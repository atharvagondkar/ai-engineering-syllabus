---
title: Small language models and specialised/decision models
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 33
---
# Small language models and specialised/decision models

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
Small language models (SLMs, roughly 0.5B–15B parameters) are compact LLMs optimised for speed, cost, and on-device/edge deployment, often distilled from larger teachers or trained on curated high-quality data. Specialised/decision models target narrow outputs: classifiers, rerankers, embedding models, guardrail models, and classical ML models (boosting) making bounded decisions with calibrated scores.

## Intuition
Most production decisions are narrow: route this ticket, extract these fields, score this risk, rank these candidates. A specialised model trained for exactly that decision beats a generalist frontier model on cost, latency, consistency, and often accuracy — because its capacity and training data focus entirely on the task distribution.

## How it works / Formal theory
SLM production techniques: distillation (student learns teacher outputs/rationales), curated textbook-quality training data, quantisation (int4/int8) for edge, speculative decoding. Deployment: on-device (phone/laptop NPUs), edge servers, high-throughput CPU/GPU batching; latency tens of ms, cost orders below frontier APIs. Decision models: encoder classifiers with calibrated probabilities, cross-encoder rerankers scoring query–doc pairs, gradient boosting for tabular risk. System pattern — cascade/router:
```
Request → SLM/classifier (fast, cheap) → confidence high? answer : escalate to frontier model
Expected cost = C_small + P(escalate) × C_frontier
```
With escalation rate 10%, blended cost approaches small-model cost while accuracy approaches frontier on hard tail. Confidence calibration of the small model is therefore critical; uncalibrated confidence misroutes. Fine-tuned SLMs on narrow domains routinely match larger generalists in-domain while failing out-of-domain — scope enforcement (input classification, out-of-scope detection) is part of design.

Evaluation: task accuracy, calibration, latency p95, cost/request, out-of-scope behaviour, robustness slices. Distillation data governance: teacher outputs may carry licence restrictions for training competing models — check terms.

## Diagram

```text
+-------------------------------+
| Request                       |
+-------------------------------+
                |
                v
+-------------------------------+
| Small / specialised model     |
+-------------------------------+
                |
                v
+-------------------------------+
| Confident + in scope?         |
+-------------------------------+
                |
                v
+-------------------------------+
| Answer | escalate to frontier |
+-------------------------------+
                |
              `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: intent classification + entity extraction for banking chat, 3M messages/month. Frontier LLM: accuracy 94%, $0.006/message → $18k/month, p95 1.8 s. Fine-tuned 3B SLM self-hosted: accuracy 93.2%, infra $1.2k/month, p95 180 ms. Cascade: SLM answers when calibrated confidence ≥0.9 (82% traffic, accuracy 96% on that slice), escalates rest to frontier: blended accuracy 94.1%, cost ≈ $1.2k + 0.18×$18k ≈ $4.4k/month, p95 latency dominated by escalated slice but median 180 ms. Out-of-scope detector routes investment-advice requests to human/compliant flow regardless of confidence. Specialisation plus cascade beats either extreme.

Training-data curation is the SLM advantage: deduplicated, domain-focused, quality-filtered corpora plus teacher rationales can outperform raw scale for narrow tasks. Evaluation should include adversarial and out-of-distribution slices, because SLMs degrade more abruptly outside training distribution than frontier models. Lifecycle planning covers retraining cadence as taxonomy/products change, canary rollout to devices, and fallback to larger models when confidence or scope checks fail. Cost accounting includes data labelling and retraining operations, not only inference — still usually far below frontier-API spend at volume.

On-device SLMs add privacy and offline capability, shifting design toward local-first with cloud escalation.

Decision models also include rules-plus-model hybrids: hard constraints enforced deterministically, model scores ranking within allowed actions — a pattern that keeps specialised models safe in regulated workflows.

Specialised rerankers and guardrails are decision models too; select and evaluate them with the same rigour as generators.

Version and rollback discipline applies to small models exactly as to frontier ones; silent on-device updates cause unexplainable behaviour shifts.

Procurement should ask vendors of specialised models for slice-level performance, calibration evidence, and retraining/update policy, not only headline accuracy. A decision model embedded in a regulated workflow needs audit artefacts: training-data summary, feature list, performance by segment, and change log per version.

Latency budgets should include preprocessing and postprocessing around the small model, not only forward-pass time.

Fallback behaviour when the small model is uncertain should be designed, tested, and monitored as a first-class path.

## Comparisons & trade-offs
| Option | Accuracy (narrow task) | Latency/cost | Flexibility | Risk |
|---|---|---|---|---|
| Frontier LLM | High | High | Maximum | Cost, variance |
| Fine-tuned SLM | High in-domain | Low | Narrow | Out-of-scope failure |
| Encoder classifier | High, calibrated | Very low | Label-space bound | Taxonomy churn |
| Boosting (tabular) | High | Very low | Structured data only | Feature engineering need |
| Cascade SLM→frontier | Highest blended | Moderate-low | Balanced | Routing calibration |

## Failure modes & traps
SLM deployed beyond its trained scope without detection; confidence thresholds set without calibration data; distillation violating teacher licence terms; quantisation degrading accuracy on critical slices unmeasured; taxonomy changes requiring retraining while stakeholders expect prompt-speed adaptation; on-device model update/rollback logistics ignored. Also benchmark SLMs on general leaderboards instead of the narrow task distribution they will serve.

## Interview follow-ups
**Q1. Why SLMs can match frontier in-domain?** Capacity focused on narrow distribution; distillation + curated data; less generalisation needed.
**Q2. Cascade design essentials?** Calibrated confidence, escalation threshold from cost/accuracy trade-off, out-of-scope routing, blended metrics.
**Q3. Decision model vs LLM for risk scoring?** Calibrated probabilities, latency, auditability favour specialised models; LLM for unstructured context.
**Q4. Edge deployment constraints?** Memory (quantisation), battery/thermal, model update path, offline behaviour, privacy gains.
**Q5. Distillation governance?** Teacher licence terms, data provenance, student evaluation independent of teacher.

## Cheat sheet
- Narrow task + volume → specialised/SLM first; frontier for hard tail via cascade.
- Blended cost = C_small + P(escalate)×C_frontier; calibration makes routing work.
- Scope enforcement and out-of-scope detection are mandatory with SLMs.
- Quantisation/distillation enable edge; verify slice accuracy after compression.
- Check teacher licence before distilling.
