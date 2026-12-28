---
title: SQL and NoSQL / vector store concepts
group: TRACK C — AI Engineering (builder track)
order: 109
---
# SQL and NoSQL / vector store concepts

> C1. Software engineering foundations [P1/L3]

## Definition

SQL databases store structured data in tables with schemas, relationships enforced by keys, and a declarative query language supporting joins, aggregation, and window functions, with ACID transactions guaranteeing consistency. NoSQL stores trade some of that structure for flexibility or scale: document stores for nested JSON-like records, key-value stores for fast lookups, wide-column and graph stores for specialised patterns. Vector stores index embeddings for approximate nearest-neighbour similarity search, the retrieval backbone of RAG. AI systems typically use all three: SQL for transactional truth, NoSQL for flexible or high-volume data, vectors for semantic retrieval.

## Intuition

Choose the store by the question you will ask. "Show orders with customer details, totals by month, and each customer's rank" is SQL's home turf. "Fetch this session blob by id, millions of times" is key-value. "Find passages semantically similar to this question" is vector search — a question no exact-match index can answer. Most architecture mistakes come from forcing one store to answer another store's question.

## How it works / Formal theory

SQL fluency core: SELECT with WHERE filtering, JOIN types (inner, left) combining tables on keys, GROUP BY with aggregates (COUNT, SUM, AVG), HAVING for post-aggregation filters, ORDER BY/LIMIT, and window functions (ROW_NUMBER, RANK, LAG, running SUM with OVER/PARTITION BY) for per-group analytics without collapsing rows. Indexes (B-tree) make lookups fast at write cost; EXPLAIN shows whether a query uses them. Transactions and constraints (primary/foreign keys, unique, check) keep data valid under concurrency.

```sql
SELECT customer_id,
       COUNT(*) AS orders,
       SUM(amount) AS revenue,
       RANK() OVER (ORDER BY SUM(amount) DESC) AS revenue_rank
FROM orders
WHERE created_at >= DATE '2026-01-01'
GROUP BY customer_id
HAVING COUNT(*) >= 3
ORDER BY revenue DESC
LIMIT 20;
```

NoSQL concepts: document stores (MongoDB-style) keep nested records together, flexible schema, query by fields; key-value (Redis/DynamoDB-style) optimise point lookups and caching; eventual consistency trades immediate agreement across replicas for availability and scale, versus strong consistency when correctness dominates. Vector stores (pgvector inside Postgres, or dedicated Qdrant/Pinecone/Weaviate/Milvus) index embeddings with ANN algorithms such as HNSW, trading exactness for speed: recall@k versus latency/memory is the tuning dial, and metadata filtering (tenant, date, permissions) must combine with similarity search — the detail that makes or breaks production RAG.

## Diagram

```text
+----------------------------+
| Data store choice          |
+----------------------------+
               |
               v
+- [SQL: relational + joins]
+- [NoSQL: documents/key-value]
`- [Vector: ANN similarity]
```

## Worked example

Hypothetical: an AI support product's data layer. Postgres holds users, tickets, billing (transactions, joins for reporting). Redis caches session state and rate-limit counters. Documents for product manuals are chunked, embedded, and stored in pgvector with metadata (product, version, tenant) so retrieval filters by entitlement before ranking by similarity. A reporting query uses window functions to rank agents by resolution time within each team. When a tenant-isolation bug is feared, the metadata filter — not the embedding — is the security boundary, and an integration test asserts cross-tenant chunks never return. Each store answers its own question; none is asked to impersonate another.

## Comparisons & trade-offs

| Store | Data model | Strength | Weakness | AI use |
|---|---|---|---|---|
| SQL (Postgres/MySQL) | Tables, schema, relations | Joins, transactions, integrity | Horizontal write scaling harder | Users, billing, eval results, metadata |
| Document (MongoDB-style) | Nested JSON documents | Flexible schema, natural aggregates | Joins/consistency weaker | Conversation logs, feature data |
| Key-value (Redis/DynamoDB) | Key → value | Speed, scale, caching | Query flexibility minimal | Sessions, cache, rate limits |
| Vector (pgvector/Qdrant/etc.) | Embeddings + metadata | Semantic similarity search | Approximate; filter design critical | RAG retrieval |
| Graph | Nodes + edges | Relationship traversal | Niche operational cost | Knowledge graphs, entity links |

## Failure modes & traps

- Vector search without metadata filters: retrieving another tenant's documents because similarity ignored permissions. Filters are the security boundary; test them.
- NoSQL for transactional money data: eventual consistency and weak constraints around balances and orders. ACID exists for a reason.
- Missing indexes / N+1 queries: full table scans and per-row queries collapsing under real volume. EXPLAIN plans; join or batch.
- SQL injection via string-built queries, including LLM-generated SQL executed raw. Parameterised queries, read-only roles, validation.
- Embedding everything into a vector store: exact-match, aggregation, and transactional questions forced through similarity search.
- Schema-less drift: document stores accumulating five shapes of the same record until queries become archaeology. Validate at write boundaries.

## Interview follow-ups

**Q1. SQL versus NoSQL — how do you choose?** By query patterns and consistency needs: relations/transactions/analytics to SQL; flexible documents or massive point lookups to NoSQL; semantic similarity to vector stores.

**Q2. Explain joins, aggregation, and window functions.** Joins combine tables on keys; GROUP BY aggregates collapse rows; window functions compute across related rows (rank, lag, running totals) without collapsing them.

**Q3. How does vector search work and what do you tune?** Embeddings indexed with ANN (HNSW) for approximate nearest neighbours; tune recall@k versus latency/memory, and combine with metadata filters for tenant/permission scoping.

**Q4. Strong versus eventual consistency?** Strong: reads see latest writes, cost in availability/latency. Eventual: replicas converge, scale and availability win, application must tolerate stale reads.

**Q5. How do you make LLM-generated SQL safe?** Read-only database role, schema allowlisting, query validation/timeouts/row limits, parameterisation, and human approval for anything beyond SELECT.


## Deep dive — derivations, edge cases and decision rules

A B-tree index turns a lookup over $N$ rows into about $\log_B N$ page reads, where the fanout $B$ is typically in the hundreds, so even a hundred-million-row table is only three or four levels deep and the upper levels live in cache — effectively two or three disk reads per point lookup versus a full scan. The cost is paid on writes: every insert or indexed-column update maintains each index, so a table with eight indexes does roughly eight extra page touches per write, which is why indexing everything is its own anti-pattern. Selectivity decides whether an index helps a query at all: a filter matching 40% of rows is usually cheaper as a sequential scan than as index probes with random page access, and the query planner's choice flips near a few percent selectivity depending on row width and cache state — `EXPLAIN ANALYZE` shows which regime a real query is in, with estimated versus actual row counts exposing stale statistics.

Vector search replaces exactness with approximation. HNSW builds a layered navigable graph over embeddings; search greedily descends layers, examining a candidate list whose size (often `ef_search`) trades recall against latency — doubling `ef_search` typically buys a few points of recall@k at roughly proportional latency cost, with diminishing returns past the knee of the curve. Cosine similarity and dot product coincide only for unit-normalised vectors, since $\cos\theta = (a \cdot b)/(\lVert a\rVert \lVert b\rVert)$; mixing normalised query vectors with unnormalised stored ones, or changing embedding model without re-indexing, silently corrupts ranking while every query still returns plausible-looking neighbours. Metadata filtering interacts dangerously with approximation: post-filtering (retrieve top-$k$, then apply tenant or permission filters) can return almost nothing when the filter is selective, while pre-filtering inside the graph traversal preserves count at some recall cost.

$$\text{index depth} \approx \log_B N, \qquad \cos\theta = \frac{a \cdot b}{\lVert a\rVert \, \lVert b\rVert}, \qquad E[\text{kept}] = k \cdot \text{selectivity}$$

Hypothetical worked example: a RAG corpus holds 2 million chunks across 500 tenants, and retrieval takes the top 100 by similarity before filtering to the caller's tenant. If chunks are spread evenly, the caller's tenant owns 0.2% of the corpus, so the expected number surviving the filter is $100 \times 0.002 = 0.2$ — most queries return zero or one chunk, and answer quality collapses in a way that looks like a model problem. Sensitivity: raising $k$ to 5,000 before filtering yields about 10 surviving chunks but multiplies retrieval and reranking cost fifty-fold and still fails for the smallest tenants; the structural fixes are pre-filtering within the index, partitioning indexes per tenant or tenant-group, or storing tenant as a leading filter the engine applies during traversal. The same selectivity arithmetic governs SQL: a composite index on `(tenant_id, created_at)` serves tenant-scoped time queries, while an index on `created_at` alone forces scanning every tenant's recent rows.

Edge cases: NULL semantics surprise everyone once — `WHERE col != 'x'` excludes rows where `col` is NULL, aggregates skip NULLs except `COUNT(*)`, and unique indexes typically allow multiple NULLs. Transaction isolation levels trade anomalies for concurrency: read-committed prevents dirty reads but allows a row to change between two reads in one transaction, while serialisable prevents that at the cost of aborts the application must retry. Eventual consistency breaks read-your-writes — a user updates a profile and immediately reads a stale replica — unless the store offers session consistency or the application routes that user's reads to the primary briefly. Document stores drift schema-lessly until five shapes of one record coexist; validating shape at the write boundary with a version field keeps migration possible. Embedding-model upgrades invalidate the whole index geometrically: old and new vectors live in different spaces, so migration means dual-indexing and cutting over, not mixing.

Decision rules: choose the store by query shape and consistency need, defaulting to Postgres (with pgvector) until a measured limit forces a specialised system; index columns used in filters and joins, verify with `EXPLAIN ANALYZE` on production-scale data, and drop indexes that write cost outweighs; always combine similarity search with metadata filters inside the retrieval step, and test cross-tenant isolation as a security property; parameterise every query and give LLM-generated SQL a read-only role with statement timeouts and row limits; and treat schema changes as migrations with backward-compatible steps, because the database is the one component every deploy shares.

### Sources

- PostgreSQL documentation, "Indexes" — https://www.postgresql.org/docs/current/indexes.html
- pgvector project — https://github.com/pgvector/pgvector

## Cheat sheet

- SQL: joins, GROUP BY/HAVING, window functions, indexes, ACID transactions.
- Document = flexible nested records; key-value = fast point lookups/cache.
- Vector = ANN similarity (HNSW); recall@k vs latency; metadata filters are security.
- Choose by question shape and consistency need, not fashion.
- Parameterise queries; never execute raw LLM SQL with write privileges.
- EXPLAIN before blaming the database; index what you filter and join on.
