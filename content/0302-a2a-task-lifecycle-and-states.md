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

## Cheat sheet
- States: SUBMITTED, WORKING, INPUT_REQUIRED, AUTH_REQUIRED, COMPLETED, FAILED, CANCELED, REJECTED.
- Interrupted states resume; terminal states never restart — new linked task instead.
- contextId groups conversation; timestamps and history make tasks auditable.
- Persist state durably; scope ListTasks/fetch to the caller; unguessable IDs.
- Expire stuck tasks by policy; classify errors by retryability.
