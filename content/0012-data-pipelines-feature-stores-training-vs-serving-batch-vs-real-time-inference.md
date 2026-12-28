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

## Deep dive — derivations, edge cases and decision rules

### Point-in-time correctness is the whole game
A feature store exists to enforce one invariant: the feature vector used in training for an event at time $t$ must equal what the serving system could have computed at time $t$. Formally, for feature $x$ with event time $t_e$ and ingestion time $t_i$, a point-in-time join selects the latest record satisfying $t_e\le t$ and, in strict systems, $t_i\le t$ as well, because a value that arrived late was not knowable at decision time. Violating this creates leakage that no model architecture can fix: training sees the future, offline metrics inflate, and production performance collapses to whatever the genuinely available signal supports. The offline/online split follows from access patterns, not fashion. Training needs wide historical scans joined against labels, served well by columnar storage; inference needs single-key reads in single-digit milliseconds, served by a key-value store holding only the latest value per entity. Materialisation is the scheduled or streaming job that keeps the online store current, and its freshness lag is a first-class metric: a feature that is correct but six hours stale is a different feature from the one validated offline.

Batch versus real-time inference is a latency-versus-cost derivation. If a decision must be made while a user waits, the budget is typically $50$–$300$ ms end to end, forcing online scoring. If scores are consumed hours later, batch scoring over $N$ records costs roughly $N$ times per-record compute but with far better hardware utilisation, no always-on fleet, and trivial retries. The hybrid that dominates in practice precomputes slow features in batch, stores them online, and computes only request-context features at serving time.

$$x_{\text{train}}(t)=\text{latest value with } t_e\le t \text{ and } t_i\le t = x_{\text{serve}}(t).$$

### Second worked example (hypothetical): freshness sensitivity
Hypothetically, a payments model uses "transactions in the last hour" for an account. If materialisation runs every $15$ minutes and the online value is therefore on average $7.5$ minutes stale, a burst of $20$ fraudulent transactions in $10$ minutes is invisible to the feature until the next refresh, precisely when it matters most. Moving that one feature to a streaming aggregation with $5$-second lag costs, say, a small always-on streaming job, while leaving $200$ slow features on the $15$-minute batch. Sensitivity analysis of this kind — which features lose value per minute of staleness — should drive architecture, not a blanket real-time mandate. The same arithmetic sizes the online store: $50$ million entities $\times$ $200$ features $\times$ $8$ bytes is $80$ GB before overhead and replication, which forces feature selection or tiered storage rather than naive materialisation of everything.

### Edge cases and failure analysis
Training–serving skew has three recurring sources: different code paths computing the same feature, different default handling for missing values, and timezone or window-boundary mismatches in aggregations. The robust cure is one feature definition compiled to both environments, plus logged serving features compared against offline recomputation on sampled requests. Late-arriving and corrected events break naive append-only pipelines; without event-time semantics and idempotent upserts, restated records double-count. Schema drift — a renamed field, a currency unit change from rupees to paise — silently shifts distributions, so contract tests on producers matter as much as model monitoring. Cold entities with no history need explicit missingness indicators rather than zeros, because zero is a legitimate value for most count features and conflating the two teaches the model nonsense.

### Decision rules
Choose batch inference when the consumer tolerates the refresh interval and no request-time context changes the score; choose online when the decision is synchronous or context-dependent; precompute-and-lookup when entities are enumerable in advance but reads are synchronous. Adopt a feature store when at least two models share features or point-in-time joins are being hand-rolled repeatedly — below that, a well-tested pipeline library is cheaper. Set a freshness SLO per feature based on value-decay, alert on materialisation lag, and treat any offline metric computed without point-in-time joins as unusable for launch decisions.

### Sources
- Feast feature store documentation: https://docs.feast.dev/
- Google, Rules of Machine Learning: https://developers.google.com/machine-learning/guides/rules-of-ml

## Cheat sheet
- One feature definition, offline (point-in-time) + online (low-latency) materialisation.
- As-of join: availability_time ≤ prediction_time, always.
- Match inference mode to decision moment: batch cheap/stale, real-time fresh/costly.
- Skew checks via replay; freshness/null-rate alerts per feature.
- Design the degraded fallback before launch, not during the incident.
