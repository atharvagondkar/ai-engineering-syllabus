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

## Cheat sheet
- vLLM: throughput serving, PagedAttention, continuous batching.
- SGLang: RadixAttention prefix reuse, structured generation.
- llama.cpp: GGUF local/edge; Ollama: dev-friendly wrapper.
- Prompt design for prefix caching pays on every engine.
- Benchmark your workload shape; pin versions; canary upgrades.
