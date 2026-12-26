---
title: Durable execution for agents: checkpoint, resume, idempotency
group: Latest — Dec 2026 update
order: 322
---
# Durable execution for agents: checkpoint, resume, idempotency

## Definition

Durable execution means an agent run survives process crashes, deploys and machine failures, resuming from persisted state rather than restarting or vanishing. It rests on three mechanisms: checkpointing state after each step, resuming from the last checkpoint on recovery, and idempotent tools so that re-executing a step after a crash does not repeat side effects — no double payments, duplicate emails or double bookings.

## Intuition

A long agent task is like a multi-day trek: you do not restart from base camp because you slept. You mark where you stopped, what you are carrying and what you already paid for. The hard part is the moment of the crash: if the process died just after charging a card but before recording that it charged, resuming naively charges again. Durable execution is mostly about surviving that ambiguity window honestly.

## How it works / Formal theory

After each step, persist a checkpoint: step index, agent state (messages, variables, plan progress), tool results so far, budget consumed and pending intent. On restart, load the latest checkpoint and continue. The ambiguity window — side effect performed, checkpoint not yet written — is closed by idempotency: every side-effecting tool call carries an idempotency key derived deterministically from run ID + step ID; the tool (or a deduplication layer in front of it) records keys and returns the original result for repeats instead of re-executing.

```text
checkpoint(run_id, step, state, budget_spent) after every step
tool_call(key = hash(run_id, step, tool, args)):
    if key in dedup_store: return stored_result
    else: execute, store (key -> result), return result
resume: load last checkpoint; re-issue in-flight step with SAME key
guarantee: at-least-once execution + idempotent tools = effectively-once effects
```

Systems in this space — workflow engines like Temporal, or agent frameworks with built-in checkpointers (for example LangGraph persistence) — provide the machinery; your job is designing steps as resumable units, keeping state serialisable, and making every side effect idempotent or compensatable. Human-wait steps (approval, input-required) are checkpoints too: the run parks durably for hours or days, consuming no worker.

## Diagram

```text
+--------------------------------------------------------------------+
| Durable execution for agents: checkpoint, resume, idempotency      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Checkpoint every step; resume from last checkpoint              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. At-least-once execution + idempotent tools = effectively-once   |
| effects                                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Idempotency keys deterministic: hash(run, step, tool)           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Human waits are parked checkpoints with TTLs                    |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an agent processing a 200-invoice batch, paying approved invoices. At invoice 137 the worker is killed during a deploy — after the payment API succeeded, before the checkpoint wrote. On resume, the step re-issues with the same idempotency key; the payment layer returns the original transaction ID without charging again. The batch completes with exactly 200 payments. Test protocol: kill the process at randomised points across 50 runs (hypothetical), assert zero duplicate payments and zero lost invoices. Without idempotency keys, the same test produces duplicates in roughly the fraction of runs where the crash lands in the ambiguity window — rare per run, certain at scale.

Checkpoint storage choices follow run characteristics: a database row per checkpoint suits most systems, with object storage for large artifacts referenced by pointer rather than embedded. Retention matters too — checkpoints contain conversation and tool data, so they inherit privacy, encryption and deletion obligations, and completed runs should expire checkpoints on a defined schedule rather than accumulating a shadow copy of every interaction forever.

## Comparisons & trade-offs

| Approach | Crash behaviour | Duplicate risk | Complexity |
| --- | --- | --- | --- |
| In-memory run | Lost entirely | Restart duplicates work | Lowest |
| Checkpoint only | Resume from last step | In-flight step may duplicate | Medium |
| Checkpoint + idempotent tools | Resume safely | Effectively-once effects | Medium–high |
| Workflow engine (Temporal-style) | Managed durability, timers, signals | Effectively-once with idempotent activities | Platform adoption |
| Compensating transactions | Undo duplicates after fact | Window of incorrectness | High; not always possible |

## Failure modes & traps

- **Non-idempotent tools:** payment/email/booking calls without keys; the first crash in the ambiguity window double-acts.
- **Checkpointing too rarely:** every 20 steps means replaying 19 steps of model spend and tool calls after each crash.
- **Unserialisable state:** live objects, open connections or lambdas in agent state that cannot persist.
- **Random idempotency keys:** generating a fresh key on retry defeats deduplication; keys must derive deterministically from run + step.
- **State schema drift:** deploying new code that cannot read old checkpoints, stranding parked runs; version checkpoint schemas.
- **No parked-run expiry:** approval waits accumulating forever, holding reservations; TTLs with defined terminal states.

## Interview follow-ups

**Q1. Why is checkpointing alone insufficient?** The crash can land after a side effect but before its checkpoint. Resume re-executes that step; only idempotency prevents the duplicate effect.

**Q2. How do you derive idempotency keys?** Deterministically from run ID, step ID and tool identity — same step, same key, across crashes and retries. Stored with the result in a dedup layer.

**Q3. What goes in a checkpoint?** Step index, serialisable agent state, tool results, budget consumed, pending intent — enough to resume without re-asking the model to reconstruct history.

**Q4. Build or buy durability?** Workflow engines give timers, signals and replay; frameworks give checkpointers. Hand-rolling is justified only for narrow, well-understood runs.

**Q5. How do you test durability?** Kill processes at randomised points, including mid-tool-call, and assert effectively-once side effects and completion across many runs.

## Cheat sheet

- Checkpoint every step; resume from last checkpoint.
- At-least-once execution + idempotent tools = effectively-once effects.
- Idempotency keys deterministic: hash(run, step, tool).
- Human waits are parked checkpoints with TTLs.
- Version checkpoint schemas; test by killing mid-run.
