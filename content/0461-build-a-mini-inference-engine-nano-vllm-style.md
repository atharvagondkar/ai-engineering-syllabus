---
title: Build a mini inference engine (nano-vLLM style)
group: Latest — Dec 2026 update
order: 461
---
# Build a mini inference engine (nano-vLLM style)

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Building a mini inference engine means implementing, in a few hundred to a few thousand lines, the core machinery of a production LLM serving system such as vLLM: a scheduler, a KV cache, continuous batching, and a decode loop — then benchmarking it against a production engine and explaining every performance gap. The artefact is not meant to compete; it is a learning instrument. Quantising, serving, and benchmarking existing engines teaches operation, but building the scheduler and cache yourself teaches why those engines win: where memory goes, what batching buys, and which overheads dominate at which scale.

## Intuition

Naive generation recomputes attention over the whole sequence for every new token, and serves one request at a time while the GPU idles between memory-bound steps. Two ideas fix most of this. The KV cache stores each token's key and value vectors so a decode step only computes attention for the new token against cached history. Continuous batching lets requests join and leave the running batch at every step, so a finished sequence's slot is immediately reused instead of waiting for the longest sequence in a static batch. Everything else — paged attention, prefix caching, speculative decoding, fused kernels, CUDA graphs — is refinement on those foundations. Building the minimal version makes each refinement's motivation concrete: you feel the fragmentation, the padding waste, and the Python overhead yourself.

## How it works / Formal theory

A transformer decode step for one sequence computes attention of the new token's query against all cached keys. KV-cache memory per token is:

$$M_{token} = 2 \times L \times H_{kv} \times d_{head} \times bytes$$

for $L$ layers, $H_{kv}$ key-value heads, head dimension $d_{head}$, and the factor 2 for keys and values. Prefill processes the prompt in parallel and fills the cache; decode then generates one token per step per sequence. Prefill is compute-bound and drives time to first token (TTFT); decode is typically memory-bandwidth-bound, because each step reads all model weights to produce a handful of tokens, and drives inter-token latency (ITL) and throughput.

The scheduler decides, each step, which sequences run: admit waiting requests if KV-cache blocks and batch-token budget allow, prioritise running sequences to avoid preemption, and preempt (recompute or swap) when memory runs out. Paged attention, vLLM's key idea, allocates cache in fixed-size blocks with a block table per sequence, eliminating the fragmentation and over-reservation of contiguous allocation and enabling prefix sharing between sequences with common prompts. Continuous batching at iteration level means the batch composition changes every step; the engine must handle variable sequence lengths, which is why production engines use ragged, padding-free attention kernels.

A minimal implementation needs: a model forward pass with cache-aware attention, block allocation and freeing, a scheduler loop mixing prefill and decode (chunked prefill if ambitious), sampling, and stopping logic. Deliberately omit tensor parallelism, speculative decoding, and custom kernels at first; measure, then add one optimisation at a time. Benchmark honestly: TTFT, ITL, output tokens per second, and requests per second across concurrency levels, with identical model, precision, prompt and output length distributions, and hardware for your engine and the production baseline. Gaps then attribute cleanly — kernel efficiency, scheduling overhead, cache management, sampling on GPU versus CPU, synchronisation stalls.

Quantisation interacts with all of this: weight-only quantisation reduces bytes read per decode step, directly attacking the memory-bandwidth bound, at some quality cost that must be evaluated separately. Serving a quantised model before building teaches the operational side; building teaches why the speedup appears in decode more than prefill.

## Diagram

```text
Requests -> Waiting queue
                |
                v
        Scheduler (per step):
        admit? preempt? token budget?
                |
        +-------+--------+
        v                v
   Prefill (prompt)  Decode (1 token/seq)
        |                |
        +-------+--------+
                v
        KV cache (paged blocks,
        block table per sequence)
                |
                v
        Sample -> append token -> finished?
                |                    |
                +---- loop ----------+--> stream out
```

## Worked example

Hypothetical arithmetic for a 7-billion-parameter model in 16-bit precision. Weights occupy about 14 GB. Suppose 32 layers, 32 KV heads (no grouped-query attention), head dimension 128: KV per token is $2 \times 32 \times 32 \times 128 \times 2$ bytes = 524,288 bytes, about 0.5 MB per token. A 4,096-token sequence therefore needs roughly 2 GB of KV cache — the reason concurrency collapses on long contexts and grouped-query attention, which cuts KV heads, matters so much. On a hypothetical GPU with 80 GB, after weights and overhead perhaps 60 GB remains for cache, holding about 120,000 tokens total across all sequences. Decode bandwidth: each step reads roughly 14 GB of weights; at a hypothetical 2 TB/s effective bandwidth that is 7 ms per step before overheads, whether the batch holds 1 sequence or 32 — which is precisely why batching multiplies throughput almost for free until compute or cache binds. If your mini engine achieves, say, 40 per cent of a production engine's throughput at batch 32 in your own benchmark, the gap hunt proceeds through kernel fusion, Python scheduling overhead per step, and synchronisation — each measurable, none mysterious.

## Comparisons & trade-offs

| Component | Mini engine | Production engine | Gap it explains |
|---|---|---|---|
| Scheduler | Simple FIFO, token budget | Priority, preemption, chunked prefill | Latency under mixed load |
| KV cache | Contiguous or basic blocks | Paged blocks, prefix sharing | Concurrency, memory waste |
| Attention kernel | Framework default | Fused, ragged, flash-style | Decode throughput |
| Batching | Continuous, naive | Continuous plus CUDA graphs | Per-step overhead |
| Sampling | CPU or basic GPU | GPU-resident, vectorised | Synchronisation stalls |
| Parallelism | Single GPU | Tensor/pipeline parallel | Large-model serving |

## Failure modes & traps

Benchmarking with a single request and concluding batching does not matter. Comparing engines at different precisions, sequence lengths, or sampling settings. Ignoring warmup and compilation time, or including model load in TTFT. Measuring throughput while latency objectives silently collapse. Memory leaks in block management that only appear under churn — sequences finishing and new ones arriving. Numerical divergence from the reference implementation that goes unnoticed because outputs "look fine"; compare logits or greedy outputs token-for-token on fixed prompts. Building features in the wrong order — speculative decoding before a correct scheduler — and being unable to attribute gains. Finally, treating the toy as production-ready: it lacks fault tolerance, multi-tenancy, and security hardening by design.

## Interview follow-ups

**1. Why is decode memory-bandwidth-bound while prefill is compute-bound?** Prefill processes many prompt tokens in parallel with high arithmetic intensity; decode reads all weights per step to produce one token per sequence, so bytes moved dominate unless batching amortises the weight read.

**2. What problem does paged attention solve?** KV-cache fragmentation and over-reservation from contiguous allocation; fixed blocks with per-sequence block tables raise usable cache and enable prefix sharing.

**3. How does continuous batching beat static batching?** Sequences join and leave each iteration, so slots never idle waiting for the longest sequence; throughput and latency both improve under variable output lengths.

**4. Your engine is far slower than vLLM. Where do you look first?** Per-step Python and synchronisation overhead, unfused kernels, padding waste, cache allocation patterns, and sampling location — measured by profiling, not guessed.

**5. How does quantisation change the picture?** Fewer weight bytes per decode step raises the bandwidth-bound ceiling; quality impact needs separate evaluation, and KV-cache quantisation separately raises concurrency.

## Mastery check

- Compute KV-cache bytes per token and maximum total cached tokens for a given model and GPU budget.
- Implement or sketch scheduler, block allocation, and the prefill/decode loop with correct freeing under churn.
- Benchmark TTFT, ITL, and throughput versus a production engine under matched conditions and attribute each gap.
- Explain where vLLM, SGLang, and TensorRT-LLM each win, in terms of mechanisms you have implemented or measured.

## Sources

- Stanislav Beliaev, LinkedIn post: https://www.linkedin.com/feed/update/urn:li:activity:7513617832052568064
