---
title: Data engineering
group: Latest — Dec 2026 update
order: 284
---
# Data engineering

> L8. Software & data foundations for AI engineering

## Definition
Data engineering for AI builds the pipelines that feed models and retrieval: ingestion, ETL/ELT, data quality checks, feature stores, and the discipline of online/offline consistency, with PII handling throughout. AI quality ceilings are usually data ceilings: stale documents, leaked labels, skewed samples and inconsistent features quietly cap model performance no matter how good the modelling is.

## Intuition
A model is a student; data pipelines are the school, the textbooks and the exam timetable. If textbooks are outdated, answer keys leak into practice papers, or the exam uses different notation than lessons, grades mislead. Feature stores exist because training and serving must speak the same language: a feature computed one way offline and another way online is two different features sharing a name.

## How it works
Pipeline design: extract from sources (databases, APIs, files, event streams) with change-data-capture or scheduled batches; land raw data immutably; transform with tested, versioned code (dbt/SQL/Spark-style) into curated tables; serve to training, retrieval indexes and online features. Batch suits most training and indexing; streaming (Kafka-style) suits fraud signals, freshness-critical retrieval and online features, at higher operational cost. Data quality as code: schema contracts, freshness SLAs, completeness, uniqueness, distribution checks, and alerts when row counts or null rates step-change; quarantine bad partitions instead of poisoning downstream. Feature stores manage feature definitions once, materialise offline for training (point-in-time correct joins to prevent label leakage) and online for low-latency serving, with the same transformation logic. Point-in-time correctness is the subtle core:

```
training_row(event_time t) may use only feature values known at time t
leakage = feature computed with information from after t (e.g. future aggregates)
online/offline skew = same feature name, different computation or freshness
```

For LLM systems, pipelines also chunk/embed documents with metadata (source, ACL, version, timestamp), deduplicate, detect PII, and handle updates/deletes propagating to indexes. Lineage and cataloguing record where data came from and who may use it; retention and deletion jobs enforce policy. Cost engineering: partition pruning, incremental processing, and not re-embedding unchanged documents.

## Diagram

```text
  data engineering for AI:
  sources --> [ingest: batch+stream] --> [validate/schema]
        --> [warehouse/lakehouse] --> features, corpora, eval sets
  lineage + freshness SLAs; PII tagging at ingest;
  training/serving skew starts as a data pipeline bug
```

## Worked example (hypothetical)
Hypothetical: a credit-risk model shows 0.94 AUC offline and disappoints in production at 0.81. Investigation finds two data bugs: a feature "average balance last 30 days" computed at training time using the full month including after the application date (leakage), and online serving computing the same feature over calendar month-to-date (skew). Fixes: point-in-time joins in the feature store, one shared transformation definition, backfill with as-of logic, and a training-serving skew monitor comparing feature distributions. Honest offline AUC becomes 0.86 and production matches at 0.85; threshold and pricing decisions are re-based on truth. In parallel, the RAG corpus pipeline adds freshness checks after discovering policy documents three versions stale in the index — same discipline, different consumer.

Team practices matter as much as tooling: data contracts owned by producers, schema-change review, backfill runbooks, and cost dashboards per pipeline. For AI specifically, dataset versioning must align with model and index versions so any production behaviour can be reproduced from recorded inputs. Treat data incidents with the same severity process as service outages, because stale or corrupted data silently degrades every downstream model.
 Documentation of datasets — owners, definitions, known quality issues, refresh cadence — is part of the pipeline deliverable, not an afterthought, because consumers cannot judge fitness for use without it and auditors will ask for exactly that record.
 Backfills deserve the same care as daily runs: idempotent, resumable, and communicated to consumers whose historical numbers may change.

## Comparisons & trade-offs
| Choice | Strength | Cost/risk |
|---|---|---|
| Batch ETL/ELT | Simple, cheap, testable | Freshness lag |
| Streaming | Fresh features/events | Operational complexity, exactly-once pain |
| Feature store | Consistency, reuse, point-in-time joins | Platform overhead for small teams |
| Warehouse-first ELT | SQL transforms, lineage tools | Online serving needs separate path |
| Lakehouse/files | Flexible, cheap storage | Governance must be added deliberately |

## Failure modes & traps
Label leakage through future information in features or target-derived fields. Training-serving skew from duplicated feature logic. Silent schema changes upstream breaking transforms or, worse, changing meaning. Duplicated records inflating counts and biasing training. PII copied into every layer including logs and embeddings without policy. No freshness monitoring, so stale data serves confidently. Deletes not propagating to indexes, features and backups.

## Interview follow-ups
**Q: What is point-in-time correctness?** A: Training features must reflect only information available at prediction time; as-of joins prevent future leakage that inflates offline metrics.
**Q: How do you prevent online/offline skew?** A: Single feature definitions in a feature store, shared transformations, distribution monitoring between training and serving.
**Q: Batch or streaming for this use case?** A: By freshness requirement and cost: minutes-to-hours freshness usually means batch/micro-batch; streaming when seconds change decisions.
**Q: How do you monitor data quality?** A: Contracts and checks on schema, freshness, completeness, distributions; quarantine and alert; quality metrics beside model metrics.
**Q: How do deletes propagate?** A: Lineage-driven jobs purging warehouse, features, indexes, caches and backups, with verification queries.

## Cheat sheet
- Raw landing immutable; transforms versioned, tested, lineage-tracked.
- Point-in-time joins prevent leakage; shared definitions prevent skew.
- Quality checks: schema, freshness, completeness, distribution — alerted.
- LLM pipelines: chunk/embed with ACL/version metadata; propagate updates/deletes.
- PII policy applies to every copy, including embeddings and logs.
