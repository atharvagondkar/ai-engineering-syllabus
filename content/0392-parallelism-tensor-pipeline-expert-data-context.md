---
title: Parallelism: tensor, pipeline, expert, data, context
group: Latest — Dec 2026 update
order: 392
---
# Parallelism: tensor, pipeline, expert, data, context

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Model parallelism splits a model across GPUs: tensor parallelism (TP) shards individual layers/matrices, pipeline parallelism (PP) assigns layer ranges to stages, expert parallelism (EP) places MoE experts on different devices, data parallelism (DP) replicates the model for independent requests, and context parallelism (CP) shards sequence length. Serving design picks the combination that fits memory while minimising communication on the available interconnect.

## Intuition

Each strategy splits a different dimension and pays a different communication tax. TP communicates every layer — needs NVLink-class bandwidth. PP communicates activations between stages — tolerates slower links but creates pipeline bubbles. DP communicates nothing per request — perfect scaling until one replica cannot fit or latency demands sharding. Choose the cheapest split that satisfies memory and latency.

## How it works / Formal theory

TP shards attention heads and MLP columns/rows; each layer needs all-reduce of partial results, typically twice per layer. PP splits layers into stages; micro-batches flow through, with bubble fraction roughly `(stages-1)/(microbatches+stages-1)` in training; in serving, PP adds stage latency and complicates scheduling but crosses nodes more gracefully. EP routes tokens to expert-owning GPUs via all-to-all; imbalance creates stragglers. CP shards tokens for very long contexts, exchanging KV/attention partials (ring-attention style). DP replicates whole models (possibly each replica itself TP/PP-sharded) behind a router.

```text
memory_per_gpu ~= (weights + KV + activations) / shard_factor + replicated_parts
TP_comm_per_token ~= layers x 2 all-reduces x hidden_size x dtype_bytes (order of magnitude)
latency_step = compute_time + comm_time;  comm_time = bytes / link_bandwidth + hops x latency
```

Rules of thumb: fit on one GPU if possible (DP across replicas); TP within a node over NVLink for large dense models; PP across nodes when TP group exceeds node size; EP for MoE with expert placement and load balancing; CP only when context length itself breaks memory/latency.

## Diagram

```text
+--------------------------------------------------------------------+
| Parallelism: tensor, pipeline, expert, data, context               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. DP first if it fits; TP within NVLink node                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. TP tax: all-reduce per layer on decode critical path            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Memory/GPU = sharded weights+KV plus replicated parts - count   |
| both                                                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Communication bytes/token scale with layers x hidden size       |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: 70B model, FP8 weights 70 GB, KV and overhead need 40 GB at target concurrency. One 80 GB GPU cannot hold it. TP=2 over NVLink: ~35 GB weights per GPU, KV sharded by heads, all-reduce traffic per token roughly `80 layers x 2 x 8192 hidden x 1 byte ≈ 1.3 MB/token` before reduction efficiencies — trivial bandwidth at 50 tokens/s per sequence but multiplied by batch. TP=8 across nodes over 25 GB/s Ethernet would make all-reduce latency dominate decode steps. Alternative: quantise to INT4 (~35 GB) and run DP replicas on single GPUs if quality passes — often the best serving answer is avoiding parallelism entirely.

## Comparisons & trade-offs

| Strategy | Splits | Communication | Latency effect | Use when |
|---|---|---|---|---|
| DP | Requests | None per token | None; scales throughput | Model fits one GPU/replica |
| TP | Matrices/heads | All-reduce every layer | Low on NVLink, bad on Ethernet | Large model within a node |
| PP | Layers | Activations between stages | Adds stage latency/bubbles | Model exceeds node, slower links |
| EP | MoE experts | All-to-all token routing | Straggler-sensitive | MoE serving at scale |
| CP | Sequence | KV/attention exchange | Helps huge contexts | 100k+ token contexts |

## Failure modes & traps

- TP across slow interconnect: all-reduce latency per layer destroys ITL while GPUs idle waiting.
- Sharding KV incorrectly in estimates: KV shards with TP heads, but embeddings, norms and some buffers replicate.
- PP stage imbalance: embedding/LM-head or uneven layer costs make one stage the bottleneck.
- EP hot experts: routing imbalance leaves some GPUs saturated, others idle; need placement/replication of popular experts.
- DP replicas with uneven prefix-cache warmth causing latency variance by route.
- Parallelism degree chosen for training reused for serving; serving favours latency and replica count over huge shard groups.

## Interview follow-ups

**Q1. 70B model, 8x80 GB node — layout?** Model answer: consider FP8 TP=2 or TP=4 replicas (DP across groups) for throughput/latency balance, versus TP=8 single replica for max KV/concurrency; decide by SLO goodput measurement.

**Q2. Why is TP sensitive to interconnect?** Model answer: all-reduce in every layer, twice per layer, on the critical path of each decode step; latency multiplies by layer count.

**Q3. MoE parallelism plan?** Model answer: EP for experts with all-to-all over fast fabric, TP/DP for attention parts, expert replication for hot experts, capacity/load monitoring per expert.

**Q4. When PP over TP?** Model answer: crossing node boundaries or very large models where TP group would span slow links; PP communicates far less per token.

**Q5. How does quantisation change the plan?** Model answer: smaller weights may eliminate sharding entirely, enabling DP replicas — usually better latency, fault isolation and scaling than a sharded giant.

## Deep dive — derivations, edge cases and decision rules

Tensor parallelism pays for sharding with a collective whose cost is set by message size, not by how much arithmetic each rank saved. For a decode step with batch $B$, hidden width $h$, $L$ layers and $b$ bytes per element, a Megatron-style block normally needs two all-reduces, after attention output projection and after the MLP down-projection. A ring all-reduce over $N$ ranks moves approximately $2(N-1)/N$ times the tensor size per rank, so the per-rank traffic is not divided by $N$ even though the weights are. That asymmetry is the whole design problem: weight memory falls as $1/N$, activation communication stays roughly constant, and collective latency grows with rank count and topology.

$$V_{\mathrm{rank}}\approx 2\ \mathrm{collectives}\times L\times \frac{2(N-1)}{N}\times B h b,\qquad t_{\mathrm{comm}}\approx \frac{V_{\mathrm{rank}}}{W_{\mathrm{eff}}}+2L\alpha(N)$$

Here $W_{\mathrm{eff}}$ is achieved collective bandwidth and $\alpha(N)$ is per-collective latency, including synchronisation waiting for the slowest rank. Pipeline parallelism instead moves one activation tensor per micro-batch boundary, $B_{\mathrm{micro}}hb$ bytes, but serialises stages; expert parallelism moves dispatched tokens in all-to-all; context parallelism exchanges key/value blocks or partial attention outputs whose size grows with the local sequence shard. Data parallelism moves nothing during a request, which is why it wins whenever a replica fits and its single-replica latency already meets the service objective.

**Second hypothetical (distinct from the worked example).** Consider a 32-layer model with $h=4096$, BF16 activations, decode batch $B=64$, and TP$=8$. One all-reduce tensor is $64\times4096\times2=512$ KiB; ring traffic per rank is about $2\times7/8\times512\approx896$ KiB, and 64 collectives per token step give roughly 56 MiB per rank per step. At an achieved 200 GB/s that is about 0.28 ms of bandwidth time, but if each collective adds 8 microseconds of latency and straggler wait, latency alone contributes $64\times8=512$ microseconds, exceeding the bandwidth term. Sensitivity is therefore inverted versus intuition: doubling batch doubles bytes yet leaves latency fixed, so large-batch prefill tolerates TP far better than small-batch decode; doubling layers doubles both terms; moving the same TP group from NVLink to a 25 GB/s fabric multiplies only the bandwidth term by eight, turning 0.28 ms into about 2.2 ms before latency.

Edge cases follow from indivisibility and imbalance. KV heads may not divide by TP degree, forcing replication or uneven shards; vocabulary parallelism creates an all-gather at sampling; pipeline stages with embedding or LM-head layers are heavier than middle stages, so equal layer counts are not equal time. A single slow rank, thermal throttle, or noisy neighbour delays every collective, making tail latency a property of the maximum rank rather than the mean. Context parallelism can also be defeated by attention sinks and by prefill kernels that need global softmax statistics, while expert parallelism fails when routing concentrates tokens on few devices. Finally, shrinking per-GPU weights can increase total KV capacity yet lower goodput if collectives consume the decode step.

Decision rules with thresholds:

- If weights plus target KV fit with at least 15% memory headroom on one GPU, then prefer DP replicas and spend effort on routing, not TP.
- If TP is required, then keep the group inside one NVLink domain; if estimated $t_{\mathrm{comm}}$ exceeds 20% of the decode step, reduce TP, quantise, or enlarge batch before crossing nodes.
- If the model spans nodes, then prefer PP across nodes and TP within nodes, provided micro-batch count keeps the pipeline bubble below about 10%.
- If MoE routing skew makes the hottest expert device exceed 1.3 times mean expert load, then fix placement or replication before adding EP ranks.
- If context length, not weights, exhausts memory, then evaluate CP or KV compression; if prompt length is under roughly 32k and KV fits, CP complexity is rarely repaid.

### Sources

- [Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism](https://arxiv.org/abs/1909.08053)
- [Ring Attention with Blockwise Transformers for Near-Infinite Context](https://arxiv.org/abs/2310.01889)

## Cheat sheet

- DP first if it fits; TP within NVLink node; PP across nodes; EP for MoE; CP for extreme context.
- TP tax: all-reduce per layer on decode critical path.
- Memory/GPU = sharded weights+KV plus replicated parts — count both.
- Communication bytes/token scale with layers x hidden size.
- Quantisation can remove the need for parallelism; test quality first.
- Optimise SLO goodput per GPU, not maximum model size per replica.

Before committing, run a controlled comparison on identical traffic replay: same prompts, arrival pattern, SLO thresholds and GPU count, reporting goodput, cost per successful request and p95/p99 latencies for each candidate configuration. Architectural elegance is not evidence; the replay either shows an SLO or cost advantage worth the operational complexity, or it does not.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
