---
title: Agent harness concerns (checkpointing, resumability, idempotent tools, audit log)
group: TRACK C — AI Engineering (builder track)
order: 156
---
# Agent harness concerns (checkpointing, resumability, idempotent tools, audit log)

## Definition
The agent harness is the deterministic software around the model loop: it persists state after every step (checkpointing), can resume an interrupted run without repeating completed work (resumability), guarantees that retried tool calls do not double-apply side effects (idempotency), and records who did what, when, with which inputs (audit log). The model is stateless and unreliable; the harness is where reliability is engineered. Most production agent failures are harness failures, not reasoning failures.

## Intuition
A long agent run is a multi-leg journey with layovers: processes deploy, machines die, providers time out, humans take hours to approve. Without checkpoints, every interruption restarts from zero — re-paying model costs and, worse, re-executing actions like sending emails or charging cards. The harness turns an ephemeral conversation into a durable workflow with the same guarantees backend engineers expect from job queues.

## How it works / Formal theory
Checkpoint after each node transition: serialise state, step index, and pending action to durable storage keyed by run id, with a monotonically increasing version. On restart, load the latest checkpoint and continue from the next node — the model never needs to "remember" where it was. Idempotency: every mutating tool call carries a key derived from run id plus step id (or a hash of normalised arguments); the tool records processed keys and returns the original result on replay instead of re-executing:

```text
key = sha256(run_id + ":" + step_id + ":" + tool_name)
if key in processed: return stored_result
else: execute; store (key, result) atomically with the side effect
```

The atomicity clause matters: recording the key after the side effect leaves a crash window where the charge happened but the key did not. Use the downstream system's own idempotency support (payment APIs accept idempotency keys) or a transactional outbox. Audit logs are append-only records: timestamp, actor (model version, tool, human approver), inputs hash, outputs hash, decision, and correlation ids — enough to reconstruct a run without storing raw sensitive payloads by default.

## Diagram

```text
  run --> [step] --> [checkpoint: state+step_id] --> [step] --> ...
              |              |                              |
              |         crash/restart                       v
              +---- resume from last checkpoint      [audit log append]
  mutating tool call: idempotency_key = hash(run_id+step_id+tool)
  retry with same key --> stored result returned, no double execution
```

## Worked example
Hypothetical: an invoice-processing agent runs 40 steps over 6 minutes, pausing for human approval. A deploy kills the process at step 27, after a payment was issued at step 26 but before the confirmation email. With checkpoints, the new process resumes at step 27; the payment tool, if re-invoked during recovery, returns the stored result via its idempotency key instead of paying twice. Recovery time: seconds. Without the harness, operators face a choice between restarting (double-payment risk) and manual forensic reconstruction from logs.

## Comparisons & trade-offs
| Mechanism | Protects against | Cost | Gap it leaves |
|---|---|---|---|
| Checkpointing | Process death, deploys | Storage + serialisation discipline | Side effect in flight during crash |
| Idempotency keys | Retries, resume replays | Downstream support or key store | Non-idempotent third parties |
| Audit log | Disputes, debugging, compliance | Volume, PII handling | Does not prevent, only reveals |
| Exactly-once illusion | — | — | Impossible in general; aim for at-least-once + idempotency |

## Failure modes & traps
Checkpointing state that contains non-serialisable objects or secrets. Version skew: resuming an old checkpoint with new graph code whose state schema changed — version the schema and migrate or fail loudly. Idempotency keys derived from arguments alone, so two legitimately identical payments collapse into one. Audit logs that record prompts verbatim, creating a PII honeypot; hash payloads, store references, apply retention. Clock and ordering issues when multiple workers append to one run — single-writer per run or sequence numbers. Finally, testing only the happy path: kill the process mid-run in staging and watch recovery.

## Interview follow-ups
**Q: Exactly-once tool execution — possible?** A: Not in general across systems; the practical pattern is at-least-once delivery plus idempotent receivers, giving effectively-once outcomes.
**Q: What goes in a checkpoint?** A: Full serialisable state, step position, pending action, schema version, budget counters — everything needed to resume without the model re-deriving it.
**Q: Crash after side effect, before checkpoint. Now?** A: Idempotency key lookup on resume returns the prior result; where downstream lacks support, reconcile by querying downstream state before re-acting.
**Q: Audit log vs debug log?** A: Audit is append-only, tamper-evident, actor-attributed, retention-managed; debug logs are ephemeral and verbose. Different purposes, different stores.
**Q: How do you test resumability?** A: Chaos-style: kill workers at random steps in staging, assert no duplicate side effects and eventual completion.

## Implementation notes
Choose checkpoint storage with transactional guarantees and point-in-time recovery; the checkpoint store is now part of your system of record. Keep checkpoints small by storing large artefacts by reference in object storage, since serialising megabytes of tool output after every step adds latency to every transition. Define retention: completed runs might keep checkpoints for 30 days for debugging, while regulated actions keep audit records far longer. Resume must re-validate the world, not just restore state — an approval granted yesterday for a price that changed overnight should be re-confirmed, and a tool result cached before a long pause may be stale. Handle concurrent resume attempts with a lease or lock per run id, so two workers cannot both continue the same run after a failover. Surface harness health as metrics: checkpoint write latency, resume count, idempotency-key hit rate, and runs stuck awaiting approval beyond their timeout. A spike in idempotency hits is not noise; it signals retries somewhere upstream that deserve investigation before they become duplicate side effects in a system that lacks protection.

## Cheat sheet
- Checkpoint every transition; resume from state, not from model memory.
- Idempotency key = run + step + tool; store atomically with the side effect.
- At-least-once + idempotent tools = effectively-once.
- Audit: append-only, hashed payloads, actor + correlation ids, retention policy.
- Version state schemas; test recovery by actually killing processes.
