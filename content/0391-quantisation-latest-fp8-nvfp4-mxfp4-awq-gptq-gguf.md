---
title: Quantisation latest: FP8, NVFP4/MXFP4, AWQ, GPTQ, GGUF
group: Latest — Dec 2026 update
order: 391
---
# Quantisation latest: FP8, NVFP4/MXFP4, AWQ, GPTQ, GGUF

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Quantisation represents weights, activations or KV cache in lower-precision formats — FP8, FP4 variants (NVFP4, MXFP4), INT8/INT4 via AWQ/GPTQ, or GGUF files for llama.cpp-class runtimes — to cut memory, bandwidth and cost, ideally with negligible quality loss. The engineering task is choosing format, granularity and calibration per model and hardware, then proving quality on your own evals.

## Intuition

Decode reads every weight for every token, so halving weight bytes roughly halves the memory-bandwidth bottleneck and doubles capacity for KV cache. The risk is numeric: a few outlier weights/activations carry disproportionate importance, and naive rounding destroys them. Modern methods protect salient channels or use floating-point formats whose range matches the data.

## How it works / Formal theory

Weight-only quantisation (AWQ, GPTQ) stores weights at 4/8 bits, dequantising to FP16/BF16 for compute; it mainly saves memory and bandwidth. AWQ identifies salient weight channels from activation magnitudes and scales them before quantising. GPTQ uses approximate second-order (Hessian) information to compensate rounding errors layer by layer. Both need calibration data representative of deployment inputs.

FP8 (E4M3/E5M2) quantises weights and often activations/KV, enabling native FP8 tensor-core compute on Hopper-class and later GPUs — throughput gains beyond memory savings. FP4 formats (NVFP4 with micro-scaling, MXFP4 block formats) push further on Blackwell-class hardware, with block scales preserving local range. GGUF is a file/container format bundling quantisation schemes (Q4_K_M, Q8_0 etc.) optimised for CPU/edge inference in llama.cpp.

```text
weight_bytes = params x bits/8  (+ scales/zero-points overhead)
8B model: BF16 16 GB | FP8/INT8 8 GB | INT4/FP4 ~4-4.5 GB
decode_ceiling_tokens_s ~= memory_bandwidth / weight_bytes_read_per_token (batch=1)
```

Granularity matters: per-tensor scales are crude; per-channel/per-group (e.g. group 128) scales track local range at small overhead. KV-cache FP8 halves cache bytes, doubling context/concurrency, with usually small quality effect — test long-context retrieval specifically.

## Diagram

```text
+--------------------------------------------------------------------+
| Quantisation latest: FP8, NVFP4/MXFP4, AWQ, GPTQ, GGUF             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Bytes/token-step drive decode: fewer bits -> less bandwidth,    |
| more KV room                                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. FP8: balanced, native compute on recent GPUs                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. AWQ protects salient channels                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. GGUF = edge/CPU container and schemes, not a GPU serving format |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a 32B model in BF16 needs 64 GB weights — one 80 GB GPU leaves little KV room. FP8 weights (32 GB) plus FP8 KV free roughly half the card for cache, enabling far higher concurrency; INT4 AWQ (~17 GB) might fit a 24 GB card entirely. Quality gate: run your task eval (say 2,000 labelled cases) plus perplexity and long-context needle tests for BF16 vs FP8 vs AWQ-INT4. If FP8 loses 0.2 points and AWQ loses 1.5 points on extraction accuracy, and the product SLO allows 0.5, FP8 ships and AWQ does not — regardless of benchmark claims from the model card. Calibration set must include your languages, code, tables and tool-call formats, not generic web text.

## Comparisons & trade-offs

| Format/method | Bits | Compute benefit | Quality risk | Hardware/runtime |
|---|---|---|---|---|
| FP8 (W8A8, KV FP8) | 8 | Native tensor cores, bandwidth | Low–medium | Hopper+/recent GPUs, vLLM etc. |
| NVFP4/MXFP4 | 4 | Highest on supporting GPUs | Medium, block scaling helps | Blackwell-class for native speed |
| AWQ INT4 | 4 weight-only | Bandwidth/capacity | Medium; salient-channel protection | Broad GPU support |
| GPTQ INT4 | 4 weight-only | Bandwidth/capacity | Medium; calibration-sensitive | Broad, mature tooling |
| GGUF Q4/Q8 | 4–8 mixed | CPU/edge efficiency | Varies by scheme | llama.cpp, local/edge |

## Failure modes & traps

- Calibrating on generic text then deploying on code, finance tables or another language; activation outliers differ by domain.
- Trusting average benchmark deltas while your tail task (exact extraction, tool JSON) degrades sharply.
- Quantising KV cache without long-context retrieval tests; small per-token errors compound over 100k tokens.
- Assuming 4-bit always faster: dequantisation overhead and kernel support decide; on some hardware FP8 beats INT4 end-to-end.
- Forgetting scale/zero-point overhead and embedding/LM-head exclusions in memory maths.
- Mixing quantised weights with LoRA adapters never tested together; adapter deltas may need higher precision.

## Interview follow-ups

**Q1. Weight-only vs weight+activation quantisation?** Model answer: weight-only saves memory/bandwidth, compute stays FP16; W8A8/FP8 also accelerates matmuls on supporting tensor cores but activation outliers make it harder.

**Q2. AWQ vs GPTQ?** Model answer: AWQ scales salient channels identified from activations; GPTQ compensates rounding using Hessian approximations. Both need calibration; choose by measured quality/speed on your model and runtime.

**Q3. How do you validate?** Model answer: task evals with confidence intervals, perplexity, long-context retrieval, structured-output validity, and latency/throughput on target hardware — per format, before rollout, with canary after.

**Q4. Why quantise KV cache?** Model answer: halves cache bytes (FP8), raising concurrency/context; risk concentrated in long-context fidelity, so test retrieval at max context.

**Q5. When is GGUF the answer?** Model answer: CPU/edge/local deployment with llama.cpp, where its mixed-precision schemes and mmap loading beat GPU-oriented formats.

## Deep dive — derivations, edge cases and decision rules

Quantisation trades numerical resolution for bytes moved and stored. For uniform $b$-bit quantisation over a range, the step size is $\Delta=(\max-\min)/(2^b-1)$; under the usual high-resolution approximation, rounding error is uniform on $[-\Delta/2,\Delta/2]$ with variance $\Delta^2/12$. Each added bit halves $\Delta$ and quarters mean-squared error, the familiar roughly 6 dB of signal-to-noise ratio per bit. Real formats differ in how they spend metadata: group-wise INT4 with a 16-bit scale per 128 weights costs $4+16/128=4.125$ bits per weight before zero-points, while block floating-point formats such as NVFP4 and MXFP4 attach shared exponents to small blocks so local dynamic range is preserved. FP8 keeps exponent range in every element, which helps activations and KV cache, whereas 4-bit weight formats rely on calibration, saliency protection or error compensation.

$$\Delta=\frac{\max-\min}{2^b-1},\qquad \mathrm{MSE}\approx\frac{\Delta^2}{12},\qquad \text{effective bits/weight}=b+\frac{\text{scale bits}}{\text{group size}}$$

**Second hypothetical (distinct from the worked example).** A 70B-parameter model needs about 140 GB for BF16 weights, 70 GB in FP8, and roughly $70\cdot4.125/8\approx36.1$ GB in group-128 INT4. If a GPU could sustain a hypothetical 2 TB/s purely reading weights for batch-one decode, the weight-only upper bounds are about 14, 29 and 55 tokens/s respectively, before KV reads, kernel inefficiency and sampling overhead. Sensitivity changes with batch size: at batch 32, weight reads amortise across sequences, compute and KV bandwidth matter more, and a format with slower dequantisation can lose despite smaller weights. Context length has the same effect through KV traffic; quantising weights while leaving a huge BF16 KV cache may disappoint on long-context serving, whereas FP8 KV can matter more than moving weights from FP8 to INT4.

AWQ protects salient weight channels identified from activation magnitudes; GPTQ uses approximate second-order information to compensate remaining weights after rounding. Both depend on calibration data resembling deployment traffic, including languages, code, tables and tool-call syntax. NVFP4 and MXFP4 are attractive where hardware executes low-precision block formats natively; on older GPUs they may be dequantised into wider types and deliver memory savings without proportional speed. GGUF serves a different niche: CPU and edge inference with llama.cpp-style kernels, mixed-precision tensors and memory-mapped loading, rather than datacentre batch serving. Edge cases include outlier activations breaking per-tensor FP8 scales, structured-output validity degrading before perplexity moves, and long-context retrieval failing under aggressive KV quantisation while short benchmarks look unchanged.

Choose by hardware path and measured task loss. If the GPU has native FP8 tensor cores and the model must serve high concurrency, then try FP8 weights and KV first as the low-risk baseline. If memory capacity is the binding constraint and calibration data are representative, then evaluate AWQ or GPTQ INT4 against FP8 on task accuracy, structured-output validity and long-context retrieval. If the deployment target is CPU, laptop or edge, then evaluate GGUF quantisation levels by tokens/s and perplexity on that device, not by GPU benchmarks. If a format loses more than your pre-set margin, for example 0.5 percentage points on the primary task or any material rise in invalid tool calls, then reject it regardless of memory savings. If kernels dequantise to BF16 on your hardware, then claim capacity benefits only and do not promise latency gains.

Evaluation must separate weight, activation and KV quantisation, because their failure signatures differ. Weight-only INT4 mainly risks task accuracy; activation FP8 risks outlier-driven errors on unusual inputs; KV quantisation risks long-context fidelity while short tests stay clean. Change one axis at a time against the BF16 baseline, then combine the winners and retest, since errors compound. Report memory as a full budget — weights, scales, KV at target concurrency, activations and fragmentation — rather than weight size alone. A format that fits the model but leaves no room for the context length users need has not actually made the deployment feasible.

### Sources

- [AWQ: activation-aware weight quantisation (arXiv:2306.00978)](https://arxiv.org/abs/2306.00978)
- [GPTQ: accurate post-training quantisation (arXiv:2210.17323)](https://arxiv.org/abs/2210.17323)

## Cheat sheet

- Bytes/token-step drive decode: fewer bits → less bandwidth, more KV room.
- FP8: balanced, native compute on recent GPUs. FP4: max compression, newer hardware.
- AWQ protects salient channels; GPTQ compensates via Hessian; both need representative calibration.
- GGUF = edge/CPU container and schemes, not a GPU serving format.
- Gate every format on your task evals, structured-output validity and long-context tests.
- Include scales overhead and unquantised layers in memory arithmetic.

Before committing, run a controlled comparison on identical traffic replay: same prompts, arrival pattern, SLO thresholds and GPU count, reporting goodput, cost per successful request and p95/p99 latencies for each candidate configuration. Architectural elegance is not evidence; the replay either shows an SLO or cost advantage worth the operational complexity, or it does not.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
