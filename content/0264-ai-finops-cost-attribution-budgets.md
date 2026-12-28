---
title: AI FinOps: cost attribution & budgets
group: Latest — Dec 2026 update
order: 264
---
# AI FinOps: cost attribution & budgets

> L5. Evals, observability & LLMOps (2026)

## Definition

AI FinOps is managing inference spend as an engineered quantity: attributing token and infrastructure cost per feature, user, tenant, and task; setting budgets and alerts; and optimising unit economics — cost per successful task, not cost per token — through routing, caching, context discipline, and step limits. Inference differs from classic cloud spend because cost is incurred per request in proportion to behaviour the system itself chooses: an agent loop decides how much money to spend.

## Intuition

A feature demo costs pennies; at a million users with agents looping, it costs a salary budget per day. The dangerous property is variance: median request $0.01, p99 request $4.00 because an agent looped forty times. FinOps for AI means knowing where money goes at task granularity, capping the tail, and treating quality-per-dollar as the optimisation target — the cheapest model that fails and escalates to a human is the most expensive option on the menu.

## How it works / Formal theory

Attribution: every model/tool call logs tokens, model, price, feature, tenant/user, task id; rollups produce cost per feature, per tenant (for pricing and abuse detection), per task type, and cost per successful task (total spend / verified successes) — the headline unit-economics metric. Budgets at multiple levels: per-request caps (tokens, steps, dollars enforced in harness), per-user/tenant rate and spend limits, per-feature daily budgets with alerts at 50/80/100% and defined degradation behaviour (route to cheaper model, queue, or refuse gracefully) rather than surprise bills.

```
cost_task = sum over calls (in_tokens * p_in + out_tokens * p_out) + tool/infra
cost_per_success = total_spend / verified_successful_tasks
levers: routing (small model first, escalate), prompt caching (cached input ~10%),
        context trimming, output length control, batch APIs (~50% for async),
        step/tool caps, semantic caching of repeated queries, self-hosting at scale
```

Optimisation ordering by typical impact: routing/cascades (most requests are easy), prompt caching via stable prefixes, context reduction (retrieval precision, tool-result compression), output caps, batch processing for non-interactive work, model right-sizing per stage (extraction on small models, synthesis on large), and only then provider negotiation or self-hosting. Each lever is validated against quality evals — cost cuts that drop success raise cost per success. Forecasting: spend = traffic × tasks/user × cost/task, with scenario bands for agent-loop variance; finance gets ranges, not point estimates.

Abuse and runaway protection: per-tenant anomaly alerts, hard caps that degrade gracefully, and kill switches per feature. Pricing alignment: if customers pay flat fees while your cost scales with their agent usage, attribution data drives tier limits and overage design.

## Diagram

```text
  AI FinOps:
  meter: tokens x price per {feature, user, release, task}
        --> budgets, alerts, showback/chargeback
        --> optimise: routing, caching, context diet, batching
  north star: cost per successful task, margin per task;
  a cost spike is an incident class with its own playbook
```

## Worked example

Hypothetical: copilot feature, 2M tasks/month, spend $48k/month ($0.024/task), success rate 82% → cost per success $0.029. Attribution shows 8% of tasks (agent loops >15 steps) consume 41% of spend with below-average success. Interventions: step cap 12 with graceful summary-on-cap; routing simple intents (55% of traffic) to a small model (success parity in evals); prompt-cache prefix stabilisation lifting cache hit rate 40% → 85%; tool-result compression cutting input tokens 18%. New spend $29k/month, success 83% → cost per success $0.0175, a 40% unit-cost reduction with quality intact. Budgets: per-tenant daily caps with alerts, per-request dollar cap in the harness, feature budget dashboard reviewed weekly with product.

## Comparisons & trade-offs

| Lever | Typical saving | Quality risk | Effort |
|---|---|---|---|
| Model routing/cascade | 30–70% on easy traffic | Misrouting hard cases | Classifier + evals |
| Prompt caching | Up to ~90% of cached input cost | None if prefix stable | Prefix discipline |
| Context trimming/compression | 10–40% input tokens | Dropping needed evidence | Retrieval tuning |
| Step/tool caps | Tail-cost elimination | Truncated hard tasks | Harness config |
| Output length control | Output tokens are pricier | Incomplete answers | Prompt/schema design |
| Batch API for async work | ~50% | Latency hours | Pipeline split |
| Semantic/result caching | Repeated-query savings | Stale answers | Invalidation design |
| Self-hosting open models | At high sustained volume | Ops, quality gap | Significant |

## Failure modes & traps

- Optimising cost per token while success rate falls; cost per success is the metric that pays salaries.
- No per-request caps: one looping agent or abusive tenant creates the month's bill in a night.
- Attribution gaps: spend visible in total, invisible per feature/tenant, so pricing and abuse decisions fly blind.
- Cache-hostile prompt design: timestamps and user data in the prefix destroying prompt-cache hits.
- Budgets that hard-stop the product at month-end instead of degrading gracefully with alerts beforehand.
- Self-hosting for cost before volume justifies GPU ops; do the break-even arithmetic with utilisation.

## Interview follow-ups

**Q1. Headline AI cost metric?** Cost per successful task — total spend divided by verified successes — sliced by feature/tenant/task type. Cost per token alone misleads.

**Q2. Biggest cost levers in order?** Routing easy traffic to small models, prompt caching, context discipline, step caps for tail control, batch APIs for async, then negotiation/self-hosting.

**Q3. How do you prevent runaway agent spend?** Per-request token/step/dollar caps in harness code, per-tenant budgets with alerts and graceful degradation, anomaly detection, feature kill switches.

**Q4. Attribution design?** Log tokens/model/price/feature/tenant/task on every call; roll up to cost per feature, tenant, and successful task; join with quality outcomes.

**Q5. When does self-hosting beat APIs on cost?** Sustained high utilisation where GPU cost per token undercuts API pricing after ops overhead — compute break-even with realistic utilisation, not peak.

## Deep dive — derivations, edge cases and decision rules

### Routing thresholds come from expected value

Cost per successful task divides all spend by verified successes, which makes reliability part of the price. A routing policy can be derived by comparing expected cost per success across models for a given request class, including retries and human escalation. The cheapest call is not necessarily the cheapest resolution. Prompt caching changes the input-price term only for the stable prefix; variable suffixes, tool outputs, and retrieved chunks still bill at full rate, so cache benefit depends on prefix share as much as hit rate.

$$
\mathrm{CPS}=\frac{\sum_j \left(T^{\mathrm{in}}_j p^{\mathrm{in}}_j+T^{\mathrm{out}}_j p^{\mathrm{out}}_j+C^{\mathrm{tool}}_j\right)}{S_{\mathrm{verified}}}, \qquad C_{\mathrm{input}}=T_{\mathrm{prefix}}\left[h p_{\mathrm{cached}}+(1-h)p_{\mathrm{full}}\right]+T_{\mathrm{suffix}}p_{\mathrm{full}}
$$

Agent loops create a heavy-tailed cost distribution because each additional step can trigger more retrieval, tool calls, and context growth. Context often grows superlinearly in spend when every step resends an expanding transcript: step $t$ pays for roughly $t$ prior observations, so total input tokens scale closer to $O(s^2)$ in steps $s$ unless summarisation or truncation intervenes. Budget caps therefore protect against a mathematical tail, not merely user abuse. Attribution must join spend to outcomes at task level; otherwise a model that fails cheaply and transfers work to support staff looks efficient inside the inference ledger while exporting cost to another department.

### A second, quantified scenario

Consider 5.6 million monthly classification-and-drafting tasks. A small model costs $0.006$ dollars per attempt with $88\%$ verified success, while a large model costs $0.031$ dollars with $94\%$ success. Routing $70\%$ of tasks to the small model and $30\%$ to the large gives blended attempt cost $0.7(0.006)+0.3(0.031)=0.0135$ dollars and blended success $0.7(0.88)+0.3(0.94)=0.898$, assuming routing classes retain those rates. Cost per success is therefore about $0.0150$ dollars, versus $0.0330$ dollars for large-model-only. Sensitivity to escalation share is material: if uncertainty sends $50\%$ rather than $30\%$ to the large model, attempt cost rises to $0.0185$ dollars, success to $0.91$, and cost per success to roughly $0.0203$ dollars. The router threshold, not the list price, becomes the dominant financial control. If small-model success on routed traffic falls to $80\%$ because the router misclassifies hard cases, blended success drops to $0.842$ and cost per success rises to about $0.0160$ dollars, before counting extra human review.

### Leakage points in the ledger

Retries after timeouts can bill twice for one user-visible answer, especially when idempotency keys are absent. Evaluation, shadow traffic, red-teaming, and data-flywheel labelling consume inference that product dashboards may omit. Reasoning tokens, image inputs, audio minutes, embeddings, reranking, and vector storage each meter differently, so a token-only model understates multimodal pipelines. Reserved capacity looks cheap at high utilisation and punitive during holidays or launch delays. Currency movement and provider price changes can invalidate budgets set in another quarter. Free tiers and credits mask unit economics until they expire. Tenant-level attribution can also be gamed if shared caches or batch jobs are allocated by crude averages, causing profitable customers to subsidise abusive automation.

### Rules for budgets and optimisation

- If a cheaper route lowers success enough that cost per verified success rises, then revert the route even if cost per call falls.
- If p99 task cost exceeds twenty times the median, then impose step, token, and dollar caps in the harness and review loop transcripts weekly.
- If cache hit rate is high but prefix share is under $30\%$ of input tokens, then restructure prompts or trim suffix context before expecting material savings.
- If one tenant consumes over $10\%$ of feature spend without corresponding revenue, then apply tenant budgets, rate limits, and an abuse review.
- If forecast utilisation stays below $50\%$ for reserved or self-hosted capacity, then prefer elastic API pricing until sustained demand proves otherwise.

### Sources

- [FinOps Foundation Framework](https://www.finops.org/framework/)
- [FinOps Open Cost and Usage Specification](https://focus.finops.org/)

## Cheat sheet

- Cost per successful task is the unit-economics metric; attribute per feature/tenant/task.
- Caps everywhere: per-request (harness), per-tenant, per-feature budgets with alerts.
- Levers: routing, prompt caching, context trimming, step caps, batch APIs.
- Validate every saving against quality evals; cheap failures are expensive.
- Tail control matters: p99 task cost, not just the median.
