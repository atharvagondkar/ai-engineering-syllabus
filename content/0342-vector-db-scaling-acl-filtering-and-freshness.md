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

## Deep dive — derivations, edge cases and decision rules

Selectivity decides whether filtering is a nuisance or a recall catastrophe. If a user may see fraction $s$ of the corpus and post-filtering keeps each of $k$ retrieved chunks independently with probability $s$, expected survivors are $ks$ and emptiness probability is $(1-s)^k$. For $s=0.01$ and $k=50$, expectation is 0.5 chunks and emptiness about 60%; oversampling to 500 yields only about five expected survivors while forbidden candidates enter the pipeline. Pre-filtering changes the searched set itself; cost depends on whether the index traverses only admitted nodes or scans a posting list of size $sN$. Sharding adds merge and tail effects: $S$ shards each returning $k$ means sorting $Sk$ candidates, trivial beside search, but response latency is the maximum shard latency, so p95 worsens as $S$ grows even at fixed per-shard p95. Replication helps reads but multiplies delete propagation work.

Freshness lag $L$ between source change and searchable state gives expected stale answers per day near query rate times probability a query touches changed content times $L$ in days:

$$\mathbb{E}[\text{stale/day}]\approx Q\cdot p_{\text{changed}}\cdot L,\qquad P(\text{empty post-filter})=(1-s)^k$$

Revocation is not averaged this way: one forbidden chunk is an incident, so ACL lag needs a hard bound, not an expectation. Tombstone fraction similarly degrades graph search because traversal wastes visits on dead nodes.

**Second hypothetical (labelled, distinct):** a bank holds 30 million chunks across 2,000 branches; a typical adviser sees 0.4% ($s=0.004$). Post-filtering top 100 gives 0.4 expected chunks, so the prototype looks broken. Partitioning by region into 20 shards raises within-shard selectivity to 8%, and filter-aware search then returns full top-10 reliably. Sensitivity: if a merger doubles tenants per shard, $s$ halves and post-filter oversampling must double for the same yield, whereas pre-filter cost grows mainly with admitted posting-list size. If daily churn rises from 0.2% to 3%, nightly compaction stops being cosmetic and fragmentation begins taxing recall and p95. Adding replicas for read scale triples delete fan-out, so freshness SLA must be measured at the slowest replica, not the primary.

Edge cases include group membership cached longer than the ACL itself, chunk ACLs copied before reclassification, tombstones honoured by the vector index but not the keyword index, and replicas serving deletes at different times. Counts, autocomplete and citation titles can leak existence even when chunk text is filtered. Hot tenants skew shard load, and merging per-shard scores is invalid if shards use different embedding versions or normalisation.

Decision rules: if typical $s<0.05$, then pre-filtering or partitioning is mandatory and post-filtering is only a backstop. If a tenant exceeds roughly 20% of corpus or query load, then give it dedicated shards. If revocation SLA is under 15 minutes, then check an ACL version at query time rather than relying on reindexing. If tombstoned entries exceed about 20% of an index, then compact or rebuild blue-green. If any leakage query returns forbidden text, titles or counts, then block release regardless of recall gains.

Consistency semantics deserve explicit choice. Read-your-writes matters when a user uploads a document and immediately asks about it; without session stickiness or version checks, a lagging replica answers as if the upload never happened. Bounded staleness can be expressed as a version watermark: queries carry the minimum index version they must observe, and routers wait or redirect until a replica reaches it. ACL changes have the same structure but stricter stakes, so permission version should travel with the request and be compared against chunk ACL version inside the search layer. Shard rebalancing during growth must preserve these guarantees while data moves, which argues for dual-read or shadow-index cutovers rather than in-place migration. Capacity tests should include the largest tenant, the most selective ACL and a delete-heavy workload simultaneously, because each stresses a different subsystem and failures compound: hot shards slow replication, slow replication widens freshness lag, and lag turns revocation into exposure.

### Sources
- [Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs](https://arxiv.org/abs/1603.09320)
- [DiskANN: Fast Accurate Billion-point Nearest Neighbor Search on a Single Node](https://proceedings.neurips.cc/paper/2019/hash/09853c7fb1d3f8ee67a61b6bf4a7f8e6-Abstract.html)

## Cheat sheet

- ACL filtering inside search; post-filter is backstop, never the control.
- Shard by tenant/collection; replicate reads; watch hot shards.
- Incremental upsert/delete with tombstones; revocation SLA in minutes.
- Leakage test suite: cross-tenant queries must return nothing, ever.
- Blue-green rebuilds for model/parameter changes.

Capacity planning should model growth in chunks, query rate and ACL selectivity together: a corpus doubling with stricter filtering changes index choice, not just node count. Review the trio quarterly against measured recall, latency and leakage-test results rather than extrapolating any single axis.
