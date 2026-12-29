---
title: 'Always-on and multiplayer agent session engineering: leases, shared state, per-user authorisation'
group: Latest — Dec 2026 update
order: 524
---
# Always-on and multiplayer agent session engineering: leases, shared state, per-user authorisation

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition

The 2026-07-28 stateless core removed the initialize handshake and protocol sessions, so any server instance can handle a request — and session state became explicitly the application's problem. Always-on agents (triggered by Events, working via Tasks) and multiplayer agents (several participants in one session) both need that state engineered: durable session records with explicit handles, versioned state stores, lease-based single-owner execution, idle-cost control, shared-state concurrency rules, and per-user authorisation inside a session so one participant's credentials never serve another's request. Identity roadmap work — DPoP, Workload Identity Federation, ID-JAG, token exchange — strengthens how workloads and delegation chains prove themselves, but session engineering remains yours to build and test.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29 and primary MCP/Claude sources; author claims are labelled unverified, roadmap items are not firm commitments, and beta/stable/GA status is stated per primitive. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

Stateless protocol, stateful product. The moment an agent must remember across triggers, devices or participants, someone owns that memory, its concurrency rules and its failure modes — the only question is whether it is designed or accidental. Leases are the classic answer to 'exactly one worker owns this session' and the classic source of split-brain when expiry, clock skew and long pauses interact; fencing tokens exist because leases alone lie under pauses. Multiplayer adds a sharper edge: shared context with unshared authority. The engineering posture that works is explicitness everywhere — explicit handles, explicit state versions, explicit attribution on every tool call, explicit kill switches — because implicit session magic is what stateless design deliberately removed.

## How it works / Formal framework

- **Durable session record, explicit handles.** Session state in a versioned store keyed by explicit handle, never in connection memory; any instance can resume, and state schema versions migrate deliberately.
- **Lease plus fencing for single ownership.** Heartbeat lease to own a session, fencing token checked on every write so a paused former owner cannot corrupt state after losing the lease. Test pause-and-resume, not just crash.
- **Idle cost and wake discipline.** Sleep, compaction and wake-on-event for always-on sessions; budget caps per session and tenant; kill switches that actually stop triggers, tasks and spend.
- **Shared-state concurrency.** Serialise mutations per aggregate, optimistic concurrency on shared artefacts, presence and steering arbitration; concurrent tool calls from participants are normal, not exceptional.
- **Per-user authorisation and attribution.** Tool calls authorised as the requesting participant under session policy intersection, stamped with requester and delegation chain; context visibility redacted per participant.

The quantitative spine is:

$$\text{idle cost per agent-day}=\text{resident compute}+\text{state storage}+\text{heartbeat/wake overhead}\qquad \text{write accepted iff fencing token}=\text{current lease epoch}$$

Always-on economics are won or lost on idle cost: an agent that costs real money while doing nothing will be switched off. The fencing rule is the correctness counterpart — ownership claims expire, write authority must be proven per write.

## Diagram

```text
Durable session record with explicit handle
        |
        v
Lease acquired, fencing epoch issued
        |
        v
Triggers and tasks wake the owner
        |
        v
Shared state versioned, mutations serialised
        |
        v
Per-user authorisation and attribution per call
```

## Worked example

Hypothetical worked example (illustrative numbers only). An always-on support agent fleet holds 30,000 sessions. Resident-worker design costs $0.42 per agent-day idle; moving to durable state plus wake-on-event workers cuts idle cost to $0.05, with wake latency p95 of 1.8 seconds. During a deploy, a worker pauses for 90 seconds under garbage collection, loses its lease, then resumes and tries to write session state: the fencing epoch check rejects the write and the new owner's state survives — the exact split-brain the token exists for. Multiplayer review sessions then add a second participant class: per-user authorisation tests catch a path where an observer's prompt could invoke a diagnostic tool under the owner's credentials; intersection policy and requester stamping close it before launch. Kill-switch drill: one tenant's fleet halts triggers, tasks and spend within 60 seconds, verified by billing meters, not by UI state.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Connection-held session state | Simple to prototype | Dies with instances, breaks stateless scaling, unresumable | Prototypes only |
| Durable state plus lease/fencing | Resumable, single-owner, testable failure modes | Lease discipline and state versioning to maintain | Always-on and multiplayer production |
| Actor framework per session | Natural ownership and mailbox ordering | Framework lock-in, operational learning curve | Large fleets with strong platform team |
| Shared state, last-writer-wins | No concurrency machinery | Silent overwrites, attribution loss, participant conflicts | Disposable, single-writer artefacts only |

Review session designs with three drills: kill the owner mid-action, pause the owner past lease expiry, and have a low-authority participant request a high-authority tool. Passing all three is the bar.

## Failure modes & traps

- Leases without fencing tokens, so paused former owners write over current state.
- Session state hidden in connection or process memory after adopting a stateless protocol.
- Multiplayer context shared while authority silently follows the session creator.
- Idle always-on agents burning budget until finance switches the feature off wholesale.
- Kill switches that stop the UI but not triggers, background tasks or spend.

## Interview follow-ups

**1. How do you choose lease duration?**
Long enough to avoid churn under normal pauses, short enough for acceptable failover; fencing makes correctness independent of the choice, duration only tunes availability.

**2. Where does conversation context live versus task state?**
Separately versioned: context compacts and redacts per participant, task and session state remain durable records with explicit schemas.

**3. Concurrent tool calls from two participants on one aggregate?**
Serialise mutations per aggregate with optimistic concurrency; reads proceed in parallel under per-requester authorisation.

**4. What do identity standards change in this design?**
Stronger proof of workload and delegation chain at tool-call time, replacing pasted keys; session, lease and attribution design remain application responsibilities.

**5. First metrics for an always-on fleet?**
Idle cost per agent-day, wake latency, lease conflicts and fenced writes, budget-cap hits, kill-switch drill time.

## Mastery check

- Implement lease plus fencing with pause-and-resume tests.
- Design versioned session state that any instance can resume.
- Enforce per-user authorisation and attribution inside a shared session.
- Measure and cut idle cost per agent-day without breaking wake latency.

## Sources

- Sydney Runkle, 2026-12-28, seed post: all-in on MCP for 2027, persistent agents, Tasks/Events/Skills/Elicitation/Apps, roadmap — https://lnkd.in/p/dFbmWssC (author claims labelled; 6B downloads unverified)
- MCP project, 2026-07-28 spec release: stateless core, MRTR elicitation, cache hints — https://blog.modelcontextprotocol.io/posts/2026-07-28/ (primary source)
- MCP project, roadmap (updated 2026-11-16; current thinking, not firm commitments; next spec targeted 2027-03-30) — https://modelcontextprotocol.io/development/roadmap (primary source)
- The Dave Stack, 2026-12-08, stateless core SEPs, Skills SEP-2640, Tasks SEP-2663, MRTR SEP-2322, server-served skills supply-chain warning — https://www.linkedin.com/posts/the-dave-stack_mcp-aiagents-softwareengineering-activity-7535976936787996673-Qb5h (author claims spec-checked in sweep; 'MCP 2.0' is author label, versions are date-named)
- Re-verify fast-changing spec, extension-status and host-support claims against primary documentation before building or teaching; treat reported numbers as author claims until replicated.
