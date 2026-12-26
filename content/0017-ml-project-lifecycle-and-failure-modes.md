---
title: ML project lifecycle and failure modes
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 17
---
# ML project lifecycle and failure modes

> B1. AI/ML foundations [P0/L2]

## Definition
The ML lifecycle runs: problem framing → data collection/labelling → feature engineering → model development → offline evaluation → shadow/canary deployment → monitoring → retraining/iteration → retirement. Unlike deterministic software, behaviour depends on data distributions that shift, so the lifecycle is a loop with feedback, not a line with a launch at the end.

## Intuition
Software ships and stays correct until code changes; ML systems decay while code sits still, because the world moves. Budget accordingly: a model without monitoring, retraining path, owner, and rollback is a prototype with production access. Most ML failures are lifecycle failures — wrong target, leaky features, unmonitored drift, unowned pipeline — not algorithm failures.

## How it works / Formal theory
Stage gates with artefacts: framing doc (decision, target, economics); data audit (volume, label maturity, bias, access approvals); baseline model (rules/logistic) establishing floor; candidate models with time-split evaluation; model card (data window, features, metrics by segment, limitations); shadow deployment (latency, distribution, swap-set); canary experiment (primary + guardrail metrics); production monitoring (data quality, drift PSI, performance on matured labels, business outcomes); retraining policy (schedule/trigger, challenger gating); retirement criteria. MLOps machinery: versioned data/features/models, reproducible training pipelines, model registry, CI tests for feature logic, infrastructure as code for serving.

Failure-mode taxonomy by stage: framing (target ≠ decision, proxy distortion); data (leakage, label noise/delay, selection bias, access delays); modelling (overfitting, metric mismatch, no baseline); deployment (training–serving skew, latency, fallback absence); operation (drift, feedback loops, alert fatigue, unowned features); organisation (no adoption by ops, incentives misaligned, success declared on offline metric). Cost of failure rises by stage: framing errors discovered in production waste the entire build.

Quantitative planning: label delay L, experiment duration E, and retraining cadence R define iteration speed; if L=90 days, quarterly learning cycles are physics, not laziness. Monitoring sample sizes: detecting precision drop 50%→45% needs roughly 1,500 reviewed alerts per period for reasonable power.

## Diagram

```text
+--------------------------+
| Frame problem            |
+--------------------------+
              |
              v
+--------------------------+
| Data + baseline          |
+--------------------------+
              |
              v
+--------------------------+
| Model + offline eval     |
+--------------------------+
              |
              v
+--------------------------+
| Deploy + monitor         |
+--------------------------+
              |
              v
+--------------------------+
| Learn, retrain or retire |
+--------------------------+
              |
            <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: credit-line increase model. Framing: predict default within 12 months if limit raised; economics from interest margin vs expected loss. Data audit finds labels mature 12 months — full evaluation impossible before launch; team uses 6-month early-default proxy plus vintage curves, states uncertainty. Baseline rules captured; LightGBM challenger offline AUC 0.79 vs rules-equivalent 0.71 (time-split). Shadow 2 weeks: score distribution matches offline, swap-set shows +9% approvals at same predicted bad rate. Canary 5% accounts, guardrails on utilisation and early delinquency (30-day) as leading indicators. Monitoring dashboard: feature PSI, approval rate, early-delinquency by vintage, realised loss as labels mature. Retraining quarterly with challenger gating. Total framing-to-canary: 10 weeks, of which modelling was 2 — a realistic ratio to communicate.

Maturity models help sequence investment: level 0 notebook experiments; level 1 reproducible training pipeline; level 2 automated deployment with shadow/canary; level 3 monitored retraining with drift triggers; level 4 continuous experimentation with exploration traffic. Most organisations need level 2–3 for core models, not level 4 everywhere. Platform teams should build paved roads — feature store, model registry, experiment tooling — only against proven repeated needs from real models, otherwise platform becomes the project. Lifecycle costing must include human operations: analyst review queues, annotation, on-call for pipelines, and periodic fairness/compliance audits. A model saving $1M/year in losses but requiring $800k/year in review operations is a different decision than its offline metrics suggest.

Retirement and deprecation deserve planned paths: downstream consumers of scores, archived artefacts for audit reconstruction, and data-retention obligations. Deleting a model that priced historical decisions can create compliance gaps; archive weights, feature definitions, and training-data snapshots per policy.

## Comparisons & trade-offs
| Approach | Speed to first value | Risk |
|---|---|---|
| Rules/heuristic first | Days | Ceiling low; becomes baseline to beat |
| Batch model v1 | Weeks | Stale scores; simpler ops |
| Real-time model v1 | Months | Latency/skew/fallback complexity |
| Buy vendor model | Fast start | Data sharing, customisation, lock-in |
| LLM-based v1 (text tasks) | Days–weeks | Cost, variance, evaluation burden |
| Big-bang platform first | Slow | Platform without proven use case |

## Failure modes & traps
Prototype-to-production gap: notebook model with manual features presented as nearly done; no owner after launch; monitoring only uptime, not data/performance; retraining pipeline never tested until drift incident; success metric disconnected from business outcome; data dependencies without SLAs or contracts; fairness/privacy review at the end instead of framing. Also zombie models: nobody knows if the model still helps, but turning it off feels risky — schedule periodic value re-validation with holdout/exploration traffic.

## Interview follow-ups
**Q1. Where do ML projects most often fail?** Framing/data stage: wrong target, label problems, leakage, no baseline, unowned production operation.
**Q2. Minimum viable production ML?** Baseline-beating model, point-in-time features, shadow+canary, monitoring (drift/performance), rollback, named owner.
**Q3. Plan iteration speed?** Bounded by label delay + experiment duration; use proxies/leading indicators with stated limits.
**Q4. Model card contents?** Purpose, data window/label definition, features, metrics overall+segments, limitations, monitoring/retraining policy, owner.
**Q5. Retire a model when?** Value re-validation fails, drift unfixable, data source deprecated, or simpler rules match performance at lower risk.

## Cheat sheet
- Lifecycle is a loop: frame → data → model → shadow/canary → monitor → retrain → retire.
- Stage gates with artefacts: framing doc, data audit, baseline, model card, experiment record.
- Modelling is often ~20% of timeline; data, pipelines, experiments dominate.
- No monitoring/owner/rollback = prototype, regardless of offline score.
- Periodically re-validate value; zombie models accumulate risk.
