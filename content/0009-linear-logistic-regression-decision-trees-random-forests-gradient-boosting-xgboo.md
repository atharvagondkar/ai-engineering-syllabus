---
title: Linear/logistic regression, decision trees, random forests, gradient boosting (XGBoost/LightGBM) at engineering depth
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 9
---
# Linear/logistic regression, decision trees, random forests, gradient boosting (XGBoost/LightGBM) at engineering depth

> B1. AI/ML foundations [P0/L2]

## Definition
Logistic regression models log-odds as a linear function of features. Decision trees recursively split feature space to minimise impurity. Random forests average many decorrelated trees trained on bootstrap samples. Gradient boosting (XGBoost, LightGBM, CatBoost) builds trees sequentially, each fitting residuals/gradients of the loss, with shrinkage and regularisation. Together they remain the default toolkit for tabular product ML.

## Intuition
Logistic regression draws one straight boundary and gives calibrated, explainable weights. A tree asks a flowchart of questions, capturing interactions and thresholds naturally. Forests vote among many flowcharts to stabilise variance. Boosting is a committee that keeps fixing its predecessor's mistakes — powerful, and correspondingly prone to overfitting if unchecked. On tabular data with engineered features, boosting usually beats deep learning; on raw text/images, neural nets win because features must be learned.

## How it works / Formal theory
```
Logistic: p = σ(w·x + b),  σ(z)=1/(1+e^-z);  loss = −[y log p + (1−y) log(1−p)] + λ||w||²
Tree split gain (Gini): Δ = I(parent) − (n_L/n)I(L) − (n_R/n)I(R),  I = 1 − Σ p_k²
Boosting: F_m(x) = F_{m−1}(x) + ν·h_m(x),  h_m fits −∂L/∂F (pseudo-residuals), ν = learning rate
XGBoost objective adds Ω(h)=γT + ½λΣw_j²  (leaf count + leaf-weight penalty)
```
Engineering knobs: max_depth (3–8 typical), learning_rate (0.01–0.1) × n_estimators with early stopping, subsample/colsample for decorrelation, min_child_weight/min_data_in_leaf, L1/L2 penalties, histogram binning (LightGBM) for speed on millions of rows, native categorical handling (LightGBM/CatBoost) vs one-hot/target encoding. Monotonic constraints encode domain knowledge (higher utilisation → higher risk) and improve trust/robustness. Calibration after boosting via Platt/isotonic. Interpretability: coefficients/odds ratios for logistic; SHAP values and partial-dependence for trees; reason codes from top SHAP contributors for adverse-action style explanations.

## Diagram

```text
+----------------------------+
| Tabular features           |
+----------------------------+
               |
               v
+- [Linear/logistic: w.x]
+- [Tree: recursive splits]
+- [Forest: bagged trees]
`- [Boosting: sequential trees]
```

## Worked example
Hypothetical: credit-default model, 400k rows, 60 features. Logistic regression (standardised, one-hot): AUC 0.761, well calibrated (ECE 0.008), trains in seconds, coefficients auditable. Random forest (500 trees, depth 12): AUC 0.779, slower scoring, probabilities compressed toward middle. LightGBM (lr 0.05, depth 6, 900 trees early-stopped, min_leaf 100, monotonic constraints on utilisation/income): AUC 0.798, PR-AUC 0.41 vs logistic 0.34. After isotonic calibration ECE 0.006. Scoring latency 1.8 ms/row CPU — acceptable. Decision: LightGBM champion, logistic challenger/fallback for explainability reviews. Gain translated: at constant 80% approval, bad rate falls 3.1%→2.7%, worth roughly 0.4% × approved volume × average loss — the number that justifies added complexity.

Production engineering separates these models further. Logistic regression coefficients can be hard-coded into a scorecard, versioned, and explained line by line; boosted ensembles need model artefacts (ONNX/Treelite compilation for low-latency serving), feature-order contracts, and regression tests on golden input rows to catch silent feature misalignment — a classic incident where training and serving feature order diverge. Hyperparameter search should be budgeted: random search over 30–60 configurations with time-based CV usually finds most of the gain; exhaustive grids waste compute. Class-imbalance handling via scale_pos_weight or sampling changes the effective prior, so probabilities must be recalibrated on a naturally distributed holdout before use in expected-loss maths. Feature-importance stability across CV folds is a useful robustness check: if top features shuffle wildly between folds, suspect leakage, collinearity, or insufficient data before trusting explanations built on them.

## Comparisons & trade-offs
| Model | Strengths | Weaknesses | Use when |
|---|---|---|---|
| Logistic regression | Calibrated, explainable, fast, stable | Linear boundary, needs feature engineering | Scorecards, regulated decisions, baselines |
| Decision tree | Interpretable rules, interactions | High variance alone | Rule extraction, small models |
| Random forest | Robust, little tuning, parallel | Large, slower, mediocre probabilities | Quick strong baseline, noisy data |
| Gradient boosting | Best tabular accuracy, handles missing/nonlinear | Tuning, overfit risk, calibration needed | Default for tabular production |
| Neural net (tabular) | Embeddings for high-cardinality | Data/tuning hungry, rarely beats GBDT | Huge data, mixed text+tabular |

## Failure modes & traps
Unscaled features with L2-penalised logistic regression; one-hot explosion for high-cardinality IDs fed to trees; target encoding without out-of-fold discipline; boosting with lr 0.3 and 5,000 trees memorising noise; ignoring class imbalance handling (scale_pos_weight changes calibration — recalibrate after); extrapolating trees beyond training range (trees predict constant outside observed splits — dangerous for trending amounts); serving a model whose categorical levels unseen in training map inconsistently. Also latency: a 5,000-tree forest may miss an 80 ms budget that a 600-tree boosted model meets.

## Interview follow-ups
**Q1. Why does boosting beat forests usually?** Sequential bias reduction with shrinkage vs variance reduction by averaging; boosting fits residuals, forests cannot fix systematic bias.
**Q2. XGBoost vs LightGBM?** LightGBM leaf-wise growth + histogram binning: faster, sometimes deeper trees needing min_leaf control; XGBoost level-wise, mature regularisation. Empirically close; benchmark on your data.
**Q3. Explain a boosted decision to a regulator/customer?** SHAP-based reason codes, monotonic constraints, partial dependence; keep logistic challenger for comparison.
**Q4. Handle missing values?** Trees learn default split direction (XGBoost/LightGBM); logistic needs imputation + missingness indicators — missingness itself is often predictive.
**Q5. When logistic over boosting?** Small data, strict explainability/calibration needs, linear true boundary, extreme latency/simplicity, or as stable fallback.

## Cheat sheet
- Logistic: p=σ(w·x+b), calibrated, auditable. Trees: impurity-gain splits, interactions free.
- Boosting: F += ν·h(residuals); tune lr×trees with early stopping, depth 3–8, min_leaf.
- Monotonic constraints + SHAP reason codes for trust; recalibrate boosted scores.
- Trees cannot extrapolate; watch trending features and unseen categories.
- Tabular default order: logistic baseline → LightGBM/XGBoost champion → calibrate → translate to cell economics.
