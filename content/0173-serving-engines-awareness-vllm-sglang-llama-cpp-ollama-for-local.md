---
title: Serving engines awareness (vLLM, SGLang, llama.cpp, Ollama for local)
group: TRACK C — AI Engineering (builder track)
order: 173
---
# Serving engines awareness (vLLM, SGLang, llama.cpp, Ollama for local)

## Definition
Serving engines are the runtimes that execute LLM inference efficiently. vLLM is a high-throughput GPU serving engine built around PagedAttention and continuous batching, exposing an OpenAI-compatible API. SGLang adds a programming model for structured generation and aggressive prefix/RadixAttention caching for multi-call workflows. llama.cpp runs quantised GGUF models efficiently on CPUs and consumer GPUs; Ollama wraps llama.cpp-style local models in a friendly pull-and-run interface for development. Awareness means matching engine to setting: datacentre throughput, structured agent workloads, or local experimentation.

## Intuition
Same model, different engines, wildly different economics — like the same engine block in a truck, a race car, or a scooter. vLLM is the truck: maximum payload per trip. SGLang is tuned for stop-start city driving with repeated routes (shared prefixes, constrained outputs). llama.cpp and Ollama are scooters: not for freight, perfect for getting around locally without a licence or a datacentre.

## How it works / Formal theory
Shared foundations: continuous batching, KV-cache management, quantisation support, streaming. Differentiators: cache reuse strategy, structured-output handling, parallelism (tensor/pipeline across GPUs), and ecosystem maturity.

```text
vLLM:     PagedAttention KV blocks, continuous batching, prefix caching,
          tensor parallelism, OpenAI-compatible server, LoRA serving
SGLang:   RadixAttention (prefix tree reuse across requests),
          constrained decoding, frontend language for multi-step programs
llama.cpp: GGUF quantised weights, CPU+GPU hybrid offload, minimal deps
Ollama:   model registry + CLI/API over local runtime, dev ergonomics
```

Prefix reuse matters when prompts share long system instructions or few-shot blocks: cache hit turns prefill from compute into lookup. Structured generation matters when outputs must match JSON schemas or grammars; engines differ in overhead and correctness guarantees.

## Diagram

```text
  +----------------+  datacentre GPU serving, PagedAttention,
  | vLLM / SGLang  |  continuous batching, OpenAI-compatible API
  +----------------+
  +----------------+  local/edge: GGUF models, CPU+GPU offload,
  | llama.cpp      |  single-user latency over throughput
  | Ollama         |  local model manager wrapping llama.cpp-style
  +----------------+  runtimes; dev convenience, not fleet serving
```

## Worked example
Hypothetical: an agent workload issuing 6 model calls per task with a shared 2,000-token system-plus-tools prefix. On a generic engine without prefix reuse, each call re-prefills 2,000 tokens: TTFT ~600 ms per call. With radix/prefix caching, calls after the first hit cache: TTFT ~140 ms, and GPU capacity for the same task rate fell by roughly 40%. Locally, developers ran the same 8B model via Ollama on laptops for prompt iteration, accepting slower tokens for zero cloud cost — one model artefact family, two engines, chosen per environment.

## Comparisons & trade-offs
| Engine | Setting | Strength | Watch out |
|---|---|---|---|
| vLLM | GPU production serving | Throughput, ecosystem, LoRA, parallelism | Tuning surface, version churn |
| SGLang | Agent/structured workloads | Prefix reuse, constrained decoding | Smaller ecosystem |
| llama.cpp | Local/edge, CPU+GPU | GGUF efficiency, portability | Single-node focus |
| Ollama | Local development | Ergonomics, model library | Not a production serving layer |

## Failure modes & traps
Benchmarking engines on short prompts and discovering production long-context behaviour differs. Assuming OpenAI-compatible means identical semantics — sampling defaults, stop handling, and structured-output support vary. Version upgrades changing performance or breaking adapters; pin and re-benchmark. Prefix cache defeated by variable content placed early in prompts. Using a local dev runtime in production without auth, rate limits, or observability. Multi-GPU parallelism configured by guesswork: tensor parallelism across slow interconnects can underperform a single larger GPU. And ignoring licence or model-availability differences between local libraries and production artefacts.

## Interview follow-ups
**Q: vLLM's key innovation?** A: PagedAttention — KV cache in blocks like virtual memory — plus continuous batching, raising throughput and concurrency.
**Q: When SGLang over vLLM?** A: Heavy prefix reuse across calls and structured/constrained generation in agent programs; validate with your workload.
**Q: llama.cpp/Ollama role?** A: Local and edge inference with GGUF quantisation; development, privacy-sensitive, or offline use — not datacentre throughput.
**Q: How do you choose?** A: Workload shape (prompt/output lengths, prefix sharing, concurrency), hardware, then benchmark candidates under production-like load.
**Q: Engine upgrade process?** A: Pin versions, staging load test, quality eval (numerics can shift), canary, rollback plan.

## Implementation notes
Benchmark with your prompt-length distribution, concurrency, and output lengths; engine rankings invert across workloads. Measure TTFT, token rate, throughput at latency SLO, and cost per 1k tasks — not peak tokens/sec alone. Design prompts for cache reuse: stable system and tool definitions first, variable user content last, across all engines. Keep an abstraction layer so engine swaps do not rewrite application code, while accepting that some features (adapters, structured decoding) leak through. For local development, standardise model tags so laptop behaviour approximates production; document where quantisation differences make local results indicative only. Operate production engines like databases: capacity planning, rolling upgrades, metrics on queue depth and KV utilisation, and a fallback route. Re-evaluate annually — this layer moves fast, and last year's correct choice is a hypothesis, not a law.

Engine selection also interacts with model architecture support: mixture-of-experts models, multimodal inputs, long-context attention variants, and new quantisation formats arrive in engines at different times, so a model choice can silently dictate an engine choice. Check feature parity for structured outputs, tool calling, and adapter serving against your actual requirements rather than roadmap promises. Operational maturity matters as much as peak throughput: metrics export, graceful shutdown, request cancellation, and memory behaviour under overload decide whether the engine survives production. A slightly slower engine with predictable failure modes usually beats a faster one that wedges under the first traffic spike.

## Deep dive — derivations, edge cases and decision rules

Engines differ mainly in how they schedule work and reuse KV state, so the useful derivation is a reuse accounting. Suppose each request has a shared prefix of $P$ tokens and a unique suffix of $U$ tokens, and prefill runs at $R$ tokens/s. Without prefix reuse, TTFT includes $(P+U)/R$; with a cache hit it includes roughly $U/R$ plus lookup and block-copy overhead. The fractional saving is $P/(P+U)$, which is why agent workloads with long tool definitions benefit far more than chat workloads with short system prompts. RadixAttention generalises this from exact shared prefixes to a tree of token sequences, so partial overlaps — a shared system prompt plus diverging few-shot examples — still reuse the common stem. PagedAttention attacks the orthogonal problem: allocating KV in fixed blocks removes internal fragmentation, raising the number of sequences that fit in a given memory budget.

$$TTFT_{\text{hit}} \approx \frac{U}{R} + T_{\text{lookup}}, \qquad \text{saving} \approx \frac{P}{P+U}, \qquad B_{\max} \approx \frac{M_{\text{GPU}} - W}{KV_{\text{per seq}}}$$

Local engines invert the optimisation target. llama.cpp assumes one user, limited RAM and possibly no discrete GPU, so it optimises single-sequence latency per watt using GGUF quantised weights and CPU/GPU layer offload: layers that fit in VRAM run there, the rest stream from system RAM at far lower bandwidth. Ollama adds model management and an API over that style of runtime; it is an ergonomics layer, not a fleet scheduler.

Hypothetical worked example: an agent makes 8 calls per task, each with $P = 2500$ shared tokens and $U = 300$ unique tokens, prefill rate $R = 20000$ tokens/s per replica. Without reuse, prefill per call is $2800/20000 = 140$ ms, or 1.12 s per task. With prefix hits after the first call, subsequent calls cost $300/20000 = 15$ ms plus, say, 5 ms lookup: total $140 + 7 \times 20 = 280$ ms, a 75% reduction in prefill time. Sensitivity: if the shared prefix shrinks to 500 tokens, saving falls to $500/800 \approx 62\%$ of a much smaller number — 25 ms per call — and engine choice matters less than decode speed. If unique suffixes grow to 3000 tokens, hit saving drops to $2500/5500 \approx 45\%$. Measure your own $P/(P+U)$ before paying migration costs for cache features.

Edge cases: prefix caches are evicted under memory pressure, so hit rate collapses exactly at peak load when it matters most; capacity-plan with the loaded hit rate, not the idle one. Tensor parallelism across GPUs linked by slow interconnect can be slower than one larger GPU because every layer synchronises. Structured-output support differs in correctness, not just speed: some engines guarantee schema validity, others merely bias sampling. Local runtimes may silently fall back to CPU for unsupported quantisation formats, producing 10x slowdowns with no error. Model architecture support lags releases, so a new model may force an engine change.

Decision rules: (1) Choose vLLM-style serving when throughput per GPU and ecosystem breadth dominate. (2) Choose SGLang-style serving when measured $P/(P+U)$ exceeds roughly 0.4 across multi-call workflows or constrained decoding is central, and verify with a bake-off. (3) Use llama.cpp for edge or single-user deployment; use Ollama for developer ergonomics, never as the production fleet layer without auth, limits and observability added. (4) Pin engine versions and re-run latency plus quality evals on upgrade; treat numerics changes as model changes. (5) Reject any engine whose p95 TTFT at your concurrency misses SLO, regardless of peak tokens/s claims.

Migration cost is part of engine selection. OpenAI-compatible APIs hide surface differences but not semantics: stop-string handling, logprob availability, seed behaviour, tool-call formatting and error shapes vary, and each difference can break an agent harness in ways latency benchmarks never reveal. A sane bake-off therefore runs the real application test suite against each candidate engine, not only a load generator, and budgets engineering time for adapter differences. The cheapest engine per token can be the most expensive choice once a week of compatibility debugging and a delayed launch are priced in honestly.

### Sources
- [vLLM documentation](https://docs.vllm.ai/en/latest/)
- [llama.cpp repository](https://github.com/ggml-org/llama.cpp)

## Cheat sheet
- vLLM: throughput serving, PagedAttention, continuous batching.
- SGLang: RadixAttention prefix reuse, structured generation.
- llama.cpp: GGUF local/edge; Ollama: dev-friendly wrapper.
- Prompt design for prefix caching pays on every engine.
- Benchmark your workload shape; pin versions; canary upgrades.
