---
title: Search fundamentals
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 50
---
# Search fundamentals

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
Search fundamentals are the principles of finding relevant items in a corpus: indexing, tokenisation, inverted indexes, ranking functions such as BM25, vector similarity search, hybrid retrieval, and evaluation with precision, recall, and ranking metrics. In LLM systems, search is usually the retrieval layer feeding context assembly, so its quality caps answer quality.

## Intuition
A library with no catalogue forces you to read every shelf. An inverted index is the catalogue: for each term, the list of documents containing it. Ranking decides which of the matching books to hand over first. Vector search adds a different catalogue organised by meaning rather than exact words — powerful for paraphrase, weaker for exact codes and names.

## How it works / Formal theory
Lexical search tokenises text, normalises (lowercasing, stemming or lemmatisation), and builds an inverted index of term → postings with frequencies and positions. BM25 scores documents by term frequency saturation and inverse document frequency, length-normalised:

```
BM25(D,Q) = sum over terms IDF(t) * f(t,D)*(k1+1) / (f(t,D) + k1*(1-b+b*|D|/avgdl))
typical k1=1.2-2.0, b=0.75
IDF(t) = ln(1 + (N - df(t) + 0.5)/(df(t) + 0.5))
```

Vector search embeds queries and documents into a shared space and retrieves nearest neighbours by cosine similarity, accelerated by approximate indexes (HNSW, IVF) trading recall for speed. Hybrid search fuses lexical and vector rankings, commonly with Reciprocal Rank Fusion: score = sum 1/(60 + rank). Filters (metadata, permissions, date) constrain the candidate set before or during ranking. Evaluation uses recall@k (is the gold item in top k), precision@k, MRR, and nDCG for graded relevance.

## Diagram

```text
+-----------------------------------+
| Documents                         |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Analyse + index (inverted/vector) |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Query parse                       |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Retrieve + rank                   |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Results with snippets             |
+-----------------------------------+
```

## Worked example
Hypothetical: searching support docs for error code "ERR-4021 payment timeout". Pure vector search returns semantically similar timeout articles but misses the exact code document in top 10, because embeddings blur rare tokens. BM25 ranks the exact-code document first. Hybrid fusion keeps it first while vector results add the paraphrased "payments timing out" guide at rank 2. Recall@5 rises from 0.71 (vector only) to 0.89 (hybrid) on a 300-query labelled set. Exact identifiers are the classic case where lexical search remains unbeaten.

## Comparisons & trade-offs
| Method | Strength | Weakness |
|---|---|---|
| BM25 lexical | Exact terms, codes, names; explainable | Vocabulary mismatch, synonyms |
| Vector dense | Paraphrase, semantic match | Rare tokens, negation, numbers |
| Hybrid + RRF | Best of both, robust | Two indexes to run and tune |
| Reranker (cross-encoder) | Precise top-k ordering | Latency/cost per candidate |
| Knowledge graph | Relationships, multi-hop | Build/maintenance effort |

## Failure modes & traps
- Evaluating end answers only, never retrieval recall@k, so search bugs hide.
- Chunking that splits the answer across boundaries, making it unfindable as a unit.
- No metadata filters, so stale or unauthorised documents rank into results.
- Embedding model changed without re-indexing the corpus; query and document vectors must share a model version.
- Approximate index parameters tuned for speed silently dropping recall.
- Query-document asymmetry ignored: short queries versus long documents need appropriate models or query expansion.

## Practical playbook
Build a labelled query set early — 200–500 real queries with known relevant documents — and report recall@5/@10 and nDCG per query type: exact-code, natural question, navigational, and multi-hop. Tune in order: chunking and metadata first, hybrid fusion weights second, reranker third, because upstream fixes compound. Log zero-result and low-score queries in production; they reveal vocabulary gaps, missing documents, and new user intents better than any survey. Keep index freshness measurable: time from document publish to searchable, with alerts when pipelines lag. Treat the embedding model as a versioned dependency with a re-indexing plan and budget, since upgrading it means re-embedding the corpus and re-validating recall before cutover.

Operationally, separate the index into versioned builds with atomic alias swaps, so a bad indexing run can be rolled back instantly and re-indexing never serves a half-built corpus. Capacity-plan for index size: vectors dominate storage, roughly dimensions × 4 bytes per chunk before compression, so a million 1,536-dimension chunks is about 6 GB raw, plus graph overhead. Quantisation (scalar or product) can cut this several-fold at small recall cost; measure that cost on your labelled set rather than trusting vendor figures. Also decide deletion behaviour up front: removed documents must leave lexical and vector indexes and caches within a stated SLA, which matters for both privacy and correctness when policies are withdrawn.

## Interview follow-ups
**Q1: BM25 versus vector search?** BM25 excels at exact terms and rare tokens; vectors handle paraphrase. Production systems usually fuse both and rerank.
**Q2: What does IDF do?** Down-weights common terms, up-weights discriminative ones, so "the" matters less than "4021".
**Q3: Recall@k or precision@k for RAG?** Recall@k at the k you feed the model, since missing evidence cannot be cited; precision matters via distraction.
**Q4: HNSW trade-off?** Approximate nearest neighbours: graph index giving large speedups for small recall loss, tuned by efSearch and M parameters.
**Q5: Search quality suddenly drops. Checks?** Index freshness, embedding version mismatch, chunking change, filter bugs, and query mix shift, in that order.

## Cheat sheet
- Inverted index: term → postings; BM25 = TF saturation × IDF × length norm.
- k1≈1.2–2.0, b≈0.75 are standard BM25 settings.
- Hybrid fusion: RRF score = Σ 1/(60+rank).
- Exact codes/names → lexical; paraphrase → vector; use both.
- Measure recall@k and nDCG on labelled queries, by query type.
