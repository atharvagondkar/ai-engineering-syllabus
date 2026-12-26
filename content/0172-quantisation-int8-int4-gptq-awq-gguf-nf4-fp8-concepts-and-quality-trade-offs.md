---
title: Quantisation (INT8/INT4, GPTQ/AWQ/GGUF/NF4/FP8 concepts) and quality trade-offs
group: TRACK C — AI Engineering (builder track)
order: 172
---
# Quantisation (INT8/INT4, GPTQ/AWQ/GGUF/NF4/FP8 concepts) and quality trade-offs

## Definition
Quantisation reduces the numeric precision of model weights (and sometimes activations and KV cache) from FP16/BF16 to INT8, FP8, or INT4, shrinking memory and increasing throughput at some quality cost. GPTQ and AWQ are post-training weight-quantisation methods using calibration data to choose scales and protect important weights; GGUF is a file format (from the llama.cpp ecosystem) packaging quantised weights for CPU/GPU local inference; NF4 is a 4-bit NormalFloat format designed for normally distributed weights, used in QLoRA. The trade-off is always memory/speed versus measured quality on your task.

## Intuition
Weights are like a photograph: FP16 is the raw file, INT4 a well-compressed JPEG. Most viewers cannot tell, storage drops fourfold, and loading is faster — but zoom into fine detail (rare tokens, precise arithmetic, minority languages) and artefacts appear first. Good quantisation methods spend their limited precision budget where the model is most sensitive, like a photographer protecting faces while compressing sky.

## How it works / Formal theory
Weights are grouped (e.g. 64–128 per group) with a scale and zero-point per group: w ≈ scale × (q − zero). Finer groups track distribution better at slight overhead. GPTQ quantises layer by layer, using Hessian information from calibration data to compensate remaining weights for quantisation error. AWQ identifies salient weight channels by activation magnitude and scales them up before quantising, protecting the weights that matter most. FP8 (E4M3/E5M2) keeps floating-point range, suiting activations and newer GPU tensor cores; INT8 suits weights and some activation paths; INT4 weight-only with FP16 activations is the common local/serving sweet spot.

```text
memory: 8B model  FP16 ≈ 16 GB | INT8/FP8 ≈ 8 GB | INT4 ≈ 4-4.5 GB
speed:  decode is bandwidth-bound -> fewer bytes, faster tokens
        (until dequantisation compute or kernel efficiency limits)
quality: typically INT8/FP8 ≈ negligible loss; INT4 small but
         task-dependent; below 4-bit degrades quickly
```

KV-cache quantisation (FP8/INT8) separately buys concurrency for long contexts.

## Diagram

```text
  weights bf16 (16-bit) --quantise--> INT8 / INT4 / FP8 / NF4
  70B model memory:  bf16 140GB | INT8 70GB | INT4 ~35-40GB
  GPTQ/AWQ: calibration data picks scales, protect salient weights
  GGUF k-quants: mixed precision per tensor, CPU/local friendly
  trade: memory + decode speed  vs  quality (maths/JSON slices first)
```

## Worked example
Hypothetical: serving a fine-tuned 8B extractor. FP16 needed a 40GB GPU class for weights plus KV headroom; INT4 AWQ weights (~4.6GB) fit a 24GB card with room for larger batches. Throughput rose from 1,150 to 1,900 requests/minute, p95 latency fell 35%. Quality on the frozen eval: field accuracy 95.8% FP16, 95.7% FP8, 95.1% INT4 AWQ, 93.9% naive INT4 round-to-nearest — method mattered as much as bit-width. The team shipped INT4 AWQ for the high-volume path and kept FP8 for a low-volume accuracy-critical path.

## Comparisons & trade-offs
| Scheme | Memory vs FP16 | Quality risk | Best for |
|---|---|---|---|
| FP8 | ½ | Very low on supported GPUs | Serving throughput, KV cache |
| INT8 (GPTQ/AWQ) | ½ | Low | Broad compatibility |
| INT4 GPTQ/AWQ | ¼ | Low–moderate, task-dependent | Local, cost-sensitive serving |
| NF4 | ¼ | Low for frozen base | QLoRA training |
| GGUF Q4/Q5 variants | ¼–⅓ | Low–moderate | llama.cpp CPU/GPU local use |
| ≤3-bit | <¼ | High | Only with strong evidence |

## Failure modes & traps
Quantising then evaluating on generic benchmarks while your task — code, maths, a specific language — degrades more. Calibration data unrepresentative of production prompts, misallocating precision. Double quantisation: merging LoRA into an already quantised base, or quantising twice through format conversions. Assuming speed scales with bit-width when kernels or dequantisation overhead dominate, especially small batches. Activation outliers breaking INT8 activation quantisation. Forgetting that smaller weights do not shrink KV cache unless separately quantised, so concurrency may not improve. And shipping quantised artefacts without recording method, group size, and calibration set — irreproducible quality.

## Interview follow-ups
**Q: GPTQ versus AWQ?** A: GPTQ compensates errors via Hessian-guided updates; AWQ protects salient channels identified by activations. Both calibration-based; AWQ often faster to quantise, quality comparable — measure on your eval.
**Q: Why does INT4 speed decode?** A: Decode is memory-bandwidth-bound; quarter-size weights mean roughly quarter bytes read per step, minus dequantisation overhead.
**Q: What is NF4 for?** A: Information-theoretically matched 4-bit format for normal weight distributions; QLoRA's frozen base.
**Q: How do you validate a quantised model?** A: Same frozen task eval plus capability/safety slices, FP16 versus quantised paired comparison, and latency/throughput under load.
**Q: Quantise KV cache?** A: FP8 KV usually near-lossless and doubles context concurrency; validate on long-context tasks.

## Implementation notes
Treat quantisation as a model change requiring the full evaluation gate: task quality, slices, safety probes, and load behaviour. Calibrate on representative production-like prompts, including long contexts and minority categories. Record artefact lineage — base checkpoint, method, group size, calibration data version — in the model registry. Benchmark on target hardware; kernel support varies enough that paper speedups may not materialise on your GPU or batch profile. Consider mixed strategies: FP8 for accuracy-critical paths, INT4 for bulk, and routing by task value. For local deployment, GGUF variants let you trade size against quality per device tier; test on the weakest device you support. Watch memory accounting holistically: weights, KV cache, activations, and fragmentation together decide whether a model fits, not weights alone. Revisit choices when engines add better kernels — yesterday's slow format can become today's fastest.

## Cheat sheet
- Group-wise scales; GPTQ compensates, AWQ protects salient channels.
- 8B: FP16 16GB → INT8/FP8 8GB → INT4 ~4.5GB.
- Decode speedup from bandwidth savings; kernels decide reality.
- NF4 for QLoRA; GGUF for llama.cpp local inference.
- Re-evaluate task quality after quantising — always paired vs FP16.
