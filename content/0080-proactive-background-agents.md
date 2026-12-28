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

## Deep dive — derivations, edge cases and decision rules

A proactive agent's core decision — interrupt or stay silent — is a classification problem governed by base rates, and base rates are brutal. Suppose a genuinely urgent event occurs on 0.5% of account-days, and the agent's detector has 90% sensitivity and 95% specificity. By Bayes' rule, the probability an alert is real is

$$P(\text{real}\mid\text{alert})=\frac{0.9\times0.005}{0.9\times0.005+0.05\times0.995}\approx\frac{0.0045}{0.0543}\approx8.3\%.$$

Eleven of twelve interruptions are false, and users will mute the agent within weeks regardless of how good the demo felt. Raising specificity to 99.5% lifts precision to about 47% — still half false. This is why proactive systems live or die on precision engineering: combining independent signals, requiring persistence across two checks, and reserving interruption for the tier where precision is demonstrably high, while everything else goes to a digest the user reads on their own schedule.

**Second worked example (hypothetical).** An agent watches 2,000 accounts nightly for churn risk; true churn events run at 10 per week. Version one alerts on any single signal: 140 alerts weekly, of which 8 are real — 6% precision, and owners stop opening them. Version two requires two independent signals (usage drop plus champion departure, say) or one signal persisting three days: 14 alerts weekly, 7 real, 50% precision, while recall falls from 80% to 70%. Expected value decides: if catching a churn event early saves \$3,000 in expectation and each alert costs 20 minutes of owner time valued at \$25, version one nets $8\times3000-140\times25=\$20{,}500$ on paper but zero in practice once ignored; version two nets $7\times3000-14\times25=\$20{,}650$ and stays trusted. Sensitivity: if alert cost is really 45 minutes including context-switching, version one's net falls by a further \$2,300 while version two barely moves — interruption cost estimation is where these business cases are won and lost.

The mandate is the contract that makes proactivity legitimate: scope (what it may read), actions (what it may do without asking), budget, quiet hours, expiry, and a kill switch. Triggers need deduplication and idempotency because events arrive at-least-once: the same threshold crossing observed by two runs must not send two messages or place two orders. State must carry timestamps, since acting on a stale snapshot — reordering stock already replenished, alerting on a resolved incident — is the signature background-agent embarrassment; re-verify current state immediately before any irreversible action. Cost control is structural, not hopeful: per-run and per-day caps enforced outside the model, step limits, and circuit breakers that trip on repeated failure or spend velocity, because nobody is watching at 3 a.m. when a loop decides to re-read the entire CRM.

Edge cases: alert storms during incidents, when every account trips simultaneously and the agent must aggregate rather than amplify; feedback loops, where the agent's own actions (a discount email) trigger its own sensors; mandate creep as users casually widen scope in chat without revisiting budget or approval gates; and silent death, where a broken trigger means weeks of no alerts that look exactly like calm — heartbeat reporting ("checked 2,000 accounts, nothing to report") distinguishes the two. Decision rules: optimise precision at the interruption tier and recall in the digest; measure action rate per alert and mute rate as the ultimate trust metrics; expire mandates and re-confirm them; log every read, decision, action, and cost so trust can be audited retrospectively; and make pause and kill one click, tested, and actually effective within one run cycle.

### Sources
- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Temporal documentation (durable execution)](https://docs.temporal.io/)

## Cheat sheet

- Triggers: schedule, event, threshold, chain; always with durable state + idempotency.
- Core decision: act / notify / stay silent; precision beats recall for interruptions.
- Mandate = scope + budget + approval gates + quiet hours + expiry.
- Digest low urgency; page only on high severity; suppress repeats.
- Hard cost caps and circuit breakers — nobody watches at 3 a.m.
- Audit log of reads, decisions, actions, cost; trust is retrospective.
- Kill switch and pause must be one click and actually work.
