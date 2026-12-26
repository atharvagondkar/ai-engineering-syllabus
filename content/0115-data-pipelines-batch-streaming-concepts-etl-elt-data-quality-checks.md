---
title: Data pipelines (batch/streaming concepts), ETL/ELT, data quality checks
group: TRACK C — AI Engineering (builder track)
order: 115
---
# Data pipelines (batch/streaming concepts), ETL/ELT, data quality checks

> C2. Data engineering for AI [P1/L2–L3]

## Definition
A data pipeline is a repeatable, observable process that moves records from a source to a destination while applying defined transformations and quality rules. Batch pipelines process a bounded window, such as all orders from yesterday, on a schedule. Streaming pipelines process unbounded events continuously, usually with a latency target of seconds or minutes. ETL transforms data before loading it into the target; ELT loads raw data first and transforms it inside a warehouse or lakehouse. For AI, pipelines produce training sets, retrieval corpora, features, and evaluation data, so their correctness directly bounds model quality.

## Intuition
Think of a pipeline as a factory line with inspection gates. Raw material arrives with duplicates, late deliveries, broken labels, and changed packaging. A model trained downstream cannot tell whether a missing value means “zero”, “not applicable”, or “the sensor failed” unless the pipeline records that distinction. Good pipelines therefore preserve raw data, make transformations deterministic and replayable, and quarantine bad records rather than silently dropping or inventing values.

## How it works / Formal theory
A robust design has five layers: ingestion, raw landing, validation, transformation, and serving. Ingestion uses change-data-capture, APIs, files, or event streams such as Kafka. The raw zone is append-only and partitioned by ingestion date, retaining source payloads and a schema version. Validation checks schema, uniqueness, ranges, referential integrity, freshness, and volume. Transformation builds curated tables with tools such as dbt, Spark, or Flink. Serving publishes feature tables, documents for embedding, or training snapshots.

Two timestamps matter: event time, when something happened, and processing/ingestion time, when the system saw it. Watermarks in streaming declare how late data may arrive before a window is emitted; a five-minute watermark trades completeness for latency. Idempotency means replaying the same input produces the same output, normally through deterministic keys and upserts rather than blind appends. Exactly-once delivery is usually approximated by at-least-once delivery plus deduplication on a stable event ID.

Quality can be expressed as checks with thresholds, for example:
```
illustrative thresholds (set per source/SLA):
completeness = non_null_required_rows / total_rows  >= 0.999
duplicate_rate = duplicate_keys / total_rows        < 0.0001
freshness_lag = now - max(event_time)               < 15 minutes
```
Schema evolution should be backward-compatible where possible: add nullable columns, do not rename or narrow types without a versioned contract. Orchestrators such as Airflow or Dagster schedule tasks, manage retries and backfills, and record lineage from source table to model artefact.

## Diagram

```text
+--------------------------+
| Sources                  |
+--------------------------+
              |
              v
+--------------------------+
| Batch / streaming ingest |
+--------------------------+
              |
              v
+--------------------------+
| ETL/ELT transforms       |
+--------------------------+
              |
              v
+--------------------------+
| Data quality checks      |
+--------------------------+
              |
              v
+--------------------------+
| Curated tables           |
+--------------------------+
```

## Worked example
Hypothetical: a support-ticket pipeline receives 2 million tickets daily for a classifier. A nightly batch job loads tickets, deduplicates on `ticket_id + updated_at`, redacts emails, and writes a training snapshot. Streaming is unnecessary because labels arrive after resolution, often 48 hours later. Quality gates reject the run if duplicate rate exceeds 0.1%, label completeness falls below 98%, or row volume deviates more than 20% from the trailing seven-day median. One day volume falls 43% because an API pagination bug stops at page 100. The gate blocks training, the raw zone shows the truncated page count, and a backfill replays only that date. Without the gate, the model would have trained on a biased subset of easy tickets.

## Comparisons & trade-offs
| Choice | Strength | Cost / risk | Use when |
|---|---|---|---|
| Batch | Simple, cheap, easy backfill | Hours of staleness | Training data, reports, daily features |
| Streaming | Seconds-level freshness | State, late data, harder debugging | Fraud signals, live recommendations |
| ETL | Target stays clean and small | Transform logic outside warehouse | Sensitive data must be filtered early |
| ELT | Raw data retained, flexible reprocessing | Storage and governance burden | Warehouse compute is strong, needs evolve |
| Drop bad rows | Pipeline keeps running | Silent bias | Only for provably irrelevant records |
| Quarantine bad rows | Auditable, recoverable | Extra storage and triage | Default for AI training/retrieval data |

## Failure modes & traps
- **Silent schema drift:** a field changes from integer cents to decimal currency units; values pass type checks but features shift 100×. Add range and distribution checks, not only types.
- **Late-arriving labels:** joining features at prediction time with labels known later leaks the future. Use point-in-time joins.
- **Duplicate replay:** a retry appends the same partition twice, overweighting those examples. Make writes idempotent.
- **Timezone and DST errors:** daily windows in local time create 23- or 25-hour days. Store UTC, convert at presentation.
- **Quality checks after training:** discovering corruption in model metrics wastes a full cycle. Gate before publication.
- **Deleting raw data:** if a transform bug is found, history cannot be rebuilt. Retain raw within privacy limits.

## Interview follow-ups
**Q1: Batch or streaming for a churn model scored nightly?** Batch. Inputs and decisions are daily; streaming adds state and late-data complexity without changing any action sooner.
**Q2: How do you handle a source that sends corrections?** Keep an append-only raw log with event ID and version, then materialise the latest valid version in the curated layer; never overwrite history without an audit trail.
**Q3: What quality checks run first?** Freshness and volume, because a missing feed invalidates everything; then schema, uniqueness, nulls, ranges, and distribution drift against a baseline.
**Q4: How do you backfill safely?** Parameterise by date partition, write to a staging location, run the same gates, then atomically swap or upsert; verify row counts against the original run.
**Q5: ETL or ELT for documents containing personal data?** Transform and redact before broad loading, or load raw into a restricted zone with strict access; convenience does not override minimisation.

## Cheat sheet
- Raw zone: append-only, schema-versioned, replayable.
- Separate event time from ingestion time; set explicit watermarks for streams.
- Idempotent writes + stable keys beat promises of exactly-once delivery.
- Gate on freshness, volume, schema, uniqueness, completeness, ranges, drift.
- Quarantine, do not silently drop, bad records.
- Point-in-time correctness prevents label leakage.
