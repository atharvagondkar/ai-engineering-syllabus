---
title: Vector stores
group: Latest — Dec 2026 update
order: 257
---
# Vector stores

> L4. RAG & retrieval engineering (2026)

## Definition

A vector store indexes embeddings for approximate nearest-neighbour (ANN) search with metadata filtering: given a query vector, return the k closest stored vectors, optionally constrained by attributes like tenant, date, or ACL. Options span Postgres with pgvector, dedicated engines (Qdrant, Weaviate, Milvus, Pinecone as managed service), and search platforms with vector support (Elasticsearch/OpenSearch, Vespa). The engineering content is index algorithms, filtering behaviour, scaling, and operational fit — not the API surface, which is uniformly simple.

## Intuition

Exact nearest-neighbour search over millions of high-dimensional vectors is too slow to brute-force per query at interactive latency, so stores trade a little recall for a lot of speed using graph or clustering indexes. The traps live in the trade-offs: filters that silently degrade recall, indexes that need rebuilding as data grows, memory footprints that surprise finance. Choosing a store is mostly choosing which operational problems you prefer, at your scale, with your existing stack.

## How it works / Formal theory

HNSW (Hierarchical Navigable Small World) builds a layered proximity graph; search greedily navigates from coarse to fine layers. Parameters: M (edges per node, 16–64) and efConstruction/efSearch (candidate list size) trade recall against memory, build time, and query latency. IVF (inverted file) clusters vectors into cells (nlist), searches only the nearest nprobe cells; cheaper memory, recall sensitive to cluster balance and nprobe. Product quantisation compresses vectors for very large corpora at recall cost. Disk-based indexes (DiskANN-style) serve billion-scale from SSD.

```
memory ≈ N * (dims * bytes + graph overhead ~ M * 8-16 bytes)
example: 10M vectors, 768 dims, fp16: 10M * 1536 B ≈ 15 GB + graph ~2-4 GB
recall@10 target 0.95+ at p95 latency budget; tune efSearch upward until met
```

Filtering is the subtle part. Pre-filtering (restrict candidates, then search) can starve ANN traversal when filters are selective; post-filtering (search, then drop) returns fewer than k results and can leak existence. Production stores implement filtered HNSW variants, payload indexes, or partition-by-tenant designs. Test recall under your real filter selectivity — a tenant with 0.1% of vectors is the case that breaks naive setups. Multi-tenancy patterns: shared index with tenant filter (efficient, isolation by query discipline), namespace/partition per tenant (better isolation, overhead per tenant), separate indexes for large tenants.

Scaling axes: vector count, dimensionality, query QPS, update rate (HNSW inserts are fine; deletes often tombstone until rebuild/compaction), and replication/HA. Managed services (Pinecone, cloud offerings) trade money for not operating any of this; pgvector trades peak scale for one less system, transactional consistency with your relational data, and SQL joins between vectors and metadata — frequently the right answer below tens of millions of vectors.

## Diagram

```text
  vector stores:
  vectors + metadata --> [ANN index: HNSW / IVF] --> top-k by
  cosine/dot distance, filtered by metadata (tenant, date, ACL)
  choices: pgvector (in Postgres) | dedicated (Qdrant/Milvus/
  Pinecone-style) | embedded (local dev)
  scale questions: index build, recall vs latency, update/delete
```

## Worked example

Hypothetical: SaaS copilot, 6M chunks across 800 tenants, 1024-dim embeddings, ACL+tenant filtering on every query, p95 budget 150 ms. Option A pgvector on existing Postgres: HNSW index ~6M × (1024×2 + overhead) ≈ 14 GB RAM-resident for best latency; filtered recall tested at smallest-tenant selectivity: 0.93 at efSearch 100, latency p95 90 ms. Option B dedicated Qdrant cluster: recall 0.97, p95 45 ms, plus a new system to operate, sync, and back up, and ACL data duplicated. Decision: pgvector now — one datastore, transactional deletes for compliance, adequate recall — with a documented trigger to revisit (50M vectors or p95 breach). The deciding factor was operational gravity, not benchmark deltas.

## Comparisons & trade-offs

| Store | Strength | Weakness | Fits |
|---|---|---|---|
| pgvector (Postgres) | One DB, SQL joins, transactions, deletes | Scale ceiling, tuning burden | <10–50M vectors, existing Postgres |
| Qdrant | Filtered search, payload indexes, Rust performance | Another system to run | Filter-heavy, self-hosted |
| Weaviate | Hybrid search built in, modules | Operational weight | Hybrid-first designs |
| Milvus | Billion-scale, distributed | Complexity | Very large corpora |
| Pinecone (managed) | Zero ops, fast start | Cost at scale, data residency, lock-in | Teams valuing speed over control |
| Elasticsearch/OpenSearch | BM25 + vector in one engine | Vector performance tuning | Already running search infra |
| Vespa | Hybrid ranking at scale | Learning curve | Large-scale search products |

## Failure modes & traps

- Benchmarking recall without filters, then discovering tenant-filtered recall collapses in production.
- Index parameters copied from a blog: M/ef values mismatched to corpus size and latency budget. Tune with recall/latency curves on your data.
- Deletes that tombstone forever: deleted documents still returned until compaction/rebuild. Verify delete visibility end-to-end, especially for compliance.
- Dimension/model changes requiring full re-index with no migration plan; version indexes and dual-run.
- Memory underestimation: vectors plus graph plus metadata exceed RAM, latency falls off a cliff. Compute footprint before committing.
- Treating the vector store as the system of record; keep source documents and metadata in a primary store you can rebuild from.

## Interview follow-ups

**Q1. HNSW vs IVF?** HNSW: graph navigation, high recall/latency, memory-hungry, insert-friendly. IVF: clustering, leaner memory, recall depends on nprobe and cluster balance, retraining as data drifts.

**Q2. pgvector or dedicated vector DB?** pgvector when Postgres exists, scale is moderate, and transactional consistency/deletes matter. Dedicated when scale, filtered-search performance, or QPS outgrow it — decide with measured recall/latency under real filters.

**Q3. How do filters interact with ANN recall?** Selective filters starve graph traversal or post-filtering returns <k. Use payload/partition designs and test recall at worst-case selectivity.

**Q4. How do you size memory?** N × (dims × bytes + graph overhead), plus metadata and headroom; decide RAM vs disk index by latency budget.

**Q5. Embedding model change — migration plan?** New index version, backfill embeddings, shadow-query comparison, cut over, retire old. Never mix models in one index.

## Cheat sheet

- HNSW (M, efSearch) vs IVF (nlist, nprobe): recall/latency/memory triangle, tune on your data.
- Filtered recall is the real test — measure at worst-case tenant selectivity.
- Memory ≈ N × (dims×bytes + graph overhead); plan RAM or disk indexes explicitly.
- pgvector default when Postgres exists; dedicated stores when scale/QPS demand.
- Verify deletes propagate; keep a rebuildable system of record outside the index.
