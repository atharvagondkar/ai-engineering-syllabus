---
title: Cost-aware engineering
group: TRACK C — AI Engineering (builder track)
order: 114
---
# Cost-aware engineering

> C1. Software engineering foundations [P1/L3]

## Definition

Cost-aware engineering is designing and operating systems with unit economics in view: knowing what a request, a user, a task, or a feature costs to serve — model tokens, compute, storage, bandwidth, third-party APIs, human review — and making architecture choices that keep cost proportional to value. For AI systems, where per-request inference cost is material and variable, cost is a first-class design constraint alongside latency and quality, not a finance afterthought discovered in the monthly bill.

## Intuition

Traditional software's marginal cost per user is often near zero, so engineers could ignore it. AI features break that: every chat message, embedding, and agent step spends real money, and a viral feature or a runaway loop can spend it very fast. Cost-aware engineers ask, for every design: what does this cost per successful task, how does it scale with usage and input size, and what happens when someone abuses it. Those questions, asked early, are cheap; asked after the invoice, they are a crisis.

## How it works / Formal theory

Start with unit economics. Cost per request decomposes into input tokens, output tokens, retrieval/embedding calls, tool/API fees, compute time, and amortised human oversight. Track cost per successful task — including retries, failures, and escalations — sliced by feature, segment, and model, with budgets and alerts like any operational metric.

```text
cost_per_task = (tokens_in*price_in + tokens_out*price_out + api_fees + compute)
                * attempts_including_retries / success_rate
levers: model routing by difficulty | prompt/context trimming | caching
        batching | smaller models for subtasks | output length control
        rate limits + quotas | async/batch pricing for non-urgent work
```

Optimisation levers in rough order of leverage: route easy requests to small models and reserve frontier models for hard ones (classification or confidence-based routing); trim context — retrieved chunks, history summarisation, prompt compression — since input tokens recur every call; cache aggressively (prompt caching for repeated prefixes, semantic/result caching for repeated queries, embedding caches); control output length with max_tokens and concise-format instructions; batch non-urgent work (evals, enrichment) through batch APIs at discount; and set quotas, rate limits, and per-user budgets so abuse and bugs have a ceiling.

Quality–cost trade-offs must be measured, not assumed: eval suites quantify what a cheaper model or shorter context loses, per segment. The goal is a Pareto frontier — maximum quality per unit cost — with deliberate choices about where on it each feature sits. Cost regressions gate releases like latency regressions: a prompt change doubling tokens needs justification.

## Diagram

```text
+--------------------------+
| Request                  |
+--------------------------+
              |
              v
+--------------------------+
| Route by difficulty      |
+--------------------------+
              |
              v
+--------------------------+
| Trim context, cache      |
+--------------------------+
              |
              v
+--------------------------+
| Model call               |
+--------------------------+
              |
              v
+--------------------------+
| Cost per successful task |
+--------------------------+
```

## Worked example

Hypothetical: a support assistant costs $0.11 per resolved conversation at 200k conversations/month — $22,000 monthly, growing 15% a month. Analysis: frontier model answers everything, context includes 12 retrieved chunks (median relevant: 3), history resends in full, no caching. Changes: route simple intents (password, status, hours — 45% of volume) to a small model verified on evals; retrieve 5 chunks with reranking; summarise history beyond 6 turns; prompt-cache the system+policy prefix. Hypothetical result: cost per resolution $0.045, quality metrics within noise on every slice, monthly spend $9,000 at same volume. The saving funds the human-review programme. None of the levers required a smarter model — only measuring where money went.

## Comparisons & trade-offs

| Lever | Typical saving | Quality risk | Notes |
|---|---|---|---|
| Model routing by difficulty | Large | Misrouted hard cases | Eval per route; fallback escalation |
| Context trimming / better retrieval | Medium–large | Missing needed information | Measure recall and faithfulness |
| Prompt/result caching | Medium–large | Staleness | Invalidation policy per data type |
| Output length control | Medium | Truncated or terse answers | Format instructions plus max_tokens |
| Batch API for async work | Medium | Latency | Evals, enrichment, backfills |
| Smaller/fine-tuned model | Large at volume | Capability ceiling | Upfront training/eval investment |
| Quotas and rate limits | Caps worst case | Legit power users throttled | Tiered by plan/segment |

## Failure modes & traps

- Cost measured only in aggregate: total bill known, per-feature or per-segment culprit unknown. Attribute cost to requests, features, models.
- Optimising cost per call instead of per successful task: cheap calls that fail and retry cost more. Include failures and escalations.
- Quality-blind cuts: smaller model shipped on price alone, segment quality collapsing unmeasured. Eval gates for cost changes too.
- No abuse ceiling: public endpoint, no rate limits or quotas, one script empties the budget. Caps per user/IP/feature with alerts.
- Context bloat by default: stuffing retrieved chunks and full history because tokens feel free. They recur every call; trim deliberately.
- Ignoring human cost: automation that saves tokens but doubles review burden. Unit economics include people.

## Interview follow-ups

**Q1. How do you calculate cost per task honestly?** All inference, API, and compute spend including retries and failures, plus human oversight, divided by successful tasks — sliced by feature and segment.

**Q2. Biggest cost levers in an LLM feature?** Model routing by difficulty, context trimming, caching, output control, batch pricing for async work, and quotas as the safety ceiling.

**Q3. How do you cut cost without hurting quality?** Measure quality per segment on eval suites for each lever, route with fallbacks, and gate cost changes like quality changes.

**Q4. How do you protect against runaway spend?** Per-user/feature quotas, rate limits, budget alerts, circuit breakers on spend velocity, and max_tokens/context caps in code.

**Q5. When is a more expensive model worth it?** When eval-measured quality gains convert to outcomes — resolution, conversion, retention — worth more than the unit-cost increase, per segment.

## Cheat sheet

- Unit: cost per successful task, failures and human time included, sliced.
- Levers: routing, context trimming, caching, output control, batch pricing.
- Eval-gate cost changes; quality per segment is the constraint.
- Quotas, rate limits, budget alerts, spend circuit breakers — ceilings in code.
- Pareto thinking: choose quality-per-cost deliberately per feature.
- Attribute spend to features/models/segments; aggregates hide culprits.
