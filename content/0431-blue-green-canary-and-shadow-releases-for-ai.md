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

## Deep dive — derivations, edge cases and decision rules

A canary is an experiment whose budget is exposure, so size it from the smallest regression worth stopping, not from a round percentage. For a binary success metric with baseline $p_0$, degraded rate $p_1=p_0-\delta$, two-sided level $\alpha$ and power $1-\beta$, the normal approximation gives per-arm tasks

$$n \approx \frac{(z_{1-\alpha/2}+z_{1-\beta})^2\,[p_0(1-p_0)+p_1(1-p_1)]}{\delta^2}.$$

The $\delta^{-2}$ term is the governing fact: halving the detectable drop quadruples the sample. With $p_0=0.92$, $\delta=0.02$, $\alpha=0.05$ and 80% power, $n\approx7.84(0.0736+0.0900)/0.0004\approx3{,}207$ tasks per arm. Sticky assignment by tenant introduces clustering: if each tenant contributes $m$ correlated tasks with intra-cluster correlation $\rho$, multiply by the design effect $1+(m-1)\rho$; at $m=20$ and $\rho=0.05$ the requirement nearly doubles to about 6,250, which is why tenant-level canaries on enterprise accounts are far slower than request counts suggest. Sequential peeking compounds this: checking a fixed-horizon test hourly inflates false rollbacks, so either pre-commit decision times or use an alpha-spending boundary that spends little error probability early.

Second hypothetical: a payments-dispute agent handles 12,000 tasks daily and the team wants to catch a fall from 92% to 90% resolution. A 2% canary yields only 240 tasks a day, needing roughly 13 days per arm-equivalent, while 10% yields 1,200 a day and reaches the threshold in under three days — but exposes five times as many customers to a genuinely bad build. Shadow traffic resolves the tension only partly: mirroring 25% gives 3,000 paired comparisons daily with zero user exposure, yet paired agreement measures output divergence, not resolution, because the shadow answer never meets the customer. Sensitivity is brutal: tightening $\delta$ to one point raises $n$ to roughly 12,800 per arm, so a one-point guarantee at 2% traffic is a seven-week promise nobody should make; widening to three points cuts $n$ to about 1,430 and a six-day 2% canary.

Edge cases break naive gates. A new model may improve average success while harming one language, plan tier or tool path, so segment guardrails need their own minimum counts before promotion. Judge-scored quality drifts when the judge model itself is upgraded mid-canary, confounding the comparison. Blue/green cutover can strand in-flight multi-turn conversations on drained instances unless sessions are pinned or state is externalised. Shadow replicas that call real tools can double-charge customers or duplicate tickets unless side effects are stubbed at the tool layer, not merely hidden in the UI. Retrieval-index swaps add a further trap: old and new embeddings are incomparable, so a mixed fleet answering from two indexes produces incoherent citations within one conversation.

Decision rules follow. If daily volume cannot deliver the computed $n$ within the release window, then shadow first and canary only for behavioural metrics, stating the undetectable $\delta$ explicitly. If any safety or policy-violation rate exceeds its pre-registered absolute ceiling, roll back immediately regardless of $n$, because rare-harm gates are ceilings, not significance tests. If the confidence interval for $\delta$ lies entirely above the non-inferiority margin and latency and cost guardrails hold for two consecutive decision windows, promote one step; if it straddles the margin, hold traffic share rather than expanding on hope. If a segment exceeds 5% of traffic and its interval excludes zero on the harmful side, block promotion even when the aggregate passes.

A subtler statistical trap is regression to the mean in step-up decisions: a canary promoted because its first window looked unusually good will usually look worse at the next share without anything changing, so step criteria should be evaluated on cumulative data rather than the latest slice alone. Cost asymmetry also deserves explicit treatment. Shadow evaluation of a larger candidate model might cost more per mirrored request than production itself; sampling shadow traffic at the rate needed for the paired comparison, rather than mirroring everything, can cut that bill by an order of magnitude while preserving the decision quality. Conversely, blue/green doubles fixed environment cost but buys rollback measured in seconds, which is worth paying for stateful migrations where canary cohorts would write incompatible data. Choosing among the three is therefore an optimisation over detection speed, exposure and fixed cost, not a maturity ranking.

### Sources

- [Google Cloud Deploy — canary deployment strategy](https://cloud.google.com/deploy/docs/deployment-strategies/canary)
- [AWS CodeDeploy — deployment configurations](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html)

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
