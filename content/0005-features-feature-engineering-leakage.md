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

## Deep dive — derivations, edge cases and decision rules

Feature engineering is applied statistics with a timestamp. Target encoding illustrates the shrinkage logic: for category $c$ with $n_c$ rows and mean $\bar y_c$, the smoothed encoding $\text{enc}(c)=(n_c\bar y_c+m\bar y)/(n_c+m)$ is a posterior mean under a prior centred at the global mean $\bar y$ with pseudo-count $m$. When $n_c\ll m$, the encoding stays near $\bar y$ and refuses to trust a category seen twice; when $n_c\gg m$, it approaches the category's own rate. Choosing $m$ is choosing how many observations a category needs before it earns its own identity — values of 10–100 are common, tuned on validation. Leakage has a formal signature: a feature $x_j$ is legitimate only if it is measurable with respect to information available at prediction time $t$, that is, computable from events with availability time $\le t$. Any feature whose construction uses events in $(t, t+W]$ for outcome window $W$ correlates with the label through the future, and offline metrics reward it precisely because the future is informative. Population Stability Index quantifies feature drift between reference and current distributions over bins $i$:

$$\text{PSI}=\sum_i (a_i-e_i)\ln\frac{a_i}{e_i}$$

with conventional readings below 0.1 stable, 0.1–0.25 moderate shift, above 0.25 major shift — heuristics, not laws, but useful tripwires. Rolling-window features encode a bias–variance choice in time: a 7-day velocity reacts fast and is noisy (Poisson counts, relative error $1/\sqrt{N}$), a 90-day window is stable and stale; ratio features such as 7-day over 90-day baseline normalise for entity size but explode when the denominator is near zero, needing clipping or additive smoothing.

Hypothetical sensitivity analysis: a fraud feature "transactions in last 10 minutes" is computed offline from event timestamps but online from ingestion timestamps, and a payments pipeline adds a median 90-second delay. Hypothetically, during a card-testing attack generating 30 transactions in 10 minutes, the online feature at scoring time sees only about 25–26 of them, shifting the feature distribution for exactly the attack pattern it was built to catch; offline AUC 0.91 degrades to 0.84 in shadow scoring. Sensitivity checks that vary the window (5, 10, 30 minutes), inject simulated ingestion delay, and compare offline versus shadow feature distributions (PSI per feature, null-rate deltas) would catch this before launch. A second sensitivity: target-encoding a merchant category with $m=5$ versus $m=100$ changes encodings for categories with 20 rows from mostly-own-rate to mostly-global-mean; if validation AUC moves by more than ~0.005 between those settings, the model is leaning on thin categories and needs the stronger smoothing.

Edge cases: identifiers as features (device ID, account number) memorise entities and fail on new ones; hash them into embeddings or drop them. Features derived from the decision itself — manual review outcome, collections activity, account closure date — are target leakage wearing operational clothing. Availability time differs from event time for bureau data, chargebacks, and batch tables; joining on event time leaks the reporting lag. Missingness is often informative (no bureau record is a signal), so imputing silently and dropping the indicator destroys information; conversely, a feature that is 40% null in training and 2% null online signals pipeline change, not model improvement. Proxy features (postcode, device model, name-derived signals) can reconstruct protected attributes, creating fairness exposure even with the attribute removed.

Decision rules: (1) Every feature carries an availability-time definition and an owner; no timestamp, no feature. (2) Any single feature with offline AUC above ~0.95 on a hard problem is audited for leakage before it is celebrated. (3) Target encoding is out-of-fold and smoothed, or ordered (CatBoost-style); never fit on the full training set for training rows. (4) Compare offline and online feature distributions in shadow mode; PSI above 0.25 or null-rate shifts above a few points block launch. (5) Prune features whose permutation importance is near zero across folds — each retained feature is a dependency that can break at 3 a.m.

### Sources
- Prokhorenkova et al., "CatBoost: Unbiased Boosting with Categorical Features": https://arxiv.org/abs/1706.09516
- scikit-learn, "Preprocessing data": https://scikit-learn.org/stable/modules/preprocessing.html

## Cheat sheet
- Feature must exist at prediction time, identically computed offline and online.
- Leakage types: target, temporal, preprocessing, identity, train–serve skew.
- Suspicious single-feature AUC > 0.95 → audit lineage before celebrating.
- Target encoding: smoothed + out-of-fold. Cyclical time: sin/cos.
- Point-in-time joins and pipeline-in-fold fitting are the structural defences.
