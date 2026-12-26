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

## Cheat sheet

- Evaluate on your corpus/queries; leaderboards are hints, not verdicts.
- Check prefixes, normalisation, distance metric against training.
- Storage = chunks × dims × bytes; quantisation/truncation are levers.
- Segment evals by language and query type; include hard negatives.
- Model change = corpus migration; version and A/B it.

Embedding drift monitoring belongs in production: query distribution shifts, new product vocabulary arrives, and recall decays silently. Periodic re-evaluation on fresh labelled samples, plus tracking retrieval score distributions, catches decay before answer quality complaints do. Document the chosen model, prefixes and metric in the index metadata so future migrations start from facts, not archaeology.
