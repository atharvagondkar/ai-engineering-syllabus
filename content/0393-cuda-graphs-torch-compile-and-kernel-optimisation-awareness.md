---
title: CUDA graphs, torch.compile and kernel optimisation awareness
group: Latest — Dec 2026 update
order: 393
---
# CUDA graphs, torch.compile and kernel optimisation awareness

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

CUDA graphs capture a fixed sequence of GPU kernel launches into a replayable graph, eliminating per-kernel CPU launch overhead. `torch.compile` JIT-compiles PyTorch model code into fused kernels (via TorchInductor/Triton). Kernel optimisation — FlashAttention-class attention, fused RMSNorm/RoPE/MLP operations, persistent matmuls — reduces memory traffic and launch count inside the model. Serving engines such as vLLM combine all three, with piecewise/full graph modes and attention-backend selection.

## Intuition

A decode step for a small model may launch hundreds of tiny kernels; the CPU spending 5–10 microseconds launching each can rival GPU execution. Graphs turn hundreds of launches into one replay. Compilation fuses elementwise chains so data stays in registers/SRAM instead of round-tripping HBM. Both attack overhead, not arithmetic — which is why gains are largest at small batch and small models.

## How it works / Formal theory

CUDA graphs require static shapes and memory addresses. Engines capture graphs for a set of batch sizes (padding smaller batches up to captured sizes) and replay per step. Piecewise graphs capture segments between operations that need dynamic behaviour (attention with variable KV lengths), while full graphs capture the whole step where supported. Capture costs startup time and memory for graph pools; changing LoRA adapters, batch shapes or sampling paths can force recapture or fallback to eager.

`torch.compile` traces/dynamo-captures Python model code, fuses operations and generates Triton kernels; compile time can be minutes, with caching across restarts. Graph breaks (data-dependent control flow, unsupported ops) split compilation and reduce gains.

```text
step_time = GPU_kernel_time + launches x launch_overhead + CPU_scheduling
graph_gain ~= launches_eliminated x launch_overhead / step_time
memory_traffic_fused < sum of unfused intermediate reads/writes
```

FlashAttention tiles attention in SRAM, avoiding materialising the `seq x seq` score matrix in HBM — memory linear in sequence length, large speedups at long context. Attention backend choice (FlashAttention, FlashInfer, Triton, native) interacts with head dimension, dtype, sliding window, MLA and paged KV support; the fastest backend on one model may not support another's features.

## Diagram

```text
+--------------------------------------------------------------------+
| CUDA graphs, torch.compile and kernel optimisation awareness       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Graphs remove launch overhead                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Gains largest at small batch/model                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Static shapes required: padding and capture-size choice matter  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Startup cost (compile+capture) is part of autoscaling design    |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: 8B model, batch 8 decode, eager step 18 ms of which CPU launch/scheduling gaps total 6 ms (GPU idle bubbles). CUDA graphs cut launch overhead to near zero: step ~12.5 ms, ITL improves ~30%, throughput rises similarly. At batch 128, step is 45 ms mostly GPU compute; graphs save the same ~5 ms, about 11%. Compilation adds fusion gains in both cases but costs, say, 3 minutes startup — unacceptable for scale-to-zero cold starts unless compile cache is baked into the image and warmup is budgeted. Measure startup, steady-state and tail separately; optimising one can wreck another.

## Comparisons & trade-offs

| Technique | Attacks | Cost/risk | Best when |
|---|---|---|---|
| CUDA graphs (full) | Launch overhead | Static shapes, capture memory/time | Fixed decode shapes, small batch |
| Piecewise graphs | Launch overhead with dynamic attention | Partial gains | Variable KV lengths, mixed features |
| torch.compile | Fusion, memory traffic | Compile time, graph breaks, debug difficulty | Stable model code, long-lived replicas |
| FlashAttention-class kernels | Attention HBM traffic | Feature/dtype constraints | Long context, supported head dims |
| Eager mode | Nothing | Slowest steady state | Debugging, exotic models, fast iteration |

## Failure modes & traps

- Padding to captured batch sizes wasting compute at awkward batch distributions; capture sizes should match traffic.
- Compile/capture time ignored in autoscaling: new replicas take minutes to serve, so scale-out lags bursts.
- Silent fallback to eager after a config change, doubling ITL with no error; alert on graph/compile status metrics.
- Numerical differences from fused kernels changing outputs slightly; validate quality, especially with quantisation stacked on top.
- Multi-LoRA or structured-output paths breaking graph capture assumptions.
- Benchmarking warm steady state only, while production has frequent restarts, canaries and scale events.

## Interview follow-ups

**Q1. Why do graphs help small batch most?** Model answer: launch overhead is fixed per kernel while GPU work per step shrinks with batch/model size, so overhead fraction grows.

**Q2. Piecewise vs full graphs?** Model answer: full captures the entire step for maximum gain but needs static behaviour; piecewise leaves dynamic segments (attention) outside, trading some gain for flexibility.

**Q3. torch.compile risks in production?** Model answer: startup/compile time, graph breaks, harder debugging, version sensitivity; mitigate with compile cache in image, warmup budget and eager fallback alerts.

**Q4. How choose attention backend?** Model answer: check feature support (paged KV, sliding window, MLA, dtype, head dim), then benchmark TTFT/ITL at production context lengths on target GPU.

**Q5. Cold start budget?** Model answer: image pull + weight load + compile + graph capture + warmup; each stage measured, cached or pre-warmed according to autoscaling SLO.

## Deep dive — derivations, edge cases and decision rules

Kernel-launch overhead is a fixed tax per operator, so its importance is determined by arithmetic intensity and batch size rather than by model size alone. If a decode step launches $K$ kernels, each costing $\ell$ seconds of CPU launch and scheduling time that is not overlapped, eager step time is approximately GPU busy time plus the exposed launch gap. CUDA graphs capture the kernel sequence once and replay it with one launch, removing most per-kernel CPU work, but they do not make the kernels themselves faster. Compilation through Inductor additionally fuses elementwise chains and may choose better matmul templates, reducing both $K$ and memory traffic; the two effects must be measured separately or gains get double-counted.

$$T_{\mathrm{eager}}\approx T_{\mathrm{GPU}}+K\ell_{\mathrm{exposed}},\qquad \mathrm{speedup}_{\mathrm{graph}}\approx \frac{T_{\mathrm{GPU}}+K\ell_{\mathrm{exposed}}}{T_{\mathrm{GPU}}+\ell_{\mathrm{replay}}}$$

For a memory-bound decode step, $T_{\mathrm{GPU}}$ is roughly weight bytes read divided by HBM bandwidth, nearly independent of small batch, whereas $K\ell$ is also fixed; hence graphs matter most at batch 1 to 16. As batch grows, matmuls become compute-bound, $T_{\mathrm{GPU}}$ rises, and the same absolute saving becomes a small percentage. Graph capture also pins static input and output buffers and often a private memory pool per captured shape, so capturing many batch sizes trades HBM that could hold KV cache for launch savings.

**Second hypothetical (distinct from the worked example).** Suppose a 3B FP8 model reads about 3 GB of weights per decode step; at 2 TB/s effective HBM bandwidth the weight-streaming floor is 1.5 ms, and attention plus sampling bring GPU time to 2.2 ms. With 600 kernels and 4 microseconds exposed launch cost each, eager time is $2.2+2.4=4.6$ ms; graph replay at 0.05 ms gives about 2.25 ms, roughly a 2x inter-token latency improvement. Sensitivity: if fusion first cuts kernel count to 250, eager time falls to 3.2 ms and the graph gain shrinks to about 30%; if batch rises to 64 and GPU time becomes 9 ms, the same 2.4 ms launch tax is only about 21% of eager time; if the runtime already overlaps launches on another stream, exposed $\ell$ may be near zero and graphs add risk without benefit.

Edge cases are mostly correctness and operability traps. Data-dependent control flow, dynamic shapes, CPU synchronisation inside the captured region, and allocations during capture either break capture or force graph breaks and recompiles. Padding to captured batch buckets wastes compute when request counts fall between buckets, and a bucket ladder that is too fine consumes memory and warmup time. Compiled kernels can regress on unseen shapes, change numerics through fusion and reduced-precision accumulation, or silently fall back for an unsupported operator, so a benchmark on one shape does not certify the fleet. Cold start is the other failure: autotuning and capture during scale-up can make a new replica miss its readiness deadline even while steady-state latency improves.

Decision rules with thresholds:

- If profiling shows GPU idle gaps above 15% of decode step time, then enable CUDA graphs for decode before buying larger GPUs.
- If batch is routinely above 64 and idle gaps are under 5%, then prioritise fusion, quantisation and scheduling over graph capture.
- If captured-shape memory would displace more than about 10% of KV capacity, then use a coarse bucket ladder such as powers of two and pad.
- If compile plus capture exceeds the autoscaling readiness budget, then bake caches into the image, warm up offline, or serve eager until graphs are ready.
- If a compiled build changes outputs beyond the agreed numeric tolerance on regression prompts, then block rollout regardless of speed.

### Sources

- [PyTorch documentation: torch.compile](https://docs.pytorch.org/docs/main/generated/torch.compile.html)
- [NVIDIA CUDA C++ Programming Guide: CUDA Graphs](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#cuda-graphs)

## Cheat sheet

- Graphs remove launch overhead; compile fuses ops; FlashAttention cuts HBM traffic.
- Gains largest at small batch/model; measure at production batch distribution.
- Static shapes required: padding and capture-size choice matter.
- Startup cost (compile+capture) is part of autoscaling design.
- Alert on silent eager fallback; validate numerics after enabling.
- Backend support matrix first, benchmark second.

A useful diagnostic is a GPU timeline trace: gaps between kernels indicate launch or CPU scheduling overhead that graphs can remove, while long saturated kernels indicate genuine compute or bandwidth limits that only better kernels, quantisation or parallelism will move. Optimising without that distinction wastes weeks — teams add graphs to a compute-bound workload, or rewrite kernels for a launch-bound one, and wonder why nothing changed.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
