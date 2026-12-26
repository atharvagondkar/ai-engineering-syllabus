---
title: Features, feature engineering, leakage
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 5
---
# Features, feature engineering, leakage

> B1. AI/ML foundations [P0/L2]

## Definition
A feature is a measurable input available at prediction time. Feature engineering transforms raw data into signals a model can use: aggregates, ratios, encodings, embeddings, time-window statistics. Leakage is any feature (or preprocessing) that encodes information unavailable at prediction time — typically from the future or from the label itself — inflating offline metrics and collapsing in production.

## Intuition
Features are the questions you allow the model to ask. Good features compress domain knowledge: "failed logins in last 10 minutes" beats raw timestamps. Leakage is letting the model peek at the answer sheet: "days until account closure" predicts churn perfectly and exists only after closure. The discipline is point-in-time correctness: every feature must be reconstructable as of the prediction timestamp.

## How it works / Formal theory
Feature types: numeric (scale for linear/NN, not trees), categorical (one-hot for low cardinality; target/mean encoding with out-of-fold computation for high cardinality; embeddings for DL), temporal (cyclical sin/cos encoding, recency, rolling windows), text (TF-IDF, embeddings), geospatial, graph (degree, neighbour aggregates). Target encoding:

```
enc(c) = (Σ_{i∈c} y_i + m·ȳ) / (n_c + m)   # smoothed; compute out-of-fold
```

Leakage taxonomy: target leakage (feature derived from label), temporal leakage (future aggregates), train–serve skew (feature computed differently offline vs online), preprocessing leakage (scaler/imputer fitted on all data), and duplicate/identity leakage (same entity both sides of split). Defences: point-in-time joins in a feature store, pipeline objects fitted inside CV folds, feature availability timestamps, and suspicious-feature audits — any single feature with AUC > 0.95 in a hard problem is guilty until proven innocent. Feature importance (permutation, SHAP) plus ablation quantifies contribution; stability checks (PSI per feature) catch upstream breakage.

## Diagram

```text
+---------------------------------+
| Raw events                      |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Point-in-time features          |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Leakage check (available at t?) |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Feature set vN                  |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Train + serve same defs         |
+---------------------------------+
```

## Worked example
Hypothetical: loan-default model. Feature "number of collections calls" gives offline AUC 0.97 — but collections calls happen after default: target leakage. Removing it: AUC 0.78, honest. Legitimate engineering then adds: utilisation = balance/limit, payment-to-income ratio, 90-day spend velocity vs 365-day baseline, days since last missed payment (as of application), bureau score band target-encoded out-of-fold. Validation AUC rises to 0.81. A second trap: "average balance over the loan term" uses future months; replaced by trailing-90-day average as of application date via point-in-time join. Offline honesty costs 0.16 AUC and saves a production incident.

Operationally, features need owners, freshness SLAs, and backfill semantics. A rolling 30-day aggregate must define window boundaries, timezone, handling of late-arriving events, and what value is served when the upstream table is delayed — null, last known, or population default — and training must see the same defaults at the same rate, or skew appears exactly during incidents. Feature selection is also an operational decision: each feature is a dependency that can break, drift, or incur privacy review. Prune by permutation importance on validation, correlation clustering (keep one of a |ρ|>0.95 pair), and stability (PSI across months). Sensitive-attribute proxies deserve explicit review: postcode, device model, or name-derived features can reconstruct protected characteristics, creating fairness and legal exposure even when the protected attribute itself is excluded. Version features like code: changing a window from 30 to 31 days silently invalidates model comparisons and can shift scores enough to move approval rates; feature definitions belong in version control with changelogs, and model artefacts should record the feature-definition versions they were trained against.

A practical audit rhythm is monthly: re-check top-feature lineage, freshness, null rates, and PSI, and re-run single-feature AUCs; leakage and skew usually enter through upstream schema changes, not through model code, so monitoring belongs at the feature layer.

## Comparisons & trade-offs
| Technique | Strength | Risk |
|---|---|---|
| Raw features + boosting | Fast baseline, handles interactions | Misses ratios/windows domain knows |
| Hand aggregates/ratios | Interpretable, data-efficient | Window definitions drift; serving cost |
| Target encoding | High-cardinality categoricals | Leakage if not out-of-fold/smoothed |
| Embeddings (entity/text) | Captures similarity, DL-ready | Opaque, versioning, cold entities |
| Automated feature synthesis | Breadth | Leakage-prone, bloated serving |
| Feature store (point-in-time) | Train/serve parity, reuse | Platform investment, freshness SLAs |

## Failure modes & traps
Aggregates computed over the full dataset including post-outcome periods; joins on event date instead of availability date (bureau data arriving 30 days late used as if same-day); imputing with full-data means; feature named innocently but derived downstream of the decision ("manual review outcome" as input to the auto-decision model); online feature defaulting to 0 when the pipeline lags while training never saw 0 — skew that looks like drift. Also feature creep: 800 features, 30 matter, serving cost and breakage surface grow.

## Interview follow-ups
**Q1. Detect leakage?** Single-feature AUC audit, feature timestamp/lineage review, time-based split performance drop, train vs production score distribution shift at launch.
**Q2. Target encoding safely?** Out-of-fold encoding for training rows, smoothed toward global mean, full-data encoding only for test/serving; or use ordered boosting (CatBoost).
**Q3. Ratio vs raw pair for trees?** Trees split axis-aligned; ratios/diagonals are hard to approximate, so engineered ratios often help trees too.
**Q4. Point-in-time correctness?** As-of joins: feature value = latest value with availability_time ≤ prediction_time, in training and serving identically.
**Q5. Feature importance caveats?** Correlated features split credit; permutation on validation is more honest than impurity importance; importance ≠ causality.

## Cheat sheet
- Feature must exist at prediction time, identically computed offline and online.
- Leakage types: target, temporal, preprocessing, identity, train–serve skew.
- Suspicious single-feature AUC > 0.95 → audit lineage before celebrating.
- Target encoding: smoothed + out-of-fold. Cyclical time: sin/cos.
- Point-in-time joins and pipeline-in-fold fitting are the structural defences.
