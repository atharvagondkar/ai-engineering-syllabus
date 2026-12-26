---
title: Data versioning and lineage awareness
group: TRACK C — AI Engineering (builder track)
order: 122
---
# Data versioning and lineage awareness

> C2. Data engineering for AI [P1/L2–L3]

## Definition
Data versioning records immutable snapshots of datasets so any training run, index build, or evaluation can be reproduced or rolled back. Lineage records how data flowed: which sources, transformations, code versions, and parameters produced a given table, feature set, model, or index. Together they answer the two questions every incident eventually asks: “exactly what data produced this?” and “what else is affected?”

## Intuition
Code has Git; data usually has a folder named `final_v2_REAL`. When a model regresses or a regulator asks why a customer was declined, unversioned data makes the question unanswerable. Versioning treats datasets like releases: content-addressed, immutable, and referenced by ID in every downstream artefact. Lineage is the map connecting those releases, so a poisoned source table can be traced forward to every model and index it touched.

## How it works / Formal theory
Approaches range from snapshot manifests — a list of file hashes plus schema and row counts — to table formats such as Delta Lake, Apache Iceberg, and Hudi, which provide ACID transactions, time travel to prior snapshots, and schema evolution on object storage. Tools such as DVC or lakeFS version data alongside code. A dataset version identifier should capture:
```
dataset_id = hash(source_snapshot_ids + transform_code_version + parameters + schema)
```
Each training run logs dataset ID, code commit, hyperparameters, random seed, and environment; each index build logs corpus snapshot and embedding model. Lineage systems (OpenLineage, Marquez, DataHub, warehouse-native tools) capture job-level inputs and outputs automatically from orchestrators and query engines, building a directed graph from raw tables to dashboards and models. Retention policies balance reproducibility against storage cost and privacy law: keeping every snapshot forever conflicts with deletion rights, so versions need expiry and legal-hold handling.

## Diagram

```text
+------------------------+
| Source snapshots       |
+------------------------+
             |
             v
+------------------------+
| Transform code version |
+------------------------+
             |
             v
+------------------------+
| Dataset hash / version |
+------------------------+
             |
             v
+------------------------+
| Lineage graph          |
+------------------------+
             |
             v
+------------------------+
| Reproduce or roll back |
+------------------------+
```

## Worked example
Hypothetical: a retrieval index suddenly returns outdated refund policies. Lineage shows the index was built from corpus snapshot `2026-11-30`, while the policy source published corrections on 2026-12-02 and the ingestion job failed silently on 2026-12-03. Because the previous index version is retained, traffic rolls back in minutes while ingestion is fixed, and the rebuilt index references snapshot `2026-12-05`. In a second incident, a mislabelled training file is discovered; forward lineage lists the three model versions trained on it, so only those are retrained instead of every model the team owns.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Fits |
|---|---|---|---|
| Dated folders / file copies | Zero tooling | No integrity, duplication, confusion | Tiny one-off analyses |
| Manifests with hashes | Cheap, verifiable, portable | Manual discipline required | Training sets, corpora |
| DVC / lakeFS | Git-like workflow for data | Extra system, large-file handling | ML teams versioning datasets |
| Iceberg / Delta / Hudi | Time travel, ACID, schema evolution | Platform commitment | Warehouse/lakehouse tables |
| Full lineage platform | Impact analysis across systems | Instrumentation effort | Regulated or multi-team estates |
| Experiment tracker only | Links runs to parameters | Weak on data provenance | Necessary but not sufficient |

## Failure modes & traps
- **Mutable “latest” references:** training on `data/latest` makes runs irreproducible the moment latest moves.
- **Versioning data but not code or parameters:** the same snapshot through changed transforms is a different dataset.
- **Lineage captured only at table level** when a single column, such as a label, is the corrupted part; column-level lineage matters for sensitive fields.
- **Snapshots that violate deletion rights:** versioning must support erasure workflows, not fight them.
- **Hashing after transformation only:** two different raw inputs can converge; record source snapshot IDs too.
- **No rollback rehearsal:** retained versions that have never been restored are a hope, not a capability.

## Interview follow-ups
**Q1: A model regressed after retraining. First checks?** Diff dataset version, label distribution, and transform code between runs before touching hyperparameters.
**Q2: How do you version a 2 TB corpus cheaply?** Content-addressed storage with deduplication and snapshot manifests; store hashes and references, not full copies.
**Q3: What belongs in a training run record?** Dataset ID, code commit, config, seed, environment, metrics, and artefact location — enough to rebuild bit-for-bit or explain differences.
**Q4: Lineage for an LLM index?** Corpus snapshot, chunking config, embedding model version, index build ID, and the serving alias pointing at it.
**Q5: Privacy deletion vs reproducibility?** Crypto-shredding or targeted snapshot expiry with documented exceptions; reproducibility yields to legal erasure, and affected models are retrained.

## Cheat sheet
- Immutable, content-addressed dataset versions; never train on “latest”.
- Dataset ID = sources + transform code + parameters + schema.
- Log dataset, code, config, and seed for every run and index build.
- Lineage graph enables impact analysis and surgical retraining.
- Table formats (Iceberg/Delta/Hudi) give time travel on object storage.
- Rehearse rollback; plan snapshot expiry against privacy duties.

## Practical checklist
Start with the artefacts that already exist: tag every model and index with the dataset snapshot, code commit, and configuration that produced it, even if capture is initially manual. Automate lineage at job boundaries next, since orchestrators already know inputs and outputs. Agree a retention policy that distinguishes reproducibility snapshots from convenience copies, with expiry dates attached at creation. Then run a game day: pick a production model at random and rebuild its training data from recorded identifiers alone, timing how long reconstruction takes and noting every missing piece.
