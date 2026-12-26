---
title: Quantisation
group: Latest — Dec 2026 update
order: 271
---
# Quantisation

> L6. Models, post-training & inference (2026)

## Definition
Quantisation represents weights (and sometimes activations and KV cache) in fewer bits — INT8, INT4, FP8, or mixed formats — to reduce memory footprint, memory-bandwidth demand and cost, at some risk to quality. Methods include GPTQ and AWQ (weight-only, calibration-based), GGUF k-quants for llama.cpp-style local inference, and FP8 for datacentre GPUs with native support. NF4 is the 4-bit format used in QLoRA training.

## Intuition
A bf16 weight is a number written to many decimal places; most of those digits barely affect the answer. Quantisation rounds weights to a coarser grid, like compressing a photo: at high quality nobody notices, pushed too far artefacts appear first in the hardest regions — here, rare tokens, maths, and long-context reasoning. Because decode speed is limited by reading weights from memory, halving the bytes roughly doubles potential decode speed on bandwidth-bound hardware, which is why a 4-bit 70B model can run on a single consumer GPU.

## How it works
The basic scheme maps a range of floats to integers with a scale and zero-point, usually per group of 64–128 weights to handle outliers:

```
q = clamp(round(w / scale) + zero_point);   w_hat = (q - zero_point) * scale
memory ~= params * bits / 8   (plus scales/zero-points overhead)
70B model: bf16 140 GB | INT8 70 GB | INT4 ~35-40 GB with overhead
```

GPTQ uses calibration data and Hessian information to quantise layer by layer, compensating error in remaining weights. AWQ observes that a small fraction of salient weights (identified by activation magnitude) matter most and protects them via per-channel scaling. FP8 (E4M3/E5M2) keeps floating-point range, suits activations as well as weights, and is fast on H100-class hardware. GGUF k-quants mix bit-widths by tensor importance for CPU/GPU local inference. Activation quantisation is harder due to outliers; smooth-quant style migration of difficulty from activations to weights helps. KV-cache quantisation (FP8/INT8) extends context or concurrency. Always evaluate on your task set: perplexity deltas understate damage to exact-match tasks like extraction, code and arithmetic.

## Diagram

```text
  quantisation:
  memory ~= params x bits/8 (+ scales overhead)
  70B: bf16 140GB | INT8 70GB | INT4 ~35-40GB
  methods: GPTQ/AWQ (calibrated weight-only), GGUF k-quants
  (local), FP8 (native datacentre), NF4 (QLoRA training)
  validate slices: maths/JSON/safety degrade before prose does
```

## Worked example (hypothetical)
Hypothetical: a team wants a 70B open-weight model for internal document QA. bf16 needs 140 GB — two 80 GB GPUs with tensor parallelism, hypothetical $4.40/hour. INT8 fits one GPU at $2.20/hour with quality within noise (golden-set accuracy 91.2% vs 91.5%). AWQ INT4 fits a 48 GB card at $1.10/hour, accuracy 90.1% overall but maths-slice accuracy drops from 84% to 76%. Decision: INT4 for summarisation traffic, INT8 for the finance-QA slice, routed by task type; both evaluated monthly against the bf16 reference. On the edge, a 3B model quantised to INT4 (~1.9 GB) runs on-device for offline form assistance, accepting lower quality for privacy and zero connectivity.

Mixed-precision strategies often beat uniform bit-widths: keep embeddings, output heads and sensitive layers at higher precision while quantising bulk MLP weights aggressively, and treat KV-cache quantisation as a separate decision with its own eval. Calibration set choice matters too — a few hundred representative prompts usually suffice for GPTQ/AWQ, but they must match production language, domain and sequence lengths, or salient-weight protection targets the wrong weights.
 Report quantisation results with hardware, kernel and batch size stated, because speed claims without that context cannot be reproduced or compared fairly by readers.

## Comparisons & trade-offs
| Format | Bits | Typical quality loss | Hardware | Use |
|---|---|---|---|---|
| FP8 | 8 | Minimal | H100+ datacentre | Production serving, activations+weights |
| INT8 (GPTQ/AWQ) | 8 | Very small | Broad GPU support | Safe default compression |
| INT4 (AWQ/GPTQ) | 4 | Small-moderate, task-dependent | GPU serving | Cost-sensitive serving |
| GGUF Q4_K_M etc | ~4-5 | Moderate | CPU/Apple/consumer GPU | Local and edge |
| NF4 | 4 | Training-oriented | GPU training | QLoRA base model |

## Failure modes & traps
Quoting perplexity while your product needs exact JSON or arithmetic, where quantisation damage concentrates. Quantising with calibration data unlike production (different language or domain), misprotecting salient weights. Forgetting scales/zero-point and KV-cache memory in fit calculations. Assuming 4-bit is always 4x faster: dequantisation overhead and compute-bound prefill limit gains. Shipping a quantised model without re-running safety/refusal evals — behaviour can shift. Mixing quantised weights with incompatible kernels that silently fall back to slow paths.

## Interview follow-ups
**Q: Why does quantisation speed up decode more than prefill?** A: Decode is bandwidth-bound reading weights per token; prefill is compute-bound over many tokens, so fewer bytes helps decode most.
**Q: GPTQ vs AWQ in one line each?** A: GPTQ compensates quantisation error using Hessian-guided updates; AWQ protects salient weights identified by activation scales.
**Q: How do you validate a quantised model?** A: Same golden set as bf16 reference, slice-level deltas, exact-match and safety slices, latency/memory measured on target hardware.
**Q: When is FP8 preferable to INT4?** A: When hardware supports it natively and quality/activation handling matter more than maximum compression; INT4 wins on memory-constrained or edge targets.
**Q: What else can be quantised besides weights?** A: Activations and KV cache; KV quantisation buys context length and concurrency at some attention-quality risk.

## Cheat sheet
- Memory approx params x bits/8 + overhead; 70B: 140 GB bf16, ~38 GB INT4.
- Group-wise scales (64–128 weights) tame outliers.
- AWQ protects salient weights; GPTQ compensates error via Hessian; FP8 suits H100 serving.
- Evaluate task slices, not just perplexity; maths/code/extraction degrade first.
- Decode gains track bandwidth saved; verify kernels actually accelerate on your GPU.
