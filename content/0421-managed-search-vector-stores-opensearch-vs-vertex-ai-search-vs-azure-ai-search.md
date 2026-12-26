---
title: Managed search/vector stores: OpenSearch vs Vertex AI Search vs Azure AI Search
group: Latest — Dec 2026 update
order: 421
---
# Managed search/vector stores: OpenSearch vs Vertex AI Search vs Azure AI Search

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Managed search/vector stores are hosted services that index text and embeddings and answer hybrid queries — keyword (BM25), vector similarity, and filtered by metadata/access-control lists — without operating the underlying cluster. The main offerings are Amazon OpenSearch Service (and OpenSearch Serverless), Google Vertex AI Search / Gemini Enterprise Agent Platform search, and Azure AI Search. They sit between a raw vector database (pgvector, Qdrant, Milvus, Pinecone) and a full enterprise-search product with connectors, chunking, and grounded-answer generation built in.

## Intuition

Retrieval quality is decided before the LLM sees anything: if the right chunk is not in the top-k, no prompt rescues the answer. Managed search sells you the unglamorous machinery around that moment — ingestion connectors, index replication, ACL-aware filtering, freshness pipelines, and hybrid ranking — as a service. The trade is control: you accept the provider's chunking, embedding, and ranking choices in exchange for not running shards, snapshots, and upgrades at 3 a.m. The engineering question is which parts of retrieval are differentiating for your product and which are plumbing.

## How it works / Formal theory

Hybrid retrieval combines sparse and dense signals, commonly fused with reciprocal rank fusion (RRF) or a weighted score blend, then optionally reranked by a cross-encoder over the top 50–200 candidates. Filters — tenant, document ACL, date, language — must apply during candidate generation (pre-filtering) or results leak or starve: post-filtering a top-10 that contains 9 unauthorised chunks returns 1 result and hints at what was hidden.

```text
RRF score(d)        = sum over rankers r of 1 / (60 + rank_r(d))
recall@k            = relevant docs in top-k / total relevant docs
index memory (HNSW) ~ vectors x (dims x bytes + graph overhead ~ 100+ bytes/vector)
freshness lag       = time from source edit to searchable; target minutes, measure p95
query cost          = search units provisioned x hours, or per-query pricing where serverless
```

OpenSearch exposes the most knobs: k-NN indexes (HNSW/IVF), BM25 tuning, custom analysers, and document-level security, at the cost of capacity planning in OCUs or nodes. Vertex AI Search leans productised: managed ingestion from Google sources and websites, built-in chunking/embeddings, and grounded generation, with less ranking control. Azure AI Search offers hybrid search with semantic ranker, skillsets for enrichment (OCR, entity extraction), and integrated vectorisation, scaling in search units and replicas/partitions. All three support ACL trimming, but the model differs: index-time ACL fields you maintain, versus connector-synced permissions from sources like SharePoint or Drive.

Freshness is a pipeline, not a feature: change-data-capture or connector polling, re-chunking and re-embedding edited documents, tombstoning deletes, and re-indexing without downtime via aliases/blue-green indexes. Evaluate with a golden query set measuring recall@k and answer groundedness per index version before promoting it.

## Diagram

```text
+--------------------------------------------------------------------+
| Managed search/vector stores: OpenSearch vs Vertex AI Search vs    |
| Azure AI Search                                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Hybrid = BM25 + vector, fused by RRF: score = sum 1/(60 + rank) |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Pre-filter ACLs during candidate generation                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. HNSW memory vectors x (dims x bytes + graph overhead)           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. OpenSearch = control, Vertex AI Search = productised, Azure AI  |
| Search = Microsoft estate + enrichment                             |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an internal assistant indexes 800,000 documents into 6 million chunks, each with a 1,024-dimension embedding. Raw vectors are 6M x 1024 x 4 ≈ 24.6 GB in FP32, roughly double with HNSW graph overhead, so the index needs several search units/replicas for both memory and query throughput. Queries run 120/second at peak with ACL filters per employee group. In a hypothetical bake-off, pure vector recall@10 is 0.78, BM25 alone 0.71, hybrid with RRF 0.86, and hybrid plus cross-encoder rerank of top 100 reaches 0.90 but adds 180 ms p95. The team ships hybrid without rerank for interactive chat (latency budget 800 ms end-to-end) and enables rerank for a slower research mode. Freshness SLA is 15 minutes from document edit; connector polling every 5 minutes plus incremental indexing meets it, verified by synthetic canary documents.

## Comparisons & trade-offs

| Dimension | OpenSearch (AWS) | Vertex AI Search (Google) | Azure AI Search |
|---|---|---|---|
| Control | Highest: analysers, k-NN params, scoring | Lowest: managed pipeline | Middle: skillsets, semantic ranker |
| Ingestion | DIY pipelines / connectors | Managed connectors, websites | Indexers for Azure sources, skillsets |
| ACL model | Document-level security, your fields | Source-synced permissions | Security filters, SharePoint ACL sync |
| Scaling unit | Nodes / OCUs (serverless) | Managed, per-query/document pricing | Search units = replicas x partitions |
| Best when | Ranking control matters, AWS estate | Fast enterprise search, Google estate | Microsoft 365 estate, enrichment needs |

Self-hosted vector DBs win on unit cost at large scale and full control; managed search wins on time-to-production, ACL plumbing, and operational load.

## Failure modes & traps

- **Post-filter ACL leakage**: filtering after ranking starves results and can reveal existence of restricted documents through counts and snippets.
- **Stale index**: deletes and permission revocations lag; a departed employee's documents remain searchable. Tombstones and ACL re-sync need SLAs.
- **Chunking mismatch**: provider default chunks split tables and code badly; retrieval quality caps out regardless of model.
- **Embedding lock-in**: switching embedding models means re-embedding the whole corpus; budget the reindex and dual-index period.
- **Recall measured, answers not**: high recall@k with poor chunk boundaries still yields ungrounded answers; evaluate end-to-end.
- **Cost surprise**: replicas for HA plus partitions for index size multiply search units; model both dimensions before launch.

## Interview follow-ups

**Q1. Managed search or self-hosted vector DB?** Managed when ACLs, connectors, and ops burden dominate and corpus is moderate; self-hosted when scale makes unit economics decisive or ranking needs deep customisation. Prototype on managed, keep chunk/embedding pipeline portable.

**Q2. How do you enforce permissions in retrieval?** Index ACL metadata with each chunk, pre-filter during candidate generation using the caller's group memberships, re-check at answer time for high-sensitivity sources, and test with canary restricted documents.

**Q3. Why hybrid instead of pure vector?** Exact terms — part numbers, names, error codes — are where embeddings blur and BM25 excels; fusion lifts recall@k measurably on enterprise corpora.

**Q4. How do you keep the index fresh?** Incremental ingestion with change feeds, tombstones for deletes, alias-swapped reindexes for schema/embedding changes, and a monitored freshness-lag metric with alerts.

**Q5. What do you measure before launch?** Recall@k and MRR on golden queries, groundedness/faithfulness of answers, ACL leakage tests, p95 latency, freshness lag, and cost per 1,000 queries.

## Cheat sheet

- Hybrid = BM25 + vector, fused by RRF: score = sum 1/(60 + rank); rerank top 50–200 if latency allows.
- Pre-filter ACLs during candidate generation; never post-filter top-k.
- HNSW memory ≈ vectors x (dims x bytes + graph overhead); size replicas and partitions separately.
- OpenSearch = control, Vertex AI Search = productised, Azure AI Search = Microsoft estate + enrichment.
- Freshness is a pipeline with an SLA; deletes and revocations are first-class events.
- Changing embeddings = full reindex; plan dual-index migration.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
