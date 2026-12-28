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

## Deep dive — derivations, edge cases and decision rules

A cascade is a sequential decision problem. Let the small model cost $c_s$ with accuracy $a_s$ on the traffic it accepts, the large model cost $c_L$ with accuracy $a_L$, and escalation probability $e$. Expected cost is $c_s + e c_L$; expected accuracy is $(1-e) a_s^{\text{acc}} + e a_L$, where $a_s^{\text{acc}}$ is small-model accuracy conditional on acceptance — the quantity the router or verifier actually controls. The cascade beats all-large on cost whenever $e < 1 - c_s/c_L$, which is almost always; the binding constraint is accuracy. If the quality floor is $A$, we need $(1-e) a_s^{\text{acc}} + e a_L \ge A$, which bounds how much traffic may be accepted and how accurate accepted traffic must be. False accepts enter directly: every wrong-but-accepted answer subtracts from $a_s^{\text{acc}}$ with no chance of repair.

$$C = c_s + e\,c_L, \qquad A_{\text{cascade}} = (1-e)\,a_s^{\text{acc}} + e\,a_L, \qquad e < 1 - \frac{c_s}{c_L}$$

Threshold choice is a cost-of-error optimisation. For a request with estimated small-model success probability $\hat{p}$ and error cost $L$ (rework, churn, compliance), accepting costs $(1-\hat{p})L$ in expectation, while escalating costs $c_L$ plus residual large-model error. Accept only when $(1-\hat{p})L < c_L$, i.e. $\hat{p} > 1 - c_L/L$. High-stakes classes therefore demand near-certain small-model success, while low-stakes classes can accept aggressive routing. This is why one global threshold is almost always wrong.

Hypothetical worked example: $c_s = \$0.001$, $c_L = \$0.025$, escalation $e = 0.30$, $a_s^{\text{acc}} = 0.97$, $a_L = 0.985$. Cost per request is $0.001 + 0.3 \times 0.025 = \$0.0085$, a 66% saving versus all-large. Accuracy is $0.7 \times 0.97 + 0.3 \times 0.985 = 0.679 + 0.2955 = 0.9745$, about one point below all-large. Sensitivity: if verifier quality slips so $a_s^{\text{acc}}$ falls to 0.93 at the same escalation rate, accuracy drops to $0.7 \times 0.93 + 0.2955 = 0.9465$ — nearly four points lost while cost saving is unchanged, showing that verifier quality, not escalation rate, is the sensitive variable. If instead $e$ rises to 0.5 with $a_s^{\text{acc}} = 0.98$, cost becomes \$0.0135 (46% saving) and accuracy $0.5 \times 0.98 + 0.5 \times 0.985 = 0.9825$, near all-large. Trading escalation for accuracy is usually the safer direction.

Edge cases: confidence from logprobs is often miscalibrated, especially after fine-tuning, so $\hat{p}$ must be recalibrated on held-out production samples. Routers trained on large-model labels inherit the large model's blind spots. Escalated requests pay both latencies, so p95 can worsen while p50 improves; latency SLOs must be checked on the escalated slice. Feedback blindness arises because accepted traffic stops generating large-model comparisons, hiding drift. Segment-level harm — one language routed down and degrading — disappears in aggregate metrics.

Decision rules: (1) Set per-class thresholds from $\hat{p} > 1 - c_L/L$ with explicit error costs, not a global confidence cutoff. (2) Require $a_s^{\text{acc}}$ measured on accepted traffic to sit within a fixed margin, e.g. 1 point, of $a_L$ per segment. (3) Shadow-evaluate a random 2–5% of accepted traffic against the large model continuously. (4) Auto-rollback to all-large for any class whose sampled quality breaches its floor. (5) Price router, verifier, retries and escalations in cost per successful task; if net saving falls below 20%, simplify back to a single model.

Latency deserves equal billing with cost in cascade design. Escalated requests pay small-model latency, verifier latency and large-model latency in series, so the escalated slice is slower than all-large serving would have been. If escalations are also the hardest and longest requests, tail latency concentrates exactly where users are already struggling. Mitigations include streaming a provisional small-model answer while verification runs, capping small-model output length on likely-escalation classes, and routing predicted-hard requests directly to the large model so they never pay the double latency at all.

### Sources
- [FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance (arXiv:2305.05176)](https://arxiv.org/abs/2305.05176)
- [RouteLLM: Learning to Route LLMs with Preference Data (arXiv:2406.18665)](https://arxiv.org/abs/2406.18665)

## Cheat sheet
- Triage: easy requests to small models, hard ones escalate.
- Cascade cost = small + P(escalate) × large; false accepts are the danger.
- Thresholds from labelled evals weighted by error cost.
- Verify outputs (schema, tests, judges) to trigger escalation.
- Monitor per-segment quality; degrade to large model on failures.
