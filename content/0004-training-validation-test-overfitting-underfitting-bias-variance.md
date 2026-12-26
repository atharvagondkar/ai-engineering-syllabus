---
title: Training/validation/test, overfitting/underfitting, bias–variance
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 4
---
# Training/validation/test, overfitting/underfitting, bias–variance

> B1. AI/ML foundations [P0/L2]

## Definition
Training data fits parameters; validation data selects hyperparameters, thresholds, and early stopping; test data gives one final unbiased estimate. Overfitting is fitting noise/idiosyncrasies so training error ≪ generalisation error; underfitting is insufficient capacity or training so both errors stay high. Bias is systematic error from wrong assumptions; variance is sensitivity to the particular training sample.

## Intuition
Training error is a rehearsal score; test error is exam day. A student who memorised past papers (overfit) fails new questions; one who only learned "always answer B" (underfit) fails everything. Validation is the mock exam you may retake while tuning study strategy — but retake it 500 times and you have memorised the mock too, which is why the test set stays sealed.

## How it works / Formal theory
For squared error, expected generalisation error decomposes exactly:

```
E[(y − f̂(x))²] = Bias[f̂(x)]² + Var[f̂(x)] + σ² (irreducible noise)
```

Increasing capacity/complexity typically lowers bias and raises variance; regularisation (L1/L2, dropout, early stopping, tree depth, learning rate) trades them. Cross-validation (k-fold, stratified, grouped, time-based) reuses data for selection; nested CV separates selection from estimation. Learning curves diagnose: large train–validation gap → variance problem (more data, regularise, simplify); both errors high and close → bias problem (richer features/model, train longer). Split strategy must mirror deployment: time-based for forecasting/fraud, group-based when entities repeat (same customer in train and test leaks identity), stratified for rare classes. Test-set reuse inflates estimates: selecting the best of m models on the same test set biases reported performance upward roughly like max of m noisy estimates.

## Diagram

```text
+------------------------------+
| All data                     |
+------------------------------+
                |
                v
+------------------------------+
| Train: fit model             |
+------------------------------+
                |
                v
+------------------------------+
| Validation: tune + threshold |
+------------------------------+
                |
                v
+------------------------------+
| Test: touch once             |
+------------------------------+
                |
                v
+------------------------------+
| Report + uncertainty         |
+------------------------------+
```

## Worked example
Hypothetical: churn model, 60,000 customers, 8% churn. A depth-12 tree: train AUC 0.99, validation 0.71 — variance. Depth-4 with min-leaf 200: train 0.83, validation 0.80. Logistic regression: train 0.78, validation 0.775 — slight bias, low variance. Adding recency/frequency features lifts logistic validation to 0.795. Final pick: depth-4 boosting, threshold tuned on validation, then one test read: AUC 0.798. If instead the team had tried 200 configurations against the test set and reported the best, 0.82, that number would be selection bias, not skill — production would regress to ~0.80 and trust would be spent.

Sample-size arithmetic keeps splits honest. Estimating an accuracy near 80% to ±1 percentage point at 95% confidence needs roughly n ≈ 1.96²·0.8·0.2/0.01² ≈ 6,150 test examples; with only 800 test rows the interval is about ±2.8 points, so a claimed 0.6-point improvement is noise. Rare-event problems are harsher: at 0.5% prevalence, 20,000 test rows contain ~100 positives, and recall estimates swing wildly. This is why repeated stratified CV, bootstrap confidence intervals, and reporting intervals rather than point scores are professional habits. Regularisation paths also deserve explicit search: for ridge, λ spans orders of magnitude (10⁻³ to 10³ on standardised features); for boosting, learning rate × number of trees × depth interact, so early stopping on validation with a patience window is standard. Data augmentation and label smoothing reduce variance in DL; mixup/cutmix effectively enlarge the training distribution. Finally, distribution shift breaks the classical picture: a model can be neither overfit nor underfit on yesterday's data and still fail tomorrow, which is why time-based validation and post-launch monitoring complement, rather than replace, split discipline.

In interviews, always state split strategy, sizes, and uncertainty alongside any metric; a score without its split design and confidence interval is an anecdote, not evidence, and experienced reviewers will probe exactly there first.

## Comparisons & trade-offs
| Lever | Bias | Variance | Notes |
|---|---|---|---|
| More training data | — | ↓ | Best variance cure; check label quality first |
| Larger model / deeper trees | ↓ | ↑ | Watch train–val gap |
| L2 regularisation / dropout | ↑ slightly | ↓ | Tune λ on validation |
| Bagging (random forest) | ≈ | ↓ | Averages decorrelated trees |
| Boosting | ↓ | ↑ if unchecked | Early stopping essential |
| Simpler features | ↑ | ↓ | Also cuts leakage/serving cost |
| Ensembling diverse models | ↓ | ↓ | Costs latency/complexity |

## Failure modes & traps
Random splits on time-ordered or grouped data; preprocessing (imputation, scaling, target encoding) fitted on full data before splitting — leakage through statistics; tuning thresholds on test; reporting validation numbers after hundreds of selection rounds as if unbiased; diagnosing overfitting from train accuracy alone in imbalanced problems; and "double descent" confusion: very large models can generalise again past the interpolation threshold, but that does not license ignoring validation in tabular/product settings.

## Interview follow-ups
**Q1. Train 0.99, val 0.71 — actions?** Regularise, reduce depth/capacity, more data, feature selection, early stopping; check leakage inflating train.
**Q2. When is k-fold wrong?** Time series (use rolling origin), grouped entities (GroupKFold), tiny data with rare events (stratify/repeat).
**Q3. Why separate validation and test?** Selection on validation biases it; test estimates the selected pipeline once. Nested CV if data is scarce.
**Q4. Bias–variance for k-NN?** Small k: low bias, high variance. Large k: high bias, low variance. k chosen on validation.
**Q5. Does more data fix bias?** No — bias is assumption error; more data mainly cuts variance. Fix bias with capacity/features.

## Cheat sheet
- Error = bias² + variance + noise. Diagnose with learning curves and train–val gap.
- Split like deployment: time/group/stratified; fit preprocessing inside folds.
- Validation selects; test reports once. Selection on test = optimistic bias.
- Variance cures: data, regularisation, bagging, simpler model. Bias cures: capacity, features, training.
- Thresholds are hyperparameters — tune on validation, never test.
