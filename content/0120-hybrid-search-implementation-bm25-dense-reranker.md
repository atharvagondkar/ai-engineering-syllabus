---
title: Hybrid search implementation (BM25 + dense + reranker)
group: TRACK C — AI Engineering (builder track)
order: 120
---
# Hybrid search implementation (BM25 + dense + reranker)

> C2. Data engineering for AI [P1/L2–L3]

## Definition
Hybrid search combines lexical retrieval, typically BM25 over an inverted index, with dense vector retrieval over embeddings, merges the two ranked lists, and often passes the merged candidates to a cross-encoder reranker that scores each query–document pair directly. It exists because the two retrievers fail differently: BM25 excels at exact terms, names, codes, and rare words; dense retrieval excels at paraphrase and semantic similarity.

## Intuition
A user searching “ERR_4021 payment timeout” needs the exact error code; an embedding may return generally payment-ish pages. A user asking “why did my card get declined abroad?” needs semantic matching; BM25 may miss documents that say “foreign transaction refused”. Running both and fusing results covers both failure modes, and a reranker then spends expensive computation only on a few dozen candidates where precision matters most.

## How it works / Formal theory
BM25 scores a document by term frequency saturation and inverse document frequency:
```
BM25(q,d) = Σ_t IDF(t) · f(t,d)(k1+1) / (f(t,d) + k1(1 - b + b·|d|/avgdl))
IDF(t) = ln(1 + (N - n_t + 0.5)/(n_t + 0.5))
```
Typical `k1` is 1.2–2.0 and `b` about 0.75. Dense retrieval embeds the query and finds nearest chunk vectors by cosine similarity. Because BM25 scores and cosine scores live on incomparable scales, fusion usually uses Reciprocal Rank Fusion, which only needs ranks:
```
RRF(d) = Σ_lists 1 / (60 + rank_list(d))
```
Retrieve perhaps top 50 from each list, fuse to top 30–50, then rerank with a cross-encoder that reads query and chunk together — far more accurate than comparing precomputed vectors, but too slow for the whole corpus. Final top 5–10 go to the prompt. Metadata and access filters must apply inside both retrievers, and score thresholds for “no good result” need calibration per corpus.

## Diagram

```text
+---------------------+
| Query               |
+---------------------+
           |
           v
+---------------------+
| BM25 lexical search |
+---------------------+
           |
           v
+---------------------+
| Dense vector search |
+---------------------+
           |
           v
+---------------------+
| Fuse ranks (RRF)    |
+---------------------+
           |
           v
+---------------------+
| Reranker            |
+---------------------+
           |
           v
+---------------------+
| Top-k context       |
+---------------------+
```

## Worked example
Hypothetical: a developer-docs assistant evaluates 300 questions. BM25 alone reaches recall@10 of 0.71, dense alone 0.78, and RRF fusion of both 0.86. Adding a reranker over the fused top 40 lifts precision@5 from 0.58 to 0.74 and answer correctness from 71% to 80%, at a cost of about 90 ms p95 extra latency and a small per-query rerank fee. Error analysis shows remaining misses are mostly questions whose answer spans two pages — a chunking issue, not a ranking issue — which redirects effort correctly instead of buying a bigger reranker.

## Comparisons & trade-offs
| Component | Strength | Weakness | Role |
|---|---|---|---|
| BM25 | Exact terms, codes, names; cheap; explainable | No paraphrase understanding | Lexical recall |
| Dense vectors | Semantic matching, multilingual potential | Misses exact IDs, opaque | Semantic recall |
| RRF fusion | Scale-free, robust, no training | Ignores score magnitudes | Merge ranked lists |
| Weighted score fusion | Tunable per corpus | Needs normalisation and tuning data | When labelled data exists |
| Cross-encoder reranker | Highest precision on candidates | Latency and cost per candidate | Final ordering of top 30–50 |
| LLM reranker | Reasoning over candidates | Slow, expensive, variable | Small candidate sets, high value |

## Failure modes & traps
- **Fusing raw scores** without normalisation, letting BM25's unbounded scores swamp cosine values.
- **Filters applied to only one retriever**, leaking restricted documents through the other path.
- **Reranking too few candidates:** if recall@50 is poor, the reranker cannot invent the missing document. Fix retrieval first.
- **Tokenisation mismatch:** error codes split differently at index and query time, destroying exact-match advantage.
- **Stale sparse index** while vectors update, producing inconsistent halves.
- **No abstention path:** always returning top-k even when scores are weak forces the model to answer from irrelevant context.

## Interview follow-ups
**Q1: Why not dense-only with a bigger embedding model?** Exact identifiers, rare terms, and negations remain weak points; BM25 covers them cheaply and measurably.
**Q2: RRF constant 60 — magic?** It dampens the influence of top ranks so agreement across lists matters; tune it on labelled queries if you have them.
**Q3: How many candidates to rerank?** Enough that recall@N plateaus — often 30–100 — balanced against latency budget; measure the recall curve.
**Q4: How do you evaluate hybrid search?** Recall@k for retrieval stages, MRR or nDCG for ranking, and end-to-end answer correctness with citations on a fixed question set.
**Q5: Query is a product SKU. What changes?** Boost lexical weight or route exact-pattern queries to BM25-first; query-type routing beats one global weighting.

## Deep dive — derivations, edge cases and decision rules

BM25 can be read as two saturating mechanisms multiplied together. The term-frequency factor $f(k_1+1)/(f+k_1(1-b+b|d|/\mathrm{avgdl}))$ rises steeply for the first occurrences of a term and then flattens toward $k_1+1$, so the tenth repetition adds far less than the second. Differentiating with respect to $f$ shows the marginal gain falling roughly as $1/f^2$ once $f$ exceeds the length-normalised $k_1$ term, which is the formal reason keyword stuffing has diminishing returns. The inverse document frequency factor rewards rarity across the corpus, so a shared error code outweighs a shared common verb. Length normalisation through $b$ penalises long documents that accumulate term matches by size alone; setting $b=0$ disables that correction and biases toward manuals over concise answers.

Fusion exists because the two score scales are incommensurable: BM25 is unbounded and corpus-dependent, cosine similarity lies in a narrow band, and neither is a calibrated probability of relevance. Reciprocal rank fusion discards magnitudes and sums $1/(k+\mathrm{rank})$, so agreement between lists is rewarded and a single list's enthusiasm is damped by $k$. The derivative with respect to rank, $-1/(k+r)^2$, shows that with $k=60$ the difference between rank $1$ and rank $2$ is tiny compared with $k=1$, meaning RRF mostly rewards being present near the top of both lists rather than winning one list outright. A cross-encoder reranker then applies a learned relevance function to each query-chunk pair, but it can only reorder candidates it receives, so final recall is bounded by candidate recall.

$$
\mathrm{RRF}(d)=\sum_{lists}\frac{1}{k+\mathrm{rank}_{list}(d)}, \qquad \mathrm{recall}_{final}\le\mathrm{recall}_{candidates}
$$

Hypothetical sensitivity analysis: on a labelled set, BM25 recall@50 is $0.84$, dense recall@50 is $0.88$, and their union reaches $0.93$, so fusion has something real to work with. Reranking the fused top $50$ lifts precision@5 from $0.61$ to $0.76$. Cutting candidates to top $10$ before reranking saves latency but caps recall at the fused recall@10 of $0.79$, and precision gains shrink because the right chunk is often absent. Raising candidates to $150$ adds only $0.01$ candidate recall while tripling reranker cost and adding, say, $120$ ms. The operating point is where the candidate-recall curve flattens, found by plotting recall against candidate count per query type. Exact-identifier queries may already saturate with BM25 alone, while paraphrase queries need the dense list, so a single global candidate count is a compromise to revisit with query routing.

Edge cases include tokenisation mismatch, where an error code is indexed as one token and queried as three, destroying the lexical advantage. Negation is another: BM25 rewards documents containing the negated term, and dense models may embed a statement and its negation nearby, leaving the reranker to rescue precision. Stale sparse indexes beside fresh vectors produce results that cite deleted text. Score thresholds for abstention calibrated on one corpus misfire after a corpus or model change. Duplicated chunks from overlap can fill the candidate list with copies of one passage, starving diverse evidence before reranking begins.

Decision rules: apply access and metadata filters inside both retrievers, deduplicate by span before reranking, and log per-stage recall on a stratified query set covering identifiers, paraphrases, misspellings, and unanswerable questions. Start with RRF at $k=60$, retrieve enough candidates that candidate recall plateaus, and tune $k$, candidate count, and any lexical boost only against labelled data. Route exact-pattern queries toward lexical weight when measurements support it. Calibrate an abstention threshold so weak evidence produces a refusal or a clarifying question rather than a confident answer built on irrelevant context, and recalibrate after every index or model change.

### Sources
- Cormack, Clarke and Büttcher, Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods (SIGIR 2009): https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf
- Elasticsearch similarity module documentation: https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-similarity.html

## Cheat sheet
- BM25: exact terms; dense: meaning; reranker: precision on candidates.
- Fuse ranks with RRF: Σ 1/(60 + rank); do not add raw incomparable scores.
- Retrieve 50 + 50, fuse, rerank top 30–50, prompt with top 5–10.
- Apply ACL/metadata filters inside both retrievers.
- Calibrate a no-result threshold; abstaining beats irrelevant context.
- Measure recall per stage to find where losses actually occur.

## Practical checklist
Before launch, build a query set stratified by type: exact identifiers, paraphrases, misspellings, multi-hop questions, and queries with no good answer. Record recall after BM25, after dense retrieval, after fusion, and after reranking, so each stage's contribution is visible rather than inferred from the final score. Check latency separately for the two retrievers, because a slow sparse index and a slow vector index need different fixes. Finally, inspect twenty fused result lists by hand; duplicated chunks, stale versions, and permission-filtered gaps are obvious in raw lists long before they move aggregate metrics.
