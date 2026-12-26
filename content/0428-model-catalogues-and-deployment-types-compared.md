---
title: Model catalogues and deployment types compared
group: Latest — Dec 2026 update
order: 428
---
# Model catalogues and deployment types compared

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

A model catalogue is a cloud platform's menu of foundation models — first-party, partner, and open-weight — each offered through one or more deployment types. The main types are serverless/on-demand (shared capacity, pay per token, rate-limited), provisioned throughput (reserved capacity units guaranteeing throughput at a fixed hourly cost), and dedicated/managed deployment (your own endpoint instances, sometimes your own fine-tuned weights). Bedrock, Gemini Enterprise Agent Platform/Model Garden, and Microsoft Foundry all implement this pattern with different names, quotas, and regional availability.

## Intuition

It is the difference between a taxi, a leased car, and buying the car. On-demand suits spiky, modest traffic and experimentation: no idle cost, but rate limits and noisy-neighbour latency. Provisioned throughput suits steady high volume where guaranteed tokens-per-second and predictable latency matter more than flexibility. Dedicated deployment suits fine-tuned or open models, strict isolation, or throughput so high that owning capacity wins. Most production systems blend: provisioned baseline, on-demand burst, dedicated only where customisation demands it.

## How it works / Formal theory

Rate limits are expressed as requests per minute (RPM) and tokens per minute (TPM), separately for input and output on some platforms, enforced per model, per region, per account/project. Provisioned units (for example Bedrock Provisioned Throughput model units, Azure PTUs, Google provisioned throughput GSUs) each deliver a model-specific tokens-per-second envelope; the number needed depends on input/output mix because output tokens are generated serially and cost more capacity.

```text
peak_TPM            = peak_requests_per_min x (avg_input_tokens + avg_output_tokens)
provisioned_units   = ceil(peak_TPS_required / TPS_per_unit_for_your_token_mix)
on_demand_cost/day  = (input_tokens x price_in + output_tokens x price_out) / 1e6
provisioned_cost/day= units x unit_hourly_price x 24   (paid whether used or not)
break_even_utilisation = on_demand_cost_at_full_use / provisioned_cost
```

Version pinning matters: catalogues add model versions and retire old ones on published schedules; pinning a dated version protects behaviour but starts a migration clock, while floating aliases absorb silent changes. Regional availability is uneven — the newest model may exist in two regions — interacting with residency and latency. Fine-tuning and dedicated deployment add data-residency and isolation benefits but also capacity management: you own scaling, idle cost, and upgrade cadence. Quota increases are requests with lead times, not API calls; capacity planning includes filing them before launch marketing does.

## Diagram

```text
+--------------------------------------------------------------------+
| Model catalogues and deployment types compared                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Types: on-demand per token, provisioned units per hour,         |
| dedicated instances, batch discounts                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Limits: RPM and TPM per model/region/account                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Break-even utilisation = on-demand cost at full use /           |
| provisioned cost                                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Pin model versions; treat upgrades as migrations with eval      |
| gates                                                              |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a support assistant peaks at 600 requests/minute, averaging 2,000 input and 400 output tokens. Peak demand is 600 x 2,400 = 1.44M tokens/minute, but output-heavy capacity math matters: 240k output TPM is the binding constraint. Daily volume is 220M input and 44M output tokens. At hypothetical on-demand prices of $3 per 1M input and $15 per 1M output, daily cost is $660 + $660 = $1,320. Provisioned capacity covering peak costs a hypothetical $55/hour = $1,320/day — identical at peak-shaped pricing, but traffic is peaky: average utilisation of provisioned capacity would be 35%, so on-demand wins until volume triples or latency SLOs tighten. The team provisions for the steady 40% baseline during business hours where the platform allows scheduled scaling, bursts on-demand, and sets TPM alerts at 70% of quota. Sensitivity: if output length doubles (longer answers), on-demand cost rises 50% and the provisioned break-even arrives sooner — token mix, not request count, drives the decision.

## Comparisons & trade-offs

| Deployment type | Pricing shape | Guarantees | Best for | Watch out |
|---|---|---|---|---|
| Serverless/on-demand | Per token | Rate limits (RPM/TPM), best-effort latency | Spiky, low/medium volume, experiments | Throttling at peak, quota lead time |
| Provisioned throughput | Per unit-hour, committed | Reserved TPS envelope, steadier latency | Steady high volume, strict SLO | Idle cost, token-mix sensitivity |
| Dedicated endpoint | Per instance-hour | Isolation, custom/fine-tuned weights | Fine-tunes, open models, compliance | Scaling and upgrades are yours |
| Batch inference | Discounted per token | Completion window, not latency | Offline jobs, evals, backfills | No interactive use |

## Failure modes & traps

- **Quota discovered at launch**: TPM limits are per model/region/account; a successful launch throttles itself.
- **Provisioned for peak, idle all night**: utilisation under 30% usually means on-demand or scheduled scaling was cheaper.
- **Token-mix blindness**: capacity sized on requests, then output length grows and throughput collapses.
- **Floating model alias**: silent version change shifts behaviour and breaks eval baselines; pin and re-evaluate upgrades.
- **Regional mismatch**: model unavailable where data must live; residency design and catalogue checked in the wrong order.
- **Retry amplification**: throttling retries multiply TPM demand; backoff with jitter and client-side rate limiting are required.

## Interview follow-ups

**Q1. On-demand or provisioned throughput for a spiky workload?** Model both with peak/average token volumes and mix; provision the steady baseline, burst on-demand, and compute break-even utilisation explicitly.

**Q2. How do RPM and TPM limits interact?** Whichever binds first throttles you; long prompts hit TPM at low RPM. Size quotas from token math, not request counts.

**Q3. Why pin model versions?** Reproducible behaviour and eval validity; upgrades become deliberate migrations with regression testing instead of surprises.

**Q4. When is a dedicated deployment worth it?** Fine-tuned/open weights, isolation or residency requirements, or sustained throughput where instance economics beat per-token pricing.

**Q5. How do you handle throttling gracefully?** Client-side token-bucket limiting, exponential backoff with jitter, request queuing with deadlines, model fallback tiers, and quota alerts before the ceiling.

## Cheat sheet

- Types: on-demand per token, provisioned units per hour, dedicated instances, batch discounts.
- Limits: RPM and TPM per model/region/account; output tokens usually bind first.
- Break-even utilisation = on-demand cost at full use / provisioned cost; below it, stay on-demand.
- Pin model versions; treat upgrades as migrations with eval gates.
- Catalogue availability is regional; check residency before architecture.
- File quota increases early; alert at ~70% of TPM.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
