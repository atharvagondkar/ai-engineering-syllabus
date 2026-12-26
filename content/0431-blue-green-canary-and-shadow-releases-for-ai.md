---
title: Blue/green, canary and shadow releases for AI
group: Latest — Dec 2026 update
order: 431
---
# Blue/green, canary and shadow releases for AI

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Blue/green, canary, and shadow releases are progressive-delivery strategies for changing a live AI system — model version, prompt, retrieval index, or agent logic — without betting all traffic on an unproven change. Blue/green runs two full environments and switches traffic atomically. Canary routes a small percentage (typically 1–10%) of real traffic to the new version and expands on evidence. Shadow (dark launch) mirrors live requests to the new version without serving its responses, comparing outputs offline. Feature flags decouple release from deployment, enabling per-tenant or per-cohort control and instant kill switches.

## Intuition

Offline evals tell you a change should be better; production traffic tells you whether it actually is, on real users, real data drift, and real tool behaviour. Progressive delivery buys that information at bounded risk: 5% of users experiencing a regression for 30 minutes is an incident you learn from; 100% is an outage you apologise for. For AI changes the risk is subtler than crashes — quality, cost, and latency degrade silently — so the rollout machinery must watch quality signals, not only error rates.

## How it works / Formal theory

Traffic splitting happens at the gateway/load balancer or in application routing keyed by user/tenant hash, so a given user consistently sees one version (important for conversation coherence and experiment validity). Each version emits metrics tagged by model/prompt/index version: task success proxies (acceptance, edit rate, escalation), LLM-judge scores on sampled responses, latency percentiles, token cost per task, tool error rates, and safety filter hits. Automated rollback triggers when guardrail metrics breach thresholds with statistical confidence, not on single-sample noise.

```text
canary decision after n tasks per arm:
  delta = success_new - success_old
  SE    = sqrt(p(1-p) x (1/n_new + 1/n_old))
  promote if delta > -margin and latency/cost within SLO
  rollback if delta < -margin with |delta| > 2 x SE, or safety breach at any n
sample size: detecting a 2-point drop from 90% needs roughly 3,500 tasks per arm
             (two-proportion test, 80% power) -> size canary % and duration from traffic
shadow cost = mirrored requests x model cost   # you pay for both versions' inference
```

Shadow mode suits high-risk changes (new model family, retrieval overhaul) where even 1% user exposure is too much, but it cannot measure user behaviour changes and doubles inference cost during the trial; side-effecting tool calls must be suppressed or sandboxed in shadow. Blue/green suits infrastructure-level swaps needing instant cutover/rollback, at double environment cost. Canary suits most prompt/model changes. Index changes need care: a new embedding model requires a parallel index, so blue/green at the index level with alias switching is the natural pattern.

## Diagram

```text
+--------------------------------------------------------------------+
| Blue/green, canary and shadow releases for AI                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Blue/green = atomic switch, 2x env                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Sticky assignment by user/tenant hash                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Pre-register margin + guardrails (quality, latency, cost,       |
| safety)                                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Sample size: ~3,500/arm to detect 2-point drop from 90% success |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a prompt change for a support agent canaries at 5% of 40,000 tasks/day, giving 2,000 canary tasks daily. Baseline task success (resolved without escalation) is 88%; the team pre-registers a non-inferiority margin of 1.5 points and guardrails of p95 latency under 6 s and cost per task within 10% of baseline. After day one, canary success is 89.1% versus 88.0% control; standard error of the difference is about 0.75 points, so the improvement is suggestive, not conclusive, but non-inferiority is comfortably met and guardrails hold. Traffic steps 5% → 25% → 50% → 100% over four days, each step re-checking metrics. In a second hypothetical change the following month, judge-scored groundedness drops 4 points within 3 hours at 5%; automated rollback fires before human review, exposing roughly 250 tasks instead of 40,000. The pre-registered thresholds, not in-the-moment judgement, made both calls.

## Comparisons & trade-offs

| Strategy | User risk | Signal quality | Cost | Best for |
|---|---|---|---|---|
| Blue/green | Low after switch, all-at-once | Post-switch only | 2x environment | Infra swaps, index alias switches |
| Canary | Bounded by % | Real user behaviour | Small duplicate capacity | Prompt/model/agent changes |
| Shadow | Zero user impact | Output comparison, no behaviour | 2x inference during trial | High-risk model/retrieval changes |
| Feature flags | Per-cohort control | Segment-level analysis | Flag platform overhead | Tenant rollouts, kill switches |
| Big-bang | Maximum | None until failure | Lowest | Almost never for AI changes |

## Failure modes & traps

- **Watching only errors/latency**: quality regressions pass silently; include judge scores, escalation, and edit rates as guardrails.
- **Underpowered canary**: 0.5% of low traffic cannot detect a 2-point drop in reasonable time; compute sample size first.
- **Inconsistent assignment**: users flip versions mid-conversation; hash by user/tenant for stickiness.
- **Shadow side effects**: mirrored agent runs sending real emails or charges; sandbox tools in shadow mode.
- **No pre-registered thresholds**: rollout decisions become arguments; define promote/rollback criteria before exposure.
- **Rollback not rehearsed**: prompt/model/index versions must be independently revertible, including data migrations.

## Interview follow-ups

**Q1. Canary a prompt change at 5% — walk me through it.** Sticky routing by user hash, version-tagged metrics (success, judge quality, latency, cost), pre-registered non-inferiority margin and guardrails, stepped expansion, automated rollback on breach.

**Q2. When shadow instead of canary?** When user exposure risk is unacceptable (new model family, safety-critical), accepting double inference cost and no behavioural signal; suppress side effects.

**Q3. How long must a canary run?** Until per-arm sample size can detect the smallest regression you care about; compute from baseline rate, margin, and traffic — hours at high volume, days at low.

**Q4. What triggers automated rollback for AI changes?** Quality guardrail breach with statistical confidence, safety-filter spike, latency/cost SLO breach — not error rate alone.

**Q5. How do feature flags complement canaries?** Flags control who gets what (tenant, cohort, kill switch) independently of deployment; canaries control traffic proportion for measurement.

## Cheat sheet

- Blue/green = atomic switch, 2x env; canary = % of real traffic; shadow = mirrored, unserved, 2x inference.
- Sticky assignment by user/tenant hash; version-tag every metric.
- Pre-register margin + guardrails (quality, latency, cost, safety); automate rollback.
- Sample size: ~3,500/arm to detect 2-point drop from 90% success.
- Shadow must sandbox side-effecting tools.
- Index/embedding changes: parallel index + alias switch.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
