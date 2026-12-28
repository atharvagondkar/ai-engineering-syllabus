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

## Deep dive — derivations, edge cases and decision rules

### Mechanism: content addressing and the lineage graph
Content addressing makes a dataset version a function of its bytes: a manifest lists each file with a cryptographic hash, and the dataset identifier hashes the manifest together with schema, transform code version, and parameters. If any input changes, the identifier changes, which converts reproducibility from a promise into a checkable equality. For a hash of $b$ bits, the birthday bound says collisions become likely only after about $2^{b/2}$ objects, so a 256-bit hash makes accidental collision negligible; the realistic risk is not collision but incomplete manifests that omit a parameter, a random seed, or a lookup table. Lineage is a directed acyclic graph whose nodes are datasets, jobs, models, and indexes, and whose edges record derivation. Impact analysis is then graph reachability: the blast radius of a corrupted source is its forward reachable set, and the provenance of a model is its backward reachable set. Table formats such as Iceberg implement versioning physically with immutable data files plus snapshot metadata pointing at file sets, so time travel is selecting an older metadata pointer rather than restoring a copy:

$$\text{snapshot}_k = \{\text{files}\}_k, \qquad \text{storage} = \left|\bigcup_k \{\text{files}\}_k\right|$$

Storage therefore grows with the union of distinct files across snapshots, not with snapshot count times table size, provided unchanged files are shared and compaction does not rewrite everything.

### Second worked example (hypothetical)
Hypothetical: a 2 TB corpus is snapshotted daily for 90 days, with 0.5% of bytes changing each day, i.e. 10 GB of new files daily. Naïve full copies cost $90 \times 2 = 180$ TB. Content-addressed snapshots sharing unchanged files cost $2 + 89 \times 0.01 = 2.89$ TB, a 98.4% saving. Sensitivity: if daily churn rises to 2%, new data is 40 GB per day and total storage becomes $2 + 89 \times 0.04 = 5.56$ TB — still 97% below full copies, but nearly double the low-churn case, so retention budgets must be set from measured churn, not table size. If a compaction job rewrites the whole table weekly, each rewrite adds up to 2 TB of new files and destroys the sharing assumption; four compactions in the window would add roughly 8 TB. The operational conclusion is to schedule compaction and snapshot expiry together, expiring snapshots that pin pre-compaction files.

### Edge cases and failure modes
Schema evolution breaks naive hashing: adding a nullable column changes every file hash although no values changed, so schema must be versioned separately from data. Non-deterministic transforms — unseeded sampling, floating-point reduction order, dictionary iteration — make the same inputs produce different bytes, defeating equality checks. Lineage captured from orchestrators misses ad-hoc notebook writes and manual uploads, which are exactly the inputs nobody can later explain. Deletion requests conflict with immutability: crypto-shredding per-subject keys or rewriting affected files is required, and both invalidate snapshot hashes downstream. Lineage graphs also rot when jobs are renamed, splitting one logical pipeline into two apparent ones.

### Decision rules
Refuse to train or build an index from a mutable reference such as `latest`; require an immutable snapshot ID in the run record. Capture lineage automatically at job boundaries; manual lineage older than one release cycle should be treated as absent. Set snapshot retention from churn arithmetic: keep daily snapshots while projected storage stays within budget, then thin to weekly. Rehearse rollback quarterly and time it; a restore slower than the incident tolerance is not a capability. Any model whose backward reachable set cannot be enumerated within an hour fails the provenance bar for regulated use.

A practical audit closes the loop: pick a deployed model at random, enumerate its backward reachable set, and rebuild its training data from recorded identifiers alone, timing the exercise. If reconstruction needs a person who remembers where a file lived, lineage is documentation rather than infrastructure. Record that rebuild time as a tracked metric; it is the honest measure of whether versioning would survive an incident, an audit, or the departure of the engineer who built the pipeline.

### Sources
- [Apache Iceberg documentation](https://iceberg.apache.org/docs/latest/)
- [OpenLineage documentation](https://openlineage.io/docs/)

## Cheat sheet
- Immutable, content-addressed dataset versions; never train on “latest”.
- Dataset ID = sources + transform code + parameters + schema.
- Log dataset, code, config, and seed for every run and index build.
- Lineage graph enables impact analysis and surgical retraining.
- Table formats (Iceberg/Delta/Hudi) give time travel on object storage.
- Rehearse rollback; plan snapshot expiry against privacy duties.

## Practical checklist
Start with the artefacts that already exist: tag every model and index with the dataset snapshot, code commit, and configuration that produced it, even if capture is initially manual. Automate lineage at job boundaries next, since orchestrators already know inputs and outputs. Agree a retention policy that distinguishes reproducibility snapshots from convenience copies, with expiry dates attached at creation. Then run a game day: pick a production model at random and rebuild its training data from recorded identifiers alone, timing how long reconstruction takes and noting every missing piece.
