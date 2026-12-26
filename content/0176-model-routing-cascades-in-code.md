---
title: Model routing/cascades in code
group: TRACK C — AI Engineering (builder track)
order: 176
---
# Model routing/cascades in code

## Definition
Model routing directs each request to the cheapest model likely to succeed; cascades try a small model first and escalate to a larger one when confidence is low or verification fails. Implemented in code — classifiers, rules, confidence thresholds, verifiers — routing exploits the fact that most requests are easy. Done well it cuts cost and latency severalfold at equal quality; done badly it silently sends hard requests to weak models and quality craters on exactly the cases users remember.

## Intuition
A hospital triage desk does not send every patient to the chief surgeon. Nurses handle routine cases, escalate the ambiguous, and specialists see only what needs them. Routing is triage for inference: the skill is not having a small model, it is knowing — measurably — which requests it can be trusted with, and catching its mistakes before users do.

## How it works / Formal theory
Router designs, weakest to strongest signal: rules (task type, length, language, customer tier); a trained classifier on request features predicting small-model success; embedding similarity to known-hard examples; the small model's own confidence (logprobs, self-consistency across samples); and post-hoc verification (schema checks, unit tests, judge model) triggering escalation. Cascade economics:

```text
cost_cascade = cost_small + P(escalate) × cost_large
quality      = P(small correct, accepted) + P(escalate) × quality_large
win when: P(escalate) low AND false-accept rate near zero
```

The dangerous error is false accept: small model wrong, router confident, no escalation. Thresholds should be set from labelled evaluation data with cost-of-error per task class, not from vibes. Log router decisions with outcomes to retrain and detect drift.

## Diagram

```text
  request --> [small model] --> [confidence/verifier check]
                    | pass                 | fail / low confidence
                    v                      v
                 answer            [large model] --> answer
  cost = cost_small + P(escalate) x cost_large
  route by: task type, difficulty signal, risk, latency budget
```

## Worked example
Hypothetical: a document-processing pipeline routing between an 8B fine-tuned model ($0.001/call) and a frontier model ($0.02/call). Rules plus a success classifier sent 78% to the small model; schema and arithmetic verification escalated a further 6% of those. Final quality 96.4% versus 96.8% all-frontier and 91% all-small. Blended cost: 0.78×$0.001 + 0.28×$0.02 ≈ $0.0064/call — about 68% cheaper than all-frontier — with p50 latency down from 2.4 s to 0.7 s. The residual quality gap concentrated in handwritten documents, which a rule then routed directly to frontier.

## Comparisons & trade-offs
| Strategy | Cost saving | Quality risk | Complexity |
|---|---|---|---|
| Single large model | None | Lowest | Minimal |
| Rule-based routing | Moderate | Misclassified hard cases | Low |
| Learned router | High | Drift, training data bias | Medium |
| Cascade + verifier | Highest safe saving | False accepts | Medium–high |
| Ensemble/voting | Negative (pays n×) | Lowest variance | Medium |

## Failure modes & traps
Router trained on yesterday's traffic drifting as task mix changes. Confidence signals that are poorly calibrated — small models are often confidently wrong, so logprob thresholds need validation. Escalation loops or double-billing when retries re-route. Latency worse than single-model for escalated requests, hurting p95 while p50 shines. Quality measured in aggregate while a routed-down segment (a language, a customer tier) degrades. Cost accounting ignoring router/verifier inference. And no fallback when the small model endpoint is down, turning an optimisation into an outage.

## Interview follow-ups
**Q: Router versus cascade?** A: Routing decides upfront from request features; cascades decide after seeing the small model's output or verification. Cascades cost an extra call on escalation but judge with more evidence.
**Q: How do you set thresholds?** A: From labelled evals: plot quality and cost versus threshold per task class, weight by error cost, choose operating point, monitor drift.
**Q: Biggest risk?** A: False accepts — hard requests confidently mishandled by the small model. Verifiers and conservative thresholds for high-stakes classes.
**Q: Confidence from logprobs — reliable?** A: Only after calibration checks per task; combine with verifiers or self-consistency for important routes.
**Q: How do you evaluate routing?** A: End-to-end quality/cost/latency versus all-large and all-small baselines, sliced by segment, including router overhead.

## Implementation notes
Start with rules for obviously-easy and obviously-hard classes, measure, then add learned routing where volume justifies it. Build the labelled dataset from production samples scored by the large model or humans, refreshed as traffic evolves. Make routing decisions observable: log features, chosen model, confidence, escalation, and final outcome for every request. Set per-class quality floors that routing may not breach, with automatic rollback to the large model if sampled quality dips. Price the whole system — router, verifier, escalations, retries — in cost-per-successful-task terms. Test failure modes: small-model outage, verifier timeout, router service down; each should degrade to the large model, not to errors. Revisit thresholds when models change; a new small model may deserve more traffic, and a cheaper frontier model may erase the cascade's advantage. Routing is a living policy, not a one-time configuration.

Routing also creates a data flywheel worth designing deliberately: log every request the small model handled, sample its outputs for large-model or human grading, and use disagreements to retrain the router and target fine-tuning data. Over months this converts routing from a static cost trick into the mechanism that tells you exactly where the small model falls short. Conversely, beware feedback blindness: requests routed away from the large model stop generating large-model comparison data, so periodic shadow evaluation on routed-down traffic is essential to confirm the small model still deserves its share as traffic evolves.

## Cheat sheet
- Triage: easy requests to small models, hard ones escalate.
- Cascade cost = small + P(escalate) × large; false accepts are the danger.
- Thresholds from labelled evals weighted by error cost.
- Verify outputs (schema, tests, judges) to trigger escalation.
- Monitor per-segment quality; degrade to large model on failures.
