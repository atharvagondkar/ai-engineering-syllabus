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

## Deep dive — derivations, edge cases and decision rules

A specialist-plus-escalation system is a mixture whose quality and cost are set by the routing threshold. Let the small model handle fraction $1-q$ of traffic at cost $c_s$ with error rate $e_s$ on that slice, and escalate fraction $q$ to a large model or human at cost $c_L$ with error $e_L$. Blended cost is $(1-q)c_s + q c_L$ and blended error is $(1-q)e_s + q e_L$; moving the confidence threshold trades one against the other along a curve you can measure before committing. Calibration makes the threshold meaningful: a specialist whose stated $0.9$ confidence is right $90\%$ of the time lets you sort traffic by true risk, while an uncalibrated score sorts by an arbitrary monotone transform and the optimal cut must be found empirically per slice. Distillation explains why specialists punch above their size — training on a teacher's softened output distribution transfers similarity structure between classes that hard labels discard, so a compact student can approach teacher accuracy on the target distribution while remaining far cheaper. The catch is distribution scope: the student inherits the teacher's behaviour only where training data covers, and outside that envelope it fails without the generalist's fallback knowledge, which is why out-of-distribution detection is part of the architecture, not an afterthought.

$$
C_{\text{blend}} = (1-q)c_s + q c_L, \qquad E_{\text{blend}} = (1-q)e_s + q e_L
$$

Picture a hypothetical insurer triaging 2.2 million inbound documents a month into 14 categories. A fine-tuned small classifier handles the stream at \$0.0004 per document with $96.8\%$ accuracy on the $88\%$ of traffic above its confidence threshold; the remaining $12\%$ escalate to a large model at \$0.03 per document, scoring $97.5\%$ on that harder slice. Blended cost per document is $0.88 \times 0.0004 + 0.12 \times 0.03 \approx \$0.0040$, about \$8,700 monthly, versus \$66,000 for the large model on everything — with blended accuracy near $96.9\%$. Sensitivity check: a new product launch shifts document mix, confidence falls, and escalation climbs to $26\%$; monthly cost jumps to roughly \$18,000 and, worse, the specialist's accuracy on its retained slice may sag as unfamiliar layouts leak above threshold. Monitoring escalation rate is therefore both a cost alarm and a drift detector, and retraining triggers should watch it alongside accuracy.

Specialists fail in characteristic ways. Label taxonomies rot: categories merge, split or change meaning, and the model keeps confidently predicting yesterday's scheme. Feedback loops corrupt training data when only escalated cases receive human labels, leaving the auto-accepted slice unmeasured — random audit sampling of confident decisions is the antidote. Rare but critical classes drown in aggregate accuracy; a category comprising $0.2\%$ of traffic can be entirely wrong inside a $99\%$ headline. Adversarial inputs exploit narrowness, since a classifier with a fixed label set must put novel attacks somewhere. On-device deployment adds version skew, with old specialists running long after the server-side taxonomy moved on.

Govern the portfolio with explicit rules. If a task is narrow, high-volume and labelled outcomes exist or can be distilled, then build a specialist before scaling generalist spend. If escalation fraction rises more than five points above its trailing baseline, then investigate drift and schedule retraining rather than absorbing cost silently. If a class carries outsized error cost, then set its threshold by that cost, not by global accuracy, and report its metrics separately. If confident-slice audit accuracy falls below target, then lower the auto-accept threshold immediately, even at higher escalation cost. If the task definition is still changing monthly, then keep the generalist in front and specialise only when the taxonomy stabilises.

Procurement should mirror the architecture: price the blended system, including escalation and audit labour, rather than comparing a specialist licence against a generalist token bill as if either operated alone in production.

### Sources

- [Sanh et al., DistilBERT, a Distilled Version of BERT](https://arxiv.org/abs/1910.01108)
- [Chen and Guestrin, XGBoost: A Scalable Tree Boosting System](https://arxiv.org/abs/1603.02754)

## Cheat sheet

- Specialists for volume decisions; frontier models for ambiguity and reasoning.
- Fine-tuned small models: ms latency, tiny cost, calibrated, predictable.
- Escalate on low confidence, high value or out-of-distribution inputs.
- Distillation and labelled production data build specialists; monitor drift.
- Classical ML still wins much of tabular decisioning.
