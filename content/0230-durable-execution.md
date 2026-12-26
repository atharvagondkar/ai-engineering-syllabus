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

## Cheat sheet

- Checkpoint after every step; persist intent before side effects.
- Idempotency key = hash(run_id + step + tool), never time-based.
- Retry: exponential backoff with jitter, cap attempts, dead-letter with state intact.
- Interrupts suspend to storage; each needs timeout + escalation owner.
- Version state schema; test resuming old checkpoints before deploys.
