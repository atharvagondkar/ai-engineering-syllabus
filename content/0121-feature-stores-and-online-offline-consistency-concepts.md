---
title: Feature stores and online/offline consistency concepts
group: TRACK C — AI Engineering (builder track)
order: 121
---
# Feature stores and online/offline consistency concepts

> C2. Data engineering for AI [P1/L2–L3]

## Definition
A feature store is a system for defining, computing, storing, and serving machine-learning features consistently for training and inference. It typically has an offline store, holding historical feature values for training, and an online store, holding the latest values for low-latency prediction. Its central promise is eliminating training–serving skew: the feature the model saw in training is computed the same way, from the same definition, at prediction time.

## Intuition
Without a feature store, the same feature — “transactions in the last 24 hours” — gets implemented once in a notebook for training and again in production code, with subtly different windows, timezones, or null handling. The model then performs worse live than offline and nobody knows why. A feature store makes one definition the source of truth and materialises it to both places, with point-in-time correctness so training rows only use information available at prediction time.

## How it works / Formal theory
Features are declared with an entity (user, account, merchant), a value type, a freshness requirement, and a transformation. Batch pipelines compute historical values into the offline store, often Parquet or a warehouse table; stream processors compute near-real-time features; a materialisation job copies the latest values into an online key-value store such as Redis or DynamoDB. At inference, the model service fetches features by entity key with a latency budget often under 10–20 ms.

Point-in-time joins are the subtle core. For a training example labelled at time `t`, each feature must be the value as of `t`, not the current value:
```
training_row(entity, t) = latest feature value with event_time <= t
                         (and created_time <= t, to exclude late corrections)
```
TTL (time-to-live) defines how stale an online value may be before it is treated as missing. Feature definitions are versioned; changing a definition creates a new version so models can pin the version they trained on. Registries record owners, descriptions, and lineage, and monitoring tracks null rates, distribution drift, and freshness per feature.

## Diagram

```text
+--------------------------+
| Feature definitions      |
+--------------------------+
              |
              v
+--------------------------+
| Offline store (training) |
+--------------------------+
              |
              v
+--------------------------+
| Online store (serving)   |
+--------------------------+
              |
              v
+--------------------------+
| Point-in-time joins      |
+--------------------------+
              |
              v
+--------------------------+
| Consistent features      |
+--------------------------+
```

## Worked example
Hypothetical: a fraud model uses “count of transactions in the last hour” and “days since account opened”. Offline, an analyst computes the count including the current transaction; online, the serving code excludes it. Every live score is shifted, and precision at the operating threshold drops from 0.42 to 0.31 despite identical model weights. Moving the feature into a store with one definition, backfilling history with point-in-time joins, and adding a skew check that compares logged serving values against offline recomputation catches the discrepancy in a day. The fix is definitional, not a better algorithm.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Fits |
|---|---|---|---|
| Features computed in app code | No new platform | Skew, duplication across models | One model, simple features |
| Shared SQL/feature library | One definition, cheap | Online serving still hand-built | Batch-scored models |
| Full feature store (Feast, Tecton, Vertex) | Offline+online consistency, registry, TTL | Platform cost and learning curve | Many models, real-time features |
| Warehouse-only features | Great for training | Too slow for online lookup | Nightly batch scoring |
| Stream-computed features | Seconds-level freshness | State management, late events | Fraud, recommendations |
| Precomputed embeddings as features | Reuses retrieval assets | Versioning with embedding model | Ranking and personalisation |

## Failure modes & traps
- **Label leakage through features** computed after the outcome, such as “chargeback filed” predicting fraud. Point-in-time joins prevent this.
- **Stale online values** served silently past TTL after a pipeline failure; return missing and let the model handle it explicitly.
- **Entity key mismatch:** training joins on account ID, serving looks up user ID, producing all-null features live.
- **Definition drift:** someone edits a feature in place; old models now receive new semantics. Version, never mutate.
- **Backfill overwriting history** with corrected values that were not available at training time, inflating offline metrics.
- **Ignoring freshness SLAs:** a “real-time” feature materialised hourly is a batch feature with extra steps.

## Interview follow-ups
**Q1: What problem does a feature store actually solve?** Training–serving skew and duplicated feature logic, by single definitions materialised offline and online with point-in-time correctness.
**Q2: How do you detect skew in production?** Log served feature values, recompute offline for the same entities and times, and alert on divergence rates per feature.
**Q3: Batch or streaming features for fraud?** Velocity features need streaming or request-time computation; slow-changing attributes can be batch-materialised daily.
**Q4: What happens when the online store is down?** Fallback to defaults or a degraded model, with explicit missing indicators — decided in advance, not improvised.
**Q5: Do LLM applications need feature stores?** Sometimes: user context, entitlements, and personalisation signals served consistently to prompts and rankers benefit from the same discipline.

## Deep dive — derivations, edge cases and decision rules

### Mechanism: two clocks, not one timestamp
A point-in-time join is an as-of join over two distinct clocks: event time $t_e$, when the underlying fact became true, and created or ingestion time $t_c$, when the system could first know it. For an example scored at time $t$, the admissible feature value is the latest version satisfying both constraints, optionally bounded by a time-to-live $\tau$:

$$x_e(t)=\text{value of } \arg\max_{t_e \le t,\ t_c \le t,\ t-t_e \le \tau} t_e$$

Dropping the $t_c \le t$ condition is the commonest silent leak: a backfilled correction stamped with yesterday's event time but created today is joined into yesterday's training row, although no serving system could have seen it. Dropping the TTL bound has the opposite effect, serving arbitrarily old values as if fresh. Skew can be measured directly by logging served vectors $x^{serve}$ and recomputing $x^{offline}$ for the same entity and time, then tracking a divergence rate $d = P(x^{serve} \ne x^{offline})$ per feature, or a normalised mean absolute difference for continuous features. A feature can be perfectly fresh yet skewed (different window logic), or perfectly consistent yet stale (same logic, old materialisation); the two failure axes need separate monitors, because their fixes — definition unification versus pipeline latency — are unrelated.

### Second worked example (hypothetical)
Hypothetical: a velocity feature counts an account's transactions in the last hour, and accounts generate transactions as a Poisson process at rate $\lambda = 0.5$ per hour. If the online store is materialised with lag $L$, the probability that at least one transaction occurred since materialisation, so the served count is already wrong, is $1-e^{-\lambda L}$. With hourly materialisation, $L=1$ gives $1-e^{-0.5}=0.393$, so about 39% of lookups serve a stale count. Cutting lag to 15 minutes gives $1-e^{-0.125}=0.118$, roughly 12%. Sensitivity: for a busier segment with $\lambda=2$ per hour, hourly lag is stale $1-e^{-2}=0.865$ of the time, and even 15-minute lag is stale $1-e^{-0.5}=0.393$ of the time. The same pipeline therefore passes a freshness SLA for dormant accounts while failing badly for active ones, precisely the segment a fraud model cares about. The remedy differs by segment: request-time computation over a short event buffer for high-$\lambda$ entities, batch materialisation for the rest. Freshness budgets should be set from $\lambda L$, the expected number of missed events, not from lag alone.

### Edge cases and failure modes
Late-arriving events with old $t_e$ rewrite history unless $t_c$ filtering is enforced. Clock skew between services makes $t_e \le t$ comparisons wrong by seconds, which matters for velocity windows. Entity resolution changes — merged accounts, reissued cards — split one entity's history across keys, so counts reset to zero after a merge. TTL expiry during a pipeline outage converts a freshness incident into a missingness incident; if the model was never trained with that missing rate, scores shift abruptly. On-demand features computed from request payloads bypass the store entirely and reintroduce skew unless the identical function runs in training. Embedding features versioned separately from the model can silently change dimension or semantics.

### Decision rules
Require $t_c$ filtering whenever backfills or corrections exist; treat its absence as leakage until proven otherwise. Set TTL from the feature's change rate: choose $\tau$ so $\lambda\tau$ stays below about 0.1 for high-impact features. Alert when per-feature divergence $d$ exceeds 0.1% for exact-match features, or when online null rate moves more than 2 percentage points from its training rate. Adopt a full store when three or more models share features, or when any feature needs sub-minute freshness; below that, a shared library plus logged-value comparison usually suffices. Pin feature versions to model versions, and block promotion if the shadow comparison has not covered a full business cycle.

### Sources
- [Feast documentation](https://docs.feast.dev/)
- [Vertex AI Feature Store overview](https://cloud.google.com/vertex-ai/docs/featurestore/overview)

## Cheat sheet
- One definition, two materialisations: offline for training, online for serving.
- Point-in-time join: feature value as of prediction time, never current value.
- TTL turns staleness into explicit missingness.
- Version feature definitions; models pin versions.
- Log served values; continuously compare against offline recomputation.
- Leakage and skew, not algorithm choice, cause most offline–online gaps.

## Practical checklist
Inventory every feature with its owner, entity, source, freshness requirement, and consumers before building platform machinery. Many teams discover that half their features are batch-friendly attributes and only a handful need streaming computation, which changes the architecture entirely. Define missing-value semantics per feature in advance: zero, null, and a separate indicator mean different things to a model. During rollout, run the store in shadow mode, comparing served values with the existing path for at least one full business cycle, including weekends and month-end, when data patterns and pipeline loads differ most.
