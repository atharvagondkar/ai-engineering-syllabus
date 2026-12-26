---
title: ANN indexes: HNSW, IVF, PQ and vector quantisation
group: Latest — Dec 2026 update
order: 341
---
# ANN indexes: HNSW, IVF, PQ and vector quantisation

## Definition

Approximate nearest neighbour (ANN) indexes find vectors close to a query without scanning every vector, trading a small recall loss for orders-of-magnitude speed. HNSW builds a navigable small-world graph; IVF partitions vectors into clusters and searches only nearby clusters; product quantisation (PQ) compresses vectors into short codes for memory efficiency; scalar and binary quantisation reduce per-dimension precision, typically with rescoring of top candidates at full precision.

## Intuition

Finding a friend in a city: exact search knocks on every door. HNSW is a road network — highways between distant neighbourhoods, streets within them — letting you zoom from city scale to the right door in few hops. IVF divides the city into districts and searches only the few districts nearest your target. Quantisation is describing each address approximately — "near the river, north side" — enough to shortlist, then verifying exact addresses for finalists.

## How it works / Formal theory

**HNSW:** layered graph; upper layers sparse with long links, bottom layer dense. Parameters: M (links per node, commonly 16–32; higher = better recall, more memory), efConstruction (build-time search width), efSearch (query-time width; higher = recall up, latency up). **IVF:** k-means partitions into nlist clusters; query probes nprobe nearest clusters — recall rises with nprobe, latency with it. IVF-PQ combines partitioning with PQ compression for very large corpora.

**Quantisation:** scalar quantisation float32→int8 gives 4× compression with small recall loss; binary quantisation gives 32× with larger loss, viable with oversampling and rescoring; PQ splits vectors into subvectors each coded by a codebook centroid. Rescoring pattern: retrieve 4–10× candidates with compressed vectors, rescore with full-precision vectors stored on disk or in RAM.

```text
memory = N x dims x bytes: 100M x 1024 x 4B = 410GB float32
  int8 -> 102GB; binary -> 13GB (+ full vectors for rescoring if kept)
HNSW recall/latency knob: efSearch (query), M (memory/recall), efConstruction (build)
IVF knob: nprobe/nlist fraction searched
evaluate: recall@10 vs exact search, p95 latency, memory — plot the curve, pick the knee
```

## Diagram

```text
+--------------------------------------------------------------------+
| ANN indexes: HNSW, IVF, PQ and vector quantisation                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. HNSW graph: M connectivity, efSearch recall/latency knob        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. IVF: search nprobe of nlist clusters                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. int8 = 4x smaller, binary = 32x                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Always measure recall vs exact ground truth                     |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: 50M chunks, 1024 dims. Exact float32 storage 205GB — too much RAM. HNSW with int8 scalar quantisation and rescoring: index ~55GB, recall@10 97% of exact, p95 latency 18ms at efSearch=100. Raising efSearch to 200: recall 98.5%, latency 31ms — chosen for a quality tier, not the default. Binary quantisation variant: 8GB index, recall@10 93% after rescoring top-100 — adopted for a cost-sensitive archive search. IVF-PQ alternative reaches similar recall with slower build and trickier incremental updates; HNSW wins on update behaviour for this workload. All figures hypothetical; the curve-plotting method is the deliverable.

## Comparisons & trade-offs

| Index | Recall/latency | Memory | Updates | Best for |
| --- | --- | --- | --- | --- |
| HNSW | Excellent both | High (graph + vectors) | Good incremental inserts | Default up to ~100M vectors |
| IVF (flat) | Tunable via nprobe | Vectors only | Rebalance clusters periodically | Large corpora, batch builds |
| IVF-PQ | Good, compressed | Very low | Rebuild/retrain codebooks | Billion-scale, memory-bound |
| Scalar quantisation + rescore | Small recall loss | 4× smaller | Easy | RAM reduction, low risk |
| Binary quantisation + rescore | Larger loss, oversample | 32× smaller | Easy | Massive corpora, cost tiers |
| Exact flat | Perfect recall | Full vectors, slow scan | Trivial | Small corpora (<~1M), ground truth |

## Failure modes & traps

- **Tuning without ground truth:** no exact-search recall baseline, so "fast" hides silent recall collapse.
- **efSearch folklore:** copying parameters from blogs instead of plotting recall–latency on your data.
- **Memory amnesia:** graph overhead and metadata forgotten in capacity planning.
- **Quantisation without rescoring:** binary codes used as final scores where precision matters.
- **Update blindness:** index chosen for build speed, then incremental inserts/deletes degrade it.
- **Filter interaction:** metadata filters applied after ANN returning too few results — filter-aware search needed.

## Interview follow-ups

**Q1. HNSW or IVF?** HNSW default for recall/latency and incremental updates at moderate scale; IVF/IVF-PQ when memory or billion-scale economics dominate and batch rebuilds are acceptable.

**Q2. What do M and efSearch control?** M: graph connectivity — recall and memory. efSearch: query-time exploration width — recall versus latency, tunable per query/tier.

**Q3. How does quantisation keep quality?** Oversample candidates with compressed vectors, rescore finalists at full precision; measure recall against exact search.

**Q4. How do you tune an ANN index?** Plot recall@k vs p95 latency vs memory on representative data; pick the knee for your tier; re-tune as corpus grows.

**Q5. When is exact search right?** Small corpora, ground-truth generation for evals, and high-stakes niches where recall loss is unacceptable and scan cost is affordable.

## Cheat sheet

- HNSW graph: M connectivity, efSearch recall/latency knob.
- IVF: search nprobe of nlist clusters; PQ compresses vectors.
- int8 = 4× smaller, binary = 32×; rescore finalists full-precision.
- Always measure recall vs exact ground truth.
- Plot recall–latency–memory; choose the knee per tier.

Index build time and rebuild strategy belong in capacity plans: a graph that takes six hours to build needs blue-green index swaps for model or parameter changes, while incremental-friendly setups can roll changes gradually. Decide the swap mechanism before the corpus outgrows the maintenance window. Benchmark with production-like filters and concurrency, not single-threaded unfiltered queries, or the chosen parameters will disappoint under real load.
