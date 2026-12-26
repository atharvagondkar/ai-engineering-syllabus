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

## Cheat sheet

- SQL: joins, GROUP BY/HAVING, window functions, indexes, ACID transactions.
- Document = flexible nested records; key-value = fast point lookups/cache.
- Vector = ANN similarity (HNSW); recall@k vs latency; metadata filters are security.
- Choose by question shape and consistency need, not fashion.
- Parameterise queries; never execute raw LLM SQL with write privileges.
- EXPLAIN before blaming the database; index what you filter and join on.
