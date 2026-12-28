---
title: Inference stack
group: TRACK C — AI Engineering (builder track)
order: 171
---
# Inference stack

## Definition
The inference stack is everything between an API request and generated tokens: request routing and load balancing, tokenisation, the serving engine's scheduler, prefill and decode execution on GPU, KV-cache management, sampling, streaming transport, and observability. For LLM products it determines latency, throughput, cost per token, and reliability more than model choice alone. Understanding the stack means knowing which layer owns which symptom — queueing, TTFT, token rate, or errors.

## Intuition
A restaurant analogy holds: the host stand (router) seats parties, the kitchen (GPU) cooks in batches, prep (prefill) differs from plating each course (decode), and the pass (streaming) sends dishes as they are ready. Most "the model is slow" complaints are actually seating delays, oversized orders, or a kitchen configured for banquets when the room wants à la carte. Tuning the stack is matching batching and capacity to the workload's shape.

## How it works / Formal theory
Request lifecycle: authenticate and rate-limit, tokenise, check prefix cache for shared prompt segments, schedule into a running batch. Prefill processes all prompt tokens in parallel — compute-bound, sets time-to-first-token. Decode generates one token per sequence per step — memory-bandwidth-bound, since each step reads all weights. Continuous batching inserts and removes sequences at step granularity; paged attention allocates KV cache in blocks to avoid fragmentation and enable sharing.

```text
TTFT        ≈ queue_wait + prefill_time(prompt_tokens)
token_rate  ≈ memory_bandwidth / bytes_read_per_step (weights + KV)
throughput  ≈ batch_size × token_rate, until compute or KV bound
KV bytes    = 2 × layers × kv_heads × head_dim × seq_len × precision
```

Sampling (temperature, top-p), stop conditions, and structured-output constraints (grammar-guided decoding) run per step on the host or GPU. Streaming returns tokens over SSE/WebSocket as generated, converting total latency into perceived responsiveness.

## Diagram

```text
  request --> [tokenise] --> [prefill: prompt in parallel, build KV]
                                  |
                                  v
                        [decode loop: 1 token/step,
                         attend over KV cache, sample]
                                  |
  batching scheduler <------------+--> stream tokens to client
  KV bytes = 2 x layers x kv_heads x head_dim x seq_len x precision
```

## Worked example
Hypothetical: an internal assistant on a self-hosted 14B model shows p95 total latency of 9 s. Stack instrumentation splits it: queue wait 3.8 s (under-provisioned at peak), prefill 0.7 s (long system prompt, no prefix cache), decode 4.5 s for 450 tokens (~100 tok/s per sequence at batch 24). Fixes: prefix caching cut prefill to 0.15 s, one added replica halved queue wait, and capping default output length trimmed decode. p95 fell to 4.6 s without changing the model — each layer owned part of the problem.

## Comparisons & trade-offs
| Layer | Optimisation | Gains | Costs/risks |
|---|---|---|---|
| Routing | Least-loaded, prefix-aware routing | Cache hits, balanced queues | Complexity, hotspots |
| Scheduling | Continuous batching, chunked prefill | Throughput, fairer TTFT | Decode jitter |
| Memory | Paged KV, FP8 KV cache | More concurrency | Slight quality risk |
| Weights | Quantisation INT8/FP8/INT4 | Speed, smaller GPUs | Quality regression if untested |
| Output | Streaming, length discipline | Perceived latency | Client complexity |

## Failure modes & traps
Optimising decode while queue wait dominates. Batch size tuned for throughput benchmarks, destroying per-request latency in production. Prefix cache assumed but invalidated by a timestamp or user id early in the prompt. Long contexts exhausting KV cache, causing preemption thrash. Tokeniser mismatch between training and serving for fine-tuned models. Streaming implemented but buffered by a proxy, negating the benefit. No backpressure: accepting unlimited requests so latency degrades for everyone instead of shedding load with honest 429s. And measuring only averages — inference pain lives in p95/p99 tails.

## Interview follow-ups
**Q: TTFT versus throughput — tension?** A: Larger batches raise throughput but slow each sequence and delay first tokens; chunked prefill and scheduling policies balance them per SLO.
**Q: Why is decode bandwidth-bound?** A: Each step reads all model weights to produce one token per sequence; arithmetic intensity is low until batch size grows.
**Q: What does paged attention solve?** A: KV-cache fragmentation and over-allocation, enabling more concurrent sequences and prefix sharing.
**Q: First checks when latency spikes?** A: Queue wait, batch size, prompt/output lengths, cache hit rate, GPU utilisation and memory — layer by layer with percentiles.
**Q: Where does structured decoding fit?** A: Per-step logit masking by grammar/schema; small overhead, large reliability gain for JSON outputs.

## Implementation notes
Instrument every layer with histograms: queue wait, prefill time, decode rate, tokens in/out, cache hit rate, batch size, KV utilisation. Define SLOs in user terms — p95 TTFT and completion for interactive, throughput and cost for batch — and tune the stack to those, not to benchmark headlines. Separate interactive and batch traffic onto different pools or priorities; a bulk job should never starve a user waiting on a chat reply. Load-test with realistic length distributions, including the long tail, since a few 30k-token prompts change memory behaviour completely. Keep engine, model, and quantisation versions pinned and change one at a time with eval and latency comparisons. Plan capacity from tokens per second at target latency, not requests per second in isolation. Finally, expose graceful degradation: shorter outputs, smaller model fallback, or queued responses with honest status, chosen in advance rather than improvised during an outage.

Disaggregation is the frontier of stack design: splitting prefill and decode onto separate GPU pools, since prefill is compute-bound and decode bandwidth-bound, lets each pool scale and be tuned independently, at the cost of transferring KV cache between them. Most teams should not start there; a well-tuned monolithic engine with continuous batching and prefix caching captures the majority of gains. The stack also includes the unglamorous layers that decide real reliability: connection pooling, timeouts aligned across gateway and engine, retry policies that do not stampede a recovering replica, and request-size limits that reject pathological prompts before they consume the KV cache for everyone else.

## Deep dive — derivations, edge cases and decision rules

The stack can be modelled as two different machines sharing one GPU. Prefill is a matrix-matrix product: for a dense model with $N$ parameters, processing $P$ prompt tokens costs roughly $2NP$ floating-point operations, so its duration is set by achievable compute $F$ (FLOP/s) rather than memory. Decode is a matrix-vector product per sequence; with batch $B$ it becomes matrix-matrix again, but each step still streams essentially all weights once. If weights occupy $W$ bytes and effective memory bandwidth is $M$ bytes/s, the step time has a hard floor, and arithmetic intensity rises only as $B$ grows. This asymmetry, not model quality, is why TTFT and inter-token latency respond to different knobs.

$$T_{\text{prefill}} \approx \frac{2NP}{F}, \qquad T_{\text{step}} \ge \frac{W + B \cdot KV_{\text{read}}}{M}, \qquad \text{throughput} \approx \frac{B}{T_{\text{step}}}$$

A second constraint is KV capacity. For $L$ layers, $H_{kv}$ KV heads of dimension $d$, sequence length $S$ and $b$ bytes per element, one sequence needs $2LH_{kv}dSb$ bytes; the factor 2 covers keys and values. Concurrency is therefore capped by memory left after weights, however fast the GPU is. Grouped-query attention exists precisely to shrink $H_{kv}$ and loosen this cap.

Hypothetical worked example: a 32B model in FP8 has $W \approx 32$ GB. On a GPU delivering an effective $M = 2.4$ TB/s, the weight-streaming floor is $32/2400 \approx 13.3$ ms per decode step, i.e. at most about 75 steps/s before KV reads and overhead. At batch $B=16$ that is an upper bound near $16 \times 75 = 1200$ output tokens/s; at $B=64$, near 4800 tokens/s, provided compute and KV capacity allow. Prefill of a 4,000-token prompt at an effective $F = 600$ TFLOP/s costs $2 \times 32\times10^9 \times 4000 / 6\times10^{14} \approx 0.43$ s. Sensitivity: halving effective bandwidth through poor kernels doubles step time to 26.7 ms and halves throughput at every batch size, while halving prompt length only halves TTFT and leaves decode untouched. If 70% of the prompt is a cached prefix, prefill falls to roughly $0.3 \times 0.43 \approx 0.13$ s. The lesson is directional: bandwidth problems cannot be fixed with prompt trimming, and TTFT problems cannot be fixed with larger batches.

Edge cases cluster at the joins. Chunked prefill interleaves prompt chunks with decode steps, improving TTFT fairness but adding jitter to inter-token latency; a long chunk still stalls every running sequence. Preemption under KV pressure recomputes or swaps sequences, so throughput can fall as offered load rises — a non-monotonic regime that naive autoscaling misreads. Grammar-constrained decoding can serialise sampling on CPU and become the step bottleneck at large batch. Streaming through a buffering proxy silently converts token-by-token delivery into one late blob. Tokeniser or chat-template mismatch corrupts quality without any latency signal at all.

Decision rules: (1) If queue wait exceeds 30% of p95 total latency, add replicas or shed load before tuning kernels. (2) If TTFT breaches SLO while inter-token latency is healthy, attack prefill: prefix caching, prompt trimming, chunked prefill. (3) If inter-token latency breaches while TTFT is fine, reduce batch cap or quantise weights to cut $W$. (4) Keep KV utilisation below roughly 85% at peak; above that, preemption risk dominates any batching gain. (5) Raise batch size only while p95 inter-token latency stays within SLO — throughput bought by breaching latency is not capacity.

One further derivation governs admission control. If arrivals average $\lambda$ requests/s and each occupies a batch slot for mean time $\bar{W}$, Little's Law gives mean concurrency $\lambda\bar{W}$, which must stay below the KV-limited slot count with margin for variance. When a marketing launch doubles $\lambda$ while longer prompts also raise $\bar{W}$ by half, concurrency demand triples, so a fleet sized from request rate alone fails suddenly. This multiplicative interaction is why admission limits should be expressed in concurrent tokens, not just requests per second, and why shedding the longest requests first protects the most users per unit of freed KV memory.

### Sources
- [vLLM documentation](https://docs.vllm.ai/en/latest/)
- [Efficient Memory Management for Large Language Model Serving with PagedAttention (arXiv:2309.06180)](https://arxiv.org/abs/2309.06180)

## Cheat sheet
- Layers: routing → tokenise → schedule → prefill → decode → sample → stream.
- Prefill compute-bound (TTFT); decode bandwidth-bound (token rate).
- Continuous batching + paged KV + prefix cache are the big three.
- Diagnose by layer with p95s; queue wait often dominates.
- Backpressure and load shedding beat universal slowdowns.
