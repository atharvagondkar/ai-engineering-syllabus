---
title: Feature engineering
group: TRACK C — AI Engineering (builder track)
order: 127
---
# Feature engineering

> C3. Classical ML engineering [P1/L2–L3]

## Definition
Feature engineering is the design and construction of input variables that make the underlying pattern learnable: aggregations over time windows, ratios, encodings of categories, text and date decompositions, interaction terms, and domain-derived quantities. For classical models especially, feature quality usually matters more than algorithm choice, because a linear model with the right feature can beat a complex model fed raw columns.

## Intuition
Models learn from the representation you give them. A tree cannot easily discover “spending divided by income” from the two raw numbers, and a linear model cannot invent “days since last purchase” from timestamps. Feature engineering injects domain knowledge into the representation so the model's job becomes fitting a simple boundary instead of rediscovering arithmetic. The best features encode a hypothesis about the mechanism generating the outcome.

## How it works / Formal theory
Families of features: numeric transforms (log for skewed amounts, clipping outliers, binning); categorical encodings (one-hot, frequency, out-of-fold target encoding); temporal features (hour, day of week, cyclical sin/cos encodings, recency, rolling counts and sums over 1h/24h/30d windows); aggregations per entity (mean, max, standard deviation, distinct counts); text features (length, keyword flags, TF-IDF, embeddings); and interactions or ratios between variables. Cyclical encoding preserves adjacency:
```
hour_sin = sin(2π·hour/24),  hour_cos = cos(2π·hour/24)
```
Target encoding replaces a category with its smoothed outcome rate:
```
encoded = (n_category · mean_category + m · global_mean) / (n_category + m)
```
with smoothing strength `m` often 10–100, computed out-of-fold to avoid leakage. Every feature needs a serving story: computable at prediction time from data available then, within latency budget, with defined behaviour for missing or unseen values. Feature importance, permutation importance, and ablation studies verify which features earn their complexity.

## Diagram

```text
+----------------------------------+
| Raw fields                       |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Encode, scale, aggregate         |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Leakage-safe transforms in folds |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Feature matrix                   |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Model                            |
+----------------------------------+
```

## Worked example
Hypothetical: a fraud model starts with raw transaction amount, merchant category, and hour, reaching PR-AUC 0.38. Adding velocity features — count and sum of transactions in the last hour and day, time since previous transaction, amount relative to the customer's 30-day median, and distance from the previous transaction location — lifts PR-AUC to 0.57. The single strongest feature is amount divided by customer median, because fraud is defined relative to normal behaviour, not absolute size. A leakage check removes “chargeback filed within 7 days”, which had briefly produced PR-AUC 0.94 and would have been useless at authorisation time.

## Comparisons & trade-offs
| Technique | Strength | Risk | Notes |
|---|---|---|---|
| Ratios / relative features | Capture abnormality vs baseline | Division by zero, instability | Clip and handle denominators |
| Rolling window aggregates | Behavioural context | Point-in-time complexity | Must exclude future events |
| Target encoding | Handles high cardinality | Leakage without out-of-fold computation | Smooth toward global mean |
| One-hot encoding | Clean, interpretable | Column explosion | Cap cardinality |
| Log transform | Tames skew for linear models | Undefined at zero/negative | Use log1p, check domain |
| Embeddings as features | Rich semantics from text/images | Versioning, opacity | Freeze model version |
| Raw features + GBM | Less manual work | Misses ratios/windows trees can't build | Still needs temporal features |

## Failure modes & traps
- **Leakage features** computed from post-outcome data; ask of every feature, “was this knowable at prediction time?”
- **Train/serve mismatch:** feature computed in SQL for training and Python for serving with different null handling.
- **Unbounded cardinality:** user IDs as categories memorise training data and fail on new users.
- **Outlier-sensitive aggregates:** a single erroneous amount destroys means; prefer medians and clipping.
- **Feature sprawl:** hundreds of correlated features slow serving and obscure debugging; ablate and prune.
- **Ignoring missingness meaning:** missing income may itself predict default; add indicators instead of only imputing.

## Interview follow-ups
**Q1: Which features for predicting late delivery?** Distance, carrier history, promised window, weather at dispatch, order size, historical lateness for the route — all knowable at dispatch time.
**Q2: How do you encode a category with 50,000 levels?** Frequency plus smoothed target encoding out-of-fold, or embeddings; one-hot is impractical and sparse.
**Q3: How do you detect a leaking feature?** Suspiciously high importance, availability audit against prediction timestamp, and performance collapse in time-based validation.
**Q4: Trees vs linear models in feature needs?** Linear models need explicit interactions and transforms; trees find thresholds but still cannot build ratios or window aggregates alone.
**Q5: How do you decide a feature is worth keeping?** Ablation on validation, stability across time folds, serving cost, and whether its meaning can be explained to stakeholders.

## Cheat sheet
- Features encode mechanism hypotheses; relative-to-baseline beats raw values.
- Windows, recency, velocity, and ratios are the workhorses for behavioural data.
- Target encoding: smoothed, out-of-fold, or it leaks.
- Cyclical variables get sin/cos encodings.
- Every feature needs a prediction-time availability and missing-value story.
- Ablate ruthlessly; prune features that do not earn their serving cost.

## Practical checklist
Maintain a feature catalogue recording each feature's definition, source fields, computation window, owner, and the prediction-time availability argument. Prototype features in the same code path that will serve them, or generate training and serving features from one shared definition to prevent silent divergence. Test edge cases explicitly: first-ever transaction with no history, entities with a single event, timezones crossing midnight, and currencies with different scales. Review the top features with domain experts before launch; a feature that experts find implausible is often leakage or a data artefact wearing a convincing name.
