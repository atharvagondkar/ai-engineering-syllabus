---
title: Imbalanced classification techniques
group: TRACK C — AI Engineering (builder track)
order: 130
---
# Imbalanced classification techniques

> C3. Classical ML engineering [P1/L2–L3]

## Definition
Imbalanced classification is learning when one class is rare — fraud at 0.1% of transactions, defects at 1% of parts, disease at 2% of screenings. Techniques span data-level methods (resampling, synthetic minority examples), algorithm-level methods (class weights, focal loss, anomaly detection), and decision-level methods (threshold tuning under explicit costs). The foundation is evaluation: accuracy is meaningless when predicting “never” scores 99.9%.

## Intuition
Imbalance is rarely the real problem; the real problem is asymmetric costs and scarce positive examples. A model can rank fraud beautifully and still be useless if the alert queue holds 200 cases a day and the threshold sends 5,000. Conversely, resampling tricks cannot manufacture information that 80 positive examples do not contain. The mature approach treats the model as a ranking engine, chooses the operating point from capacity and costs, and measures precision and recall where the system will actually operate.

## How it works / Formal theory
Metrics first: precision, recall, F-beta, PR-AUC (average precision), and recall at fixed precision or fixed alert volume. ROC-AUC can look stellar while precision is unusable, because the false-positive rate denominator is huge. The precision at a given recall depends on prevalence:
```
precision = (recall × prevalence) / (recall × prevalence + FPR × (1 - prevalence))
```
At 0.1% prevalence, even 90% recall with 1% false-positive rate gives precision near 8%. Class weights scale the loss contribution of positives, roughly by the negative/positive ratio, shifting the decision boundary. SMOTE interpolates between minority neighbours to synthesise examples; it must run inside training folds only. Threshold selection minimises expected cost:
```
expected_cost(t) = FN(t)·cost_FN + FP(t)·cost_FP
```
Calibration matters because resampling and weighting distort predicted probabilities away from true prevalence; recalibrate on untouched validation data.

## Diagram

```text
+------------------------------+
| Imbalanced data              |
+------------------------------+
                |
                v
+------------------------------+
| Resample / class weights     |
+------------------------------+
                |
                v
+------------------------------+
| Train classifier             |
+------------------------------+
                |
                v
+------------------------------+
| Threshold by cost + capacity |
+------------------------------+
                |
                v
+------------------------------+
| Precision/recall live        |
+------------------------------+
```

## Worked example
Hypothetical: payment fraud prevalence is 0.2% across 1 million daily transactions, so about 2,000 frauds. A model at threshold 0.5 flags 20,000 transactions with 1,600 true frauds: recall 80%, precision 8%, and an operations team that can review 3,000 alerts is overwhelmed. Raising the threshold to flag the top 3,000 captures 1,350 frauds: recall falls to 67.5% but precision rises to 45%, and reviewed alerts actually get worked. If each missed fraud costs $400 and each review costs $6, expected daily cost improves despite lower recall. The threshold, not the algorithm, was the binding decision.

## Comparisons & trade-offs
| Technique | Strength | Risk | Use when |
|---|---|---|---|
| Class weights | Simple, no data fabrication | Distorts probabilities | Default first move |
| Random undersampling | Fast training, balances classes | Throws away majority information | Huge majority, redundant examples |
| Random oversampling | Keeps all data | Duplicates invite overfitting | Mild imbalance |
| SMOTE | Synthetic variety in feature space | Unrealistic points, leakage if misapplied | Continuous features, few positives |
| Focal loss | Focuses on hard examples | Extra hyperparameters | Deep learning, extreme imbalance |
| Anomaly detection | Needs few/no positives | Flags novelty, not necessarily the target | Fraud/defect novelty settings |
| Threshold + cost tuning | Directly optimises the decision | Needs cost estimates and capacity data | Always, regardless of the above |

## Failure modes & traps
- **Resampling before splitting:** synthetic or duplicated positives leak across folds, inflating every metric.
- **Reporting accuracy or ROC-AUC alone** while precision at operating volume is single digits.
- **SMOTE on categorical/one-hot features** creating fractional, impossible examples.
- **Forgetting recalibration:** weighted models output scores that no longer mean probability, breaking cost calculations.
- **Ignoring alert capacity:** a threshold the operations team cannot staff is a theoretical optimum and a practical failure.
- **Collecting more majority data** when the bottleneck is positive examples; label acquisition should target the rare class.

## Interview follow-ups
**Q1: First three moves for 1:1000 imbalance?** Fix metrics to PR-based ones, add class weights, and tune the threshold against costs and review capacity before trying resampling.
**Q2: Why can ROC-AUC mislead here?** False-positive rate divides by the enormous negative count, so thousands of false alarms barely move it while destroying precision.
**Q3: SMOTE — when does it help or hurt?** Helps with smooth continuous feature spaces and very few positives; hurts with categorical data, overlapping classes, or when applied before splitting.
**Q4: How do you choose the threshold?** Minimise expected cost on validation data, subject to operational capacity, then verify stability across time folds.
**Q5: Probabilities after class weighting?** Recalibrate with Platt or isotonic regression on untouched data at natural prevalence.

## Cheat sheet
- Accuracy is void under imbalance; use precision, recall, PR-AUC.
- Precision collapses at low prevalence even with low FPR — do the arithmetic.
- Class weights first; resampling inside folds only; recalibrate after.
- Threshold from costs and capacity, not the default 0.5.
- More positive labels usually beat cleverer resampling.
- Report performance at the operating point you will actually run.

## Practical checklist
State prevalence, alert capacity, and the cost of false positives and false negatives in the project brief before modelling, since these numbers determine whether the system can succeed at all. Evaluate on time-based folds at natural prevalence, never on resampled test data. Monitor precision and recall in production with delayed labels, and track the score distribution for drift. When performance plateaus, invest in labelling more positives through targeted review of borderline cases — active learning usually buys more than another resampling variant.
