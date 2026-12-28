---
title: FinOps for AI (budgets, alerts, per-feature cost attribution)
group: TRACK C — AI Engineering (builder track)
order: 191
---
# FinOps for AI (budgets, alerts, per-feature cost attribution)

> C9. LLMOps / GenAIOps and observability [P1/L2–L3]

## Definition

FinOps for AI is the practice of measuring, attributing, budgeting and controlling the variable cost of model inference and its supporting infrastructure, per feature, tenant and request. Unlike a fixed SaaS licence, LLM cost scales with input tokens, output tokens, retrieval calls, retries, tool calls and agent steps, so a single user action can cost 100x another. The discipline combines cloud cost management (tagging, budgets, anomaly alerts) with unit economics: cost per successful task, per resolved ticket, per extracted document — not merely cost per 1,000 tokens.

## Intuition

Think of tokens as metered electricity and each feature as an appliance. Without sub-meters you only see the total bill and cannot tell whether the summariser, the agent loop or a runaway retry is responsible. Attribution is the sub-meter; budgets are circuit breakers; alerts are smoke detectors. The goal is not minimising spend in isolation — a cheaper model that halves task success can raise cost per success — but keeping spend proportional to value delivered.

## How it works / Formal theory

Every model call should emit a structured usage record: timestamp, feature tag, tenant/user id, model and version, input tokens, cached input tokens, output tokens, latency, status, retry count, and a task/outcome id. Cost is then computed from a versioned price table, never hard-coded in application logic, because provider prices change and cached/batch tokens are priced differently.

```
request_cost = (input_tokens - cached_tokens) * p_in
             + cached_tokens * p_cached
             + output_tokens * p_out
             + embedding_tokens * p_emb
             + tool_calls * p_tool
             + (gpu_seconds * p_gpu_second)   # self-hosted
cost_per_success = total_feature_cost / successful_tasks
gross_margin_per_task = price_per_task - cost_per_success
```

Attribution requires propagation: an agent run may fan out into retrieval, reranking, three model calls and a code sandbox. All child spans inherit the parent trace id and feature tag, so rollups sum the whole tree. Shared costs (vector database, gateway, observability) are allocated by a stated driver — requests, tokens or tenants — and labelled as allocated rather than direct.

Controls layer on top: (1) hard caps per user/tenant/day in tokens and currency, enforced at the gateway before the call; (2) soft budgets with alerts at 50/80/100% of monthly budget and burn-rate alerts (projected month-end spend from the last 7 days); (3) anomaly detection on hourly spend and tokens-per-request, which catches prompt-template regressions that silently double context; (4) routing policies that send easy requests to small models and reserve frontier models for hard cases; (5) caching — prompt-prefix caching, semantic response caching, embedding reuse; (6) output-length discipline via max_tokens and structured outputs. Showback (reporting cost to teams) precedes chargeback (billing them), because teams first need trustworthy numbers.

## Diagram

```text
  every request: tokens x price, tagged {feature, user, release_id}
        |
        v
  [cost attribution] --> budgets + alerts per feature/team
        |
        v
  cost_per_success = feature cost / successful tasks
  margin/task = price/task - cost_per_success   (optimise this,
  not raw token spend: cheap failures are still failures)
```

## Worked example

Hypothetical: a support assistant handles 100,000 conversations/month. Each averages 3 model calls, 2,500 input and 400 output tokens per call. At hypothetical prices of $2.50 per million input tokens and $10 per million output tokens, one call costs 2,500×2.5e-6 + 400×1e-5 = $0.00625 + $0.004 = $0.01025. Per conversation: $0.0308; monthly: $3,075. If 62% resolve without a human, cost per resolution is $3,075 / 62,000 = $0.0496. Routing 70% of calls to a small model at one-tenth the price, with resolution falling only to 60%, cuts model spend to roughly $3,075 × (0.3 + 0.07) = $1,138 and cost per resolution to $0.019 — a win. But if a prompt change adds a 4,000-token policy document to every call, input cost per call rises by $0.01, nearly doubling spend; a tokens-per-request alert catches this within an hour, while the monthly invoice would not.

## Comparisons & trade-offs

| Lever | Saves | Risk / cost |
|---|---|---|
| Smaller-model routing | 5–20x per-token price | Lower quality; needs eval gate per route |
| Prompt caching | Up to ~90% on cached input | Cache invalidation; prefix must be stable |
| Semantic response cache | Whole calls on repeats | Stale or wrong reuse; threshold tuning |
| Batch API | Typically ~50% discount | Hours of latency; async only |
| Self-hosting open weights | Predictable at high utilisation | GPU idle cost, ops burden, capacity risk |
| Shorter prompts / RAG trimming | Input tokens every call | May drop needed context, hurt accuracy |
| Hard per-tenant caps | Bounds worst-case bill | Legitimate power users get blocked |

## Failure modes & traps

- **Retry storms:** a downstream outage plus aggressive retries multiplies token spend exactly when the system is failing; cap retries and count failed calls in attribution.
- **Agent loops without step/token ceilings:** one task consuming 500k tokens dwarfs thousands of normal requests; enforce per-run budgets.
- **Untagged traffic:** a new feature ships without a feature tag and lands in "unallocated", destroying trust in showback. Reject or quarantine untagged calls at the gateway.
- **Optimising cost per token, not per success:** a cheaper model needing two attempts and a human escalation is more expensive end-to-end.
- **Ignoring non-model costs:** vector search, rerankers, sandboxes, egress and observability can exceed token spend in RAG-heavy systems.
- **Price-table drift:** finance reconciles against the invoice and finds a 15% gap because cached-token pricing was never modelled.

## Interview follow-ups

1. **How would you attribute cost when one agent run calls many services?** Propagate trace id and feature/tenant tags through every span; price each span from a versioned table; roll up the tree; allocate shared infra by an explicit driver and label it allocated.
2. **Spend doubled overnight. How do you diagnose?** Decompose by feature, model, tenant, tokens-per-request and request volume. Volume vs unit-cost split tells you whether traffic grew or a prompt/routing change inflated each call; check deploys in the window.
3. **When is self-hosting cheaper than an API?** When sustained utilisation is high enough that GPU-hour cost divided by tokens served beats API price, after counting ops, redundancy and idle capacity — usually only at large, steady volume.
4. **How do you stop a single tenant bankrupting you?** Gateway-enforced per-tenant token/currency caps per hour and day, concurrency limits, and graceful degradation to a smaller model or queue rather than silent failure.
5. **What metric do you report to leadership?** Cost per successful task and gross margin per task by feature, with quality held constant — not raw token spend.

## Deep dive — derivations, edge cases and decision rules

### Unit economics, and when caching actually pays

Feature cost is a sum over calls, but the decision-relevant quantity divides by outcomes. If a feature spends $C$ in a period and produces $S$ successful tasks, cost per success is $C/S$, and any optimisation must be judged on that ratio: a change that cuts $C$ by $20\%$ while cutting $S$ by $25\%$ raises unit cost despite a smaller invoice. Prompt caching has a clean break-even. Suppose a reusable prefix of $P$ tokens is written to cache at price $p_w$ per token, read at $p_r$, and would otherwise be processed fresh at $p_i$ each time, with $p_r<p_i<p_w$ in typical pricing. Across $k$ reuses, caching wins when

$$P\,p_w + k\,P\,p_r < (k+1)\,P\,p_i \quad\Longleftrightarrow\quad k > \frac{p_w-p_i}{p_i-p_r}$$

so the required reuse count depends only on price ratios, not prefix size. With illustrative prices $p_w=1.25$, $p_i=1.0$, $p_r=0.1$ in arbitrary units, break-even is $k>0.25/0.9\approx0.28$: a single reuse already pays. The catch is time-to-live: a prefix reused after expiry is a fresh write, so effective $k$ is reuses *within* the cache window, which couples the economics to traffic shape. Batch discounts obey similar logic with latency as the currency — you are selling delay tolerance, and the trade only clears if the workload genuinely tolerates it.

### Invoice extraction at scale, with a reasoning-model surprise

Take a hypothetical accounts-payable pipeline extracting fields from $1.2$ million invoices a month. Each call averages $3{,}800$ input and $350$ output tokens; at illustrative prices of $\$2$ per million input and $\$8$ per million output, one call costs $3800\times2\times10^{-6}+350\times8\times10^{-6}=\$0.0076+\$0.0028=\$0.0104$, so monthly model spend is about $\$12{,}480$. If $94\%$ of invoices extract cleanly without human touch, cost per clean invoice is $\$12{,}480/(0.94\times1.2\times10^6)\approx\$0.0111$. Sensitivity check: switching to a reasoning model that emits $1{,}400$ output tokens per invoice (visible plus internal) at the same output price quadruples the output term to $\$0.0112$, lifting per-call cost to $\$0.0188$ and monthly spend to about $\$22{,}560$ — an $81\%$ increase that only pays if clean-extraction rate rises enough: at $97\%$ clean, unit cost is $\$0.0194$, still far worse than $\$0.0111$, so the upgrade fails on unit economics even though quality improved. The reverse sensitivity also instructs: caching a $2{,}900$-token instruction-and-schema prefix read at a tenth of input price saves roughly $2900\times0.9\times2\times10^{-6}\approx\$0.0052$ per call, about $\$6{,}260$ a month, with no quality change at all.

### Attribution leaks and forecast traps

Untagged calls pooling into "unallocated" destroy trust in showback faster than any pricing dispute; the fix is rejecting or quarantining untagged traffic at the gateway, not monthly archaeology. Retries and agent loops concentrate spend in failure modes, so average cost per task hides a tail where $1\%$ of tasks consume $30\%$ of budget — report percentiles of task cost, not just means. Forecasts built on token volume break when output length shifts after a prompt or model change, because output tokens are the expensive, behaviour-dependent term. Reserved capacity and committed-use discounts invert the risk: you save on steady load and pay for idle commitment when a feature is deprecated. Finally, provider price changes, cache-pricing revisions and currency effects mean the price table itself needs versioning, or finance reconciliation will chase phantom variances.

### Budget rules that bite before the invoice

- If unallocated spend exceeds $2\%$ of monthly AI cost, then freeze new feature launches on the gateway until tagging is fixed; attribution is infrastructure, not bookkeeping.
- If p99 task cost exceeds $20\times$ the median, then impose per-run step and token ceilings before optimising average cost.
- If a model or prompt change raises cost per success in eval, then it needs an explicit quality justification with a named approver, however good the demo looks.
- If forecast error exceeds $15\%$ for two consecutive months, then re-derive the forecast from task volume and tokens per task rather than adjusting a growth percentage.
- If a feature's cache hit rate within TTL falls below the break-even reuse implied by current prices, then stop writing cache entries for that prefix.

### Sources

- [FinOps Foundation: FinOps Framework](https://www.finops.org/framework/)
- [AWS Cost Explorer documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)

## Cheat sheet

- Log per call: feature, tenant, model, in/cached/out tokens, retries, outcome id.
- `cost_per_success = total cost / successful tasks` is the headline metric.
- Alerts: 50/80/100% budget, burn-rate projection, tokens-per-request anomaly.
- Biggest levers: routing, prompt caching, output caps, batch, context trimming.
- Enforce caps at the gateway, before spend happens; reconcile against invoices monthly.
