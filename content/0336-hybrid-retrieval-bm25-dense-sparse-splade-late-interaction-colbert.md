---
title: Hybrid retrieval: BM25 + dense + sparse (SPLADE) + late interaction (ColBERT)
group: Latest — Dec 2026 update
order: 336
---
# Hybrid retrieval: BM25 + dense + sparse (SPLADE) + late interaction (ColBERT)

## Definition

Hybrid retrieval combines complementary matching signals: BM25 lexical matching (exact term statistics), dense vector similarity (semantic meaning in a single embedding), learned sparse retrieval such as SPLADE (neural term expansion producing sparse, interpretable vectors), and late-interaction models such as ColBERT (per-token embeddings scored by maximum similarity). Results are fused — commonly by reciprocal rank fusion (RRF) or weighted score combination — because each signal fails where another succeeds.

## Intuition

Finding a book: BM25 is searching the exact title words; dense retrieval is asking for "something about grief and recovery" and getting semantically right books with different words; SPLADE is a librarian who knows "heart attack" also means "myocardial infarction" and expands your terms; ColBERT reads every word of your query against every word of each candidate, catching fine-grained matches a single summary vector smears away. Serious search uses several of these senses at once.

## How it works / Formal theory

BM25 scores term frequency saturated and length-normalised, weighted by inverse document frequency — unbeatable for exact identifiers, codes, names and rare terms, blind to synonyms. Dense bi-encoders embed query and passage into one vector each; cosine similarity captures paraphrase but compresses all meaning into one point, losing term-level precision. SPLADE learns sparse expansions over the vocabulary, keeping inverted-index efficiency with semantic expansion. ColBERT keeps per-token vectors and scores by MaxSim: each query token matches its best document token, summed — precise, but index size grows roughly with total tokens.

```text
BM25: score = Σ IDF(t) x tf(t,d)(k1+1) / (tf(t,d) + k1(1-b+b|d|/avgdl))
dense: cos(embed(q), embed(d))
ColBERT: score = Σ_i max_j (q_i . d_j)      # late interaction MaxSim
RRF fusion: score(d) = Σ_signals 1 / (60 + rank_signal(d))
evaluate: recall@k / nDCG per signal and fused; ablate each signal
```

Fusion choice matters: RRF is robust without score calibration; weighted sums need normalised scores and tuning per corpus. Typical production shape: BM25 + dense fused, reranker on top; SPLADE or ColBERT added when evals show residual failures they specifically fix.

## Diagram

```text
+--------------------------------------------------------------------+
| Hybrid retrieval: BM25 + dense + sparse (SPLADE) + late            |
| interaction (ColBERT)                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. BM25 exact, dense semantic, SPLADE expanded-sparse, ColBERT     |
| token-level                                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Fuse with RRF: sum 1/(60+rank)                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Codes/names need lexical; paraphrase needs dense                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. ColBERT precision costs index size                              |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example

Hypothetical: support-document search with product codes and paraphrased questions. BM25 alone: recall@10 71% (nails codes, misses paraphrases). Dense alone: 76% (reverse pattern). BM25+dense with RRF: 86%. Adding SPLADE: 88%, mainly synonym-heavy queries. ColBERT reranking of top-100: nDCG@10 +4 points over cross-encoder baseline at higher index cost — adopted only for the premium support tier. Ablation table, not intuition, decided each addition; latency budget held by running BM25 and dense in parallel and fusing ranks. All numbers hypothetical illustrations of the measurement pattern.

Multilingual corpora stress every signal differently: BM25 tokenisation and stemming vary by language, dense models vary in per-language quality, and learned sparse models may not cover your languages at all. Evaluate hybrid mixes per language segment rather than globally, or a strong English average will hide a broken Hindi or Tamil experience.

## Comparisons & trade-offs

| Signal | Strength | Weakness | Index cost |
| --- | --- | --- | --- |
| BM25 | Exact terms, codes, names; fast, explainable | No synonym/semantic match | Small inverted index |
| Dense bi-encoder | Paraphrase, semantic match | Term precision, rare entities | One vector per chunk |
| SPLADE (learned sparse) | Expansion + inverted-index speed | Model/training dependence | Sparse vectors, moderate |
| ColBERT late interaction | Token-level precision | Storage/compute per token | Large; compression needed |
| RRF fusion | No calibration needed | Ignores score magnitudes | Negligible |

## Failure modes & traps

- **Dense-only for exact-match domains:** part numbers, error codes and names silently missed.
- **Uncalibrated score fusion:** adding BM25 scores to cosines without normalisation; one signal dominates arbitrarily.
- **Fusion without ablation:** four signals where two suffice, paying latency and index cost for nothing.
- **ColBERT everywhere:** token-level indexes exploding storage before proving nDCG gain on your corpus.
- **Stale IDF/statistics:** BM25 statistics not refreshed as corpus shifts.
- **Evaluating only end answers:** retrieval recall per signal unmeasured, so fusion weights are guesswork.

## Interview follow-ups

**Q1. Why hybrid at all?** Lexical and semantic signals fail on different queries — exact terms versus paraphrase. Fusion captures both; measure the union gain on labelled queries.

**Q2. RRF or weighted scores?** RRF by default: robust, calibration-free. Weighted fusion only with normalised scores and tuning data to justify it.

**Q3. Where does SPLADE fit?** Learned sparse expansion bridging lexical and semantic, retaining inverted-index efficiency; adopt when synonym failures persist after BM25+dense.

**Q4. ColBERT cost concern?** Per-token vectors multiply index size; use compression, or apply late interaction as reranking over a candidate set rather than full-corpus search.

**Q5. How do you tune the mix?** Per-signal recall/nDCG, fusion ablation, latency accounting — on your corpus and query distribution, not public benchmarks.

## Cheat sheet

- BM25 exact, dense semantic, SPLADE expanded-sparse, ColBERT token-level.
- Fuse with RRF: Σ 1/(60+rank); ablate every signal.
- Codes/names need lexical; paraphrase needs dense.
- ColBERT precision costs index size; consider rerank-only use.
- Measure recall@k per signal before trusting the blend.

Query-type routing can beat uniform fusion: code-like queries weighted toward BM25, natural questions toward dense, with the router itself evaluated. Uniform weights are the safe default; adaptive weights are an optimisation that must prove itself on the same labelled set. Freshness of each index also differs; a hybrid result is only as current as its stalest signal.
