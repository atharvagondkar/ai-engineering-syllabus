---
title: Partial-failure recovery in multi-system agent workflows
group: TRACK C — AI Engineering (builder track)
order: 466
---
# Partial-failure recovery in multi-system agent workflows

> C6. Agent engineering [P1/L3]

## Definition

Partial-failure recovery is the design discipline that lets a multi-step, multi-system agent workflow survive a failure halfway through — an API timeout, a crashed worker, a rejected write — without corrupting state or duplicating side effects. It combines persisted workflow state, validation before side effects, bounded retries with timeouts, idempotency keys, and compensation actions that undo completed steps when the workflow cannot proceed. The goal is not to prevent failure, which is impossible across independent systems, but to make every intermediate state known, resumable and safe to retry.

## Intuition

A workflow that creates a ticket, charges a card and sends an email spans three systems with no shared transaction. If the email step fails, you cannot roll back the charge with a database rollback; the money has moved. Worse, if the charge request times out, you do not know whether it succeeded — the response was lost, not necessarily the operation. Retrying blindly may charge twice; not retrying may leave the workflow half done. The intuition behind recovery design is to treat every step as a recorded state transition: write down intent before acting, make each action safe to repeat, verify outcomes rather than assuming them, and define in advance how each completed step can be compensated. Then a crash is an interruption, not an ambiguity.

## How it works / Formal theory

Model the workflow as a state machine whose state is persisted outside the agent process, in a database or durable-execution engine, before and after each step. Each step records its inputs, an idempotency key, its status (pending, in-flight, succeeded, failed, compensated) and its outputs. On restart, the engine replays or resumes from the last recorded state instead of starting again.

Idempotency is the core property: an operation $f$ is idempotent if applying it twice with the same key has the same effect as applying it once, $f(f(s)) = f(s)$ in effect terms. Practically, the caller generates a unique key per logical operation and the receiving system stores the key with the result; a retry with the same key returns the original result without re-executing. Where the downstream system offers no idempotency support, the workflow must check-before-act: query for an existing artefact with a deterministic external reference before creating a new one.

Retries must be bounded and selective. Retry only transient failures (timeouts, connection resets, HTTP 429 and 5xx), with exponential backoff and jitter, a maximum attempt count, and an overall deadline; never retry validation errors (most 4xx) that will fail identically. Every call needs a timeout, because an unbounded wait converts a partial failure into a stuck workflow holding resources. Validation before side effects means checking all preconditions — permissions, balances, schema, policy — before the first irreversible action, and ordering steps so reversible steps precede irreversible ones.

When a later step fails permanently, the saga pattern applies: each step $S_i$ has a compensating action $C_i$ that semantically undoes it (refund the charge, cancel the ticket, send a correction). Compensation is not rollback; it is a new, visible action, it may itself fail and need retries, and some effects (a sent email, a disclosed secret) cannot truly be undone, only mitigated. The workflow therefore also needs a terminal "needs human attention" state with an alert, rather than infinite retry or silent abandonment. Exactly-once delivery across systems is unattainable in general; the achievable target is at-least-once execution with idempotent effects, which is effectively-once from the user's viewpoint.

## Diagram

```text
Workflow state persisted at every transition
 [validate] -> [create ticket] -> [charge card] -> [send email]
      |              |                 |                |
   no effects   idempotency      idempotency      retry-safe
                key K1           key K2           template

Failure at charge (timeout = outcome unknown):
  resume -> query by key K2 -> charged? --yes--> continue
                                   \--no---> retry with SAME K2
Permanent failure at email:
  compensate in reverse: refund (C_charge) -> cancel ticket
  -> mark workflow COMPENSATED, alert if compensation fails
```

## Worked example

Consider a hypothetical agent that onboards a customer: validate documents, create an account, provision a workspace, send a welcome email. Suppose 1,000 such workflows run daily and the provisioning API times out on 2 per cent of calls, half of which actually succeeded server-side. Without idempotency, blind retries would create duplicate workspaces for roughly 10 customers a day, while no-retry handling would strand about 10 more half-onboarded. With a persisted state record and a deterministic idempotency key derived from the workflow and step identifiers, a resume first queries provisioning status by that key: succeeded steps are skipped, unknown steps are retried with the same key so the provider deduplicates, and only genuinely failed steps consume retry budget. If validation of a later compliance check fails permanently after account creation, compensation disables the account and releases the workspace rather than leaving orphaned resources. Fault injection makes this concrete: kill the worker after each step, force each API to return 500, timeout-after-success and malformed responses in turn, and assert that final state contains exactly one account, one workspace and at most one welcome email. These figures are illustrative, not measured.

## Comparisons & trade-offs

| Mechanism | Guarantees | Cost or limit | Use for |
|---|---|---|---|
| Database transaction | Atomicity within one database | Does not span external APIs | Steps inside a single system |
| Idempotency keys | Safe retries, effectively-once effects | Needs provider support or check-before-act | Charges, creation, sends |
| Saga with compensation | Cross-system consistency, eventually | Compensation is visible and may fail | Multi-system workflows |
| Two-phase commit | Atomicity across participants | Blocking; rarely offered by SaaS APIs | Tightly coupled internal systems |
| Human escalation queue | Correct handling of ambiguity | Slow; needs staffing and runbooks | Irreversible or unclear outcomes |

## Failure modes & traps

The deepest trap is treating a timeout as a failure rather than an unknown outcome; the operation may have succeeded, so retrying without an idempotency key or a status check duplicates effects. Related traps: generating a fresh idempotency key per retry, which defeats deduplication; storing workflow state only in the agent's memory or conversation history, so a crash loses it; retrying non-transient errors until rate limits cascade; and retrying without backoff, turning a provider outage into a self-inflicted denial of service. Compensation traps include assuming every step is undoable, compensating in the wrong order, and forgetting that compensation actions themselves need idempotency and monitoring. Agent-specific traps matter too: the model re-planning from scratch on resume and choosing different steps than those already executed, tool results being summarised into context so exact identifiers are lost, and side effects hidden inside "read" tools. Finally, an unmonitored dead-letter queue is silent data loss; every terminal failure needs an owner, an alert and a runbook entry.

## Interview follow-ups

**1. A payment API times out. What do you do?** Treat the outcome as unknown. Query the payment status using the idempotency key or external reference; retry only with the same key if the provider deduplicates, otherwise reconcile before any new charge.

**2. Why is exactly-once delivery impossible here?** Because sender and receiver cannot atomically agree over an unreliable network; the practical target is at-least-once delivery plus idempotent processing, giving effectively-once effects.

**3. How do you order steps to minimise compensation?** Validate everything first, do reversible steps before irreversible ones, and place the step most likely to fail as early as its dependencies allow.

**4. What belongs in persisted workflow state?** Step statuses, inputs, idempotency keys, outputs and identifiers from each system, attempt counts, deadlines and compensation status — enough to resume without asking the model to reconstruct history.

**5. How do you test recovery?** Fault-inject each step: crash before and after the call, timeout-after-success, 5xx, malformed responses; then assert final cross-system state and side-effect counts, and rehearse the runbook.

## Mastery check

- Draw a four-step workflow, mark irreversible steps, and write a compensation for each reversible one.
- Explain timeout-as-unknown and design the resume logic for a charge step.
- Specify retry policy per error class, with backoff, jitter, caps and deadlines.
- Write the runbook entry for a workflow stuck in compensation failure.

## Sources

- Source: Reshma Sriraman — https://www.linkedin.com/posts/reshmawithai_after-interviewing-more-than-100-ai-engineers-activity-7525895826699882496-Ve7K
