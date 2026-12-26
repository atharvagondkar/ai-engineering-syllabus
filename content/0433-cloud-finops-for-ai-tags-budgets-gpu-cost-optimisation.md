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
