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

## Deep dive — derivations, edge cases and decision rules

HNSW search is greedy routing on a layered proximity graph. Upper layers contain a sparse subset of nodes with long-range edges, so a query descends quickly toward the right region; the bottom layer contains every node and refines the result. The expected number of hops grows roughly logarithmically with corpus size when the graph is well formed, which is the source of the speed advantage over exact scan. Two parameters shape the graph at build time: $M$, the number of edges kept per node, and $ef_{construction}$, the candidate pool width while inserting. At query time $ef_{search}$ sets how many candidates are tracked during traversal; raising it explores more of the graph, monotonically improving recall in expectation while costing latency. Memory is dominated by vectors plus edges, approximately $N(db + M\cdot e)$ bytes for dimension $d$, $b$ bytes per component, and $e$ bytes per stored edge, with implementation overhead on top.

Filtered search breaks the routing assumption. If a filter admits a fraction $\sigma$ of points, pre-filtering during traversal can strand the search in a region where eligible nodes are poorly connected, while post-filtering an unfiltered top-$k$ returns about $\sigma k$ eligible results on average. To obtain $k$ eligible results by post-filtering alone, one must fetch roughly $k/\sigma$ candidates, which explodes as selectivity tightens. Engines answer with payload indexes, filter-aware traversal, or partitioning by tenant, and their behaviour under your selectivity is the property to benchmark.

$$
\mathrm{memory}\approx N\,(d\,b + M\,e), \qquad \mathrm{candidates\ for\ post\text{-}filter}\approx \frac{k}{\sigma}
$$

Hypothetical sensitivity analysis: a corpus has $2$ million vectors at $768$ dimensions in float32, about $6.1$ GB of raw vectors. With $M=16$ and $4$ bytes per edge identifier plus overhead, graph storage adds on the order of a few hundred megabytes, while doubling $M$ to $32$ roughly doubles that graph term and lengthens build time. Suppose recall@10 at $ef_{search}=40$ is $0.93$ with p95 latency $9$ ms, at $80$ it is $0.97$ at $14$ ms, and at $160$ it is $0.985$ at $24$ ms. If the product needs recall@10 of at least $0.95$ inside a $20$ ms retrieval budget, $ef_{search}=80$ is the operating point and further graph tuning is waste. Now add a tenant filter with $\sigma=0.001$: post-filtering would need about $10{,}000$ candidates for $k=10$, so the design must switch to per-tenant partitions or filter-aware search regardless of unfiltered benchmark numbers.

Edge cases include index builds that exhaust memory because construction needs workspace beyond the final graph size, heavy update churn degrading graph quality until a reindex is required, and deletes that are tombstoned rather than removed, leaving memory and compliance questions. Dimension or model mismatches on insert corrupt comparability silently if schema validation is lax. Replication lag can make a freshly written document unfindable, or a deleted one still retrievable, for seconds that matter in a test or an audit. Backup restore that recovers vectors but not metadata, or the reverse, yields an index that answers without provenance.

Decision rules: benchmark with production-like filters, tenancy, and update rates, reporting recall against exact search and p95 latency together. Start with pgvector when PostgreSQL is already operated and scale is in the low millions; adopt a dedicated engine when filtered recall, sharding, or throughput measurements demand it, not when a leaderboard suggests it. Size memory from the formula above with headroom for build workspace, rehearse restore, test cross-tenant isolation adversarially, and verify delete propagation end to end. Version the index by embedding model and plan reindexing as a routine operation, because model upgrades and churn make it inevitable.

### Sources
- pgvector project: https://github.com/pgvector/pgvector
- Malkov and Yashunin, Efficient and robust approximate nearest neighbor search using HNSW graphs (arXiv:1603.09320): https://arxiv.org/abs/1603.09320

## Cheat sheet
- ANN trades a little recall for large speed gains; measure recall@k vs exact search.
- HNSW knobs: `M`, `ef_construction` at build; `ef_search` at query time.
- Filtered search, tenancy, deletes, and backups decide the product — not raw QPS.
- pgvector first if you already run Postgres and scale is modest.
- Memory ≈ vectors × (dimensions × bytes + graph overhead).
- Version vectors by embedding model; never mix spaces in one index.
