---
title: Vector DB scaling, ACL filtering and freshness
group: Latest — Dec 2026 update
order: 342
---
# Vector DB scaling, ACL filtering and freshness

## Definition

Scaling a vector database means sharding and replicating indexes across nodes while preserving recall and latency. ACL filtering ensures retrieval returns only chunks the requesting user is authorised to see — permission-aware search enforced in the data layer. Freshness covers incremental inserts, updates and deletes, and index rebuild strategy, so answers reflect current documents rather than last month's corpus. In enterprise and banking settings, ACL correctness is non-negotiable: a fluent answer citing a document the user cannot access is a security incident.

## Intuition

A library with restricted sections: scaling is adding branches and copies; ACL filtering is the librarian checking your card before fetching from the vault — not fetching everything and asking you to ignore what you should not see; freshness is ensuring withdrawn books actually leave the shelves. Post-filtering ("retrieve top-50, then remove forbidden") is fetching vault books to the desk and hoping nobody reads the covers — and it also returns empty hands when the top-50 were mostly forbidden.

## How it works / Formal theory

**Scaling:** shard by tenant, document collection or hash; replicate for read throughput and availability; route queries to relevant shards and merge results. Watch recall at shard boundaries and hot shards from skewed tenants. **ACL filtering:** store ACL metadata (tenant, groups, classification) on every chunk; apply filters during search (pre-filtering / filter-aware ANN) so candidate generation respects permissions. Pre-filtering on highly selective ACLs can starve ANN search — strategies include per-tenant indexes for large tenants, oversampling with post-filter as backstop, and filter-aware graph traversal where the engine supports it.

**Freshness:** incremental upserts/deletes with tombstones, versioned chunks (document version in chunk ID), deletion propagation to all replicas and derived indexes, and periodic rebuild/compaction when fragmentation degrades recall or latency. Freshness SLA by content type: revoked access and deleted documents propagate in minutes; routine updates in hours.

```text
retrieve(query, user): candidates = ANN_search(filter: acl allows user)
  # filter inside search, never prompt-level; post-filter as defence-in-depth
scale: shard by tenant/collection; replicate reads; merge top-k across shards
freshness: upsert/delete incremental + tombstones; rebuild when
  fragmentation or model change requires; deletions SLA minutes
test: cross-tenant leakage suite — user A queries must never return B chunks,
  including via citations, counts or error messages
```

## Diagram

```text
+--------------------------------------------------------------------+
| Vector DB scaling, ACL filtering and freshness                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. ACL filtering inside search; post-filter is backstop, never the |
| control                                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Shard by tenant/collection; replicate reads                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Incremental upsert/delete with tombstones                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Leakage test suite: cross-tenant queries must return nothing,   |
| ever                                                               |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: enterprise search over 80M chunks, 400 tenants. Per-tenant indexes for the 20 largest tenants, shared sharded index with ACL pre-filtering for the rest. A leakage test suite runs nightly: synthetic users per tenant query for other tenants' distinctive terms; any returned chunk, citation or count fails the build. Freshness: document updates upsert within 15 minutes; access revocations propagate in under 5 minutes via ACL version bump checked at query time; deleted documents tombstoned immediately, physically compacted nightly. A post-filter-only prototype had returned empty results for small tenants whose permitted chunks ranked below forbidden ones — pre-filtering fixed both security posture and recall for those users.

## Comparisons & trade-offs

| Approach | Security | Recall behaviour | Complexity |
| --- | --- | --- | --- |
| Post-filter only | Weak; forbidden chunks enter pipeline | Starves small-ACL users | Low |
| Pre-filter in ANN search | Strong; candidates permission-scoped | Selective filters need care | Medium; engine support varies |
| Per-tenant indexes | Strongest isolation | Excellent per tenant | Many indexes to operate |
| Shared index + ACL metadata | Strong if enforced in data layer | Good with filter-aware search | Medium |
| Prompt-level instruction | None | Unchanged | Zero — and unacceptable |

## Failure modes & traps

- **Post-filter as security:** forbidden content reaching prompts, logs or citations before removal.
- **ACL at document level only:** chunks inheriting stale permissions after document reclassification.
- **Deletion lag:** removed documents still answering queries from replicas or stale indexes.
- **Hot shards:** one giant tenant degrading latency for all; shard/replicate by tenant size.
- **Rebuild surprise:** embedding model change requiring full re-index with no blue-green plan.
- **Leakage via counts/errors:** result counts or error messages revealing forbidden documents' existence.

## Interview follow-ups

**Q1. Pre-filter or post-filter?** Pre-filter inside search for security and recall; post-filter only as defence-in-depth. Prompt instructions are not access control.

**Q2. How do you scale vector search?** Shard by tenant/collection, replicate for reads, merge top-k; per-tenant indexes for large or sensitive tenants.

**Q3. How fresh must deletions be?** Revocations and deletions in minutes with tombstones and ACL version checks; routine updates per SLA; compaction/rebuild scheduled.

**Q4. How do you prove no cross-tenant leakage?** Automated leakage suite with synthetic per-tenant users and distinctive terms, checking chunks, citations and counts — run in CI and nightly.

**Q5. When rebuild the index?** Embedding model change, fragmentation degrading recall/latency, or major parameter change — blue-green swap with eval validation before cutover.

## Cheat sheet

- ACL filtering inside search; post-filter is backstop, never the control.
- Shard by tenant/collection; replicate reads; watch hot shards.
- Incremental upsert/delete with tombstones; revocation SLA in minutes.
- Leakage test suite: cross-tenant queries must return nothing, ever.
- Blue-green rebuilds for model/parameter changes.

Capacity planning should model growth in chunks, query rate and ACL selectivity together: a corpus doubling with stricter filtering changes index choice, not just node count. Review the trio quarterly against measured recall, latency and leakage-test results rather than extrapolating any single axis.
