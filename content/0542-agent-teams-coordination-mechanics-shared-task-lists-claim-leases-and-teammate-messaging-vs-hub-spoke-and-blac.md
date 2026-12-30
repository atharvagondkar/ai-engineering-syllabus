---
title: 'Agent Teams coordination mechanics: shared task lists, claim leases and teammate messaging vs hub-spoke and blackboard'
group: Latest — Dec 2026 update
order: 542
---
# Agent Teams coordination mechanics: shared task lists, claim leases and teammate messaging vs hub-spoke and blackboard

> Sub-agent modes · AI Engineering

## Definition

Shared-task-list coordination is the mechanism where a team of agents coordinates through a task state machine — pending, claimed, in-progress, blocked, done, failed — that teammates self-claim from, with dependency edges, claim leases, direct teammate messaging and a lead who decomposes, synthesises and shuts the team down. It differs from hub-spoke supervisor delegation, where workers report only to the lead and summaries lose detail, and from blackboard shared state, where agents read and write shared memory under optimistic locking and contend on stale reads. The task list is a concurrency primitive, and it must be engineered like one: atomic claims, fencing, crash recovery and a measured coordination tax.

> Evidence note: seed post by Sumeet Pannu, 2026-12-28. Vendor claims checked against primary documentation crawled 2026-12-29. Honesty labels: /boost, /swarm and /teamwork are real first-party Antigravity commands per primary Google docs, with a plan discrepancy — current docs say /swarm on all plans, older posts say Pro/Ultra preview; date-stamp either. Compose is not a command; it is author framing for composing your own orchestration. Claude Code Agent Teams are experimental and disabled by default (CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1), with known limitations around session resumption, task coordination and shutdown, and no worktree isolation for teammates — partition files manually. Codex worktrees start in detached HEAD, not on a clean branch, and Codex Automations / review queue are now documented as Scheduled tasks with a Scheduled inbox. A separate or different-model reviewer is a blind-spot rationale, not a guarantee. Hypothetical numbers below are labelled.

## Intuition

A shared to-do list that agents edit politely works in the demo and fails in the first real run: two teammates claim the same task, a crashed teammate's task never returns, a stalled claimant revives and overwrites the new owner's work, dependents wait forever on a failed blocker, and coordination chatter consumes the parallelism the team was bought for. None of these are model problems; they are distributed-systems problems wearing agent clothes, and the fixes are the classic ones — compare-and-swap claims, leases with heartbeats, fencing epochs, dependency transactions, orphan alarms. The vendor surfaces differ mainly in which substrate they chose: Claude Code Agent Teams pair a shared task list (for agents that have the Task tools; others coordinate by message) with direct teammate messaging; Antigravity /swarm uses a public board with mentions, no private worker messages, idle members sleeping at zero tokens and a verifier per few workers; Codex largely declines peer coordination and invests in worktree isolation plus a human review inbox. Choosing a substrate is choosing which failures you will engineer against.

## How it works / Formal framework

- **Task as state machine with a contract.** Each task carries scope (files owned), acceptance check (test command or verifier), blocked-by edges, attempt count, claim epoch, lease expiry and a result contract: structured return with evidence — commands run, outputs, files touched — not prose summary. Transitions are timestamped with the actor, so the list doubles as an audit log. The lead owns decomposition quality; teammates self-claim the next unassigned, unblocked task, which is the documented Agent Teams behaviour and the reason decomposition granularity decides contention.
- **Atomic claiming.** Claim is a compare-and-swap on task version: exactly one teammate commits, losers re-read and claim elsewhere. Log contention rate; sustained high contention means tasks are too few or too coarse, and the fix is decomposition, not retries. The same transaction that completes a task unblocks its dependents, so readiness is never stale.
- **Leases, heartbeats, fencing.** A claim is a lease, not ownership. Lease TTL comes from the task-duration distribution and covers heartbeat gaps, not whole tasks; progress signals — tool calls, commits, test runs — extend it. Expiry returns the task to pending with attempt count incremented and partial artifacts (branch, diff, notes) preserved so the next claimant resumes instead of restarting. Fencing tokens, a monotonic claim epoch checked on every write, stop a revived stale claimant from overwriting the new owner's result — the classic lease bug, and the one most likely to ship silently. Cap attempts and escalate to the lead rather than reclaim-looping.
- **Dependencies and the critical path.** A task is claimable only when all blocked-by tasks are done; cycles are detected at decomposition time. Stragglers on the critical path idle the team, so the lead splits long-pole tasks, reassigns, or accepts explicit degradation. A permanently failed blocker triggers a lead decision — split, substitute a fallback, or mark dependents degraded with a changed acceptance check — and orphaned tasks alarm immediately. Silent stalls are the failure to design out.
- **Messaging discipline.** Direct teammate messaging earns its keep in competing-hypothesis debugging and cross-checking, where teammates challenge each other's findings; it destroys value as ambient chatter. Compare substrates honestly: hub-spoke (auditable, lead bottleneck, summary detail loss), blackboard (shared evolving state, optimistic locking, stale reads), public board with mentions (/swarm: no private messages, zero-token idle, a monitor that posts only on silence), mailbox plus task list (Agent Teams). Cap message volume per task, require evidence-bearing messages, and measure coordination tokens per accepted task.
- **Isolation is a separate axis.** Coordination does not imply filesystem safety. Agent Teams provide no worktree isolation for teammates, so partition files per teammate or add worktrees yourself; Codex worktree chats start in detached HEAD under a managed directory, with the branch created only when keeping work; Antigravity /teamwork uses a dedicated project directory with exclusive file ownership and milestone gates. Parallel writers on shared files without one of these is overwrite roulette, whatever the task list says. Verification rides on top: a verifier reading diffs and running tests, pinnable to a different model in /swarm — a blind-spot rationale, not a guarantee, because same-model reviewers share correlated errors and no vendor claims elimination.
- **Shutdown and refusal criteria.** Shutdown is designed, not hoped for: the lead drains or kills, teammates checkpoint, task list and mailbox cleanup is verified — experimental team modes document limitations exactly in resumption, task coordination and shutdown. Refuse the team for sequential or same-file dependency-heavy work, weak acceptance checks, tasks so small the coordination tax dominates, or a saturated human review queue. Prove the envelope: same task set via supervisor hub-spoke versus shared-task-list team, compared on success rate, cost, wall-clock, conflict rate, duplicate and orphaned rate, and coordination tokens.

$$ \text{coordination tax} = \frac{\text{claim} + \text{heartbeat} + \text{messages} + \text{reclaim rework}}{\text{accepted tasks}} \qquad \text{team wins only if wall-clock saved} > \text{tax} + \text{extra context-window cost} $$

## Diagram

```text
Lead decomposes -> task list (state machine)
                     pending --CAS claim--> claimed --heartbeat--> in-progress
                        ^                      | lease expiry          |
                        |                      v                       v
                        +---- requeue (attempt+1, artifacts kept)   done/failed
                     blocked --all blocked-by done--> pending        |
                        ^                                            |
                        +----------- unblock (same transaction) -----+
Teammates: self-claim next unblocked task, message peers (capped,
evidence-bearing), write only with current fencing epoch
Isolation axis (separate): file partition | worktrees (detached HEAD)
                           | exclusive ownership
Verifier: reads diffs, runs tests, sends problems back to author
Lead: synthesis, straggler/orphan handling, shutdown + cleanup check
```

## Worked example

Hypothetical worked example (illustrative numbers only): 24 tasks, 4 teammates, hypothetical median task duration 6 minutes, lease TTL 4 minutes with 30-second heartbeats extended by progress signals. One teammate crashes mid-claim; heartbeats stop, the lease expires, the task returns to pending with its partial diff preserved and attempt count incremented; another teammate reclaims at a higher fencing epoch, and when the crashed agent revives and tries to write, the epoch check rejects it. Hypothetical outcome: team wall-clock 41 minutes versus supervisor hub-spoke 68, token cost 2.9x, one duplicate claim prevented by compare-and-swap, zero orphaned tasks, coordination tax measured in messages and heartbeats per accepted task. The numbers are invented; the mechanisms — atomic claim, lease plus fencing, dependency unblocking in one transaction, crash recovery with preserved artifacts, isolation as a separate axis — are the transferable design. Vendor framing is primary-documented: /boost, /swarm and /teamwork real with the /swarm plan discrepancy, compose is not a command, Agent Teams experimental with no worktree isolation, Codex detached HEAD worktrees and Scheduled tasks with a Scheduled inbox, reviewer as blind-spot rationale, not a guarantee.

## Failure modes

- Treating the shared task list as a shared document: without atomic compare-and-swap claiming, two teammates take one task and both bill you for it.
- Leases without fencing tokens, so a stalled claimant revives after expiry and overwrites the new owner's accepted result.
- Assuming team mode implies filesystem isolation; Agent Teams teammates share the workspace with no worktree isolation, so unpartitioned parallel edits overwrite each other.
- Unbounded teammate messaging, where coordination chatter consumes the parallelism gain and the token budget while looking like collaboration.
- Dependency stalls with no orphan alarm: a failed blocker quietly idles half the team until a human notices the wall-clock.
- Correlated convergence: same-model teammates quickly agree on one wrong hypothesis; mitigate with explicitly competing hypotheses, a different-model verifier where supported, and test evidence per claim — remembering the reviewer is a blind-spot rationale, not a guarantee.
- No refusal criteria and no supervisor baseline, so the team runs on sequential, same-file, unverifiable work because teams are fashionable.

## Comparisons

Versus hub-spoke supervisor: auditable delegation and cheap summaries, at the price of a lead bottleneck and detail loss; the task list wins when peer cross-checking and self-claiming matter. Versus blackboard: shared evolving state suits read-heavy collaboration; exactly-once claiming with dependencies and crash recovery wants a task state machine with leases. Versus /swarm's public board: board briefs and mentions with zero-token idle trade private negotiation for auditability and cost control. Versus worktree chats plus Scheduled inbox: isolation and human review instead of peer coordination — a different answer to parallelism, strongest when tasks are independent and review capacity is the constraint. Versus sequential challenge rounds (/boost): depth on one coupled problem instead of breadth across many.

## Sources

- Sumeet Pannu, 2026-12-28, https://lnkd.in/p/d54V4ee2 (seed; vendor claims labelled, honesty labels above)
- Anthropic Claude Code docs: https://code.claude.com/docs/en/agent-teams , https://code.claude.com/docs/en/agents
- Google Antigravity docs: https://antigravity.google/docs/swarm/ , https://antigravity.google/docs/boost/ , https://antigravity.google/docs/teamwork/ , https://antigravity.google/docs/subagents/
- OpenAI Codex docs: https://learn.chatgpt.com/docs/agent-configuration/subagents , https://learn.chatgpt.com/codex/environments/git-worktrees , https://developers.openai.com/codex/app/automations
- Alejandro Roman, Agent Teams intro (author claims unverified): https://www.linkedin.com/posts/aromanarguello_claudecode-activity-7426643881666027520-4g6m
