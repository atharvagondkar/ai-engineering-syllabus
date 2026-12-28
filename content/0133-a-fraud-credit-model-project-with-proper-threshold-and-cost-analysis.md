---
title: A fraud/credit model project with proper threshold and cost analysis
group: TRACK C — AI Engineering (builder track)
order: 133
---
# A fraud/credit model project with proper threshold and cost analysis

> C3. Classical ML engineering [P1/L2–L3]

## Definition
A fraud or credit model project is an end-to-end build — problem framing, data assembly with point-in-time correctness, feature engineering, model training, calibration, threshold selection under explicit costs, deployment, and monitoring — where the deliverable is a decision system, not a score. “Proper threshold and cost analysis” means the operating point is chosen by expected financial value and operational capacity, not by maximising accuracy or defaulting to 0.5.

## Intuition
In fraud and credit, the model is one component in an economic system. Blocking a good customer costs revenue and trust; missing fraud costs the transaction amount plus chargeback fees; reviewing an alert costs analyst time. A model with slightly worse AUC but better calibration and a threshold matched to review capacity makes more money than a leaderboard winner deployed carelessly. The project teaches the full loop from data to dollars.

## How it works / Formal theory
Framing defines the decision, its timing, and available information: authorisation-time fraud scoring has milliseconds and no future data; credit underwriting has minutes and bureau data. Labels need maturity windows — fraud labels arrive via chargebacks weeks later, credit defaults over months — so training data must exclude immature cohorts or correct for censoring. Features are point-in-time: velocity counts, behavioural baselines, device and network signals, bureau attributes. Models are typically gradient boosting with calibration, evaluated by PR-AUC, recall at fixed alert volume, and expected value:
```
EV(threshold) = prevented_fraud_value - review_costs - false_decline_costs - missed_fraud_losses
optimal threshold = argmax EV subject to alerts <= review_capacity
```
Segment analysis checks performance by channel, geography, ticket size, and customer tenure. Fairness and compliance review examines protected-attribute proxies, adverse-action reason codes, and documentation. Deployment includes score logging, drift monitoring, champion–challenger testing, and a feedback loop that captures analyst dispositions as future labels, with care for the selection bias that only alerted cases get reviewed.

## Diagram

```text
+-----------------------------+
| Fraud/credit data           |
+-----------------------------+
               |
               v
+-----------------------------+
| Train model                 |
+-----------------------------+
               |
               v
+-----------------------------+
| Threshold by expected value |
+-----------------------------+
               |
               v
+-----------------------------+
| Alert capacity check        |
+-----------------------------+
               |
               v
+-----------------------------+
| Monitor losses + friction   |
+-----------------------------+
```

## Worked example
Hypothetical: a card issuer processes 2 million transactions daily with 0.15% fraud prevalence, about 3,000 frauds averaging $180. The model at a threshold flagging 6,000 alerts daily catches 2,100 frauds (70% recall, 35% precision). Prevented loss is roughly 2,100 × $180 = $378,000 daily. Review costs at $7 per alert total $42,000; false declines among the 3,900 good alerts, if 10% abandon purchases averaging $60 margin, cost about $23,400. Net daily value is roughly $312,600 before missed-fraud losses, which are common to all thresholds considered. Lowering the threshold to 12,000 alerts catches 300 more frauds ($54,000) but doubles review cost and false declines, and exceeds the 7,000-alert staffing capacity — so the higher threshold wins economically and operationally.

## Comparisons & trade-offs
| Design choice | Strength | Weakness | Notes |
|---|---|---|---|
| Rules only | Transparent, instant to change | Brittle, misses novel patterns | Keep for hard constraints and known attacks |
| ML score + rules overlay | Accuracy plus policy control | Interaction complexity | Standard production pattern |
| Single global threshold | Simple operations | Ignores segment economics | Segment thresholds often pay |
| Auto-decline vs review queue | Scales without analysts | False declines hit customers directly | Reserve for highest confidence |
| Gradient boosting | Strong tabular performance | Needs calibration and explanations | Default model choice |
| Logistic regression | Interpretable, stable | Lower ranking power | Regulated credit contexts, challenger |

## Failure modes & traps
- **Label leakage** from post-transaction fields such as chargeback status or analyst notes.
- **Immature labels:** recent transactions labelled “good” merely because chargebacks have not arrived yet.
- **Feedback-loop bias:** training only on reviewed alerts teaches the model its own past decisions; sample below-threshold cases for review.
- **Adversarial adaptation:** fraud rings probe thresholds and shift behaviour; static models decay, monitoring and retraining cadence matter.
- **Fairness proxies:** postcode or device type encoding protected attributes in credit decisions; test outcomes by group.
- **Threshold set by accuracy** or by a round number, disconnected from costs and staffing.

## Interview follow-ups
**Q1: How do you pick the threshold?** Maximise expected value on validation data using fraud loss, review cost, and false-decline cost, subject to alert capacity; check stability across time folds.
**Q2: Labels take 45 days to mature. Training data design?** Exclude or censor-weight the immature window, and monitor label lag so recent performance estimates are not falsely rosy.
**Q3: Model AUC is high but operations complain. Why?** Precision at staffable alert volume may be low, or alerts concentrate in segments analysts cannot action; evaluate at the operating point.
**Q4: How do you handle concept drift from attackers?** Drift monitoring on scores and features, frequent retraining, champion–challenger deployment, and rules for novel attack patterns.
**Q5: Credit versus fraud differences?** Credit has slower labels, stronger fairness regulation, and adverse-action explanation duties; fraud has adversarial drift and millisecond latency.

## Deep dive — derivations, edge cases and decision rules

**Derivation: the credit threshold falls out of expected profit.** For a loan applicant with calibrated default probability $p$, approving earns margin $M$ (interest and fees net of funding cost) if they repay, loses $L$ (exposure times loss-given-default) if they default, and costs $c$ to originate and service either way. Expected profit from approval is:

$$E[\text{approve}] = (1-p)M - pL - c > 0 \iff p < p^* = \frac{M-c}{M+L}$$

Three consequences follow. First, the optimal threshold is an economic quantity, not a property of the model: the same score implies approve for a high-margin secured product and decline for a thin-margin unsecured one. Second, the formula is only as good as the calibration of $p$; a ranking score that is not a probability cannot be inserted directly, which is why calibration on a recent, representative sample precedes threshold economics. Third, because $M$ and $L$ vary by applicant — loan size, collateral, term — the threshold should vary too, applied per segment or per application rather than as one global cut-off. Fraud is the same algebra with different labels: prevented loss replaces margin, review and false-decline costs replace origination cost, and an alert-capacity constraint binds alongside the economics.

**Second worked example (hypothetical).** A lender offers a 10,000-unit unsecured loan with net margin $M = 600$, loss-given-default of 45% so $L = 4{,}500$, and origination cost $c = 25$. The break-even default probability is $p^* = (600-25)/(600+4{,}500) = 575/5{,}100 \approx 11.3\%$. An applicant scored at $p = 9\%$ has expected profit $0.91 \times 600 - 0.09 \times 4{,}500 - 25 = 546 - 405 - 25 = 116$ units, so approve. Sensitivity: in a downturn, if loss-given-default rises to 65%, $L = 6{,}500$ and $p^* = 575/7{,}100 \approx 8.1\%$; the same 9% applicant now has expected profit $546 - 585 - 25 = -64$ and should be declined or repriced — the model did not change, the economics did. If instead margin rises to 900 through pricing, $p^* = 875/5{,}400 \approx 16.2\%$, and materially more applicants clear the bar. Threshold reviews should therefore be triggered by funding-cost, recovery-rate, and pricing changes, not only by model retraining. A capital or liquidity constraint tightens the rule further: when balance-sheet capacity is scarce, each approval consumes capacity that a safer applicant could use, so the effective margin must be charged for that opportunity cost before applying the formula.

**Edge cases and failure modes.** Reject inference: outcomes are observed only for approved applicants, so training data is selected by the previous policy and the model never learns about declined segments. Label censoring: recent loans have not had time to default, so naive training treats immature cohorts as good. Calibration drift by segment can hide inside a well-calibrated average, mispricing exactly the riskiest band. Optimising expected profit without fairness and adverse-action constraints produces thresholds that are profitable and indefensible; protected-attribute proxies in features compound this. In fraud, attackers adapt to the threshold, so a static optimum decays. Costs estimated from averages mislead when loss correlates with score — large exposures defaulting together in a downturn.

**Decision rules.** Set thresholds from $p^* = (M-c)/(M+L)$ per product segment, then check the resulting approval or alert volume against operational capacity; if capacity binds, raise the threshold explicitly and record the shadow cost. Recalibrate before re-thresholding, and verify calibration within score bands near $p^*$, where errors change decisions. Re-derive thresholds when margin, recovery, or review cost moves by more than roughly 10%. Hold out a small random-approval or below-threshold exploration sample where regulation permits, to keep reject-inference bias measurable. Report expected profit per 1,000 decisions at the chosen threshold alongside AUC, and require the threshold memo to state the cost assumptions so they can be challenged.

### Sources
- [scikit-learn: post-tuning the decision threshold for cost-sensitive learning](https://scikit-learn.org/1.6/auto_examples/model_selection/plot_cost_sensitive_learning.html)
- [scikit-learn probability calibration documentation](https://scikit-learn.org/stable/modules/calibration.html)

## Cheat sheet
- Deliverable is a decision system: score + threshold + capacity + monitoring.
- Point-in-time features; mature labels; no post-outcome fields.
- Threshold maximises expected value under alert capacity.
- Evaluate precision/recall at the operating point, by segment.
- Calibrate probabilities before cost arithmetic.
- Sample below-threshold cases to fight feedback-loop bias.

## Practical checklist
Agree the cost parameters and review capacity with operations and finance before modelling, and write them into the project brief. Build the evaluation harness — time-based splits, cost curves, segment reports — before the first model, so every iteration is judged identically. Plan label collection and analyst feedback capture as part of deployment, not an afterthought. Document data sources, feature definitions, fairness checks, and threshold rationale to the standard a regulator or auditor would expect.
