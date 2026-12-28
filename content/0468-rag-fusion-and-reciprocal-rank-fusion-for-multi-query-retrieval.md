---
title: RAG fusion and reciprocal-rank fusion for multi-query retrieval
group: Latest — Dec 2026 update
order: 468
---
# RAG fusion and reciprocal-rank fusion for multi-query retrieval

> L4. RAG & retrieval engineering (2026)

## Definition

RAG fusion is a retrieval strategy that expands one user query into several variants — paraphrases, sub-questions from decomposition, a broader step-back question, or a hypothetical answer document (HyDE) — retrieves documents for each variant, and merges the resulting ranked lists into one. Reciprocal-rank fusion (RRF) is the standard merging rule: a document's score is the sum, over every list it appears in, of the reciprocal of its rank, damped by a constant. The fused list is then typically reranked before passages are passed to the generator. Fusion trades extra retrieval calls, tokens and latency for higher recall when a single query phrasing misses relevant material.

## Intuition

A single query is one guess at how the answer's documents are worded. Users ask vaguely, use different vocabulary from the corpus, or pack several sub-questions into one sentence; embedding similarity and keyword matching each fail on different subsets. Generating several variants is like asking the library catalogue the same question five ways: each list is noisy, but documents that several variants independently rank highly are probably genuinely relevant, while documents unique to one variant add recall. RRF's intuition is that ranks are comparable across lists even when raw scores are not — a cosine similarity of 0.81 and a BM25 score of 14.2 cannot be averaged meaningfully, but "ranked 2nd" means the same thing in both. Summing reciprocals rewards consistent high placement and gives diminishing credit for low ranks.

## How it works / Formal theory

For document $d$ appearing in ranked lists $L_1, \dots, L_m$ at ranks $r_i(d)$ (starting at 1, absent meaning no contribution), reciprocal-rank fusion scores

$$ \mathrm{RRF}(d) = \sum_{i=1}^{m} \frac{1}{k + r_i(d)} $$

where $k$ is a damping constant, conventionally 60 in the original formulation. The constant controls how much top ranks dominate: with $k = 60$, the difference between rank 1 and rank 2 is $1/61 - 1/62 \approx 0.00026$, while with small $k$ such as 1, rank 1 contributes $1/2$ against rank 2's $1/3$, so a single list's top hit can outweigh broad agreement. Larger $k$ flattens the curve and rewards appearing in many lists; smaller $k$ rewards being first somewhere. Tuning $k$ and the number of variants is an empirical question answered on a labelled query set, measuring recall at the cutoff passed to the reranker or generator.

Query variants come in families. Multi-query paraphrasing rewords the same intent. Decomposition splits a compound question into sub-questions, each retrieving its own evidence. Step-back prompting asks a more general question whose documents supply principles the specific question needs. HyDE generates a hypothetical answer passage and embeds that, on the theory that a fake answer is closer in embedding space to real answers than the question is. Variants can be retrieved with hybrid search (dense plus sparse) per variant, fused with RRF, deduplicated, and reranked with a cross-encoder over the fused top candidates. Costs scale roughly linearly in variant count for retrieval and embedding, plus the generation tokens for producing variants or hypothetical documents; latency can be contained by issuing retrievals in parallel, so wall-clock cost is closer to the slowest variant than the sum, though total compute and spend still grow.

## Diagram

```text
User query
   |
   +-- paraphrase 1 ----> retrieve --> ranked list A --+
   +-- paraphrase 2 ----> retrieve --> ranked list B --+
   +-- sub-question 1 --> retrieve --> ranked list C --+--> RRF merge
   +-- step-back -------> retrieve --> ranked list D --+    sum 1/(k+rank)
   +-- HyDE document ---> retrieve --> ranked list E --+
                                                              |
                                              dedupe -> rerank -> top passages
                                                              |
                                                         generator
```

## Worked example

Take a hypothetical fused ranking with $k = 60$ and three variant lists. Document X ranks 1st, 4th and 2nd; document Y ranks 2nd in one list and is absent elsewhere; document Z ranks 10th in all three lists. Then $\mathrm{RRF}(X) = 1/61 + 1/64 + 1/62 \approx 0.0481$, $\mathrm{RRF}(Y) = 1/62 \approx 0.0161$, and $\mathrm{RRF}(Z) = 3/70 \approx 0.0429$. X wins through consistent high placement, Z's broad but mediocre agreement beats Y's single strong showing, and Y may still survive into a reranker's candidate pool if the pool is deep enough. Now suppose, hypothetically, an evaluation over 300 labelled queries shows single-query hybrid search achieving recall@20 of 0.78, while four-variant fusion reaches 0.86 at the same cutoff, with answer quality improving only where the extra recalled documents contained the missing evidence. The cost side might be four embedding calls and four searches per query plus a small generation for variants; at a hypothetical USD 0.002 of extra compute per query and 100,000 queries a day, that is USD 200 a day for the recall gain — a trade worth making for high-value queries and not for autocomplete-style traffic. These figures are illustrative, not measured.

## Comparisons & trade-offs

| Approach | Recall effect | Cost and latency | Prefer when |
|---|---|---|---|
| Single-query dense search | Baseline; misses vocabulary mismatch | Lowest | Simple, well-phrased queries |
| Single-query hybrid (dense + BM25, RRF) | Better on exact terms and names | One extra sparse search | Default production baseline |
| Multi-query fusion | Higher recall on vague or compound queries | Variant generation plus parallel searches | Recall is the measured bottleneck |
| Decomposition | Finds evidence for each sub-question | More variants; needs synthesis care | Multi-hop, compound questions |
| HyDE | Bridges question–answer wording gap | One generation per query; hallucination risk in the fake answer | Sparse or terse user queries |
| Reranking alone | Improves precision of existing candidates | Cross-encoder over candidates | Candidates already contain the answer |

## Failure modes & traps

Fusion cannot fix a corpus that lacks the answer, and it can dilute precision: every variant adds its own false positives, so without reranking the generator receives more noise, longer contexts and higher cost. Variant generation can drift — paraphrases that change intent, decomposition into sub-questions the user never asked, a HyDE passage that hallucinates specifics and retrieves documents matching the hallucination. RRF-specific traps include fusing lists of very different quality with equal weight, choosing $k$ by folklore instead of measurement, and forgetting deduplication so the same chunk fills the context repeatedly. Evaluation traps are common: reporting recall gains at a cutoff deeper than what the generator actually receives, comparing fusion against a weak single-query baseline rather than tuned hybrid search, and ignoring latency percentiles and per-query cost. Finally, fusion multiplies downstream load; a retrieval tier sized for one search per query may buckle at five, turning a quality improvement into an availability incident.

## Interview follow-ups

**1. Why fuse ranks instead of scores?** Because scores from different retrievers and queries are on incomparable scales, while ranks are scale-free; RRF needs no score calibration and is robust to outliers.

**2. What does the constant $k$ control?** How sharply top ranks dominate. Small $k$ rewards being first in one list; large $k$ flattens contributions and rewards appearing across many lists. Tune it on labelled queries.

**3. When does fusion beat single-query hybrid search?** When queries are vague, compound or vocabulary-mismatched and measured recall is the bottleneck; if hybrid recall is already high, reranking or better chunking usually pays more.

**4. How do you measure whether fusion helps answers, not just retrieval?** Track recall at the generator's actual cutoff, then end-to-end answer quality on labelled questions, alongside latency percentiles and cost per query, against the tuned hybrid baseline.

**5. What are HyDE's risks?** The hypothetical answer can hallucinate entities or specifics, retrieving documents that match the fabrication; mitigate by using it as one variant among several and reranking.

## Mastery check

- Implement RRF and verify it on a hand-computed three-list example.
- Explain the effect of $k$ and design an experiment to tune $k$ and variant count.
- Compare multi-query, decomposition, step-back and HyDE for a query type you specify.
- State the latency and cost budget under which fusion is worth enabling, and for which traffic.

## Sources

- Source: Kalyan KS — https://www.linkedin.com/posts/kalyanksnlp_%F0%9D%90%91%F0%9D%90%80%F0%9D%90%86-%F0%9D%90%85%F0%9D%90%AB%F0%9D%90%A8%F0%9D%90%A6-%F0%9D%90%92%F0%9D%90%9C%F0%9D%90%AB%F0%9D%90%9A%F0%9D%90%AD%F0%9D%90%9C%F0%9D%90%A1-activity-7457299773704785921-F_7R
