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

## Deep dive — derivations, edge cases and decision rules

### Concurrency, cache occupancy and draft acceptance

Little's law links arrival rate, time in system, and average concurrency. In token serving, that concurrency determines how much KV cache must coexist and how large decode batches can become. Batching raises throughput because weight reads are shared, but each added sequence also adds attention work over its own cached context and competes for memory bandwidth. The optimum batch is therefore set by SLOs and cache capacity, not by the largest batch the engine accepts.

$$
L=\lambda W, \qquad M_{\mathrm{KV}}=L \cdot \bar{n}_{\mathrm{tokens}} \cdot b_{\mathrm{KV/token}}, \qquad E[\mathrm{tokens/pass}]=\frac{1-\alpha^{\gamma+1}}{1-\alpha}
$$

The final expression estimates speculative-decoding yield when a draft proposes $\gamma$ tokens and each is accepted independently with probability $\alpha$, including the bonus token from verification. Independence is optimistic when draft errors cluster by domain, yet the formula shows why acceptance rate dominates. Prefix caching has a similar conditional benefit: shared system prompts help only if tokenisation, ordering, and cache eviction preserve the shared prefix. Chunked prefill protects decode latency by slicing long prompts, but slicing too finely adds scheduling overhead and delays first token for the long request itself. Admission control is the safety valve when arrival rate temporarily exceeds service rate; without it, queues convert overload into universal timeout.

### A second, quantified scenario

Imagine a chat service receiving $\lambda=38$ requests per second, each spending an average $W=6.5$ seconds generating. Little's law gives average concurrency $L=38 \times 6.5=247$ sequences. If mean resident context is 2,800 tokens and KV storage is 96 KB per token, cache per sequence is about 269 MB and total KV occupancy is roughly $247 \times 269$ MB, or 66 GB. Sensitivity to context is immediate: doubling mean resident context to 5,600 tokens pushes KV demand toward 133 GB, forcing fewer concurrent sequences, more replicas, cache quantisation, or shorter context limits. Speculative decoding sensitivity is also sharp. With draft length $\gamma=4$ and acceptance $\alpha=0.62$, expected tokens per verification pass are $(1-0.62^5)/(1-0.62)\approx2.39$. If domain mismatch drops acceptance to $0.40$, expected yield falls to about $1.65$, and draft-model overhead may erase the gain, particularly at large batch sizes where the target model is already compute-saturated.

### Serving failures behind healthy averages

Averages hide head-of-line blocking from one enormous prefill, a tenant monopolising batch slots, or a small set of requests with extreme output length. Client disconnects can leave sequences generating into the void unless cancellation propagates into the engine. Autoscaling reacts slowly when model loading takes minutes, so queue-based scaling must anticipate rather than merely respond. Quantised models may fit memory yet lose quality on rare languages or structured outputs. Prefix caches can leak timing information across tenants and must respect isolation boundaries. Speculative decoding preserves the target distribution only when verification and sampling are implemented correctly; approximate acceptance rules change outputs. Finally, throughput benchmarks using short prompts and forced output lengths flatter engines that collapse under realistic context mixtures.

### Rules for capacity and admission

- If KV occupancy regularly exceeds $80\%$ of the memory reserved for cache, then cap concurrency or context before latency collapses through preemption.
- If queue time exceeds execution time at p95, then add capacity or tighten admission rather than tuning decode kernels first.
- If draft acceptance falls below $0.45$ on production-like traffic, then disable speculative decoding for that slice and reclaim its memory for KV cache.
- If one tenant can consume over $25\%$ of batch slots, then enforce per-tenant fairness limits and separate interactive from batch traffic.
- If model load time exceeds the autoscaling reaction window, then keep warm replicas for forecast peaks instead of scaling from zero.

### Sources

- [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
- [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192)

## Cheat sheet
- Prefill = parallel, compute-bound; decode = sequential, bandwidth-bound.
- Continuous batching + paged KV are the two big utilisation wins.
- KV/token = 2 x layers x kv_heads x head_dim x bytes; long context eats memory.
- Prefix caching cuts TTFT; speculative decoding cuts TPOT if acceptance is high.
- Scale on queue depth and KV utilisation; enforce deadlines and admission control.
