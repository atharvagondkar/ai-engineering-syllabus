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

## Deep dive — derivations, edge cases and decision rules

### Freshness, correctness and the as-of join

Every feature value has two timestamps: when the event happened and when the value became known to your systems. Point-in-time correctness requires joining on the second. For a prediction at time $t$, the admissible feature set is:

$$
\{\, v : \text{known\_at}(v) \le t \,\}, \qquad \text{feature}(t) = \text{latest such } v \text{ by event time}
$$

Violating this — joining on event time alone — admits values that were corrected, backfilled or aggregated after the fact, and offline metrics inflate by exactly the value of that future information. The same two-timestamp discipline governs RAG corpora: a policy document effective next month but uploaded today must not answer today's questions, and a retracted document must stop answering immediately, which means the index needs validity intervals, not just ingestion times. Freshness SLAs then become measurable: define lag as the gap between source commit and queryable state, track its p95 per pipeline, and alert on the lag rather than on job success, because a pipeline can succeed daily while silently falling a day behind each run.

### Numbers: a recommendations feature pipeline

Suppose a retailer computes "purchases in last 30 days" for 8 million customers, refreshed hourly in batch, and also streams purchase events for real-time updates. Batch-only freshness means a purchase made just after a refresh is invisible for up to an hour; if 12% of sessions occur within an hour of a purchase, those recommendations ignore the strongest recent signal. Sensitivity: move the batch to every 15 minutes. Compute cost roughly quadruples — say from \$900 to \$3,400 monthly — while the stale-session share falls to about 3%. Streaming the feature instead costs a hypothetical \$5,000 monthly in platform and on-call overhead but cuts staleness to seconds. The right choice depends on measured lift: if fresh-signal sessions convert 0.4 percentage points better on 2 million monthly sessions at \$18 margin, the gain is about \$14,400 monthly, justifying streaming; if lift is 0.05 points, the gain is \$1,800 and even the 15-minute batch is hard to defend. Vary data volume rather than cadence and a different trap appears: re-embedding an entire 3-million-document corpus nightly at a hypothetical \$0.02 per thousand documents costs \$60 a night, while incremental embedding of the 0.5% that changed costs thirty cents — change detection pays for itself immediately.

### Edge cases that corrupt quietly

Late-arriving data rewrites history: yesterday's aggregates change today, and models trained on the old snapshot no longer match the warehouse. Schema changes that widen a type or rename a column break consumers silently when they coerce nulls instead of failing. Duplicate events from at-least-once delivery inflate counts unless deduplication keys are enforced at ingestion. Timezone and daylight-saving handling splits a "day" differently in training and serving. Deleted source records linger in feature stores and indexes whose delete path was never built. Backfills that overwrite partitions without notifying consumers change historical metrics and trigger false alarms — or mask real ones.

### Decision rules

If a feature cannot be computed identically offline and online from one definition, then do not ship it until the feature store owns both paths. If freshness lag p95 exceeds the SLA your product promises, then alert on lag and degrade gracefully — stale answers labelled as such beat confident wrong ones. If a pipeline change alters historical values, then version the dataset, notify consumers and keep the prior snapshot reproducible. If reprocessing cost dominates a pipeline's budget, then add change detection and incremental processing before scaling compute. If deletes cannot propagate to features, indexes and backups within your policy window, then stop ingesting personal data into that pipeline. If row counts, null rates or distributions step-change beyond agreed thresholds, then quarantine the partition and fail the run loudly rather than poisoning downstream models.

### Sources

- Apache Kafka Documentation — https://kafka.apache.org/documentation/
- Feast Feature Store Documentation — https://docs.feast.dev/

## Cheat sheet
- Raw landing immutable; transforms versioned, tested, lineage-tracked.
- Point-in-time joins prevent leakage; shared definitions prevent skew.
- Quality checks: schema, freshness, completeness, distribution — alerted.
- LLM pipelines: chunk/embed with ACL/version metadata; propagate updates/deletes.
- PII policy applies to every copy, including embeddings and logs.
