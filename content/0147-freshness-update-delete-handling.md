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
