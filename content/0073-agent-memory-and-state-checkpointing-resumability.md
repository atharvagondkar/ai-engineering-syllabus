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

## Cheat sheet
- Explicit structured state outside context; project into context per turn.
- Checkpoint at step boundaries and before writes.
- Record side effects; resume reconciles, never blindly replays.
- Version state schema; protect and expire stored state.
- Kill-test resumability in staging.
