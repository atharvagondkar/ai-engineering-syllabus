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

## Deep dive — derivations, edge cases and decision rules

HNSW assigns each node a maximum layer $l$ by repeated coin flips: with normalisation $m_L=1/\ln M$, $P(l\ge L)=\exp(-L/m_L)=M^{-L}$ for integer $L\ge1$, so expected nodes reaching layer 1 are $N/M$, layer 2 are $N/M^2$, and maximum layer is $O(\log_M N)$. For $N=10^8$ and $M=16$, expected counts are 6.25 million, 390,625 and about 24,414 at layers 1, 2 and 3, explaining why upper layers are cheap highways. Search descends greedily, then runs best-first search of width $ef$ at layer 0; work is roughly $O(ef\cdot M)$ distance evaluations per layer visited, not $O(N)$, provided navigability holds. IVF instead scans $nprobe/nlist$ of vectors on average, so latency is near-linear in that fraction while recall depends on whether true neighbours share probed Voronoi cells. Cluster imbalance breaks the average: one giant cell makes some queries scan far more than $N/nlist$.

Product quantisation splits a $d$-dimensional vector into $m$ subvectors, each replaced by one of $K=256$ centroids, giving an $m$-byte code and compression $4d/m$ against float32. Distortion adds across subspaces, and asymmetric distance keeps the query unquantised:

$$D=\mathbb{E}\|x-\hat{x}\|^2=\sum_{j=1}^{m}\mathbb{E}\|x_j-c_{j,a_j(x)}\|^2,\qquad \hat{d}(q,x)^2=\sum_{j=1}^{m}\|q_j-c_{j,a_j(x)}\|^2$$

A lookup table of $mK$ sub-distances makes each code cheap to score. Raising $m$ lowers distortion but linearly raises code size and table work; optimised PQ first rotates the space so variance spreads evenly across subspaces.

**Second hypothetical (labelled, distinct):** 200 million vectors at $d=768$ need 614 GB in float32, 154 GB as int8, or 6.4 GB with PQ $m=32$ bytes plus IDs and overhead. If PQ recall@10 is 0.91 and rescoring top 200 with int8 vectors on SSD lifts it to 0.975, the design trades disk reads for RAM. Sensitivity: halving $m$ to 16 saves only 3.2 GB yet may drop pre-rescore recall enough that true neighbours leave the top 200, after which rescoring cannot recover them; doubling $efSearch$ buys recall more predictably than doubling $M$, but pays on every query rather than in memory. At 5,000 QPS, an extra 2 ms per query is ten core-seconds per second, so recall knobs are also fleet-size knobs.

Edge cases are duplicate clusters forming graph hubs, deletions leaving stale edges, filtered search where most neighbours fail the predicate, and distribution shift staling PQ codebooks or IVF centroids. Cosine indexes on unnormalised vectors silently rank by magnitude. Very large $k$ needs $ef\ge k$ in many implementations, and concurrent inserts during benchmarking flatter or wreck latency depending on locking.

Decision rules: if $N<1$ million and latency allows a scan, then use exact search and keep it as ground truth. If recall@10 is below 0.95 at target p95, then raise $efSearch$ first and $M$ only at rebuild. If RAM binds and rescore storage exists, then use PQ or binary codes with at least 10x oversampling. If filters admit under 1% of vectors, then use filter-aware traversal or partition by the filter key. If churn exceeds about 5% daily, then prefer incremental HNSW inserts over IVF retraining.

Construction cost also separates the families. HNSW insertion performs a search per node, so build time grows near $N\log N$ with a constant set by $efConstruction$ and $M$; rebuilding after an embedding change is therefore a planned batch job, not an afterthought. IVF training runs k-means over a sample, cheap relative to assignment of all vectors, but rebalancing after drift can move many vectors between lists. PQ codebook training needs enough sample vectors per centroid — a common floor is tens of thousands for $K=256$ — otherwise centroids fit noise. Memory accounting must include IDs, payload pointers, graph edges at $2M$ links per node on layer 0 in many implementations, and allocator overhead; headline code size routinely understates resident memory by 30% or more. Benchmarks should therefore report bytes per vector measured from process RSS, recall against exact neighbours, and p95 under concurrent load, since single-threaded queries hide cache and bandwidth contention that dominate at scale.

### Sources
- [Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs](https://arxiv.org/abs/1603.09320)
- [Product Quantization for Nearest Neighbor Search](https://doi.org/10.1109/TPAMI.2010.57)

## Cheat sheet

- HNSW graph: M connectivity, efSearch recall/latency knob.
- IVF: search nprobe of nlist clusters; PQ compresses vectors.
- int8 = 4× smaller, binary = 32×; rescore finalists full-precision.
- Always measure recall vs exact ground truth.
- Plot recall–latency–memory; choose the knee per tier.

Index build time and rebuild strategy belong in capacity plans: a graph that takes six hours to build needs blue-green index swaps for model or parameter changes, while incremental-friendly setups can roll changes gradually. Decide the swap mechanism before the corpus outgrows the maintenance window. Benchmark with production-like filters and concurrency, not single-threaded unfiltered queries, or the chosen parameters will disappoint under real load.
