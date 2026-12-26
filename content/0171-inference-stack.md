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

## Cheat sheet
- Layers: routing → tokenise → schedule → prefill → decode → sample → stream.
- Prefill compute-bound (TTFT); decode bandwidth-bound (token rate).
- Continuous batching + paged KV + prefix cache are the big three.
- Diagnose by layer with p95s; queue wait often dominates.
- Backpressure and load shedding beat universal slowdowns.
