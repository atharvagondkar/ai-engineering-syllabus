---
title: Classical ML engineering
group: Latest — Dec 2026 update
order: 285
---
# Classical ML engineering

> L8. Software & data foundations for AI engineering

## Definition
Classical ML engineering is building predictive models on structured data — scikit-learn pipelines, gradient boosting (XGBoost/LightGBM), logistic regression — with rigorous train/validation/test discipline, leakage prevention, probability calibration, threshold selection by cost, model serving, and drift monitoring. In finance and operations these models still outperform LLMs on tabular prediction: cheaper, faster, calibrated, explainable, and auditable.

## Intuition
An LLM is a generalist who has read the library; a gradient-boosted tree is a specialist who has studied your ledger for years. For "will this transaction be fraud?" or "will this customer churn?", the specialist wins because the signal lives in your structured history, not in language. The engineering craft is less about exotic algorithms and more about honest evaluation: most production failures are leakage, miscalibration, or thresholds chosen by habit rather than cost.

## How it works
Frame the problem: target definition, prediction time, label delay (fraud labels arrive weeks later), and the decision the score drives. Split data respecting time — train on the past, validate on the future — because random splits leak future patterns and overstate performance. Build features available at prediction time only; audit each feature for leakage (information from after the event, or derived from the label). Baseline first: logistic regression or a simple rule; then gradient boosting with sensible hyperparameters, early stopping on validation. Evaluate with metrics matching the decision: PR-AUC for rare positives, ROC-AUC for ranking, and always the confusion matrix at candidate thresholds in money terms.

```
expected_cost(threshold) = FP * cost_FP + FN * cost_FN + review_volume * cost_review
calibration: among cases scored 0.8, ~80% should be positive (reliability curve, Brier score)
precision = TP/(TP+FP)   recall = TP/(TP+FN)   choose threshold by cost, not F1 habit
```

Calibration (Platt/isotonic) matters when scores feed pricing, limits or expected-loss maths; ranking metrics alone hide miscalibration. Handle imbalance with class weights, threshold choice and PR metrics rather than naive oversampling that distorts probabilities. Serving: package model plus preprocessing as one pipeline artefact, version it, expose a REST endpoint with input validation, log features and scores for monitoring. Drift monitoring tracks feature distributions (PSI), score distributions, and outcome rates as labels mature; retraining triggers combine schedule, drift thresholds and performance decay, with champion-challenger evaluation before promotion. Explainability: feature importance, SHAP values for individual decisions, reason codes for regulated declines.

## Diagram

```text
  classical ML engineering:
  tabular problem --> [features + gradient boosting/logistic]
        --> often beats LLM on cost, latency, calibration
  hybrid: ML scores (fraud/credit/churn) + LLM explains/acts
  keep: train/serve consistency, drift monitoring, champion/
  challenger -- the LLM stack still needs these disciplines
```

## Worked example (hypothetical)
Hypothetical: card-fraud model scoring 2M transactions/day, fraud rate 0.08%. A model with ROC-AUC 0.97 sounds excellent, yet at a threshold catching 80% of fraud it flags 0.6% of transactions — 12,000 alerts/day, precision near 11%, overwhelming analysts. Cost analysis: fraud loss avoided per catch averages $180 hypothetically, analyst review costs $6, false decline costs $25 in lost margin and churn risk. Optimising expected cost instead of F1 selects a threshold with 68% recall, 0.15% alert rate and auto-decline only above a high-precision band, with mid-band step-up authentication. Calibration check shows scores of 0.9 correspond to 62% actual fraud, so isotonic calibration is applied before scores feed expected-loss reporting. Label delay of 30 days means performance monitoring uses early signals (decline outcomes, customer reports) plus mature-label evaluation monthly.

## Comparisons & trade-offs
| Model | Strength | Weakness | Wins when |
|---|---|---|---|
| Logistic regression | Calibrated, explainable, robust | Linear boundaries | Regulated scoring, small data, baseline |
| Random forest | Non-linear, low tuning | Larger, slower, calibration | Mixed tabular data |
| XGBoost/LightGBM | Best tabular accuracy usually | Tuning, explainability effort | Fraud, credit, churn, ranking |
| Neural net on tabular | Embeddings for high-cardinality | Data hungry, finicky | Huge data, entity embeddings |
| LLM | Language understanding | Cost, calibration, latency | Text-heavy, unstructured inputs |

## Failure modes & traps
Leakage: features encoding the outcome, random splits on time-series, target encoding computed on full data. Optimising accuracy on imbalanced data — predicting "never fraud" scores 99.92%. Threshold at 0.5 by default instead of by cost. Uncalibrated scores used as probabilities in financial maths. No label-delay plan, so monitoring declares victory before outcomes arrive. Serving preprocessing that differs from training. Drift ignored until losses spike; retraining on data polluted by the model's own decisions (feedback loops, e.g. only approved loans have outcomes — reject inference problem).

## Interview follow-ups
**Q: Why time-based splits?** A: Production predicts the future from the past; random splits leak future information and inflate estimates, especially with drift and repeated entities.
**Q: How do you choose a threshold?** A: Minimise expected cost using FP/FN/review costs and operational capacity, then sanity-check precision/recall and customer impact at that point.
**Q: ROC-AUC vs PR-AUC for fraud?** A: PR-AUC is more informative with rare positives because ROC can look strong while precision is unusable.
**Q: What is calibration and why care?** A: Predicted probabilities matching observed frequencies; required when scores drive pricing, limits or expected-loss calculations.
**Q: How do you monitor a model with delayed labels?** A: Feature/score drift (PSI), early proxy outcomes, mature-label evaluation on a lagged cadence, champion-challenger before replacement.

## Cheat sheet
- Time-based splits; audit every feature for leakage at prediction time.
- Threshold by expected cost: FP, FN and review costs in money.
- PR-AUC for rare positives; calibration curve and Brier score for probabilities.
- Ship preprocessing + model as one versioned pipeline; log features/scores.
- Monitor PSI drift, score shift, mature outcomes; champion-challenger promotion.
