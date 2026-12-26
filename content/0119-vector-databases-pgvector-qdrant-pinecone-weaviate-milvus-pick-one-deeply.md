---
title: Vector databases (pgvector, Qdrant, Pinecone, Weaviate, Milvus — pick one deeply)
group: TRACK C — AI Engineering (builder track)
order: 119
---
# Vector databases (pgvector, Qdrant, Pinecone, Weaviate, Milvus — pick one deeply)

> C2. Data engineering for AI [P1/L2–L3]

## Definition
A vector database stores embeddings with metadata and answers approximate nearest-neighbour (ANN) queries: given a query vector, return the k most similar stored vectors, usually with metadata filters. Options range from pgvector inside PostgreSQL, through dedicated open-source engines such as Qdrant, Weaviate, and Milvus, to managed services such as Pinecone. The core trade-off is operational simplicity versus scale and specialised retrieval features.

## Intuition
Exact nearest-neighbour search compares the query against every vector: perfect recall, but cost grows linearly with corpus size. ANN indexes such as HNSW organise vectors into a navigable graph so search visits a tiny fraction of nodes, accepting a small recall loss for orders-of-magnitude speed. Choosing a vector database is mostly choosing where that graph lives, how filters interact with it, and who operates it at 3 a.m.

## How it works / Formal theory
HNSW builds layered proximity graphs; parameters `M` (edges per node, commonly 16–32) and `ef_construction` (build-time search width, e.g. 100–200) control index quality and memory, while `ef_search` trades query latency against recall at runtime. IVF indexes cluster vectors into cells and probe only the nearest few; product quantisation compresses vectors for memory. Recall@k is measured against exact search on a sample:
```
recall@k = |ANN_top_k ∩ exact_top_k| / k
memory ≈ vectors × dimensions × bytes + index/graph overhead (implementation-dependent; measure, do not rely on a fixed per-vector constant)
```
Filtered search is the hard part. Pre-filtering restricts the graph traversal to eligible points and can disconnect the graph when filters are very selective; post-filtering searches first and discards ineligible results, risking fewer than k hits. Engines differ in how they handle this, and in multi-tenancy, replication, backup, and hybrid sparse+dense search. pgvector keeps vectors beside relational data, enabling joins and transactions, with HNSW and IVFFlat indexes; dedicated engines scale further and offer richer filtering and sharding.

## Diagram

```text
+---------------------------+
| Vectors + metadata        |
+---------------------------+
              |
              v
+---------------------------+
| ANN index (HNSW/IVF)      |
+---------------------------+
              |
              v
+---------------------------+
| Filtered similarity query |
+---------------------------+
              |
              v
+---------------------------+
| Top-k chunks              |
+---------------------------+
              |
              v
+---------------------------+
| Tenant isolation tested   |
+---------------------------+
```

## Worked example
Hypothetical: a product-help corpus has 800,000 chunks at 1,536 dimensions. Float32 storage is about 4.9 GB, plus HNSW graph overhead. The team already runs PostgreSQL, needs tenant filtering by `customer_id`, and query volume is 40 requests/second. pgvector with an HNSW index (`M=16`, `ef_construction=128`, `ef_search=64`) gives p95 latency of 18 ms and recall@10 of 0.97 versus exact search on a sampled benchmark. A dedicated engine would add a second system to back up, secure, and keep in sync for no measured benefit at this scale. The decision flips if the corpus grows past tens of millions of vectors or filtered recall collapses — both are monitored triggers, not guesses.

## Comparisons & trade-offs
| Option | Strength | Weakness | Fits |
|---|---|---|---|
| pgvector | One database, joins, transactions, backups you already have | Scaling and ANN tuning bounded by Postgres | Up to low millions of vectors, existing PG |
| Qdrant | Fast filtered search, payload indexes, Rust performance | Another system to operate | Filter-heavy retrieval, self-hosting |
| Pinecone | Fully managed, serverless scaling | Cost at scale, data residency questions | Teams avoiding infra operations |
| Weaviate | Hybrid search, modules, GraphQL API | Heavier footprint, opinionated | Hybrid + vector in one engine |
| Milvus | Billion-scale, distributed, many index types | Operational complexity | Very large corpora, dedicated platform team |
| In-memory FAISS | Extremely fast, simple library | No persistence, filtering, or multi-tenancy built in | Prototypes, offline jobs |

## Failure modes & traps
- **Benchmarking unfiltered recall** while production queries are tenant-filtered; selective filters are where recall dies.
- **Index build memory:** HNSW construction can need several times the raw vector size; undersized instances OOM during bulk load.
- **Updating vectors in place** without considering graph quality; heavy churn may need periodic reindexing.
- **No deletion propagation:** removed documents remain retrievable — a compliance incident, not a bug. Test delete paths.
- **Dimension/model mismatch** on insert after a model change; enforce schema validation at write time.
- **Choosing by leaderboard** instead of your filter patterns, tenancy model, backup needs, and team skills.

## Interview follow-ups
**Q1: When is pgvector enough?** When vectors number in the low millions, filters align with relational data, and one transactional store simplifies consistency, backup, and access control.
**Q2: How do you tune HNSW?** Raise `ef_search` until recall@k targets are met, then check p95 latency; increase `M`/`ef_construction` only if build time and memory allow.
**Q3: Tenant A must never see tenant B's chunks. How?** Filter on tenant ID inside the query, consider per-tenant partitions/namespaces for strong isolation, and test with adversarial cross-tenant queries.
**Q4: Recall dropped after adding a date filter. Why?** Selective pre-filtering disconnects graph traversal, or post-filtering discards most candidates; use payload indexes, larger `ef_search`, or partitioned indexes.
**Q5: How do you back up and restore?** Snapshot the index plus source chunks and metadata; rehearse restore, because an untested backup of a derived index still needs the embedding pipeline to rebuild.

## Cheat sheet
- ANN trades a little recall for large speed gains; measure recall@k vs exact search.
- HNSW knobs: `M`, `ef_construction` at build; `ef_search` at query time.
- Filtered search, tenancy, deletes, and backups decide the product — not raw QPS.
- pgvector first if you already run Postgres and scale is modest.
- Memory ≈ vectors × (dimensions × bytes + graph overhead).
- Version vectors by embedding model; never mix spaces in one index.
