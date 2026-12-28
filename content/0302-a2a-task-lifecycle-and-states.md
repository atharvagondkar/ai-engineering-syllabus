---
title: A2A task lifecycle and states
group: Latest — Dec 2026 update
order: 302
---
# A2A task lifecycle and states

> L10. A2A deep-dive & MCP↔A2A composition (2026)

## Definition
A2A work is organised as tasks with a defined lifecycle: submitted, working, then terminal states completed, failed, canceled or rejected, with input-required and auth-required as interrupted states that can resume. In v1.0 these are `TASK_STATE_*` enums (SUBMITTED, WORKING, INPUT_REQUIRED, AUTH_REQUIRED, COMPLETED, FAILED, CANCELED, REJECTED), tasks carry createdAt/lastModified timestamps, contextId groups related tasks into a conversation, and ListTasks returns only tasks visible to the caller.

## Intuition
A task is a work order with a status board everyone agrees on. The interrupted states are the interesting design: instead of failing when information or credentials are missing, the agent pauses the order, states what it needs, and resumes when supplied — possibly hours later, possibly after restarts. Terminal states are final: a completed or canceled order is not reopened; new work means a new task, linked by context.

## How it works
State machine discipline: valid transitions are enumerated and enforced server-side; clients must handle every state, including ones they did not expect. Submitted means accepted and queued; working means actively processing; input-required carries a message specifying what is needed (the multi-turn mechanism); auth-required signals credentials/consent must be provided, typically via a separate secure flow, after which the task resumes. Completed returns artifacts; failed returns error detail distinguishing retryable from terminal causes; canceled confirms cooperative stop; rejected means the agent declined the task outright (unsupported skill, policy, capacity) — distinct from failure during execution. Persistence: task state, history and artifacts stored durably so polling, streaming resubscription and push notifications all read consistent truth across restarts and replicas. contextId groups tasks in one conversation so agents can maintain continuity while each task remains independently trackable; referenceTaskIds link dependent work. ListTasks with caller-scoped visibility lets clients recover their tasks after disconnects without leaking others' work — authorisation on every task access, unguessable IDs. Idempotency: client-supplied message/task identifiers prevent duplicate tasks on retry. Timeouts and TTLs: tasks stuck in working or input-required expire under policy, transitioning to failed/canceled with notification rather than lingering forever.

```
SUBMITTED -> WORKING -> COMPLETED | FAILED | CANCELED
                    -> INPUT_REQUIRED -> WORKING (on reply)
                    -> AUTH_REQUIRED  -> WORKING (on credentials)
SUBMITTED -> REJECTED (declined)        terminal states never restart
```

Exercise: implement the lifecycle with persistence across restarts and tests for every transition, including illegal ones.

## Diagram

```text
  A2A task lifecycle (v1.0 TASK_STATE_*):
  SUBMITTED --> WORKING --> COMPLETED | FAILED | CANCELED
                    |  +--> INPUT_REQUIRED --> WORKING (on reply)
                    |  +--> AUTH_REQUIRED  --> WORKING (on consent)
  SUBMITTED --> REJECTED (declined outright)
  terminal states never restart; contextId groups related tasks
```

> Primary source: Agent2Agent (A2A) Protocol specification v1.0.0 — https://a2a-protocol.org/v1.0.0/specification — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a mortgage-processing agent receives a task to assess an application. It moves submitted → working while pulling documents, then input-required asking for a missing payslip; the client (a broker portal) prompts the applicant, uploads the document, and sends a follow-up message referencing the task, which resumes working. A credit-check step triggers auth-required for applicant consent via a secure link; consent granted, task resumes and completes with an assessment artifact. A duplicate submission from a retried request returns the existing task via idempotency key instead of double-processing. When the applicant withdraws, the client cancels; the agent stops, purges intermediate extracts per retention policy, and marks canceled. Every transition is timestamped and auditable — regulators can reconstruct the application's journey from task history alone.

Operational metrics follow from the lifecycle: task duration distributions per state, input-required response times, rejection and failure rates by skill, and stuck-task alerts. These numbers drive capacity planning and UX fixes — a skill with high input-required rates needs better upfront information collection. Capacity management also uses states: rejecting early under overload beats accepting tasks that will time out.

## Comparisons & trade-offs
| State | Meaning | Client action |
|---|---|---|
| SUBMITTED / WORKING | Queued / processing | Poll, stream or await push |
| INPUT_REQUIRED | Needs information to continue | Supply via follow-up message |
| AUTH_REQUIRED | Needs credentials/consent | Complete secure auth flow, then resume |
| COMPLETED | Done, artifacts available | Consume artifacts, verify |
| FAILED | Execution error | Inspect cause; retry as new task if appropriate |
| CANCELED / REJECTED | Stopped by client / declined by agent | Do not resume; new task if still needed |

## Failure modes & traps
Clients handling only completed/failed and hanging on input-required. Terminal tasks being "resumed" instead of creating linked new tasks. Task state in memory, lost on deploy. ListTasks or task fetch without caller scoping, leaking other tenants' work. No expiry for abandoned input-required tasks. Error detail too vague to decide retryability. Context continuity assumed without passing contextId.

## Interview follow-ups
**Q: Input-required vs failed?** A: Input-required is a resumable pause requesting information; failed is terminal execution error. Auth-required similarly pauses for credentials/consent.
**Q: Why are terminal states non-restartable?** A: Auditability and idempotency; new work creates a new task linked by contextId/reference IDs.
**Q: How do clients recover after disconnects?** A: Persisted task state, ListTasks with caller-scoped visibility, polling/streaming resubscription or push notifications.
**Q: Rejected vs failed?** A: Rejected means declined before execution (skill/policy/capacity); failed means execution began and errored.
**Q: How do you prevent duplicate tasks?** A: Client idempotency identifiers, server-side deduplication returning the existing task.

## Deep dive — derivations, edge cases and decision rules

### The lifecycle as an absorbing Markov chain

Model a task as a Markov chain over the non-terminal states {submitted, working, input-required, auth-required} with absorbing states {completed, failed, canceled, rejected}. Let $Q$ be the transition submatrix among transient states; the fundamental matrix $N = (I - Q)^{-1}$ gives expected visit counts, so expected steps to absorption from state $i$ is the row sum $\sum_j N_{ij}$, and absorption probabilities come from $B = NR$ where $R$ holds transitions into terminal states. This is not formalism for its own sake: it converts observed transition frequencies into forecasts. If each working period ends in input-required with probability $p = 0.25$ and otherwise completes or fails, the number of pauses is geometric with mean $p/(1-p) = 0.33$ pauses per task, and $P(\text{at least 3 pauses}) = p^3 \approx 1.6\%$. Capacity planning for the humans answering those pauses should use the tail, not the mean, because a 1.6% triple-pause rate across 10,000 daily tasks is 160 stuck conversations needing attention.

Wall-clock time decomposes differently from step count. With mean working time $w$, mean human response latency $h$, and pause probability $p$ per cycle,

$$E[T] = \frac{w + p h}{1 - p},$$

so when $h$ is measured in hours and $w$ in seconds, total latency is dominated by the $ph/(1-p)$ term and optimising model speed is nearly pointless until pause rate or response latency falls.

### A second quantified example (hypothetical)

Hypothetical: an insurance claims agent handles 4,000 tasks/day. Telemetry shows 62% complete without pausing, 28% pause once for documents, 8% pause twice, and 2% pause three or more times; mean working time is 45 seconds per cycle and median claimant response is 5 hours. Expected pauses per task are about $0.28 + 0.16 + 0.06 = 0.50$, so roughly 2,000 pause events/day need claimant action, and mean end-to-end time is dominated by $0.5 \times 5\text{h} \approx 2.5$ hours of waiting against under two minutes of compute. Sensitivity check: if better upfront document checklists cut the first-pause probability from 38% to 20% while conditional repeat-pause behaviour stays fixed, expected pauses fall to about 0.26 per task and mean waiting roughly halves to 1.3 hours — a larger win than any plausible inference speedup, which could save at most 90 seconds.

### Edge cases in state handling

Cancel racing completion is the classic race: a client cancels while the agent is writing the final artifact, and both sides must converge on one terminal state — the server's persisted transition order is the arbiter, and clients should treat the fetched task, not their cancel request, as truth. Rejected versus failed matters for retry logic: rejection (unsupported skill, policy, capacity) will usually recur on identical resubmission, whereas a transient failure may succeed, so collapsing them into one error state causes either futile retries or abandoned recoverable work. Tasks also leak: without TTLs on interrupted states, abandoned input-required tasks accumulate history and artifacts indefinitely, and ListTasks becomes an unbounded audit liability. Finally, a task that reports working forever after a worker crash is worse than a failed one, because clients wait instead of retrying; heartbeat-based reaping into failed is part of lifecycle correctness.

### Decision rules

- If $p h$ exceeds $10w$ in your telemetry, then invest in pause reduction and response UX before model latency; the arithmetic leaves no other lever.
- If a task sits in input-required or auth-required beyond its TTL (hours for interactive, days for batch), then expire it to a defined terminal state and release any reservations it holds.
- If the terminal state is rejected, then do not auto-retry without changing the request; if failed with a retryable cause, then retry with backoff and the same idempotency key.
- If cancel and completion race, then return the persisted terminal state and make artifact visibility follow that state, not the client's expectation.

### Sources

- [A2A Protocol specification](https://a2a-protocol.org/dev/specification/)
- [A2A project repository](https://github.com/a2aproject/A2A)

## Cheat sheet
- States: SUBMITTED, WORKING, INPUT_REQUIRED, AUTH_REQUIRED, COMPLETED, FAILED, CANCELED, REJECTED.
- Interrupted states resume; terminal states never restart — new linked task instead.
- contextId groups conversation; timestamps and history make tasks auditable.
- Persist state durably; scope ListTasks/fetch to the caller; unguessable IDs.
- Expire stuck tasks by policy; classify errors by retryability.
