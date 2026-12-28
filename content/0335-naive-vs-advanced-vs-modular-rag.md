---
title: Naive vs advanced vs modular RAG
group: Latest — Dec 2026 update
order: 335
---
# Naive vs advanced vs modular RAG

## Definition

Naive RAG is the baseline retrieve-then-generate pipeline: chunk documents, embed, retrieve top-k by similarity, stuff into the prompt, generate. Advanced RAG adds optimisation before and after retrieval — query rewriting, hybrid search, reranking, context compression, citation enforcement. Modular RAG decomposes the pipeline into interchangeable components (routers, retrievers, fusion, generators) that can be composed, swapped and evaluated independently, including non-linear flows where retrieval iterates or routes by query type.

## Intuition

Naive RAG is a vending machine: insert query, receive nearest chunks. Advanced RAG is a good librarian who clarifies your question, checks multiple catalogues, and hands you the best three sources. Modular RAG is the library system itself — catalogues, reference desk, inter-library loans — where each service can be improved or replaced without rebuilding the building. Most production pain comes from skipping the vending-machine baseline measurement and building the library system on faith.

## How it works / Formal theory

Naive pipeline failure modes define the advanced agenda: queries phrased differently from documents (fix: rewriting/HyDE), exact terms missed by dense vectors (fix: hybrid BM25+dense), relevant chunk ranked 15th (fix: reranking), context bloated with near-duplicates (fix: compression/dedup), answers uncited or unfaithful (fix: citation enforcement, groundedness checks). Each addition must earn its latency and cost on evals: recall@k and context precision for retrieval, faithfulness and answer relevance for generation.

Modular design adds routing (small talk → no retrieval; factual → hybrid search; analytical → SQL tool), fusion of multiple retrievers, iterative retrieval (generate, identify gaps, retrieve again), and per-component evals so a regression localises to a module. The cost is engineering surface: more components, more failure modes, more tuning.

```text
naive:    embed(query) -> top-k chunks -> prompt -> answer
advanced: rewrite -> hybrid retrieve -> rerank -> compress -> cite -> answer
modular:  route(query) -> {retriever_i} -> fuse -> rerank -> generate
                        -> verify -> maybe retrieve again
evaluate per stage: recall@k, context precision | faithfulness, relevance
rule: every added stage must show eval gain > its latency/cost
```

## Diagram

```text
+--------------------------------------------------------------------+
| Naive vs advanced vs modular RAG                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Naive = retrieve top-k, generate                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Advanced = rewrite, hybrid, rerank, compress, cite              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Modular = routers, fusion, iteration, per-module evals          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Separate retrieval metrics (recall@k) from generation           |
| (faithfulness)                                                     |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: internal policy Q&A over 40k documents. Naive RAG: recall@5 62%, faithfulness 81%, latency 900ms. Advanced (hybrid search + reranker + query rewriting): recall@5 84%, faithfulness 92%, latency 1.6s, cost +38%. Modular additions (router sending 20% of queries — greetings, account-specific — away from document search; iterative retrieval for multi-part questions): overall task success +5 points, latency for routed-away queries near zero. The team keeps advanced as default, modular routing only, and rejects iterative retrieval for standard queries after evals show +1 point at double latency — reserving it for a "deep research" mode. Numbers hypothetical; staged measurement is the method.

Migration path matters as much as destination: advanced and modular components should slot behind stable interfaces — retriever, reranker, generator — so each can be A/B tested against the incumbent on live traffic slices. Big-bang pipeline rewrites forfeit attribution; staged swaps preserve it and let you roll back the one component that regressed.

## Comparisons & trade-offs

| Generation | Components | Quality ceiling | Latency/cost | Engineering burden |
| --- | --- | --- | --- | --- |
| Naive | Chunk, embed, top-k, generate | Low; baseline | Lowest | Minimal |
| Advanced | + rewrite, hybrid, rerank, compress | High for single-hop QA | +50–100% | Moderate |
| Modular | Routers, fusion, iteration, verification | Highest; multi-hop, mixed sources | Varies by route | High; per-module evals needed |
| Long-context stuffing | Whole corpus in window | Corpus-size bounded | High token cost | Low, until corpus grows |

## Failure modes & traps

- **Skipping the naive baseline:** no measurement to justify advanced/modular complexity.
- **Stage accumulation:** adding rerankers, rewriters and routers without per-stage eval gains.
- **Retrieval/generation confusion:** blaming the model for answers when the right chunk was never retrieved — measure recall separately.
- **Chunking neglect:** sophisticated retrieval over badly chunked documents; garbage units in, garbage out.
- **Latency denial:** five stages each "only 200ms" totalling a 3-second answer users abandon.
- **Modular sprawl:** interchangeable components nobody evaluates individually, so regressions hide.

## Interview follow-ups

**Q1. What distinguishes advanced from modular RAG?** Advanced optimises a linear pipeline's stages; modular makes components interchangeable and flows non-linear — routing, fusion, iteration — with per-module evaluation.

**Q2. What do you build first?** Naive baseline with evals (recall@k, faithfulness), then add stages in order of measured failure: usually hybrid search and reranking first.

**Q3. How do you know a stage earns its place?** Ablation on a labelled query set: quality gain versus latency/cost added. Remove stages that cannot justify themselves.

**Q4. When does modular routing pay?** Mixed query types — chit-chat, factual, analytical, transactional — where one pipeline serves all badly.

**Q5. Naive RAG ever enough?** Small, clean corpora with well-matched queries and low stakes; measure before assuming either way.

## Deep dive — derivations, edge cases and decision rules

Pipeline generations are best understood through a recall ceiling. Let $R_k$ be the probability that at least one chunk sufficient to answer appears in the retrieved top-$k$, and let $F$ be the probability the generator answers faithfully given sufficient context. End-to-end grounded success cannot exceed the product, and in practice sits below it because sufficient chunks can still be buried, contradicted, or truncated:

$$P(\text{grounded answer}) \;\le\; R_k \times F.$$

The inequality disciplines investment: when $R_5 = 0.62$, no prompt engineering that lifts $F$ from $0.9$ to $0.95$ can push success past about $59\%$, while hybrid retrieval lifting $R_5$ to $0.84$ raises the ceiling to roughly $76\%$ at the same $F$. Advanced RAG stages attack $R_k$ and the effective $F$ (cleaner context, citations); modular routing attacks a different term entirely, the fraction of queries that should enter retrieval at all. If a share $s$ of traffic is chit-chat, account lookup, or computation, forcing it through document search caps its success at whatever retrieval does to questions documents cannot answer, so routing gains scale with $s$ and are invisible on a purely factual eval set. Latency composes additively across serial stages while quality gains compose multiplicatively with diminishing returns, which is why each stage needs a marginal-utility-per-millisecond justification.

Second, hypothetical example: a maintenance assistant over equipment manuals starts naive with $R_5=0.58$ and $F=0.88$, ceiling near $51\%$, observed grounded success $47\%$. Adding hybrid search and a reranker lifts $R_5$ to $0.83$ and, through cleaner context, $F$ to $0.92$; ceiling becomes $76\%$ and observed success $71\%$, at latency rising from 0.8 s to 1.5 s. Sensitivity check: doubling $k$ from 5 to 10 in the naive system raises $R_{10}$ only to $0.66$ while the extra near-duplicate chunks drag $F$ down to $0.84$ through distraction, giving a ceiling of $55\%$ — barely better, at higher token cost. The sensitivity contrast is the lesson: widening $k$ buys recall at the price of precision, whereas reranking buys precision at fixed $k$, and the product $R_k F$ reveals which purchase a given corpus actually needs before either is built.

Edge cases: questions whose answer requires synthesising two chunks neither of which is individually sufficient break the single-chunk recall definition, so multi-hop evals need set-recall, not chunk-recall. Near-duplicate documents inflate $R_k$ while crowding out the one updated version, making freshness metadata part of retrieval quality. Access-controlled corpora create a silent ceiling: if ACL filtering removes the sufficient chunk for legitimate users, measured recall on an unrestricted eval set overstates production recall. Parametric knowledge lets the generator answer correctly despite retrieval failure, flattering end-to-end scores and masking a broken retriever until the corpus changes. Finally, abstention behaviour matters: a system that says it does not know when $R_k$ fails may be worth more than one with higher raw success and confident fabrication in the gap.

Decision rules with thresholds:

- If $R_k$ at the production $k$ is below roughly 0.8 on labelled queries, then invest in retrieval stages before any generator or prompt work.
- If $R_k$ exceeds 0.9 but grounded success lags the $R_k F$ ceiling by more than ten points, then attack context assembly, ordering, and citation enforcement instead.
- If more than about 15% of traffic is non-documental, then modular routing earns its complexity; below that, advanced linear RAG is usually enough.
- If a proposed stage adds over 200 ms p95 latency, then require at least a two-point grounded-success gain on the labelled set to keep it.
- If doubling $k$ improves $R_k$ by under three points, then stop widening and fund reranking or chunking fixes.

### Sources

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997)

## Cheat sheet

- Naive = retrieve top-k, generate; the baseline to beat measurably.
- Advanced = rewrite, hybrid, rerank, compress, cite.
- Modular = routers, fusion, iteration, per-module evals.
- Separate retrieval metrics (recall@k) from generation (faithfulness).
- Every stage must earn its latency on ablation evals.

Corpus quality bounds all three generations: stale, duplicated or access-mislabelled documents defeat any pipeline sophistication. Budget for ingestion hygiene — deduplication, freshness, metadata and ACL correctness — as a first-class component, evaluated like retrieval itself. Document the chosen generation per use case; different products in one company legitimately sit at different generations.
