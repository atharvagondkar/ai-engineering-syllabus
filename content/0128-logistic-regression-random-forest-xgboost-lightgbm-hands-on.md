---
title: Logistic regression, random forest, XGBoost/LightGBM hands-on
group: TRACK C — AI Engineering (builder track)
order: 128
---
# Logistic regression, random forest, XGBoost/LightGBM hands-on

> C3. Classical ML engineering [P1/L2–L3]

## Definition
These four algorithms cover most tabular machine learning. Logistic regression fits a linear combination of features passed through a sigmoid to produce probabilities. Random forest averages many decision trees trained on bootstrap samples with random feature subsets. XGBoost and LightGBM build trees sequentially, each new tree correcting the residual errors of the ensemble, with regularisation controlling complexity. Hands-on competence means knowing each one's assumptions, key hyperparameters, and failure behaviour.

## Intuition
Logistic regression draws one straight boundary and tells you exactly how each feature moves the odds — interpretable, fast, and surprisingly strong with good features. Random forest reduces variance by averaging many deep, decorrelated trees; it rarely overfits catastrophically but cannot extrapolate. Gradient boosting reduces bias by sequentially fixing mistakes, usually winning tabular benchmarks, but it will also fit noise if depth, learning rate, and iteration count are not controlled together.

## How it works / Formal theory
Logistic regression models log-odds linearly:
```
P(y=1|x) = 1 / (1 + exp(-(w·x + b)))   ;   odds ratio per unit of x_j = exp(w_j)
```
It needs scaled features, handles collinearity with L1/L2 penalties, and produces reasonably calibrated probabilities. Random forest: each tree sees a bootstrap sample and, at each split, a random subset of features (often sqrt(p) for classification); predictions average, and out-of-bag samples give a free validation estimate. Gradient boosting minimises a differentiable loss by adding trees with shrinkage:
```
F_m(x) = F_{m-1}(x) + η · tree_m(x)   ;   η (learning rate) typically 0.01–0.1
```
Key controls: `max_depth` (3–8 typical), `n_estimators` with early stopping, `subsample` and `colsample_bytree` (0.6–0.9), `min_child_weight`, and L1/L2 penalties. LightGBM grows leaf-wise and histograms features for speed on large data; XGBoost offers exact and histogram methods with strong regularisation options. Both handle missing values natively by learning default split directions.

## Diagram

```text
+-----------------------+
| Tabular models        |
+-----------------------+
            |
            v
+- [Logistic regression]
+- [Random forest]
+- [XGBoost / LightGBM]
`- [Compare on validation]
```

## Worked example
Hypothetical: credit default prediction on 120,000 loans, 40 features, 6% default rate. Logistic regression with engineered features reaches ROC-AUC 0.78 and well-calibrated probabilities. Random forest reaches 0.80 but produces poorly calibrated scores compressed toward the middle. LightGBM with depth 6, learning rate 0.05, early stopping at 640 trees, reaches 0.835; after isotonic calibration its Brier score also beats the others. Serving latency is under 5 ms per row for all three, so the decision rests on accuracy and calibration, and LightGBM ships with SHAP explanations for adverse-action reasons.

## Comparisons & trade-offs
| Model | Strength | Weakness | Choose when |
|---|---|---|---|
| Logistic regression | Interpretable coefficients, calibrated, fast | Linear boundary, needs feature engineering | Regulated decisions, baseline, small data |
| Random forest | Robust, little tuning, handles interactions | Large models, weak extrapolation, calibration | Quick strong baseline, noisy data |
| XGBoost | Top tabular accuracy, regularisation control | Tuning-sensitive, slower on huge data | Competitions, medium tabular data |
| LightGBM | Very fast, leaf-wise growth, large data | Can overfit small data if unconstrained | Large datasets, fast iteration |
| Single decision tree | Fully explainable rules | High variance, weak accuracy | Teaching, simple policy rules |

## Failure modes & traps
- **Unscaled features in logistic regression** with penalties: large-magnitude features escape regularisation.
- **Boosting without early stopping:** thousands of trees memorise noise; validation loss rising is the signal to stop.
- **Treating forest/boosting scores as probabilities** without calibration checks when thresholds carry financial meaning.
- **Categorical encoding errors:** label-encoding nominal categories imposes false order; use one-hot or native categorical support.
- **Leakage dominating model choice:** all four models will happily exploit a leaking feature; fix data before comparing algorithms.
- **Extrapolation blindness:** tree ensembles predict flat beyond training ranges; a linear model may be safer for trending quantities.

## Interview follow-ups
**Q1: Why does random forest resist overfitting?** Averaging decorrelated trees cancels variance; depth mainly reduces bias, though very deep forests still memorise label noise.
**Q2: Learning rate vs number of trees in boosting?** Lower η with more trees usually generalises better but costs training time; tune together with early stopping.
**Q3: When does logistic regression beat boosting?** Small data, truly linear signal, heavy distribution shift, or when calibrated interpretable coefficients are required.
**Q4: How do you explain a LightGBM decision?** SHAP values per feature, partial-dependence plots globally, and reason codes from the largest contributions.
**Q5: Class imbalance handling per model?** `class_weight`/`scale_pos_weight`, threshold tuning on validation, and PR-based metrics rather than accuracy.

## Deep dive — derivations, edge cases and decision rules

### Mechanism: three different variance and bias strategies
Logistic regression minimises log-loss for $p = \sigma(w \cdot x + b)$; its gradient, $(p-y)x$, pushes weights until predicted probabilities match observed frequencies along each feature direction, which is why its probabilities tend to be calibrated when the linear form is adequate. Random forests attack variance: averaging $B$ trees each with variance $\sigma^2$ and pairwise correlation $\rho$ gives ensemble variance

$$\text{Var} = \rho\sigma^2 + \frac{(1-\rho)\sigma^2}{B}$$

so adding trees only removes the second term, and reducing $\rho$ through feature subsampling matters more than growing $B$ beyond a few hundred. Gradient boosting attacks bias sequentially, fitting each tree to the negative gradient of the loss; XGBoost uses a second-order approximation with gradient $g_i$ and Hessian $h_i$, scoring a split by gain $\frac{1}{2}\left[\frac{G_L^2}{H_L+\lambda} + \frac{G_R^2}{H_R+\lambda} - \frac{G^2}{H+\lambda}\right] - \gamma$, where $\lambda$ penalises leaf weights and $\gamma$ charges for each additional leaf. Shrinkage $\eta$ scales each tree's contribution, trading more trees for smaller, less overfit steps.

### Second worked example (hypothetical)
Hypothetical: a forest of $B = 500$ trees has pairwise correlation $\rho = 0.3$. Ensemble variance is $0.3\sigma^2 + 0.7\sigma^2/500 = 0.3014\sigma^2$, so the standard deviation is about $0.55\sigma$ — barely better than the $\rho$ floor. Sensitivity: reducing correlation to $\rho = 0.1$ through stronger feature subsampling gives $0.1\sigma^2 + 0.9\sigma^2/500 = 0.1018\sigma^2$, a standard deviation near $0.32\sigma$, while doubling trees to 1,000 at $\rho = 0.3$ only moves variance to $0.3007\sigma^2$. Separately, a logistic coefficient $w_j = 0.7$ means each unit increase multiplies odds by $e^{0.7} \approx 2.01$; from a baseline default probability of 0.06, odds $0.0638$ become $0.1285$, a probability of $0.1285/1.1285 \approx 0.114$. Doubling odds roughly doubles probability only while probabilities stay small.

### Edge cases and failure modes
Trees cannot extrapolate: a boosted model trained on amounts up to a cap predicts flat beyond it, which fails under inflation or growth. Leaf-wise LightGBM growth overfits small datasets quickly when leaves are unconstrained. Logistic regression with collinear features produces unstable individual coefficients even when predictions are fine, undermining reason codes. Class weighting in any of the four shifts scores away from true probabilities, so thresholds set on weighted outputs misfire. Native categorical support differs across libraries; silently label-encoding nominal categories imposes an ordering trees will exploit spuriously. Probability calibration degrades under distribution shift faster than ranking quality, so AUC can hold while decisions break.

### Decision rules
Benchmark all four through identical pipelines and splits, reporting ranking, calibration, latency, and training time together. For forests, tune feature subsampling before tree count; stop adding trees when out-of-bag score plateaus. For boosting, pair $\eta$ in 0.01–0.1 with early stopping and depth 3–8, and treat a best iteration at the search boundary as a failed search. Recalibrate whenever class weights, resampling, or threshold-based costs are used. Prefer logistic regression when data is small, shift is expected, or coefficients must be defended; prefer boosting when tabular signal is nonlinear and validation data is plentiful enough to tune honestly.

Hands-on competence also means knowing each model's data appetites. Logistic regression needs imputed, scaled numeric inputs and one-hot or otherwise encoded categoricals, and it degrades gracefully with modest data because its parameter count is small. Random forests tolerate unscaled features and monotone transformations without change, since splits depend only on order, but they need enough trees and depth to express interactions and they produce coarse probability estimates from vote fractions. Boosters exploit ordered splits and native missing-value routing, yet they are the most sensitive to label noise because later trees concentrate on the hardest, often mislabelled, examples. Checking learning curves — score against training-set size — tells you whether more data, more capacity, or better features is the binding constraint for the model you chose, and prevents tuning a model whose real problem is starvation. Error analysis by segment completes the picture: aggregate AUC can hide a model that wins overall while losing badly on new customers, rare categories, or the highest-value transactions, which is often where the business cost actually sits.

### Sources
- [XGBoost documentation](https://xgboost.readthedocs.io/en/stable/)
- [LightGBM documentation](https://lightgbm.readthedocs.io/en/stable/)

## Cheat sheet
- Logistic: linear log-odds, scale features, coefficients are odds ratios.
- Forest: bootstrap + feature randomness, averaging kills variance.
- Boosting: sequential error correction, η 0.01–0.1, depth 3–8, early stop.
- LightGBM for speed/scale, XGBoost for control; both need calibration checks.
- Native missing-value handling in boosters; impute for logistic regression.
- Compare on identical pipelines and splits, or the comparison is meaningless.

## Practical checklist
Benchmark all candidate models through identical preprocessing and splits, reporting the decision metric, calibration, training time, and prediction latency side by side. Inspect errors by segment — new versus returning customers, small versus large transactions — because aggregate scores hide pockets where a model fails badly. For boosting, plot validation performance against iteration count to confirm early stopping fired at a sensible point rather than at the search boundary. Keep the logistic regression model even when boosting wins; it remains the fallback, the sanity check, and often the explanation aid when stakeholders question individual decisions.
