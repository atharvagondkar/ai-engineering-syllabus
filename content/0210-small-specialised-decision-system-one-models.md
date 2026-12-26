---
title: Small/specialised/decision (“System One”) models
group: TRACK C — AI Engineering (builder track)
order: 210
---
# Small/specialised/decision (“System One”) models

> C12. Frontier and advanced awareness [P2/L1]

## Definition

Small/specialised models are compact models — from millions to a few billion parameters, or classical ML models — trained or fine-tuned for narrow tasks: classification, extraction, routing, ranking, embedding, moderation, forecasting. "System One" (borrowing Kahneman's term for fast, intuitive cognition) describes using them for instant, high-volume decisions, reserving large reasoning models ("System Two") for slow, deliberate work. The pattern is a portfolio: many cheap specialists plus an expensive generalist on escalation.

## Intuition

You do not convene a panel of senior consultants to sort the mail. Most production AI decisions are mail-sorting: is this spam, which queue, what language, extract the amount, score the risk. A small model trained on your labelled examples does these faster, cheaper, more predictably and often more accurately than a frontier LLM prompted generically — and runs on a CPU or a single small GPU, or even on-device.

## How it works / Formal theory

Where specialists win:

- **Latency/cost:** milliseconds and fractions of a cent vs seconds and cents; enables per-request, per-token or per-event decisions at massive scale.
- **Accuracy on narrow distributions:** fine-tuned on in-domain labels, a 100M-parameter classifier can beat a prompted frontier model on intent, moderation or entity extraction, with calibrated probabilities.
- **Predictability:** constrained output spaces (labels, scores, structured fields), easier validation, versioning and rollback.
- **Deployment:** on-device/edge for privacy and offline use; easy autoscaling; no external API dependency.
- **Decision models:** gradient boosting, logistic regression and small neural nets remain state-of-practice for tabular risk/pricing/forecasting, with feature importance and monotonicity controls regulators like.

System design: route with specialists first (classify intent, detect language, score risk), escalate uncertain or high-value cases to large models or humans using confidence thresholds; distill large-model behaviour into small models using labelled outputs; use small models as guardrails, rerankers, embedders and judges around the generalist. The frontier skill is knowing which parts of a system deserve System Two at all.

```
escalate if confidence < t OR value_at_risk > v OR input out-of-distribution
blended cost = p_small * c_small + p_escalate * c_large
```

Training data is the moat: labelled examples from production, active learning on uncertain cases, and periodic retraining as distributions drift.

## Diagram

```text
  request --> [small specialised model: classify / extract / decide]
                    | confident                | uncertain / OOD
                    v                          v
                 decision              [large general model]
  blended cost = p_small x c_small + p_escalate x c_large
  "System One" = fast, narrow, cheap; escalate only the hard tail
```

## Worked example

Hypothetical: a payments platform screens 5 million transactions/day for fraud. A gradient-boosting model scores each in 4ms at negligible cost with calibrated probabilities; transactions scoring above 0.9 are blocked, below 0.1 approved, and the uncertain 3% band goes to an LLM-assisted analyst workflow that gathers context and drafts a case summary, with humans deciding. A frontier-LLM-per-transaction design would cost roughly 5M × $0.01 = $50k/day and add seconds of latency to checkout; the specialist design costs under $500/day in compute and keeps p99 added latency under 10ms for 97% of traffic. Accuracy also improves: the specialist, trained on millions of labelled outcomes, outperforms prompted-LLM judgements on tabular patterns. System One handles volume; System Two handles ambiguity.

Organisationally, specialists create a data flywheel generalists do not. Every routed decision produces labelled outcomes — fraud confirmed, ticket resolved, extraction corrected — that retrain and recalibrate the specialist, widening its advantage over time. The routing layer itself becomes a product surface: thresholds tuned per segment, escalation reasons logged, and periodic audits of escalated cases to find new patterns worth specialising. Teams that instrument this loop compound accuracy and margin; teams that treat models as static purchases watch both erode as distributions shift.

## Comparisons & trade-offs

| Option | Latency/cost | Accuracy profile | Flexibility |
|---|---|---|---|
| Small fine-tuned model | ms, very cheap | Excellent in-distribution | Narrow; retrain for new tasks |
| Classical ML (GBM/logistic) | ms, cheap, interpretable | Best on tabular data | Feature engineering needed |
| Prompted frontier LLM | Seconds, cents | Broad, variable | Instant new tasks via prompt |
| Distilled small LLM | 10s-100s ms | Near-teacher on target task | Needs distillation pipeline |
| Human decision | Minutes-hours | Judgement, accountability | Does not scale |

## Failure modes & traps

- **Frontier-model default:** using the biggest model for classification/extraction, paying 100x for worse calibration.
- **Specialist drift:** distribution shifts silently degrade a frozen classifier; monitor input drift and outcome labels, retrain on schedule.
- **No escalation path:** forcing every case through the specialist, including out-of-distribution inputs it cannot know it fails on.
- **Uncalibrated confidence:** thresholds set on raw scores that are not probabilities; calibrate (Platt/isotonic) before routing on them.
- **Label debt:** no labelled data pipeline, so specialists cannot be trained or evaluated; log outcomes from day one.
- **Premature specialisation:** building specialists before the task definition stabilises; prototype with the generalist, specialise what repeats.

## Interview follow-ups

1. **When does a small model beat a frontier LLM?** Narrow, high-volume, well-labelled tasks needing low latency/cost and calibrated outputs — classification, extraction, routing, scoring.
2. **What is the System One/System Two architecture?** Fast specialists decide the routine majority; uncertain/high-value cases escalate to reasoning models or humans via confidence and value thresholds.
3. **How do you create a specialist?** Label production data (or distill from a large model), fine-tune/train, calibrate, evaluate per slice, deploy with drift monitoring.
4. **Why do GBMs persist in fintech?** Tabular data, interpretability, monotonicity, calibration and regulatory acceptance — LLMs add little on structured risk features.
5. **How do you set escalation thresholds?** From the cost of errors vs escalation cost, using calibrated probabilities and measured accuracy by confidence band.

## Cheat sheet

- Specialists for volume decisions; frontier models for ambiguity and reasoning.
- Fine-tuned small models: ms latency, tiny cost, calibrated, predictable.
- Escalate on low confidence, high value or out-of-distribution inputs.
- Distillation and labelled production data build specialists; monitor drift.
- Classical ML still wins much of tabular decisioning.
