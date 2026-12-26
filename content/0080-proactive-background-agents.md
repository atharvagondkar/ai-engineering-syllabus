---
title: Proactive/background agents
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 80
---
# Proactive/background agents

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition

A proactive or background agent acts without a user prompt in the moment: it wakes on a schedule, an event, or a threshold crossing, does work — monitoring, researching, drafting, reconciling — and surfaces results or requests approval asynchronously. The user delegates an outcome and a mandate ("watch competitor pricing and alert me on changes over 5%") rather than issuing each step. Its defining design problem is initiative: acting enough to be useful, never so much that it surprises, spams, or spends without consent.

## Intuition

Reactive assistants wait; background agents are staff. A good chief of staff prepares the briefing before you ask, but also knows which decisions are theirs and which need you. That judgement — mandate, thresholds, escalation — is the product. Technically the agent is unremarkable (cron plus tools plus a model); the hard parts are deciding when to interrupt a human, proving what it did while unsupervised, and bounding cost when nobody is watching the meter.

## How it works / Formal theory

Triggers come in four kinds: time-based (daily digest), event-based (new ticket, file changed, webhook), threshold-based (metric crosses a bound), and chained (another agent or workflow finished). Each run needs durable state: what it saw last time, what it already reported, and idempotency keys so a retried run does not send duplicate alerts or repeat a payment.

```text
run = trigger -> load state/checkpoint -> gather -> decide (act / notify / stay silent)
notify only if expected_value(alert) > interruption_cost
     ≈ P(actionable) * value_if_acted  >  attention cost + false-alarm trust loss
```

The notify/silent decision is the core algorithm. Precision matters more than recall for interruptions: a background agent that cries wolf gets muted, and a muted agent has zero value regardless of capability. Design patterns include digesting (batch low-urgency findings), severity tiers (act silently, log, notify, page), deduplication against previous reports, and "no news" suppression — reporting only deltas.

Mandate design specifies scope (which data, which actions), budgets (tokens, money, actions per day), approval gates (draft vs send), quiet hours, and expiry (mandates should lapse and be renewed, not run forever). Observability must be retrospective: an activity log the user can audit — what ran, what it read, what it changed, what it cost — because trust in unsupervised work comes from inspectability after the fact.

Cost control differs from interactive use: a runaway loop at 3 a.m. burns budget with no user present to stop it. Hard caps per run and per day, circuit breakers on repeated failures, and dead-letter handling for poison inputs are mandatory, not polish.

## Diagram

```text
+--------------------------------+
| Trigger: schedule/event        |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Load state, gather             |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Act / notify / stay silent     |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Value beats interruption cost? |
+--------------------------------+
                 |
               `-- fail / no: block, escalate, or roll back
```

## Worked example

Hypothetical: a sales-ops background agent watches CRM accounts for risk signals — champion left the company, usage dropped 30%, support escalations rose. It runs nightly over 2,000 accounts. Version one alerts on any signal: 140 alerts a week, account owners ignore them within a fortnight. Version two scores combined signals, alerts only the top tier (about 12 a week), digests the rest weekly, and suppresses repeats for 14 days. Hypothetical outcome: alert-to-action rate rises from 9% to 61%, and two churn saves are attributed in a quarter. The model did not improve; the interruption policy did.

## Comparisons & trade-offs

| Pattern | Initiative | User burden | Risk |
|---|---|---|---|
| Scheduled report | Low: fixed cadence | Reading time | Stale, ignored digests |
| Event-triggered alert | Medium | Interruptions | False alarms, alert fatigue |
| Draft-and-approve | Medium: prepares, human sends | Approval clicks | Approval rubber-stamping |
| Act-within-mandate | High: executes bounded actions | Audit review | Silent wrong actions at scale |
| Fully autonomous | Highest | Exception handling | Cost, trust, compliance exposure |

## Failure modes & traps

- Alert fatigue: low-precision notifications train users to ignore everything, including the critical alert. Optimise precision; digest the rest.
- Silent drift: the agent keeps running after the goal, data source, or owner changed. Mandates need expiry and re-confirmation.
- Duplicate and replayed actions: retries without idempotency send the email twice or file the ticket twice. Every side effect needs a dedup key.
- Unbounded cost: loops, retries, and large contexts at machine speed with no human present. Per-run and per-day hard caps plus circuit breakers.
- Acting on stale state: decisions from yesterday's snapshot after the world changed. Timestamp inputs; re-check before irreversible actions.
- Invisible work: no audit log means the first mistake destroys trust in all prior correct work. Log reads, decisions, actions, and cost per run.

## Interview follow-ups

**Q1. What makes a background agent different from a cron job with an LLM call?** Mandate, state, judgement about interrupting, approval gates, budgets, and auditability. The scheduling is trivial; the trust architecture is the product.

**Q2. How do you decide when it should notify the user?** Expected value of acting versus interruption cost, with precision favoured over recall; severity tiers, digests, dedup windows, and delta-only reporting.

**Q3. How do you prevent runaway cost overnight?** Hard per-run/per-day budgets enforced outside the model, step caps, circuit breakers on repeated failure, and alerts on spend velocity.

**Q4. How does the user stay in control?** Explicit mandate with scope, budget, approval gates, quiet hours, expiry, pause/kill switch, and a readable activity log.

**Q5. How do you evaluate it?** Alert precision and action rate, task completion, cost per run, duplicate-action rate, and user mute/opt-out rate as the ultimate trust signal.

## Cheat sheet

- Triggers: schedule, event, threshold, chain; always with durable state + idempotency.
- Core decision: act / notify / stay silent; precision beats recall for interruptions.
- Mandate = scope + budget + approval gates + quiet hours + expiry.
- Digest low urgency; page only on high severity; suppress repeats.
- Hard cost caps and circuit breakers — nobody watches at 3 a.m.
- Audit log of reads, decisions, actions, cost; trust is retrospective.
- Kill switch and pause must be one click and actually work.
