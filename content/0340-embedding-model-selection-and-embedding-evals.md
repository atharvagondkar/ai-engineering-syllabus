---
title: Embedding model selection and embedding evals
group: Latest — Dec 2026 update
order: 340
---
# Embedding model selection and embedding evals

## Definition

Embedding model selection chooses the model that maps queries and passages into a vector space where relevance becomes geometric closeness. Selection variables include dimensions, context length, multilingual and domain fit, asymmetric query/passage encoding, Matryoshka truncation support, latency and cost. Embedding evaluation measures retrieval quality on your corpus and query distribution — labelled query–passage pairs scored by recall@k, MRR and nDCG — rather than trusting public leaderboard rankings.

## Intuition

Choosing a map projection: every projection distorts something, and the right choice depends on whether you navigate oceans or city streets. Public benchmarks are other people's journeys. An embedding model that tops English web-search leaderboards may handle your Hindi-English support tickets, legal clauses or product codes poorly. Your corpus, your queries, your measurement.

## How it works / Formal theory

Key mechanics: bi-encoders embed query and passage independently (fast, precomputable); some models use distinct query/passage prefixes or instructions — using the wrong prefix silently degrades quality. Dimensions trade storage/latency against fidelity: 384–768 dims often suffice, 1536–3072 for maximum quality; Matryoshka-trained models allow truncating vectors (for example 1536→512) with graceful degradation, enabling tiered storage. Normalisation and distance metric (cosine vs dot product) must match model training.

Domain fit dominates: legal, medical, code and multilingual content each favour different models; fine-tuning embeddings on in-domain pairs is an option when generic models plateau. Evaluation protocol: build labelled pairs from real queries and judged passages (including hard negatives — plausible but wrong passages), measure recall@k/MRR/nDCG per candidate model, segment by language and query type, and account total cost: embedding ingestion, index storage, query latency.

```text
storage = chunks x dims x bytes_per_dim (float32=4, int8=1, binary=1/8)
e.g. 10M chunks x 1024 dims x 4B = 41GB; int8 -> 10GB; 512 dims int8 -> 5GB
eval: recall@5/10, MRR, nDCG@10 on labelled pairs, segmented by language/type
check: query/passage prefixes, normalisation, metric match training
bake-off: 3 candidate models, same chunking/index, decide on quality per rupee
```

Changing embedding models means re-embedding the corpus and rebuilding indexes — a migration to plan, version and A/B test, not a config flip.

## Diagram

```text
+--------------------------------------------------------------------+
| Embedding model selection and embedding evals                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Evaluate on your corpus/queries                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Check prefixes, normalisation, distance metric against training |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Storage = chunks x dims x bytes                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Segment evals by language and query type                        |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example

Hypothetical: bake-off for a bilingual support corpus (English/Hindi, 2M chunks). Model A (leaderboard favourite, 1536 dims): recall@10 84% English, 61% Hindi. Model B (multilingual, 1024 dims): 82% English, 79% Hindi. Model C (small, 384 dims): 76%/70% at one-fifth storage. Weighted by actual traffic (60% English, 40% Hindi), B wins overall; Matryoshka truncation of B to 512 dims loses 0.8 points and halves storage — adopted. Fine-tuning B on 20k in-domain pairs later adds 3 points on product-specific queries. Total cost comparison includes re-embedding 2M chunks and index memory, not just API price per token.

Query-side caching and batching also belong in the cost model: repeated or near-duplicate queries can reuse embeddings, and ingestion embedding should batch aggressively to use provider throughput. These operational details often separate two models whose headline quality is identical but whose monthly bills differ by multiples.

## Comparisons & trade-offs

| Factor | Smaller model/dims | Larger model/dims |
| --- | --- | --- |
| Storage/index memory | Low; fits RAM easily | High; quantisation/sharding sooner |
| Query latency | Faster ANN search | Slower, more bandwidth |
| Retrieval quality | May miss nuance/domain terms | Higher ceiling, not guaranteed per domain |
| Multilingual fit | Varies; check per language | Varies; size ≠ language coverage |
| Ingestion cost | Cheaper re-embedding | Migration costlier |
| Truncation options | Matryoshka if trained | Tiered precision possible |

## Failure modes & traps

- **Leaderboard shopping:** choosing by public benchmarks unlike your corpus/language mix.
- **Prefix/instruction errors:** embedding queries without the model's required query prefix.
- **Metric mismatch:** cosine where the model trained for dot product on unnormalised vectors.
- **English-only evaluation:** multilingual traffic unmeasured until users complain.
- **No hard negatives:** eval pairs too easy; every model scores 95% and nothing is decided.
- **Ignoring migration cost:** model switch requiring full re-embedding treated as free.

## Interview follow-ups

**Q1. How do you select an embedding model?** Bake-off on labelled in-domain pairs, segmented by language/query type, scoring recall/MRR/nDCG against total cost including storage and migration.

**Q2. More dimensions always better?** No: diminishing returns, storage/latency costs, and domain fit often dominate. Matryoshka truncation lets you tune the point empirically.

**Q3. What is asymmetric encoding?** Different treatment for queries vs passages (prefixes/instructions), reflecting their different length and role; must match model training.

**Q4. When fine-tune embeddings?** When generic models plateau on domain vocabulary and you have labelled pairs; measure gain against re-embedding and maintenance cost.

**Q5. How do you build the eval set?** Real queries, judged relevant passages, hard negatives, language/type segments; refresh as distribution shifts.

## Deep dive — derivations, edge cases and decision rules

Recall is a set-overlap statistic, not a probability that an answer is right. For query $q$ with relevant set $R_q$ and retrieved set $S_k$ of size $k$, $\mathrm{Recall@k}=|R_q\cap S_k|/|R_q|$, whereas precision divides by $k$ and MRR uses only the first relevant rank. When $|R_q|$ is one, each query scores 0 or 1, so averaging 200 queries gives standard error near $\sqrt{p(1-p)/200}$, about 3.5 points at $p=0.5$. Model gaps below roughly two standard errors are noise unless queries are paired and a paired test is used. Graded relevance needs nDCG, whose discount makes rank 1 worth far more than rank 10:

$$\mathrm{nDCG@k}=\frac{\sum_{i=1}^{k}(2^{rel_i}-1)/\log_2(i+1)}{\sum_{i=1}^{k}(2^{rel_i^*}-1)/\log_2(i+1)}$$

where $rel_i^*$ is the ideal ordering. Storage and scan bandwidth scale as $Ndb$ for $N$ chunks, dimension $d$ and $b$ bytes, so doubling $d$ doubles memory even if recall gains one point. Matryoshka truncation changes $d$ after encoding; ordinary truncation does not, because coordinates were not ordered by importance during training. Query encoding cost also matters at high QPS: a model twice as slow to embed queries can dominate p95 even with a smaller index.

**Second hypothetical (labelled, distinct):** a legal corpus has 400 judged queries, 25% code-heavy. Model X scores recall@10 0.88 overall and 0.70 on codes, implying 0.94 elsewhere; model Y scores 0.86 overall and 0.84 on codes, implying about 0.87 elsewhere. If code queries rise to 50% of traffic, X falls to $0.5(0.94)+0.5(0.70)=0.82$ while Y becomes $0.5(0.87)+0.5(0.84)=0.855$, reversing the ranking without either model changing. Sensitivity: at 800 queries the standard error shrinks by $\sqrt{2}$ versus 400, so a 1.5-point paired gap may become actionable; at 100 queries it should not trigger costly re-embedding. Weighting segments by revenue or risk rather than traffic can reverse the choice again, so weights must be declared before seeing results.

Edge cases include near-duplicate gold passages inflating recall, answers spanning two chunks so neither alone is judged relevant, and instruction prefixes applied at indexing but not query time. Long passages can win by containing more terms while diluting the exact clause, and multilingual tokenisation may truncate a passage earlier than its English twin. Identifier-heavy text often needs lexical retrieval because embeddings smooth over digits that carry all the meaning. Score distributions also shift with corpus growth, so a fixed similarity threshold calibrated on 10,000 chunks misbehaves at ten million.

Decision rules: if the paired recall@10 gap is under 2 points and its interval crosses zero, then choose on cost, latency and licence. If any segment above 15% of traffic trails the aggregate by over 8 points, then require a segment fix or hybrid retrieval before launch. If halving dimension loses under 0.5 points, then adopt the smaller index and spend saved memory on rescoring. If exact identifiers drive failures, then add BM25 or grep instead of a larger embedding model. If re-embedding cost exceeds a month of serving savings, then defer migration to a scheduled rebuild.

A subtler derivation concerns pooling judgements. If assessors label only pooled top results from candidate systems, unpooled relevant passages are treated as irrelevant, biasing recall against a new model that finds different material. Pool depth should cover every candidate's top $k$, and residual unjudged rate should be reported beside recall. Likewise, chunking is a confounder: changing chunk size changes $|R_q|$ and gold mapping, so model bake-offs must freeze chunking, index parameters and $k$, or attribute gains to the pipeline rather than the encoder. Finally, normalisation interacts with quantisation: int8 codes of unit vectors preserve cosine ranking better than codes of vectors with wide magnitude spread, so evaluate the exact stored representation, not the float original. A model winning in float32 can lose after binary quantisation if its information is spread thinly across coordinates rather than concentrated in signs. Report the full operating point — dimension, precision, index, latency and segment scores — because that bundle, not the model name, is what production actually runs.

### Sources
- [MTEB: Massive Text Embedding Benchmark](https://arxiv.org/abs/2210.07316)
- [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147)

## Cheat sheet

- Evaluate on your corpus/queries; leaderboards are hints, not verdicts.
- Check prefixes, normalisation, distance metric against training.
- Storage = chunks × dims × bytes; quantisation/truncation are levers.
- Segment evals by language and query type; include hard negatives.
- Model change = corpus migration; version and A/B it.

Embedding drift monitoring belongs in production: query distribution shifts, new product vocabulary arrives, and recall decays silently. Periodic re-evaluation on fresh labelled samples, plus tracking retrieval score distributions, catches decay before answer quality complaints do. Document the chosen model, prefixes and metric in the index metadata so future migrations start from facts, not archaeology.
