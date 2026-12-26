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
