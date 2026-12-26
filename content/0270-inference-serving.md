---
title: Inference serving
group: Latest — Dec 2026 update
order: 270
---
# Inference serving

> L6. Models, post-training & inference (2026)

## Definition
Inference serving is the runtime that turns model weights into a reliable API: scheduling requests onto GPUs, batching them, managing the KV cache, streaming tokens, and meeting latency and throughput targets. Modern engines — vLLM, SGLang, TensorRT-LLM for servers, llama.cpp/Ollama for local/edge — implement continuous batching, PagedAttention-style KV-cache paging, prefix caching and speculative decoding.

## Intuition
A GPU generating tokens for one user is a factory running one item at a time: most capacity idles because decoding is memory-bandwidth bound, reading all weights for each token. Batching many users together amortises each weight read across all of them. The KV cache is each conversation's notebook of past attention keys/values; managing it like virtual memory pages lets many notebooks share GPU memory without fragmentation. Serving engineering is mostly the art of keeping the factory full without making any single customer wait too long.

## How it works
Prefill processes the prompt in parallel and builds the KV cache; decode then generates one token per step per sequence. Key metrics: time to first token (TTFT, driven by prefill and queueing), inter-token latency / time per output token (TPOT), throughput in tokens/sec, and goodput — requests meeting SLO. Continuous (iteration-level) batching admits and retires sequences every step instead of waiting for a whole batch to finish, lifting utilisation several-fold over static batching. PagedAttention stores KV in fixed-size blocks (e.g. 16 tokens) with a block table per sequence, enabling sharing for common prefixes and copy-on-write for beam search.

```
KV bytes per token = 2 (K and V) * layers * kv_heads * head_dim * bytes
e.g. 32 layers, 8 kv_heads, 128 dim, fp16: 2*32*8*128*2 = 128 KB/token
100k context for one user ~= 12.8 GB of KV cache alone
```

Prefix/prompt caching reuses KV for shared system prompts and few-shot blocks, cutting TTFT and prefill cost. Speculative decoding drafts several tokens with a small model and verifies them in one target-model pass, gaining 1.5–3x decode speed when acceptance is high, with identical output distribution. Chunked prefill interleaves long prefills with decodes to protect inter-token latency. Autoscaling must respect model load times (minutes for large weights) and GPU scarcity; keep warm pools and queue with deadlines rather than accepting unbounded latency.

## Diagram

```text
  inference serving:
  requests --> [gateway] --> [engine: continuous batching,
               PagedAttention KV, prefix cache] --> GPU fleet
  SLOs: TTFT, inter-token latency, throughput tok/s, error rate
  scale: replicas by queue+KV pressure; quantise/speculate to
  stretch each GPU; stream always
```

## Worked example (hypothetical)
Hypothetical: serving a 32B model (bf16 weights 64 GB) on 2x80 GB GPUs for a chat product, target p95 TTFT under 800 ms and 30 tokens/sec per user. Load test shows static batching saturates at 400 tokens/sec aggregate with p95 TTFT 2.4 s. Switching to continuous batching with paged KV raises aggregate throughput to 1,600 tokens/sec at the same latency; prefix caching the 1,500-token system prompt cuts TTFT by 45% for new sessions. Adding a 1B draft model for speculative decoding lifts per-user speed from 30 to 48 tokens/sec at 68% draft acceptance. Capacity maths: peak 300 concurrent generating users x 30 tok/s = 9,000 tok/s needed, so roughly six such replicas plus headroom, autoscaled on queue depth and KV-cache utilisation rather than CPU.

Operational detail separates demos from serving: warmup requests after load, graceful draining so deploys do not kill in-flight generations, request prioritisation so interactive traffic preempts batch, and per-tenant fairness so one customer cannot monopolise the batch. Log queue time separately from execution time; most latency incidents are queueing, not slow decoding, and the fix is capacity or admission control rather than kernel tuning.

## Comparisons & trade-offs
| Engine | Best at | Watch out |
|---|---|---|
| vLLM | General serving, PagedAttention, broad model support | Tuning knobs; prefix cache hit depends on prompt structure |
| SGLang | Structured generation, prefix-heavy/RadixAttention workloads | Smaller ecosystem than vLLM |
| TensorRT-LLM | Max NVIDIA throughput/latency | Build complexity, hardware lock-in |
| llama.cpp / Ollama | Local, CPU/edge, GGUF quantised models | Not a multi-tenant production server |
| Managed APIs | Zero ops, elastic | Cost, residency, version control |

## Failure modes & traps
Benchmarking throughput with tiny prompts and reporting numbers production prompts never see. Ignoring KV-cache memory in capacity plans, then OOMing at long context. Head-of-line blocking: one 100k-token prefill stalls everyone's decoding without chunked prefill. Autoscaling on CPU while GPUs saturate. No request deadlines or admission control, so overload turns into timeouts and retries that multiply load. Streaming without handling client disconnects, wasting GPU on abandoned generations.

## Interview follow-ups
**Q: Why is decode memory-bandwidth bound?** A: Each step reads all weights to produce one token per sequence; arithmetic intensity is low, so batching amortises weight reads across sequences.
**Q: TTFT vs TPOT — which do users feel?** A: TTFT for responsiveness, TPOT for reading speed; chat wants low TTFT, voice needs both tightly bounded, batch jobs care about throughput.
**Q: How does PagedAttention help?** A: Block-paged KV eliminates fragmentation and over-reservation, allows prefix sharing, so more concurrent sequences fit in the same GPU memory.
**Q: When does speculative decoding not help?** A: Low draft acceptance (domain mismatch), large batches already saturating compute, or memory-constrained setups where draft model evicts KV cache.
**Q: How do you capacity-plan?** A: From concurrent users, tokens/sec per user, context distribution and KV bytes/token; load test to SLO, add headroom, scale on queue/KV signals.

## Cheat sheet
- Prefill = parallel, compute-bound; decode = sequential, bandwidth-bound.
- Continuous batching + paged KV are the two big utilisation wins.
- KV/token = 2 x layers x kv_heads x head_dim x bytes; long context eats memory.
- Prefix caching cuts TTFT; speculative decoding cuts TPOT if acceptance is high.
- Scale on queue depth and KV utilisation; enforce deadlines and admission control.
