---
title: Data pipelines, feature stores, training vs serving, batch vs real-time inference
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 12
---
# Data pipelines, feature stores, training vs serving, batch vs real-time inference

> B1. AI/ML foundations [P0/L2]

## Definition
Data pipelines move and transform raw events/records into training datasets and serving features. A feature store is the system that defines features once and serves them consistently: offline store (warehouse/lake, point-in-time historical values for training) and online store (low-latency key-value, latest values for inference). Batch inference scores records on a schedule; real-time (online) inference scores per request within a latency budget.

## Intuition
Most production ML failures are data-plumbing failures wearing model costumes. Training–serving skew — feature computed one way offline, another way online — silently degrades models that validated beautifully. The feature store exists to kill that class of bug: one definition, two materialisations, point-in-time correctness for training joins.

## How it works / Formal theory
Pipeline stages: ingestion (CDC/streaming via Kafka/Kinesis or batch ELT), validation (schema, null-rate, range, freshness checks — Great Expectations style), transformation (dbt/Spark/Flink), feature materialisation, training-set assembly with as-of joins, model training, registry, deployment, monitoring. Point-in-time join semantics:
```
feature value for event at time t = latest value with availability_time ≤ t
```
Freshness/latency budgets decompose: event → stream processing (seconds) → online store write → read at inference (single-digit ms). Batch scoring suits daily churn scores, credit-line reviews, recommendation precomputation; real-time suits fraud authorisation (50–100 ms total), search ranking, dynamic pricing. Streaming features (rolling 10-minute velocity) need stream processors maintaining windowed state; request-time features (amount, device) arrive with the call; precomputed features (30-day aggregates) come from the online store. Idempotency, exactly-once vs at-least-once delivery, late/out-of-order events, and backfill correctness are the distributed-systems core. Data contracts between producers and ML consumers prevent silent schema breaks.

Cost arithmetic guides architecture: scoring 10M users nightly in batch on spot compute is cheap and simple; the same as real-time calls needs always-on serving fleet sized for peak QPS. Conversely, batch scores stale within hours for fast-moving risk. Hybrid: batch base score + real-time adjustment features is a common fraud pattern.

## Diagram

```text
+--------------------------------+
| Sources                        |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Pipeline + quality checks      |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Feature store (offline+online) |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Training / inference           |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Batch or real-time score       |
+--------------------------------+
```

## Worked example
Hypothetical: payments fraud, 3,000 TPS peak, authorisation budget 100 ms, model budget 25 ms. Features: request-time (amount, merchant, device — in payload), streaming velocity (count/sum last 10 min/1 h per card — Flink state, updated per transaction), online-store aggregates (30-day spend profile, account age — batch materialised hourly), model LightGBM 2 ms. p99 feature fetch 6 ms, total model path p99 14 ms. Training set built with as-of joins from offline store; a pre-launch skew check compares offline vs online feature distributions on replayed traffic — catches a timezone bug in "transactions today" that would have shifted scores at midnight. Fallback: if feature store times out, serve model variant trained without store features rather than failing authorisations.

Governance and cost complete the picture. Feature stores need access control (PII features restricted by purpose), retention policies, and lineage from source table to model version so audits can reconstruct any historical decision. Pipeline SLAs should be explicit: freshness target, completeness checks, and alert routing to an owning team — a silently stale feature is worse than a missing one because scores look plausible. Cost drivers include streaming compute for windowed features, online-store memory for high-cardinality entities, and backfill recomputation when definitions change. A pragmatic maturity path: start with batch features and scheduled scoring, add online store when real-time decisions demand it, add streaming features only where velocity signals justify their operational weight. Overbuilding streaming infrastructure for daily decisions is a common and expensive anti-pattern.

## Comparisons & trade-offs
| Dimension | Batch inference | Real-time inference |
|---|---|---|
| Freshness | Minutes–days stale | Current request context |
| Cost profile | Scheduled compute, cheap | Always-on fleet, peak-sized |
| Complexity | Low; retries easy | Latency, availability, fallbacks |
| Failure impact | Stale scores | Blocked user journey |
| Fits | Churn, credit review, precompute recs | Fraud auth, ranking, pricing |
| Feature types | Warehouse aggregates | Streaming + online store + request |

| Store | Offline | Online |
|---|---|---|
| Purpose | Training joins, backfills | Inference reads |
| Latency | Minutes–hours queries | <10 ms point reads |
| Tech | Warehouse/lakehouse (Parquet/Iceberg) | Redis/DynamoDB/Bigtable |

## Failure modes & traps
Train–serve skew from duplicated feature logic in SQL (training) and application code (serving); point-in-time violations using event time instead of availability time; online store staleness during pipeline delays with no freshness alerting; null/default handling differing between training and serving; feature backfills overwriting history with today's logic, making training data unreproducible; schema changes upstream silently nulling a feature; no fallback path so feature-store outage becomes product outage. Also unowned pipelines: every production feature needs an owner, SLA, and lineage.

## Interview follow-ups
**Q1. What does a feature store actually buy?** Single feature definitions, point-in-time training joins, online/offline parity, reuse across models, freshness monitoring.
**Q2. Batch or real-time for churn?** Batch daily usually; real-time only if intervention happens in-session. Match freshness to decision moment.
**Q3. Detect training–serving skew?** Replay production requests through offline pipeline, compare feature values/distributions; monitor online feature stats vs training stats.
**Q4. Streaming velocity features — pitfalls?** Late/out-of-order events, state size, exactly-once semantics, cold start after deploy, window boundary definitions.
**Q5. Feature store down at inference?** Degraded model variant, cached last values with staleness flags, or rules fallback — decided in advance, tested in game days.

## Cheat sheet
- One feature definition, offline (point-in-time) + online (low-latency) materialisation.
- As-of join: availability_time ≤ prediction_time, always.
- Match inference mode to decision moment: batch cheap/stale, real-time fresh/costly.
- Skew checks via replay; freshness/null-rate alerts per feature.
- Design the degraded fallback before launch, not during the incident.
