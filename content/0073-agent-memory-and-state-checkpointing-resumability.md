---
title: Agent memory and state, checkpointing, resumability
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 73
---
# Agent memory and state, checkpointing, resumability

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
Agent memory and state are the information an agent carries across steps and sessions: task state (goal, plan, progress, intermediate results), working memory (recent observations), and long-term memory (facts and preferences). Checkpointing persists state at defined points so execution can resume after interruption, failure, or human review, rather than restarting or losing work.

## Intuition
A long task without checkpoints is a document edited for hours without saving. State is the agent's notebook: what it is trying to do, what it has done, what it found, and what remains. Checkpointing writes that notebook to disk so a crash, deploy, or approval pause does not erase the work.

## How it works / Formal theory
State should be explicit and structured — goal, plan with step statuses, collected evidence, decisions, budgets consumed — stored outside the model context and projected into context each iteration. Checkpoints occur at step boundaries or before irreversible actions, serialising state with version, timestamp, and idempotency records of completed side effects. Resumability requires that re-executing from a checkpoint does not duplicate side effects: completed tool calls are recorded, and resume logic skips or reconciles them.

```
state = {goal, plan[], step_status, evidence[], decisions[], budget_used, side_effects[]}
checkpoint: persist(state) at step boundaries / pre-write; resume: load, reconcile, continue
context each turn = projection of state (pinned goal + summary + recent observations)
```

Memory layers mirror human terms usefully: working memory in context, episodic records of past tasks, semantic facts extracted for reuse. Each layer needs write governance, expiry, and retrieval policy, as with general LLM memory, plus task-state integrity checks on resume.

## Diagram

```text
+-----------------------------------+
| Agent state                       |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Checkpoint at step boundary       |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Crash / pause                     |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Resume: load + reconcile          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Continue without replaying writes |
+-----------------------------------+
                  |
                <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: a migration agent processes 2,000 records over three hours, checkpointing after each batch of 50 with completed record IDs and error list. A deploy restarts the service mid-run; on resume, the agent loads the last checkpoint, skips 1,350 completed records, retries 12 recorded failures, and finishes without duplicates. Without checkpointing, the restart would reprocess from scratch and double-apply updates. The checkpoint design, not model quality, made the long task operable.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| State only in context | Simple | Lost on crash/length, drift |
| Structured external state | Resumable, auditable | Schema and sync design |
| Checkpoint per step | Fine-grained recovery | Storage/write overhead |
| Event sourcing | Full history, replay | Complexity, growth |
| Summary-only memory | Compact | Detail loss, unverifiable |

## Failure modes & traps
- Side effects repeated on resume because completions were not recorded.
- State schema changes breaking resume of in-flight tasks.
- Context summary drifting from true state; model acts on stale beliefs.
- Checkpoints containing secrets or personal data without protection.
- No expiry: ancient task state resurrected inappropriately.
- Concurrent executions mutating the same state without locking.

## Practical playbook
Define state schema explicitly with versioning and migration paths, since long-running tasks outlive deploys. Checkpoint at step boundaries and before irreversible actions, recording side-effect completions with idempotency keys. Test resumability by killing processes mid-task in staging and verifying no duplicates, no lost progress, and correct error handling. Project state into context deliberately: pinned goal and constraints, plan status, key evidence, recent observations, remaining budget. Protect stored state with encryption, access control, and retention limits, and expose state inspection for debugging and user transparency. Handle concurrency with locks or single-writer assignment per task. Measure resume success rate and checkpoint overhead as operational metrics.

Distinguish task state from long-term memory governance: task state is operational and expires with the task; extracted long-term facts need consent, correction, and deletion paths. Conflating them creates privacy debt.

State inspection tooling pays for itself quickly: operators who can view an agent's goal, plan status, evidence, and pending actions resolve stuck tasks in minutes and spot systematic planning errors across many runs. Expose a redacted state view to users for long tasks as well, showing progress and what remains; transparency converts anxious waiting into supervised collaboration. Aggregate state analytics — common failure steps, budget exhaustion points, resume frequency — guide harness and prompt improvements with evidence instead of anecdote. Treat state as a product surface, not merely an implementation detail hidden in a database.

Retention policy for completed task state balances debugging value against privacy and storage cost, with shorter retention for state containing personal data.

Archiving state with the final answer also supports later audits of why an agent acted as it did, which regulated workflows increasingly require as a matter of record.

## Interview follow-ups
**Q1: Why externalise agent state?** Resumability, audit, context projection, and survival across crashes and deploys.
**Q2: Checkpoint design essentials?** Step boundaries, side-effect records with idempotency, schema versioning, protected storage.
**Q3: Resume without duplicates?** Record completed actions; reconcile or skip on resume; idempotent tool design.
**Q4: State versus memory?** Task state is operational and temporary; long-term memory is governed facts with consent and deletion.
**Q5: Test resumability?** Kill mid-task in staging, verify recovery, no duplicate side effects, correct continuation.

## Deep dive — derivations, edge cases and decision rules

Checkpointing is an optimisation problem with a classical answer. Let a long agent run make progress at unit rate, let writing a checkpoint cost $c$ seconds of overhead, and let failures (deploys, OOM kills, provider timeouts) arrive as a Poisson process with rate $\lambda$ per second. If you checkpoint every $\tau$ seconds, overhead per unit time is $c/\tau$, and expected lost work per failure is $\tau/2$ (on average you are halfway through an interval), so expected rework per unit time is $\lambda\tau/2$. Minimising total waste $W(\tau)=c/\tau+\lambda\tau/2$ gives

$$\tau^{*}=\sqrt{\frac{2c}{\lambda}}.$$

If a checkpoint write takes 2 seconds and failures occur once per hour ($\lambda=1/3600$), then $\tau^{*}=\sqrt{14400}=120$ seconds. Checkpoint every step and you spend more time serialising than working; checkpoint hourly and each deploy destroys half an hour of tool calls you may have paid for. The formula also tells you what to optimise: cheaper, incremental checkpoints (diffs rather than full state) shrink $c$ and licence much finer granularity.

**Second worked example (hypothetical).** A research agent runs 40 minutes, checkpointing full state of 8 MB every 30 seconds: 80 writes, 640 MB written, trivial. But its state includes a growing transcript, so by minute 40 each checkpoint is 60 MB and serialisation blocks the loop for 6 seconds; effective overhead is 20% and rising quadratically. Switching to append-only event log plus periodic snapshot — events are small deltas, snapshot every 10 minutes — cuts write volume by roughly an order of magnitude and makes resume a replay problem instead of a blob-load problem. Sensitivity runs the other way for side effects: if each step sends an email or charges a card, the cost of rework is not time but duplicate actions, so $\lambda\tau/2$ understates loss and you must checkpoint *before* the side effect with an idempotency key recorded, then mark completion after.

Memory design separates three stores that are often conflated. Working state is the current task's structured scratchpad and must be checkpointed exactly. Episodic memory is the record of past runs, useful for audit and few-shot retrieval, and can be lossy. Semantic memory is distilled facts about the user or domain, where the danger is not loss but false persistence: a wrong "fact" written once is retrieved confidently forever. Retrieval over memory is a ranking problem, not a lookup; scoring by embedding similarity alone resurrects stale, superseded facts, so combine similarity with recency and explicit supersession links, and store provenance and confidence with every memory item.

Edge cases: resuming with a newer model or prompt version than the checkpoint was created under, so the agent disowns its own plan; checkpoint schemas that evolve without migration, bricking in-flight runs on deploy; two workers resuming the same thread concurrently after a lease expires, double-executing tool calls; and poisoned checkpoints, where a corrupted or adversarially influenced state is faithfully restored. Decision rules: make every tool call idempotent or record intent before execution; version your state schema and test resume across deploys; hold a fencing token or lease per run so only one resumer wins; expire and summarise memory rather than accumulating it unboundedly; and rehearse recovery — kill the process mid-run in staging weekly, because an untested resume path is a hypothesis, not a feature.

### Sources
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)
- [Temporal documentation (durable execution)](https://docs.temporal.io/)

## Cheat sheet
- Explicit structured state outside context; project into context per turn.
- Checkpoint at step boundaries and before writes.
- Record side effects; resume reconciles, never blindly replays.
- Version state schema; protect and expire stored state.
- Kill-test resumability in staging.
