---
title: Freshness/update/delete handling
group: TRACK C — AI Engineering (builder track)
order: 147
---
# Freshness/update/delete handling

> C5. Production RAG engineering [P1/L3]

## Definition
Freshness, update, and delete handling is the set of mechanisms keeping a retrieval index synchronised with its source documents: detecting new and changed documents, reprocessing only what changed, removing deleted content from every index and cache, and measuring how stale the index is allowed to be. It converts a static demo corpus into a living system whose answers reflect current reality.

## Intuition
A RAG system that answers from last quarter's policy is worse than one that admits ignorance, because it answers confidently and wrongly. Sources change constantly: documents edited, superseded, retracted, permissions revoked. The index is a derived copy, and every derived copy drifts unless synchronisation is engineered. Deletes deserve special respect: a document removed for legal or privacy reasons that remains retrievable is an incident, not a bug.

## How it works / Formal theory
Change detection uses source webhooks, change-data-capture, polling with modified timestamps, or content hashing to identify what actually changed. Each document has a stable ID and version; chunks derive deterministic IDs from document ID and position or content hash, so updates replace exactly the affected chunks. The pipeline: detect change, re-parse and re-chunk, embed new or changed chunks, upsert into vector and sparse indexes, delete orphaned chunks from the previous version, and invalidate related caches. Tombstones record deletions until all indexes and replicas confirm removal. Freshness is measured as lag:
```
freshness_lag = now - max(source_updated_at reflected in index)
```
with per-source service-level objectives, such as 15 minutes for policies and 24 hours for archives. Version metadata and effective dates let retrieval prefer current versions and exclude superseded ones even before physical deletion completes. Reconciliation jobs periodically compare source and index inventories to catch missed events.

## Diagram

```text
+-------------------------+
| Source change/delete    |
+-------------------------+
             |
             v
+-------------------------+
| Detect via webhook/hash |
+-------------------------+
             |
             v
+-------------------------+
| Update chunks + vectors |
+-------------------------+
             |
             v
+-------------------------+
| Tombstone deletions     |
+-------------------------+
             |
             v
+-------------------------+
| Fresh index verified    |
+-------------------------+
```

## Worked example
Hypothetical: a help-centre corpus of 12,000 articles receives about 300 edits daily. Hash-based change detection finds only 212 articles with content changes on a typical day; re-embedding their 1,900 chunks costs a few cents and completes in minutes, versus a full nightly rebuild of 96,000 chunks. A retracted article is deleted via tombstone: chunks removed from both indexes, cache entries purged, and a verification query confirms it no longer retrieves. Freshness dashboard shows p95 lag of 9 minutes against a 15-minute objective; an alert fires when a source webhook silently stops, caught by reconciliation rather than user complaints.

## Comparisons & trade-offs
| Mechanism | Strength | Weakness | Use when |
|---|---|---|---|
| Full rebuild | Simple, self-healing | Cost, downtime risk, slow freshness | Small corpora, periodic reset |
| Incremental upsert/delete | Fast, cheap, fresh | ID discipline required | Default for living corpora |
| Webhooks / CDC | Near-real-time | Missed events need reconciliation | Sources that support them |
| Polling + hashing | Works anywhere | Lag, source load | APIs without change feeds |
| Soft delete + filter | Instant invisibility | Data still stored; compliance limits | Short grace periods |
| Hard delete + tombstone | True removal, auditable | Propagation complexity | Privacy/legal deletions |

## Failure modes & traps
- **Orphaned chunks:** edited documents leave old chunks behind, so both versions retrieve and contradict each other.
- **Delete not propagated** to sparse index, caches, or replicas; verify removal in every store.
- **Timestamp-only detection** missing changes with unchanged timestamps or reprocessing unchanged content; hash content.
- **Permission revocation lag:** access removed at source but index filters still grant it; treat ACL changes as urgent updates.
- **No reconciliation:** missed webhooks silently stale the corpus until users notice.
- **Version confusion:** retrieval mixing current and superseded versions without effective-date filtering.

## Interview follow-ups
**Q1: How do you update one edited document?** Stable document and chunk IDs, reprocess only changed chunks, upsert, delete orphans, invalidate caches, verify by query.
**Q2: Delete requirements for privacy?** Hard delete from indexes, caches, and logs per retention policy, with tombstones and verification; assess backups and derived data.
**Q3: Freshness SLO design?** Per-source lag objectives based on harm of staleness, measured continuously with alerts and reconciliation backstops.
**Q4: Webhook missed an update. Recovery?** Periodic reconciliation comparing source inventory and hashes against the index, repairing differences automatically.
**Q5: Two versions of a policy exist. Retrieval behaviour?** Filter by effective date and status so only the current version answers, while historical versions remain available for audit queries if permitted.

## Deep dive — derivations, edge cases and decision rules

Freshness is a synchronisation problem between a source of truth and derived indexes. Each document needs a stable identity, a monotonically increasing version or content hash, and chunk identities derived deterministically so an update replaces exactly its previous chunks. If source changes arrive at rate $\lambda$ and the pipeline processes $\mu$ changes per unit time, stability requires $\mu>\lambda$; otherwise backlog and lag grow without bound. With polling interval $T$ and processing time $s$, expected detection-plus-processing lag is approximately:

$$E[L]\approx \frac{T}{2}+s,\qquad L_{\max}\approx T+s+\text{retry delay}$$

Webhooks reduce $T$ but introduce missed-event risk, so reconciliation compares source and index inventories or hashes at intervals. Deletes need tombstones because absence is ambiguous: a missing document may mean deletion, a failed listing page, or permission loss. Tombstones persist until vector index, sparse index, caches, replicas and derived summaries confirm removal. Permission revocation is an update with urgent priority, even when content is unchanged. Effective-date filtering provides a safety layer while physical propagation completes, but it is not a substitute for hard deletion where privacy or law requires removal from storage.

**Second worked example (hypothetical).** A corpus has 100,000 documents averaging eight chunks. Daily, 2% change: 2,000 documents or 16,000 chunks. Incremental embedding at a hypothetical \$0.02 per 1,000 chunks costs $16\times\$0.02=\$0.32$/day. A full rebuild embeds 800,000 chunks for \$16/day, fifty times more, before compute and downtime risk. Sensitivity: if change detection is timestamp-based and 30% of flagged documents are unchanged, incremental volume rises to about 22,857 chunks and cost to \$0.46, still trivial; hashing removes most waste. If a bulk policy revision changes 40% in one hour, arrival is 320,000 chunks/hour; a pipeline processing 100,000/hour needs 3.2 hours to drain, breaching a 15-minute freshness objective unless bulk changes are pre-staged and swapped atomically. Delete sensitivity is asymmetric: one missed legal deletion can outweigh months of embedding savings.

Edge cases include documents edited during parsing, causing mixed-version chunks; source IDs reused after deletion; attachments changing without parent timestamps; and ACL-only changes invisible to content hashes. Clock skew breaks modified-since polling. A rename may appear as delete plus create, losing history. Soft-deleted chunks excluded by filters may reappear if a filter bug or index restore revives them. Backups, logs, evaluation sets and cached answers can retain deleted content beyond the search index. Community summaries, entity graphs and fine-tuning data are derived copies that also need invalidation. Reconciliation itself can cause harm if a source outage returns an empty inventory and the system interprets it as mass deletion.

Decision rules: assign freshness SLOs by harm—minutes for policies and permissions, hours or days for archives—and alert on lag percentiles, backlog age and reconciliation differences. Use content hashes plus versions; treat ACL changes as priority events. Require delete verification queries against every store, with tombstone retention until all confirmations arrive. Guard reconciliation with sanity thresholds: pause automatic mass deletion if inventory drops by more than, say, 5% unexpectedly. Pre-stage bulk revisions behind an index alias swap. Test canary create-update-delete cycles continuously, and report orphan-chunk count; nonzero orphans after an update are a defect, not background noise.

Change pipelines need ordering guarantees per document: an older update arriving after a newer one must not overwrite current chunks, so version checks should reject stale writes. Idempotent upserts make retries safe, while dead-letter queues capture documents that repeatedly fail parsing or embedding instead of blocking the whole source. Freshness dashboards should show lag by source and by document type, because a healthy average can hide a broken high-value feed. Cache invalidation must include answer caches and semantic caches, not only search indexes; otherwise deleted content survives in a generated response. Derived artefacts such as summaries, entity graphs and suggested questions need lineage back to source versions so they can be invalidated selectively. Restore procedures are a freshness risk: restoring an old index snapshot can resurrect deleted documents, so tombstones must be replayed after any restore. Communicate freshness to users where stakes justify it, for example by showing source updated dates on policy answers. Periodic full reconciliation remains valuable even with reliable webhooks, because it converts unknown drift into a measured repair queue with owners and deadlines.

### Sources
- [Debezium documentation](https://debezium.io/documentation/)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)

## Cheat sheet
- Stable IDs for documents and chunks make updates surgical.
- Hash content to detect real changes; reprocess only what changed.
- Deletes propagate to vector index, sparse index, caches, replicas — verified.
- Measure freshness lag per source against explicit objectives.
- Reconcile inventories periodically; webhooks alone are not enough.
- Effective-date and status filters prevent superseded answers.

## Practical checklist
Define freshness objectives per source with document owners, based on the harm stale answers cause. Test delete handling end to end with a canary document before launch and quarterly thereafter. Dashboard lag, update failures, and orphan counts with alerts routed to owners. Keep an audit trail of deletions sufficient to prove removal when regulators or customers ask.

Freshness also has a user-facing dimension: answers can show source update dates, and the interface can warn when a source is beyond its freshness objective rather than presenting stale content with full confidence. Change volume should be monitored as a signal in itself, since a sudden spike or silence from a source usually indicates an upstream incident. Coordinate update windows with source owners for bulk changes such as annual policy revisions, pre-warming indexes so the new version becomes searchable atomically at the effective moment instead of trickling in over hours.
