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

## Cheat sheet
- One definition, two materialisations: offline for training, online for serving.
- Point-in-time join: feature value as of prediction time, never current value.
- TTL turns staleness into explicit missingness.
- Version feature definitions; models pin versions.
- Log served values; continuously compare against offline recomputation.
- Leakage and skew, not algorithm choice, cause most offline–online gaps.

## Practical checklist
Inventory every feature with its owner, entity, source, freshness requirement, and consumers before building platform machinery. Many teams discover that half their features are batch-friendly attributes and only a handful need streaming computation, which changes the architecture entirely. Define missing-value semantics per feature in advance: zero, null, and a separate indicator mean different things to a model. During rollout, run the store in shadow mode, comparing served values with the existing path for at least one full business cycle, including weekends and month-end, when data patterns and pipeline loads differ most.
