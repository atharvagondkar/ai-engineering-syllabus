---
title: 'Diversity-aware candidate selection before reranking: near-duplicate clustering, MMR, and per-document/per-source caps'
group: Latest — Dec 2026 update
order: 535
---

# Diversity-aware candidate selection before reranking: near-duplicate clustering, MMR, and per-document/per-source caps

> Advanced RAG hybrid search · AI Engineering

## Definition

Diversity-aware candidate selection is the stage between hybrid fusion and reranking that chooses which candidates earn a slot in the rerank pool, optimising for coverage rather than fused score alone. Its tools are near-duplicate clustering (grouping copies of the same passage via shingle/MinHash signatures or embedding clusters), maximal marginal relevance (MMR, which greedily selects the candidate maximising relevance minus similarity to already-selected candidates), and hard per-document and per-source caps. The problem it solves is pool starvation: in enterprise corpora the fused BM25+dense top-50 routinely fills with five copies of one resolved ticket, three versions of one manual section and near-identical wiki mirrors, while the authoritative passage sits at fused rank 63. The cross-encoder then perfectly orders a pool that never contained the answer — a recall failure that no rerank depth, model size or prompt can repair downstream.

> Evidence note: seed post by Sujan Kumar Reddy Vuyyuru, 2026-12-27 (hybrid BM25+dense, RRF, rerank, dedupe); creator claims author-claimed/unverified. Hypothetical numbers labelled.

## Intuition

Retrieval scores measure similarity to the query; they do not measure information gain over what you already have. The second copy of a passage adds almost no information but scores almost as highly as the first, so a pure top-k pool is systematically redundant — and redundancy is worst exactly where corpora are messiest, which is where enterprise support corpora live. Think of the rerank pool as a fixed budget of attention: every duplicate slot is a distinct source not examined. Diversity selection spends that budget on coverage. The subtlety is that duplicates are not always worthless — agreement across independent sources is evidence, and the freshest or most authoritative copy is the one to cite — so the goal is not deleting copies blindly but keeping one well-chosen representative per cluster and letting distinct evidence compete for the remaining slots.

## How it works / Formal framework

- **Cluster near-duplicates, elect a representative.** Index-time clustering assigns cluster ids via MinHash/shingle signatures for near-exact copies or embedding similarity for paraphrased copies; query-time clustering over the fused pool is simpler but pays latency per query and cannot reuse work. Elect the representative by authority and freshness (current manual over ticket copy), keep cluster size as a signal, and cite the representative.
- **MMR for soft diversity.** Greedy selection with score $\lambda \cdot \text{rel}(d) - (1-\lambda) \cdot \max_{s \in S} \text{sim}(d, s)$. Lambda near 1 is pure relevance; lower lambda buys diversity at measurable relevance cost. Tune lambda on labelled queries per query class — identifier queries want relevance, exploratory questions want coverage. MMR is $O(\text{pool} \times \text{selected})$ similarity computations; bound the pool or precompute embeddings.
- **Caps for hard guarantees.** Per-document cap (at most 2 chunks from one manual), per-source cap (at most 40% of pool from tickets) and per-cluster cap of 1 are simple, predictable and auditable. Caps and MMR compose: caps enforce floors of coverage, MMR orders within them. Caps are also the safer hot-path choice when MMR latency is unaffordable.
- **Placement in the pipeline is fixed by logic.** ACL filtering first (diversifying an unauthorized pool wastes slots and leaks counts), then BM25+dense fusion (RRF or weighted/convex), then diversity selection, then cross-encoder rerank, then context packing. Reranking before dedupe spends the expensive model on copies; diversifying before fusion has no fused relevance to trade against.
- **Evaluate coverage, not just recall.** Report Recall@k and nDCG alongside duplicate share of pool, distinct sources per answer, gold-passage survival through selection, and citation source mix — sliced by query class. A diversity stage that raises distinct-source coverage while holding recall is working; one that raises coverage by evicting gold passages is not, and only the sliced eval tells them apart.

$$ \text{MMR}(d) = \lambda \cdot \text{rel}(d) - (1-\lambda) \cdot \max_{s \in S} \text{sim}(d,s) \qquad \text{pool budget} = \text{distinct evidence examined, not copies} $$

Implementation order: instrument first (duplicate share of the current fused pool is usually the convincing number), then cluster dedupe with representative election, then caps, then MMR only if the eval shows residual redundancy. Each step behind the labelled slice eval, because diversity bought by evicting the gold passage is a recall regression wearing a coverage costume.

## Diagram

```text
BM25 pool ----+
              +--> RRF / weighted fusion --> fused top-100
Dense pool ---+                                   |
                                        ACL filter already applied
                                                  v
                              Near-duplicate clusters (keep 1 rep:
                              most authoritative / freshest)
                                                  v
                              Per-document cap 2 · per-source cap
                                                  v
                              MMR selection (lambda tuned per slice)
                                                  v
                              Diverse pool top-50 -> cross-encoder
                              rerank -> context packing -> cited answer
```

## Worked example

Hypothetical numbers, labelled as such: a fused top-100 for an error-code query contains 38 chunks from 6 near-duplicate ticket clusters, 22 from two manual versions, and the current manual section at rank 63 — outside the rerank top-50. After cluster dedupe (one representative each), per-document cap 2 and MMR with lambda 0.7, duplicate share falls from a hypothetical 41% to 6%, distinct sources in the pool rise from 9 to 27, the manual section enters at pool rank 11 and reranks to 2, and identifier-slice Recall@10 rises from 0.71 to 0.84 with paraphrase nDCG flat. Numbers invented; pool starvation and its repair are the lesson.

## Comparisons & trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Pure fused top-k | Clean, deduplicated corpus | Messy enterprise corpus; duplicates starve pool |
| Cluster dedupe only | Near-exact copies dominate | Paraphrased redundancy survives |
| Caps only | Predictable, cheap, auditable | Crude; may evict genuinely distinct chunks of one doc |
| MMR | Graded relevance/diversity trade-off | Latency, lambda tuning, embedding quality dependence |

## Traps

- Diversifying before ACL filtering — restricted duplicates consume slots and leak existence via counts.
- Reranking first and deduping after, paying cross-encoder cost on copies.
- Keeping the highest-scored duplicate instead of the most authoritative/freshest representative to cite.
- Tuning lambda on aggregate metrics; identifier and exploratory slices want different values.
- Reporting coverage gains without gold-passage survival — diversity that evicts answers is a regression.

## Follow-ups

**1. Index-time or query-time clustering?** Index-time cluster ids reuse work and enable representative election with authority metadata; query-time is simpler for small pools but pays per query and misses cross-pool duplicates.

**2. Caps or MMR?** Caps for hard, auditable coverage floors and hot paths; MMR when redundancy is graded and latency budget allows. They compose.

**3. Does dedupe lose corroboration signal?** Keep cluster size and source mix as features; cite the representative, but agreement across independent sources can still inform confidence.

**4. How does this interact with RRF scores?** Diversify the fused list using fused relevance as MMR's relevance term; pass original scores through to the reranker rather than replacing them.

**5. What breaks at scale?** Shard-local pools each return their own copies; enforce caps at merge with per-shard oversampling, and bound MMR pool size for p95 latency.

## Mastery check

Take a fused top-100 from a real or synthetic corpus, measure duplicate share and distinct sources, apply cluster dedupe plus cap 2 per document plus MMR lambda 0.7, and report gold-passage survival and slice Recall@k before and after.

## Sources

- Seed post, Sujan Kumar Reddy Vuyyuru, 2026-12-27 — https://lnkd.in/p/duFyEhSJ (author-claimed/unverified)
- Carbonell & Goldstein, The Use of MMR, Diversity-Based Reranking for Reordering Documents, SIGIR 1998 — https://doi.org/10.1145/290941.291025
- Cormack, Clarke & Büttcher, Reciprocal Rank Fusion, SIGIR 2009 — https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf
- Bruch, Gai & Ingber, An Analysis of Fusion Functions for Hybrid Retrieval, ACM TOIS 2023 — https://ar5iv.labs.arxiv.org/html/2210.11934
