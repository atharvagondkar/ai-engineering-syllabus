---
title: Scikit-learn workflow
group: TRACK C — AI Engineering (builder track)
order: 125
---
# Scikit-learn workflow

> C3. Classical ML engineering [P1/L2–L3]

## Definition
The scikit-learn workflow is a disciplined way to build classical machine-learning models in Python using a consistent estimator API: `fit`, `predict`, and `predict_proba`, with transformers for preprocessing, pipelines that chain steps, and cross-validation utilities for honest evaluation. Its value is less any single algorithm than the guarantee that preprocessing learned on training data is applied identically to validation and production data.

## Intuition
Most classical ML bugs are not algorithmic; they are bookkeeping bugs. A scaler fitted on the whole dataset leaks test information. A categorical encoder sees categories in production that training never had. A notebook transforms columns in an order nobody can reproduce. Scikit-learn's pipeline abstraction turns the entire recipe — impute, encode, scale, model — into one object that is fitted, evaluated, saved, and served as a unit, eliminating whole classes of inconsistency.

## How it works / Formal theory
Estimators follow a uniform interface, so models are interchangeable inside pipelines and search procedures. `ColumnTransformer` applies different preprocessing to numeric and categorical columns. `Pipeline` ensures that during cross-validation, each fold fits preprocessing only on its training part — the mechanical prevention of leakage. Key building blocks: `SimpleImputer`, `StandardScaler`, `OneHotEncoder(handle_unknown="ignore")`, `OrdinalEncoder`, `FunctionTransformer` for custom logic, and `SelectKBest` for feature selection.

Evaluation uses `cross_val_score` or `cross_validate` with an appropriate splitter and scoring function; hyperparameters are searched with `GridSearchCV` or `RandomizedSearchCV`, ideally nested when reporting unbiased performance. Class imbalance is handled through `class_weight` or resampling inside the pipeline via imbalanced-learn, never before splitting. A fitted pipeline is persisted with `joblib`, versioned alongside the scikit-learn version, because pickle compatibility across versions is not guaranteed. Feature names in and out (`get_feature_names_out`) keep transformations auditable.

## Diagram

```text
+----------------------------------+
| Dataset                          |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Pipeline: preprocess + estimator |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Cross-validation                 |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Fit on train                     |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Evaluate, persist model          |
+----------------------------------+
```

## Worked example
Hypothetical: predicting loan default from 80,000 applications with 12 numeric and 6 categorical features. A pipeline imputes numeric medians, scales numerics, one-hot encodes categoricals with unknown-category handling, and fits logistic regression. Five-fold stratified cross-validation gives ROC-AUC 0.812 ± 0.006 and PR-AUC 0.41. A naive notebook that scaled and encoded before splitting reports AUC 0.83 — inflated by leakage and by target encoding computed on all data. The pipeline version is slightly lower and honest, and the same object is deployed behind an API, so production preprocessing cannot drift from training.

## Comparisons & trade-offs
| Component | Strength | Weakness | Notes |
|---|---|---|---|
| Pipeline | Leakage-safe, deployable as one object | Debugging intermediate steps takes care | Default structure for every model |
| ColumnTransformer | Per-type preprocessing | Verbose configuration | Numeric vs categorical handling |
| GridSearchCV | Exhaustive, simple | Exponential cost | Small search spaces |
| RandomizedSearchCV | Efficient in high dimensions | May miss exact optima | Preferred default for tuning |
| OneHotEncoder | No false ordering | High cardinality explodes columns | Cap categories, use hashing/target encoding carefully |
| joblib persistence | Fast, standard | Version-sensitive, pickle security risks | Pin versions; never load untrusted files |

## Failure modes & traps
- **Fitting preprocessing before splitting:** imputation, scaling, encoding, or feature selection on full data leaks test information into training.
- **Unknown categories at serving:** encoder errors or silent misalignment; set `handle_unknown="ignore"` and monitor category drift.
- **Dataframe column order changes:** models trained on arrays misread reordered columns; keep feature names attached end to end.
- **Optimising accuracy on imbalanced data:** a useless model scores 99% by predicting the majority class. Choose PR-AUC, recall at fixed precision, or cost-based metrics.
- **Pickle version drift:** a model saved under one scikit-learn version may fail or behave differently under another; record versions and test loading in deployment.
- **Random splits on time-ordered data:** future rows leak into training; use time-based splitters when prediction is forward-looking.

## Interview follow-ups
**Q1: Why put preprocessing inside the pipeline?** So cross-validation refits it per fold and production applies the identical transformation; anything fitted outside is a leakage and skew risk.
**Q2: How do you handle high-cardinality categoricals?** Frequency or target encoding computed out-of-fold, hashing, or embeddings; one-hot with thousands of levels usually hurts.
**Q3: Grid or random search?** Random search explores more dimensions for the same budget; grid only for two or three key parameters.
**Q4: Your model must output probabilities for thresholding. Check what?** Calibration — reliability curves, Brier score — and recalibrate with `CalibratedClassifierCV` if probabilities are systematically off.
**Q5: How do you make a custom transformer pipeline-safe?** Implement `fit`/`transform` via `BaseEstimator` and `TransformerMixin`, learn state only in `fit`, and make it cloneable for cross-validation.

## Cheat sheet
- One pipeline object: impute → encode/scale → model; fit, evaluate, save, serve it whole.
- Preprocessing inside cross-validation folds, always.
- `handle_unknown="ignore"` for categorical encoders; keep feature names.
- Stratified splits for classification, time splits for temporal data.
- Randomised search over grid search in high dimensions.
- Pin library versions with the artefact; treat pickles as code.
- The honest pipeline score beats the leaky notebook score every time.

## Practical checklist
Start every project with a dummy baseline and a simple logistic or tree model inside a pipeline before trying anything elaborate; the baseline defines the floor that complexity must beat. Inspect the transformed feature matrix once, with names, to catch encoding mistakes early. Record the exact package versions, random seeds, and data snapshot beside every saved pipeline, and test that the artefact loads and predicts in a clean environment resembling production. When a pipeline grows custom steps, unit-test each transformer on tiny handcrafted frames, including empty categories, all-null columns, and single-row inputs, because serving traffic will eventually supply all three.
