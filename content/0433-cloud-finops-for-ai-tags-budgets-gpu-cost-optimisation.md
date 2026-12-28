---
title: Cloud FinOps for AI: tags, budgets, GPU cost optimisation
group: Latest — Dec 2026 update
order: 433
---
# Cloud FinOps for AI: tags, budgets, GPU cost optimisation

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Cloud FinOps for AI is the discipline of attributing, forecasting, and optimising AI spend — model API tokens, GPU capacity, vector/search services, data pipelines, and observability — down to the feature, tenant, or agent that caused it. Core mechanisms are tagging/labelling and account/project structure for cost allocation, budgets and anomaly alerts, commitment and spot strategies for GPU capacity, and unit economics such as cost per completed task or per 1M tokens. AWS Cost Explorer/Budgets, Google Cloud Billing budgets and committed-use discounts, and Azure Cost Management provide the native tooling.

## Intuition

AI costs behave differently from classic cloud costs: they scale with user behaviour (longer conversations, more agent steps), not just provisioned servers, and a prompt change can double token spend overnight without any infrastructure change. Finance sees a bill; engineering sees tokens; product sees tasks. FinOps connects the three by pricing the unit the business cares about — a resolved ticket, a generated report, an active user — so optimisation targets value, not just spend.

## How it works / Formal theory

Attribution first: every resource carries tags (team, feature, environment, tenant tier) enforced by policy, and shared services (model endpoints, search) emit per-request usage records joined to billing exports (AWS CUR, Google billing export to BigQuery, Azure cost exports) to split shared costs by tokens or requests. Budgets alert at thresholds (50/80/100% of monthly) with forecast-based alerts catching runaway agents early; anomaly detection flags step changes. Optimisation levers, roughly by impact: model routing (small model for easy tasks, frontier for hard), prompt/context trimming and caching (prefix caching discounts), batch APIs for offline work (often ~50% cheaper), provisioned throughput or commitments for steady baselines, spot for interruptible GPU work, right-sizing self-hosted GPUs, and killing idle capacity (dev clusters, forgotten endpoints, oversized search units).

```text
cost_per_task   = (model tokens + GPU hours + search + data + observability) / tasks_completed
token_cost      = input_tokens x price_in + output_tokens x price_out   (per 1M, cached input cheaper)
gpu_efficiency  = tokens_per_second_per_gpu x utilisation   # both factors matter
commitment rule: commit to the p20-p30 baseline of steady demand, burst above it
idle hunt:       resources with utilisation < 10% for 14 days -> stop, shrink, or justify
```

Showback/chargeback closes the loop: teams see their unit costs weekly, with the same dashboards engineering uses for latency and quality, so a quality improvement that triples cost per task is an explicit product decision. Guardrails in the product itself — per-tenant token budgets, agent step caps, max output tokens — are FinOps controls enforced at runtime, not after the invoice.

## Diagram

```text
+--------------------------------------------------------------------+
| Cloud FinOps for AI: tags, budgets, GPU cost optimisation          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Attribute by tags + usage records                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Levers: model routing, context trimming, prefix caching, batch  |
| APIs, commitments, spot, idle removal                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Commit to baseline percentiles, never to peak                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Budgets with forecast alerts                                    |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an AI support product spends $86,000/month. Attribution by feature shows chat resolution $52k, document summarisation $21k, internal search $13k. Unit economics: 410,000 resolved chats → $0.127 per resolution in model+infra cost. Analysis finds 62% of chat tokens go to a frontier model, but evals show a mid-tier model matches quality on 70% of intents; routing those intents cuts chat model spend by a hypothetical 41% with no measured quality change in canary. Summarisation moves to batch API overnight for non-urgent jobs, saving 50% on that slice. A forgotten GPU dev cluster idling at 4% utilisation costs $6,800/month and is scheduled off nights/weekends. Committed-use discount on the steady search/GPU baseline saves a further 28% on that portion. Total identified saving is about $31k/month (36%) while cost per resolution falls to roughly $0.08 — reported alongside quality and escalation metrics so savings are not bought with silent degradation.

## Comparisons & trade-offs

| Lever | Typical saving | Risk/effort | Applies to |
|---|---|---|---|
| Model routing/cascade | 30–70% of token spend | Eval work to prove quality parity | API model usage |
| Prompt/context trimming, caching | 10–40% | Quality regression if over-trimmed | Long-context apps |
| Batch APIs | ~50% on shifted jobs | Latency (hours) | Offline summarisation, evals |
| Commitments/provisioned | 20–60% on baseline | Idle cost if demand falls | Steady GPU/search/model capacity |
| Spot GPU | 60–90% on interruptible | Interruptions, checkpointing | Batch inference, training |
| Idle-capacity removal | 100% of waste | Low; needs ownership | Dev/test, forgotten endpoints |

## Failure modes & traps

- **Untagged shared spend**: nobody owns the model bill, so nobody optimises it; enforce tags by policy.
- **Optimising cost per token while quality falls**: cheaper model, more escalations to humans; track cost per successful outcome.
- **Commitment to peak**: reserved capacity idles most of the month; commit to baseline percentiles.
- **Runaway agent loop**: a bug burns tokens for hours; per-tenant budgets, step caps, and anomaly alerts bound the damage.
- **Ignoring egress and observability**: data transfer and trace ingestion quietly rival model spend in some architectures.
- **Savings without canary**: routing/prompt changes shipped on cost logic alone; quality gates apply to FinOps changes too.

## Interview follow-ups

**Q1. How do you attribute AI costs per feature/tenant?** Tags enforced by policy for resources, per-request usage records for shared model/search services, joined to billing exports; report cost per task, not only totals.

**Q2. Biggest FinOps lever for an LLM product?** Usually model routing — proving a cheaper model suffices for most intents — followed by context trimming/caching and batch shifting.

**Q3. How much capacity do you commit to?** The steady baseline (p20–p30 of demand) via commitments/provisioned throughput; burst above it on-demand or spot.

**Q4. How do you prevent a runaway-cost incident?** Runtime budgets per tenant/agent, step and token caps, forecast budget alerts, anomaly detection, and kill switches.

**Q5. How do you prove savings did not hurt quality?** Canary the change with quality/escalation guardrails and report cost per successful outcome before and after.

## Deep dive — derivations, edge cases and decision rules

The central FinOps quantity for self-hosted inference is cost per token as a function of utilisation. A GPU node costing $c$ per hour that sustains $r$ tokens per second at the latency SLO, but is busy only a fraction $u$ of the time, delivers $3600\,r\,u$ useful tokens hourly, so

$$\text{cost per 1k tokens} = \frac{1000\,c}{3600\,r\,u}, \qquad u^{*} = \frac{c}{3600\,r\,p_{\text{api}}},$$

where $u^{*}$ is the break-even utilisation against an API price $p_{\text{api}}$ per token. Take $c=\text{USD }3.60$ per GPU-hour, $r=2{,}500$ tokens per second and an API alternative at USD 2.00 per million tokens: break-even utilisation is $3.60/(3600 \times 2500 \times 2\times10^{-6}) = 0.20$. Below 20% average utilisation the API is cheaper before counting engineering time; at 35% utilisation self-hosting costs about USD 1.14 per million tokens, and at 70% about USD 0.57. The $1/u$ shape means the first utilisation points matter most: moving from 10% to 20% halves unit cost, while 60% to 70% gains only about 14%. Tagging discipline enters the same equation through attribution error: untagged shared clusters get allocated by guesswork, and a feature that looks profitable at allocated cost may be the one driving peak capacity, which is what actually sets $u$.

Second hypothetical: an insurer runs document extraction on four reserved GPUs at USD 2.40 per GPU-hour effective after commitment discounts, sustaining 1,800 tokens per second each. Weekday business-hours load averages 55% utilisation, but nights and weekends idle at 4%, dragging the weekly average to roughly 24% and unit cost to about USD 1.54 per million tokens. Shifting deferrable extraction to a nightly batch queue and releasing two GPUs outside business hours lifts average utilisation to 48% and cuts unit cost near USD 0.77, with no model change. Sensitivity: if throughput at the latency SLO is really 1,200 rather than 1,800 tokens per second — common when document pages are long and prefill-heavy — break-even utilisation rises by half and the batching win shrinks to roughly USD 1.16 per million, still worthwhile but no longer a headline saving.

Edge cases hide in billing mechanics. Committed-use discounts reward steady baselines but punish a workload that migrates models quarterly, stranding commitments on the wrong instance family. Spot capacity is cheap until preemption during a month-end peak forces on-demand fallback at the worst moment. Token counts are not comparable across tokenisers, so a cheaper per-token model with a verbose tokeniser can cost more per task. Cached-input pricing makes prompt architecture a FinOps lever: a stable system prompt placed first earns cache discounts, while per-request timestamps injected at the top destroy prefix reuse. Egress and cross-region replication for multi-region serving quietly add a per-token tax that unit-cost dashboards often omit.

Decision rules: if sustained utilisation over a rolling 28 days sits below $u^{*}$ plus a safety margin for operations labour, prefer API or serverless endpoints. If peak-to-average ratio exceeds about 3, split the fleet into a committed baseline near the 40th percentile of demand and elastic capacity for peaks. If a feature cannot be tagged at request level, cap its budget by allocation and review monthly rather than pretending precision. If batch-eligible work exceeds 30% of tokens, route it to batch pricing or off-peak queues before negotiating discounts. If cost per successful task rises while cost per token falls, investigate retries and quality, not prices.

Forecasting deserves the same rigour as attribution: unit cost multiplied by projected successful tasks, with sensitivity bands for token growth per task, beats extrapolating last month's bill. Agent loops make tokens per task a random variable with a long tail, so budgets should be set on cost per successful task at the p90 of loop length, not the mean, or a small share of runaway tasks will consume the headroom. Anomaly detection on daily spend by feature catches the forgotten cluster and the retry storm within a day; without it, both are discovered at invoice time, weeks after the money left. Chargeback need not be perfect to be effective — showback that ranks features by unit-cost trend changes behaviour even when shared-cost allocation remains approximate.

### Sources

- [FinOps Foundation — framework](https://www.finops.org/framework/)
- [AWS Cost Management documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html)

## Cheat sheet

- Attribute by tags + usage records; unit metric = cost per completed task/outcome.
- Levers: model routing, context trimming, prefix caching, batch APIs, commitments, spot, idle removal.
- Commit to baseline percentiles, never to peak.
- Budgets with forecast alerts; anomaly detection; runtime token/step caps per tenant.
- Billing exports: AWS CUR, Google billing→BigQuery, Azure cost exports.
- Every cost change canaries with quality guardrails.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
