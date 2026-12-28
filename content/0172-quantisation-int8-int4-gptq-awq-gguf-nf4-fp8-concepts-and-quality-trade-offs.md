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

## Deep dive — derivations, edge cases and decision rules

Group-wise affine quantisation maps a floating-point weight $w$ to an integer code $q$ using a scale $s$ and zero-point $z$ shared by a group of $g$ weights. The reconstruction error is bounded by half a step, $|w - \hat{w}| \le s/2$, where $s \approx (\max-\min)/(2^b-1)$ for $b$ bits. Two consequences follow. First, a single outlier in a group stretches $s$ and coarsens every other weight in that group, which is why group size (typically 64 or 128) trades accuracy against scale overhead. Second, error variance scales roughly as $s^2/12$ under a uniform-error assumption, so dropping from 8 to 4 bits multiplies step size by about 17 and error variance by roughly 289 before any error compensation — the gap GPTQ and AWQ exist to close.

$$q = \text{clamp}\left(\text{round}\left(\frac{w}{s}\right) + z\right), \qquad \hat{w} = s(q - z), \qquad \text{overhead} \approx \frac{16 + 16}{g} \text{ bits/weight}$$

GPTQ minimises layer output error $\|WX - \hat{W}X\|^2$ over calibration inputs $X$, quantising columns sequentially and updating the still-unquantised weights using inverse-Hessian information, so later weights absorb earlier rounding errors. AWQ instead observes that a small fraction of channels, identified by activation magnitude, disproportionately affect output; scaling those channels up before quantisation reduces their relative error at the cost of slightly larger error elsewhere. NF4 replaces uniform steps with quantiles of a normal distribution, matching where weights actually concentrate.

Hypothetical worked example: a 13B model has FP16 weights of 26 GB. INT4 with group size 128 stores 4 bits per weight plus a 16-bit scale and 16-bit zero per group, i.e. $4 + 32/128 = 4.25$ bits/weight, giving $13\times10^9 \times 4.25/8 \approx 6.9$ GB. Group size 32 raises this to $4 + 1 = 5$ bits/weight, or about 8.1 GB — 17% more memory for finer scales. On a 24 GB card, the 6.9 GB version leaves roughly 15 GB for KV cache after runtime overhead; at a hypothetical 0.5 MB of KV per token, that is about 30,000 tokens of total context across concurrent sequences. Sensitivity: if quality at group 128 misses the eval gate but group 32 passes, the 1.2 GB difference costs about 2,400 KV tokens of concurrency. Conversely, moving to INT8 (about 13.5 GB with overhead) nearly halves KV headroom. Bit-width decisions are therefore also concurrency decisions, not only quality decisions.

Edge cases: activation quantisation fails where outlier activations appear in specific channels, which is why weight-only INT4 with FP16 activations is common while full INT8 needs smoothing tricks. Calibration on short prompts can miss long-context activation ranges. Quantising an already-quantised artefact, or merging a LoRA trained against a quantised base into FP16 then re-quantising, compounds error invisibly. Small-batch decode may gain nothing if dequantisation kernels are inefficient; the bandwidth saving is real only if the kernel fuses dequantisation into the matmul.

Decision rules: (1) Default to FP8 or INT8 when memory allows; measured quality loss is usually within eval noise. (2) Adopt INT4 GPTQ/AWQ only if paired task eval drops by less than a pre-set budget, e.g. 0.5 percentage points, including worst slice. (3) Prefer group 128; drop to 64 or 32 only when evals show the gain. (4) Never quantise below 4 bits for production without task-specific evidence. (5) Benchmark tokens/s on target hardware at production batch sizes; reject formats whose speedup is under 15% despite halved memory, since kernel overhead is eating the benefit.

Calibration-set design deserves the same rigour as the quantiser. GPTQ and AWQ both infer importance from activations on calibration prompts; a set drawn only from short English chat will under-protect channels that matter for code, mathematics or other languages, and the resulting artefact can pass headline benchmarks while failing production slices. A practical check is to quantise twice with disjoint calibration sets and compare slice evals: large divergence signals calibration sensitivity rather than inherent bit-width loss. Recording calibration provenance alongside group size and method makes that diagnosis possible months later, when the original quantisation run is otherwise unreproducible.

### Sources
- [GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers (arXiv:2210.17323)](https://arxiv.org/abs/2210.17323)
- [AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration (arXiv:2306.00978)](https://arxiv.org/abs/2306.00978)

## Cheat sheet
- Group-wise scales; GPTQ compensates, AWQ protects salient channels.
- 8B: FP16 16GB → INT8/FP8 8GB → INT4 ~4.5GB.
- Decode speedup from bandwidth savings; kernels decide reality.
- NF4 for QLoRA; GGUF for llama.cpp local inference.
- Re-evaluate task quality after quantising — always paired vs FP16.
