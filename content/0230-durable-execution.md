---
title: Durable execution
group: Latest — Dec 2026 update
order: 230
---
# Durable execution

> L1. Agent runtime & harness engineering (2026)

## Definition

Durable execution means an agent run survives process crashes, deploys, and long waits: progress is checkpointed to persistent storage after each step, and on restart the run resumes from the last checkpoint instead of starting over or vanishing. Systems in this family include Temporal-style workflow engines, LangGraph checkpointers (Postgres/SQLite), and queue-backed job runners with explicit state tables. The guarantee sought is effectively-once progress: steps may execute more than once, but their visible effects happen once.

## Intuition

A thirty-step research agent that dies at step 29 has burned real money and produced nothing. Worse, a payment agent that crashes after charging but before recording the charge will, on naive retry, charge again. Durability is the difference between "the demo worked" and a system you can leave running overnight: every completed step is written down before the next begins, every side effect carries a key that makes repeating it harmless, and waiting for a human for two days costs a database row, not a held thread.

## How it works / Formal theory

Three mechanisms combine. First, checkpointing: after each node, persist (run_id, step_index, state, pending_next). Resume loads the latest checkpoint and continues. Second, idempotency: each tool call that mutates the world carries a deterministic idempotency key derived from run and step, so a replayed call returns the original result instead of repeating the effect. Third, retry policy with backoff for transient failures, and interrupts: a node can suspend the run (human approval, waiting on a webhook) and release all compute until an external event resumes it.

```
checkpoint(run_id, step, state) -> durable write before next step
idempotency_key = hash(run_id + step_index + tool_name)
tool.execute(key, args):
    if key in effects_log: return effects_log[key]   # replay, no new effect
    result = do_effect(args); effects_log[key] = result; return result
retry delay: min(cap, base * 2^attempt) + jitter,  e.g. base=1s, cap=60s
```

The subtle part is the ordering window: if the process dies after the external effect but before the checkpoint, resume replays the step. Idempotency keys close that window only if the downstream system honours them (payment APIs typically do; a random internal HTTP endpoint may not, so you build the effects log yourself). Deterministic replay engines (Temporal) additionally require workflow code to be deterministic — no wall-clock reads or random numbers outside recorded activities — because resume re-executes the code and must reach the same decisions.

Checkpoint granularity trades write cost against repeated work. Checkpointing every LLM call costs a small database write (state often 10–500 KB of messages) but saves re-paying for completed calls. For a run with 40 calls averaging $0.02, losing half the run to a crash wastes ~$0.40 plus latency; a Postgres write per step is noise by comparison. State size is the real constraint: serialising a 5 MB transcript 40 times is 200 MB of writes, so store message references or compress.

## Diagram

```text
  durable execution: workflow survives crashes/deploys
  [step A] --> [step B: tool call] --> [wait: human/timer/event]
      |              |                         |
      +--- event log / checkpoint after every step ---+
  restart: replay log, skip completed steps (idempotency keys),
  resume exactly where it stopped -- days-long runs included
```

## Worked example

Hypothetical: an invoice-processing agent runs 12 steps, including "post payment" at step 9 and human approval above $5,000 at step 8. Without durability, a deploy during approval (median wait 6 hours) kills every in-flight run; at 200 invoices/day and 15% needing approval, that is ~30 stranded invoices per deploy. With checkpointing, approval suspends the run; the resume event carries the approver's decision into state. Step 9 uses idempotency key `inv_8841:post_payment`; when a worker crashes after posting but before checkpointing, the resumed run replays step 9, the payments service returns the original transaction id, and exactly one payment exists. Retry policy: tool timeouts retry at 1 s, 2 s, 4 s, 8 s with jitter, max 5 attempts, then the run parks in a dead-letter state with full state for an operator — not silently dropped.

## Comparisons & trade-offs

| Approach | Resume granularity | Determinism required | Operational cost | Fits |
|---|---|---|---|---|
| In-memory loop | None | No | Zero | Demos, short chat turns |
| Checkpointed graph (LangGraph + Postgres) | Per node | No, state is stored | One DB table, state-size care | Most agent products |
| Temporal / durable workflow engine | Per activity, replay-based | Yes, strict | Cluster or cloud service, learning curve | Long, high-value, multi-day workflows |
| Queue + state table, hand-rolled | Per job you define | No | You own retry/DLQ logic | Simple pipelines, existing infra |
| Event-sourced log | Per event, rebuild by folding | Partially | Storage + projection code | Audit-heavy regulated flows |

## Failure modes & traps

- Checkpointing state but not the pending tool call: on resume the model re-decides and may choose a different, worse action. Persist intent before executing it.
- Idempotency keys that include a timestamp or UUID generated at call time — different on replay, so no deduplication. Derive keys from run/step identity only.
- Retrying non-idempotent tools (send email, create ticket) with the same enthusiasm as reads. Classify tools: read (retry freely), idempotent write (retry with key), irreversible (retry only with proof it did not happen).
- State schema drift: a deploy changes the state shape while old runs are suspended; resume crashes on deserialisation. Version state and write migrations, or drain runs before deploying.
- Human interrupts with no timeout or escalation: runs suspended forever, invisible. Every interrupt needs an expiry and an owner.
- Treating checkpoint storage as free and appending unbounded transcripts; prune or summarise state at node boundaries.

## Interview follow-ups

**Q1. At-least-once vs effectively-once — how do you get the latter?** Accept at-least-once execution, then make effects idempotent with deterministic keys and an effects log, so duplicates collapse into one visible outcome.

**Q2. Your agent crashed after sending an email but before checkpointing. What happens on resume?** The step replays. If the email tool checks an effects log keyed by run+step, it returns "already sent" instead of sending a duplicate. Without that log, you have a duplicate-send bug no retry policy can fix.

**Q3. When is Temporal worth it over a checkpointed graph?** Multi-day workflows, strict audit/replay needs, timers and signals at scale, and a team willing to write deterministic workflow code. For a typical product agent, Postgres checkpointing gets 90% of the value.

**Q4. How do you handle a code deploy with 10,000 suspended runs?** Version the state schema, keep old node code paths readable, test resume-from-old-checkpoint in CI with recorded fixtures, and roll out gradually while watching resume error rates.

**Q5. What do you checkpoint — full state or diffs?** Full state is simpler and fine while state stays under a few hundred KB; diffs or reference-based storage when transcripts grow. Measure state size per step before optimising.

## Deep dive — derivations, edge cases and decision rules

Durable execution rests on separating intent, effect and acknowledgement. A step that mutates the world passes through three moments: the harness records that it intends to act, the external system applies the effect, and the harness records the outcome. A crash can fall between any pair. If intent was never persisted, resume may choose a different action. If the effect happened but acknowledgement was lost, resume cannot distinguish success from failure by inspection alone. Idempotency resolves that ambiguity by making the effect addressable: replaying the same deterministic key returns the original outcome instead of applying a second effect. Formally, for key $\kappa = H(\text{run}, \text{step}, \text{tool}, \text{canonical arguments})$, the downstream system should guarantee

$$\text{apply}(\kappa, x) \circ \text{apply}(\kappa, x) = \text{apply}(\kappa, x)$$

in observable state, with the second call returning the first call's receipt. At-least-once delivery plus that guarantee yields effectively-once outcomes, whereas exactly-once execution across independent systems is generally unattainable because no atomic commit spans the model harness, network and downstream service.

Checkpoint placement follows from the same reasoning. Persist before a side effect to capture intent, persist after it to capture the receipt, and treat the interval between as a reconciliation zone rather than a gap. Human interrupts are simply long-lived checkpoints with an external resume event, which means expiry, ownership and authorisation of the resuming actor belong in the state schema. Replay-based engines add another constraint: workflow code must be deterministic so re-executing history reconstructs the same decisions, while nondeterministic work is pushed into activities whose results are recorded.

Suppose a hypothetical grants-disbursement agent processes 3,000 cases daily across nine steps, checkpoints averaging 180 KB of state, and each run waits a median of five hours for approval. Storage for one day of checkpoints, keeping every step, is roughly $3000 \times 9 \times 180\text{ KB} \approx 4.9$ GB before indexes and replication, which argues for pruning intermediate checkpoints after completion while retaining an audit summary. Sensitivity check: if transcript-heavy state grows to 900 KB per checkpoint, daily volume jumps to about 24 GB, and write latency may rival tool latency; storing references to large artefacts instead of embedding them becomes mandatory rather than elegant. On reliability, if workers crash during 0.4% of payment steps and idempotency is absent, expected duplicate-payment exposure is $3000 \times 0.004 = 12$ cases daily, a number that dwarfs most model-quality concerns.

Edge cases include clocks and schemas as much as crashes. A timer that fires during a deploy must not be lost or doubled. Resuming a month-old run under new policy may be legally wrong even when technically clean, so policy version belongs in state. Compensating actions can fail halfway, leaving a saga neither completed nor undone. Secrets captured in checkpoints outlive their intended scope. Two resume events racing, such as an approver clicking while a timeout escalates, need compare-and-swap transitions rather than last-writer-wins updates.

Use thresholds tied to blast radius. If a step is irreversible and its receipt cannot be queried, then require pre-persisted intent, a deterministic idempotency key and a manual reconciliation path before automation. If median human wait exceeds the deploy interval, then checkpointed suspension is compulsory; in-memory runs will strand work. If checkpoint state exceeds roughly 500 KB per step, then externalise transcripts and artefacts by reference. If a suspended run's schema or policy version is older than the supported migration window, then route it to an operator instead of resuming silently. If retry attempts exceed five without a changed input or error class, then park the run with full state and page an owner; further retries are noise, not resilience.

### Sources
- Temporal, What Is Durable Execution?: https://docs.temporal.io/durable-execution
- Temporal, Workflow Execution Overview: https://docs.temporal.io/workflow-execution

## Cheat sheet

- Checkpoint after every step; persist intent before side effects.
- Idempotency key = hash(run_id + step + tool), never time-based.
- Retry: exponential backoff with jitter, cap attempts, dead-letter with state intact.
- Interrupts suspend to storage; each needs timeout + escalation owner.
- Version state schema; test resuming old checkpoints before deploys.
