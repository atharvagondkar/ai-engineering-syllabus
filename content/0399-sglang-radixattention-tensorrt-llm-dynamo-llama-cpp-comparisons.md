---
title: SGLang RadixAttention, TensorRT-LLM, Dynamo, llama.cpp comparisons
group: Latest — Dec 2026 update
order: 399
---
# SGLang RadixAttention, TensorRT-LLM, Dynamo, llama.cpp comparisons

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

SGLang, TensorRT-LLM, NVIDIA Dynamo and llama.cpp are alternative inference stacks: SGLang emphasises structured generation and RadixAttention prefix reuse; TensorRT-LLM compiles models into optimised NVIDIA engines; Dynamo orchestrates disaggregated, large-scale serving on top of engines; llama.cpp runs GGUF models efficiently on CPUs and edge GPUs.

## Intuition

vLLM is the general-purpose default; these tools win specific corners. SGLang wins when prompts share branching prefixes and structured outputs dominate. TensorRT-LLM wins raw NVIDIA performance when you accept compile-time rigidity. Dynamo is fleet orchestration for disaggregation at datacenter scale. llama.cpp wins where there is no datacenter GPU at all.

## How it works / Formal theory

RadixAttention stores KV in a radix tree keyed by token sequences: shared prefixes are tree paths, branching conversations share ancestors, and LRU eviction prunes leaves. This generalises block-hash prefix caching to tree-structured reuse, strong for few-shot branching, agent tree search and multi-turn chat. SGLang also provides a frontend language for constrained/structured generation programs.

TensorRT-LLM builds an engine per model/hardware/parallelism configuration with fused kernels, in-flight batching and quantisation (FP8/INT4/FP4) support. Compilation trades flexibility — changing batch/context limits or model variants means rebuilding — for highly optimised execution.

Dynamo sits above engines (vLLM/SGLang/TensorRT-LLM backends) providing KV-aware routing, disaggregated prefill/decode orchestration, autoscaling and KV transfer management across many nodes. llama.cpp uses GGUF quantisation, mmap weight loading, CPU/GPU hybrid offload and minimal dependencies for local/edge inference.

```text
selection_score = SLO_goodput_per_dollar x operability x feature_fit x portability
prefix_reuse_gain grows with shared-prefix fraction and branching factor
compile_rigidity_cost grows with model/variant churn
```

## Diagram

```text
+--------------------------------------------------------------------+
| SGLang RadixAttention, TensorRT-LLM, Dynamo, llama.cpp comparisons |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. SGLang: radix-tree prefix reuse + structured generation         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. TensorRT-LLM: compiled NVIDIA peak performance, rigid builds    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Dynamo: disaggregated fleet orchestration above engines         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. llama.cpp: GGUF CPU/edge                                        |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical decision: (1) Cloud agent platform, many tenants, shared system prompts, structured tool calls, model changes monthly → vLLM or SGLang; SGLang if prefix branching and structured generation benchmarks show better goodput. (2) Fixed 70B model, NVIDIA fleet, latency-critical, stable for quarters → TensorRT-LLM candidate; validate compile pipeline and fallback. (3) Hundreds of GPUs, disaggregated pools, KV-aware routing needed → Dynamo-style orchestration over chosen engine. (4) On-device assistant, 8B model, laptop CPU/NPU → llama.cpp with GGUF Q4/Q5. Same organisation may run three of these in different tiers; the mistake is forcing one stack everywhere.

## Comparisons & trade-offs

| Stack | Signature strength | Weakness | Deployment |
|---|---|---|---|
| vLLM | General serving, PagedAttention/APC, broad model support | Not always peak kernel performance | Cloud/on-prem GPUs |
| SGLang | RadixAttention tree prefix reuse, structured generation | Smaller ecosystem than vLLM | Cloud GPUs, agent workloads |
| TensorRT-LLM | Compiled NVIDIA optimisation, quantisation | Build rigidity, NVIDIA-only, variant churn cost | Fixed models, NVIDIA fleets |
| Dynamo | Disaggregation, KV-aware routing at fleet scale | Operational complexity, maturity | Large datacenter fleets |
| llama.cpp | CPU/edge, GGUF, tiny footprint | Limited datacenter throughput features | Local, edge, embedded |

## Failure modes & traps

- Benchmarking engines on uniform prompts where prefix reuse and structured decoding — the differentiators — never trigger.
- TensorRT-LLM engine rebuild time ignored in deployment/rollback planning.
- Adopting fleet orchestration (Dynamo-class) before traffic justifies disaggregation complexity.
- llama.cpp success on a laptop extrapolated to multi-tenant serving requirements (isolation, autoscaling, observability).
- Model-support lag: newest architectures land in engines at different times; check day-one support needs.
- Comparing versions months apart; this space moves fast, re-benchmark at decision time.

## Interview follow-ups

**Q1. RadixAttention vs block-hash APC?** Model answer: radix tree reuses branching prefixes with tree LRU eviction; block-hash matches exact block-aligned prefixes. Tree wins with branching/shared ancestors; hash is simpler.

**Q2. When TensorRT-LLM over vLLM?** Model answer: stable model/hardware, NVIDIA fleet, measured goodput advantage justifying compile rigidity and narrower flexibility.

**Q3. What does Dynamo add over an engine?** Model answer: fleet-level KV-aware routing, disaggregated pool orchestration, autoscaling and transfer management across nodes.

**Q4. Edge deployment choice?** Model answer: llama.cpp/GGUF for CPU/consumer GPU, quantisation sized to RAM, accept lower throughput for locality/privacy/offline.

**Q5. How decide empirically?** Model answer: replay production workload (prefix sharing, structured outputs, length mix) on each candidate, compare SLO goodput/dollar and operability, pin versions.

## Cheat sheet

- SGLang: radix-tree prefix reuse + structured generation.
- TensorRT-LLM: compiled NVIDIA peak performance, rigid builds.
- Dynamo: disaggregated fleet orchestration above engines.
- llama.cpp: GGUF CPU/edge.
- vLLM: broad general-purpose default.
- Decide on production-replay goodput, not headline tokens/s; re-benchmark often.

A practical evaluation protocol: shortlist by hard constraints first (hardware, model support, licence, deployment target), then benchmark survivors on replayed traffic with identical SLOs, then score operability — upgrade cadence, observability hooks, failure behaviour, community/support depth. Many engine decisions fail on the third step, not the second: the fastest engine that your team cannot upgrade, debug or roll back safely is slower in production than the second-fastest that they can operate confidently.


Migration paths deserve explicit planning: keep prompts, sampling parameters and structured-output schemas in portable forms, isolate engine-specific flags behind deployment configuration, and maintain a fallback engine image that can serve traffic if the primary stack hits a model-support or stability gap. Portability work is cheapest before an incident forces the switch. Community velocity also matters operationally — release cadence, issue responsiveness and documentation quality determine how fast a blocking bug gets fixed, and should be weighted alongside benchmark results for any stack carrying production traffic.


Licence and support models also differ across these stacks and belong in procurement review alongside performance, particularly where enterprise support contracts or indemnities are required for production inference.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
