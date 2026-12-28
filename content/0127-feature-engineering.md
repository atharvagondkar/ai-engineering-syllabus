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

## Deep dive — derivations, edge cases and decision rules

### Mechanism: shrinkage, ratios, and representation
Target encoding is an empirical-Bayes shrinkage estimator. A category with $n_c$ observations and mean $\bar{y}_c$ is encoded by blending its own mean with the global mean $\mu$, with weight determined by a smoothing strength $m$:

$$\text{encoded}_c = \frac{n_c\,\bar{y}_c + m\,\mu}{n_c + m} = \frac{n_c}{n_c+m}\bar{y}_c + \frac{m}{n_c+m}\mu$$

When $n_c \ll m$ the encoding mostly says "average category", which is the honest statement given little evidence; when $n_c \gg m$ it trusts the category's own rate. The variance of $\bar{y}_c$ falls like $1/n_c$, so shrinkage optimally trades bias toward $\mu$ against variance from small samples. Ratio features work by a different mechanism: they make a multiplicative relationship linear. If risk depends on spending relative to income, the ratio $s/i$ is one feature a linear model can weight, whereas raw $s$ and $i$ require the model to approximate division with a plane, which it cannot do globally. Cyclical sin/cos encodings similarly embed circular distance so that hour 23 and hour 0 are neighbours in feature space, as they are in time.

### Second worked example (hypothetical)
Hypothetical: a merchant category has $n_c = 5$ transactions with fraud rate $\bar{y}_c = 0.8$, against a global rate $\mu = 0.2$. With smoothing $m = 20$, the encoding is $(5 \times 0.8 + 20 \times 0.2)/25 = (4+4)/25 = 0.32$, far below the raw 0.8. Sensitivity: with weaker smoothing $m = 5$, the encoding rises to $(4+1)/10 = 0.50$. If the same category later accumulates $n_c = 100$ transactions still at rate 0.8, then with $m = 20$ the encoding becomes $(80+4)/120 = 0.70$, approaching the observed rate as evidence mounts. The lesson is that $m$ controls how many observations a category needs before it is believed: choosing $m$ between 10 and 100 means categories need tens of examples to move far from the global mean, which protects against one-off categories memorising noise while still surfacing genuinely risky merchants with history.

### Edge cases and failure modes
Target encoding computed on the full dataset leaks each row's own label into its feature; out-of-fold computation is mandatory, and the encoding for serving must come from training data only. Ratios explode when denominators approach zero — new customers with near-zero median spend produce enormous relative-amount features — so clip ratios and add denominator-magnitude indicators. Rolling windows that include the current event, or events after prediction time, leak the future in behavioural clothing. High-cardinality identifiers encoded by frequency still memorise; unseen categories at serving need an explicit default, not an exception. Features whose meaning drifts — a category redefined by a product change — keep their name while changing semantics, defeating importance comparisons over time.

### Decision rules
Ask of every feature whether it was knowable at prediction time; if the answer needs a caveat, treat it as leakage until audited. Set target-encoding smoothing so a category needs at least $m$ observations to dominate its encoding, and compute encodings out-of-fold. Clip ratio features at a high percentile such as the 99.9th and add missingness indicators rather than imputing silently. Keep a feature only if ablation on time-based validation shows a gain exceeding fold noise and its serving cost is justified. Review top features with domain experts; implausible importance is a leakage signal, not a discovery.

Feature stability over time is as important as feature strength at a snapshot. A feature whose distribution or relationship to the label shifts monthly forces constant retraining and makes validation on old data misleading; monitor population stability and per-feature missing rates in production, and prefer slightly weaker features with stable semantics when the difference is within noise. Cost belongs in the same ledger: a feature requiring an expensive join or a third-party call at serving time must earn its latency and failure modes, not merely its validation gain. Documenting each feature's owner, source, window, and expected range turns these judgements into reviewable artefacts instead of folklore, and gives the next engineer a basis for deleting features safely.

### Sources
- [scikit-learn: Preprocessing data](https://scikit-learn.org/stable/modules/preprocessing.html)
- [LightGBM documentation](https://lightgbm.readthedocs.io/en/stable/)

## Cheat sheet
- Features encode mechanism hypotheses; relative-to-baseline beats raw values.
- Windows, recency, velocity, and ratios are the workhorses for behavioural data.
- Target encoding: smoothed, out-of-fold, or it leaks.
- Cyclical variables get sin/cos encodings.
- Every feature needs a prediction-time availability and missing-value story.
- Ablate ruthlessly; prune features that do not earn their serving cost.

## Practical checklist
Maintain a feature catalogue recording each feature's definition, source fields, computation window, owner, and the prediction-time availability argument. Prototype features in the same code path that will serve them, or generate training and serving features from one shared definition to prevent silent divergence. Test edge cases explicitly: first-ever transaction with no history, entities with a single event, timezones crossing midnight, and currencies with different scales. Review the top features with domain experts before launch; a feature that experts find implausible is often leakage or a data artefact wearing a convincing name.
