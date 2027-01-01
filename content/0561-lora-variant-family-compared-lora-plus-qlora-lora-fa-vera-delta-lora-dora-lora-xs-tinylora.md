---
title: 'The LoRA variant family compared: LoRA+, QLoRA, LoRA-FA, VeRA, Delta-LoRA, DoRA, LoRA-XS and TinyLoRA — what each freezes, shares or reparameterises, whole-model parameter counts, what it actually saves, and when it fails'
group: Latest — Dec 2026 update
order: 561
---

# The LoRA variant family compared: LoRA+, QLoRA, LoRA-FA, VeRA, Delta-LoRA, DoRA, LoRA-XS and TinyLoRA — what each freezes, shares or reparameterises, whole-model parameter counts, what it actually saves, and when it fails

> Parameter-efficient fine-tuning · AI Engineering

## Definition

**Every LoRA variant is an answer to a different question, and most confusion comes from treating them as rungs on one "smaller is better" ladder.** LoRA itself asks: can a low-rank update replace a full-rank one? **LoRA+** asks whether the two LoRA matrices should learn at different rates. **QLoRA** asks whether the *frozen base* can be stored in 4 bits while adapters train in higher precision. **LoRA-FA** asks whether freezing one adapter matrix collapses the activation memory you must store for its gradient. **VeRA** asks whether the adapter basis can be frozen, random and shared across layers, leaving only per-module scaling vectors to train. **Delta-LoRA** asks whether the change in the adapter should also be written into the base weights. **DoRA** asks whether magnitude and direction should be trained separately. **LoRA-XS** asks whether the update can live entirely inside the base weight's own singular-vector basis, training only a small core matrix. **TinyLoRA** asks the extreme version: can that core be parameterised by a handful of scalars tied across the whole model — and its famous answer, 13 parameters, holds only under reinforcement learning with verifiable rewards on a model that already largely has the skill.

The baseline mechanics — $\Delta W = (\alpha/r)BA$, the $r(d+k)$ parameter count, rank/alpha/learning-rate rules, NF4 basics, merge versus multi-adapter serving — are already taught in [parameter-efficient fine-tuning (LoRA, QLoRA, adapters)](0164-parameter-efficient-fine-tuning-lora-qlora-adapters.html) and [fine-tuning: SFT, LoRA/QLoRA and evaluation](0268-fine-tuning-sft-lora-qlora-evaluation.html), and are not re-taught here. This lesson is the variant family as one comparison: what each variant freezes, shares or reparameterises; the exact trainable-parameter count per matrix *and* extrapolated to a whole model; what memory or compute it actually saves (trainable parameters, frozen-weight storage, activations, optimiser state, adapter storage and training compute are six different budgets); the quality evidence; and the failure mode that should stop you reaching for it. Serving consequences connect to [multi-LoRA serving](0395-multi-lora-serving.html) and [harness adapter serving: runtime LoRA vs merge vs GGUF](0499-harness-adapter-serving-runtime-lora-vs-merge-vs-gguf-decode-overhead-and-kv-cache-effects.html).

> Evidence note: seed post Lan Chu, 2026-12-30, https://lnkd.in/p/dyZ-yg8V — "fine-tune a 7B model by updating only 13 numbers", worked on one 6,144×2,048 matrix from Qwen3-1.7B, covering LoRA, LoRA+, QLoRA, LoRA-FA, VeRA, Delta-LoRA, DoRA and TinyLoRA. Its per-matrix arithmetic checks out; its framing does not. The 13-parameter result is GRPO reinforcement learning on GSM8K math on Qwen2.5-7B-Instruct (base 76% → 91%, full fine-tuning ≈95%), not generic fine-tuning and not on the Qwen3-1.7B used for the worked matrix; supervised fine-tuning at the same 13 parameters reaches only 83%. The seed also simplifies QLoRA as a "smaller base model" (wrong: same model, 4-bit storage), omits Delta-LoRA's scaling/warmup, describes DoRA's magnitude loosely, and gives per-matrix VeRA counts without the whole-model total. LoRA-XS — the step TinyLoRA builds on — is missing entirely. Everything below is from the primary papers and the Qwen3-1.7B config linked in Sources, checked 2026-12-31; near-duplicate LinkedIn clusters repeating these claims (including a "70B / TinyLoRA: 13" version with a wrong mechanism) are not corroboration and nothing is copied from them.

## Intuition

Think of adapting a model as editing a book you are not allowed to reprint. LoRA tapes a thin correction slip over each page: two small matrices whose product is the edit. The variants then argue about different costs of that process. LoRA+ says the two halves of the slip should be revised at different speeds. QLoRA says the book itself can be kept in a compressed photocopy while you write the slips. LoRA-FA says if one half of the slip is printed in advance and never revised, you no longer need to keep a full copy of every page you read in order to revise the other half. VeRA prints the *same* random slip template for every page and only lets you write a row of volume knobs per page. Delta-LoRA breaks the rule and writes each revision into the book itself, so the slips stop being removable. DoRA splits each edit into "how loud" and "which direction" and trains both. LoRA-XS says the only edits allowed are recombinations of directions already in the page, controlled by a tiny mixing board. TinyLoRA wires every mixing board in the building to the same 13 knobs — which works when the job is turning up a performance the model can already give (RL elicitation), and largely fails when the job is teaching it something new (SFT knowledge injection). Naming which cost each variant attacks is the whole skill; a variant that shrinks adapter storage does nothing for your activation memory, and a variant that shrinks trainable parameters by a million-fold may shrink your training bill by almost nothing, because rollouts, activations and the frozen base still cost what they cost.

## The baseline in one paragraph (cross-link, not re-teaching)

For a frozen weight $W \in \mathbb{R}^{d \times k}$, LoRA trains $B \in \mathbb{R}^{d \times r}$ (zero-initialised) and $A \in \mathbb{R}^{r \times k}$ (random Gaussian), giving $W' = W + (\alpha/r)BA$ with $r(d+k)$ trainable parameters per adapted module; the adapter can be merged into $W$ for inference with no extra latency, or kept separate for multi-adapter serving. That, plus rank/alpha/LR practice and optimiser-memory maths, is [0164](0164-parameter-efficient-fine-tuning-lora-qlora-adapters.html) and [0268](0268-fine-tuning-sft-lora-qlora-evaluation.html). Everything below is measured against that baseline on a fixed worked example so the numbers are comparable.

## Worked counts: one matrix, then the whole model

The seed's matrix is real: Qwen3-1.7B has hidden size 2,048, intermediate size 6,144, 28 layers, 16 attention heads, 8 KV heads, head dim 128 (primary config in Sources), so a 6,144×2,048 matrix is an MLP gate/up projection. Per that single matrix at rank $r=16$: $W$ has 12,582,912 entries; LoRA trains $16 \times (6{,}144 + 2{,}048) = 131{,}072$ (≈1.04% of $W$). But nobody fine-tunes one matrix. Adapting all seven linear modules per layer (q 2048×2048, k/v 1024×2048, o 2048×2048, gate/up 6144×2048, down 2048×6144) across 28 layers means 196 adapted modules, and the whole-model counts are the ones that decide storage, optimiser memory and per-tenant cost:

| Variant (r=16 unless stated) | Per seed matrix 6144×2048 | Whole Qwen3-1.7B, all-linear | Formula per module |
|---|---:|---:|---|
| LoRA | 131,072 | 17,432,576 | $r(d+k)$ |
| LoRA+ | 131,072 | 17,432,576 | same as LoRA; optimiser only |
| QLoRA | 131,072 | 17,432,576 | same adapters; base stored 4-bit |
| LoRA-FA (train B only) | 98,304 (75% of LoRA) | 9,175,040 (52.6% of LoRA) | $r \cdot d$ |
| VeRA | 6,160 (4.7% of LoRA) | 576,576 (3.3% of LoRA) | $d + r$ (b per module, d per module) |
| VeRA at its usual r=256 | 6,400 | 623,616 | $d + r$; raising r is nearly free |
| Delta-LoRA | 131,072 | 17,432,576 | same as LoRA; $W$ also moves |
| DoRA | 133,120 (+1.6%) | 17,948,672 (+3.0%) | $r(d+k) + k$ |
| LoRA-XS (r=16) | 256 | 50,176 | $r^2$ per module |
| LoRA-XS (r=2, TinyLoRA's setting) | 4 | 784 | $r^2$ per module |
| TinyLoRA (u=13, untied) | 13 | 2,548 | $u$ per module |
| TinyLoRA (u=13, fully tied) | — | **13 total** | one shared $v \in \mathbb{R}^u$ |

Three readings matter. First, per-matrix percentages mislead in both directions: VeRA's "6,160" is per adapted matrix — the $b$ vectors are per-module and dominate (6,144 of the 6,160), so the whole model trains 576,576, still only 3.3% of LoRA's count, but not 6,160 total. Second, rectangular shapes change ratios: LoRA-FA halves trainable parameters only for square matrices; on the seed matrix it keeps 75%, and whole-model 52.6%, because $B$ is the larger factor wherever output dim exceeds input dim. Third, TinyLoRA's 13 is a *tying* statement, not a per-module statement: untied it would be 2,548, and the headline requires one $v$ shared across all 196 modules and 28 layers.

Now translate counts into the budgets they actually move. Adapter storage in bf16: LoRA ≈34.9 MB per adapter, VeRA ≈1.15 MB, LoRA-XS at r=16 ≈0.10 MB, TinyLoRA 26 bytes plus config/seed. Across 10,000 per-tenant adapters that is ≈349 GB versus ≈11.5 GB versus ≈1 GB versus a rounding error — the regime where tiny adapters are a genuine product lever (see the PM companion in Sources). Optimiser state tells a smaller story: Adam's two fp32 moments cost 8 bytes per trainable parameter, so LoRA carries ≈139 MB of moments and VeRA ≈4.6 MB — real, but small next to a ≈3.44 GB bf16 frozen base (≈1.72B parameters including the tied embedding) and next to activations at any serious sequence length. QLoRA attacks that base term: 4-bit NF4 with double quantisation is ≈4.13 bits per parameter, so the frozen base drops to ≈0.89 GB, roughly 4× less *frozen-weight storage* — not 4× less total training memory, because activations, KV cache, adapters, gradients and optimiser state are unchanged, and not faster, because weights are dequantised on the fly for compute. LoRA-FA attacks a different term again: the adapter activation stored for $B$'s gradient falls from the input $x$ (2,048 values per token on the seed matrix) to $Ax$ (16 values), a 128× cut *for that adapter activation*; whole-model, adapter inputs sum to 516,096 values per token across 196 modules versus 3,136 values of $Ax$, but attention, MLP and norm activations remain, which is why the paper reports up to 1.4× *overall* memory reduction versus LoRA, not 128×.

$$ \text{trainable} \;\ne\; \text{storage} \;\ne\; \text{activation memory} \;\ne\; \text{optimiser state} \;\ne\; \text{training compute} $$

## Deep dive: each variant, mechanism, evidence, failure mode

- **LoRA+ (Hayou, Ghosh, Yu; ICML 2024) — same parameters, asymmetric learning rates.** Nothing about the adapter changes; the optimiser uses $\eta_B = \lambda \eta_A$ with $\lambda \gg 1$. The claim is a width-scaling/feature-learning one: in the infinite-width, fixed-rank analysis, efficient feature learning needs $\eta_A = \Theta(1/n)$ and $\eta_B = \Theta(1)$, so a single shared learning rate is structurally wrong, not merely untuned. Empirically $\lambda$ lands around 2–16 depending on model, task and initialisation (the standard $B=0$ init tends to prefer smaller $\lambda$ than $A=0$ init), for roughly +1–2% quality and up to ~2× fine-tuning speedup at matched compute in the paper. What it saves: convergence time/quality at identical parameter count and identical serving artefact — the cheapest variant to adopt because the checkpoint is still plain LoRA. Failure mode: treating $\lambda$ as "B as high as possible"; it is a tuned ratio, and an excessive $\lambda$ destabilises training exactly as any excessive learning rate does. If your LoRA runs are compute-bound and quality is plateauing, LoRA+ is the first knob; it does nothing for storage or memory.

- **QLoRA (Dettmers et al.; NeurIPS 2023) — quantise the frozen base, not the adapter.** Correction first, because the seed gets it wrong: QLoRA does not use a smaller base model. It stores the *same* frozen base in 4-bit NormalFloat (NF4: quantile levels matched to normally distributed weights, block size 64), double-quantises the scale constants (overhead 0.5 → 0.127 bits/parameter), uses paged optimisers to survive memory spikes, and trains bf16 LoRA adapters on top, dequantising weights on the fly for compute. The paper fine-tunes a 65B model on a single 48 GB GPU (versus >780 GB for 16-bit full fine-tuning) while preserving 16-bit fine-tuning performance on its benchmarks. What it saves: frozen-weight storage, roughly 4× versus bf16, which is often the difference between fitting on one GPU and not training at all. What it does not save: activation memory, optimiser state for the adapters, or wall-clock — dequantisation overhead can make steps slower than bf16 LoRA when memory was never the binding constraint. Failure modes: quoting "4× less VRAM" as a total-training-memory claim; assuming NF4 quality parity transfers to every task without an eval (quantisation error interacts with task and adapter rank); and forgetting the serving question — a QLoRA-trained adapter merged into a bf16 base, merged into a 4-bit base, and served unmerged are three different artefacts with different quality/latency profiles (see [0499](0499-harness-adapter-serving-runtime-lora-vs-merge-vs-gguf-decode-overhead-and-kv-cache-effects.html)).

- **LoRA-FA (Zhang et al., 2023) — freeze A, train B, collapse adapter activations.** With $A$ frozen at its random initialisation, the gradient for $B$ needs only $Ax$ per token, so the stored adapter activation shrinks from input-dim to rank-dim values. Trainable count falls to $B$ alone (75% of LoRA on the seed matrix, 52.6% whole-model here — not "half" in general). The paper reports up to 1.4× overall memory reduction versus LoRA at close accuracy, and later versions add a closed-form gradient correction to close the gap toward full fine-tuning. What it saves: activation memory, which is the binding constraint at long sequence lengths and large batches — precisely where parameter-count variants save nothing. Failure modes: a frozen random $A$ is a fixed random projection of the input, so expressivity per parameter is lower than learned $A$; expect a quality gap on tasks needing the input subspace itself to adapt, and check whether the gradient-corrected version is what your implementation actually runs. Also note the stored-activation saving is adapter-only: if your memory profile is dominated by attention/MLP activations, LoRA-FA will disappoint relative to the 128× headline.

- **VeRA (Kopiczko, Blankevoort, Asano; ICLR 2024) — one frozen random basis, shared everywhere, train only scalings.** The update is $h = Wx + \Lambda_b B \Lambda_d A x$, where a single frozen random (Kaiming-initialised) $A$/$B$ pair is shared across all adapted layers (sized to the maximum dimensions and sliced per layer), and the trainable parameters are per-module scaling vectors $d \in \mathbb{R}^r$ and $b \in \mathbb{R}^{d_{out}}$ ($b$ zero-initialised). Because raising rank only grows $d$, VeRA is used at high rank — PEFT's default is r=256 — and the whole-model count barely moves (576,576 at r=16 → 623,616 at r=256 here, because $b$ dominates). The paper reports ~10× fewer trainable parameters than LoRA at matched quality on its benchmarks (GLUE/E2E; Llama2-7B instruction tuning with 1.4M trainable), and $A$/$B$ need not be stored per adapter at all — they regenerate from a seed. What it saves: adapter storage and optimiser state, the per-tenant/per-task artefact cost. Failure modes: a shared random basis is less expressive per parameter than learned $A$/$B$, so quality parity is benchmark-dependent and must be re-earned on your task; and anyone quoting "b ∈ R^r" (a recurring copy error in social posts) has the mechanism wrong — $b$ is output-dimensional, which is exactly why it dominates the count. Serving-wise a VeRA adapter is still a per-module delta, but your serving stack must support the $\Lambda_b B \Lambda_d A$ form or you merge; check that before adopting for storage reasons (see [0395](0395-multi-lora-serving.html)).

- **Delta-LoRA (Zi et al., 2023; preprint, "work in progress") — write the adapter's change into the base.** Train $A$ and $B$ as in LoRA, and additionally update $W \leftarrow W + \lambda(\alpha/r)(B_{t+1}A_{t+1} - B_tA_t)$ with $\lambda \approx 0.5$ in the experiments, starting after a warmup step $K$, with LoRA dropout removed because it breaks the gradient equivalence the method relies on. No gradients or optimiser moments are kept for $W$, so memory stays LoRA-like while the effective update reaches beyond a rank-$r$ delta. What it saves: nothing in storage or memory — it buys expressivity/quality headroom. The cost is architectural: $W$ itself moves, so the result is no longer a clean, removable, swappable adapter on a frozen shared base; multi-tenant serving, adapter rollback, base-model sharing and "delete the tenant's adapter" compliance stories all break or need a full per-tenant model copy. Evidence is also the weakest in this family — GLUE/E2E/summarisation-era experiments, no PEFT implementation found, no official repo verified. Failure mode: adopting it for a quality bump without pricing the loss of the frozen-base contract, which for most production adapter systems is the entire point.

- **DoRA (Liu et al., NVIDIA/HKUST; ICML 2024 oral) — train magnitude and direction separately.** Decompose each column of $W$ into magnitude $m = \|W\|_c \in \mathbb{R}^k$ (one value per *input column* — 2,048 values on the seed matrix, not a per-neuron scalar in general) and direction $V$; train $m$ directly and the direction via LoRA: $W' = m \cdot (V + BA)/\|V + BA\|_c$. The motivation is empirical: full fine-tuning makes small direction changes with large magnitude changes (or vice versa) with negative correlation between the two, while LoRA couples them positively; DoRA removes that coupling. The normalisation denominator is the mechanism, not decoration. It consistently beats LoRA in the paper (commonsense averages +3.7/+1.0 points on LLaMA-7B/13B, +2.9 on LLaMA2-7B, +4.4 on LLaMA3-8B; +0.6 on LLaVA), is mergeable with no inference overhead, and costs only +1.6% trainable parameters on the seed matrix (+3.0% whole-model here) plus small training overhead for the norm computation (with a detach trick to keep it cheap). What it saves: nothing — it buys quality at essentially LoRA's parameter count, and can match LoRA quality at lower rank. Failure modes: expecting a memory win; ignoring the training-time norm overhead at very large scale; and assuming the gain transfers to RL post-training or heavily quantised bases without measuring.

- **LoRA-XS (Bałazy et al.; ECAI 2025) — the missing middle step.** Take the truncated SVD of each frozen $W$: $U$ ($d \times r$), $\Sigma$ ($r \times r$), $V$ ($k \times r$), all frozen, and train only a core matrix $R \in \mathbb{R}^{r \times r}$ per module: $W' = W + U\Sigma R V^\top$. That is $r^2$ trainable parameters per module — 256 at r=16, 4 at r=2 — and the paper reports >100× fewer trainable parameters than LoRA at 7B scale with competitive or better quality than LoRA/VeRA on GLUE/GSM8K/MATH. The intuition: the update is constrained to recombine directions the pretrained weight already has, which is a strong, often correct prior for adaptation. What it saves: adapter storage and optimiser state, more aggressively than VeRA, with a basis derived from the model rather than random. Failure modes: the SVD basis is fixed, so updates needing directions outside the top-$r$ singular subspace of $W$ are unreachable; and per-module $R$ still means 50,176 parameters whole-model at r=16 — tiny, but not 13. That last gap is exactly what TinyLoRA closes, at a price.

- **TinyLoRA (Morris, Mireshghallah, Ibrahim, Mahloujifar, FAIR at Meta/Cornell/CMU; arXiv:2602.04118, Feb 2026) — 13 tied scalars, under RL, eliciting existing skill.** Mechanism: start from LoRA-XS with $r=2$ (the paper's main setting; $r$ 1→2 helps slightly, larger $r$ degrades because optimisation over a tiny $v$ gets harder), and replace the trainable $R$ with a weighted sum of *fixed random* matrices: $R = \sum_{i=1}^{u} v_i P_i$, $P_i \in \mathbb{R}^{r \times r}$ frozen, $v \in \mathbb{R}^u$ trainable, so $W' = W + U\Sigma(\sum_i v_i P_i)V^\top$. Then tie $v$ across modules: with full tying the entire model trains $u$ scalars — $u=13$ is 13 numbers, 26 bytes in bf16, and $u$ can go to 1. Per-module updates still differ because each module has its own $U, \Sigma, V$ and its own random projections; "the same adapter across layers" is shorthand for same coefficients, different realised $\Delta W$. Storage is the 13 numbers plus config/seed; SVD factors derive from the base model. Now the exact caveat, which must travel with the number: **the 13-parameter result is GRPO reinforcement learning with exact-match/verifiable reward on GSM8K, on Qwen2.5-7B-Instruct, base 76% → 91% at 13 parameters, 95% at 120 parameters, ~95% full fine-tuning** — so 13 parameters recover ~79% of the base→full-FT gain, and "within 5% of full fine-tuning" means 91 versus ~95 percentage points. **Supervised fine-tuning in the same setup reaches only 83% at 13 parameters and 84% at 120**; SFT needs roughly 100–1000× larger updates to match RL, plausibly because the RL reward signal is sparse and clean while SFT must absorb token-level detail including noise. Harder math (MATH/SimpleRL training, six-benchmark average): base 40.3 → 50.1 at 13 → 53.2 at 196 → 55.2 full FT, i.e. ~66% retention of the full-FT gain at 13 parameters, ~87% at 196 (with base/full-FT rows taken from SimpleRL, a different protocol — do not mix baselines). Larger backbones need fewer absolute parameters (Qwen3-8B: 94.7% GSM8K at 13 parameters, ~82% at 1), Qwen is ~10× more parameter-efficient than LLaMA at tiny sizes (LLaMA barely improves below 5 parameters, 85% at ~500), and the authors flag possible Qwen pretraining exposure to similar examples as a confound. Training details that matter: learning rate swept per update size (7 values, best-of, 3 seeds averaged), GSM8K GRPO 3 epochs, 4 samples/problem, batch 64, no KL penalty, merged-weight vLLM inference with truncated importance sampling. "13 numbers" is a trainable-parameter count, not a training-compute count — RL rollouts still cost full generation compute. The authors limit claims to math/verifiable-reward reasoning and large models; generalisation to science, creative or other domains is explicitly unknown. The honest summary: TinyLoRA is evidence that RL *elicitation* of an existing capability lives in a remarkably low-dimensional subspace — steering style, output length and already-present reasoning — not evidence that 13 parameters teach a model a new skill, a new domain, or your company's product behaviour via SFT.

## Diagram

```text
One frozen weight W (d x k)          What trains?              What it saves
-----------------------------------  ------------------------  -------------------------
LoRA        W + (a/r) B A            A (r x k), B (d x r)      trainable + optimiser
LoRA+       same, eta_B = L * eta_A  A, B (different LRs)      convergence / quality
QLoRA       W in 4-bit NF4 + BA      A, B in bf16              frozen-base storage ~4x
LoRA-FA     W + B A_frozen           B only; store Ax not x    adapter activations
VeRA        W + Lb B Ld A (shared)   b (d_out), d (r) /module  adapter storage
Delta-LoRA  W moves by d(BA)         A, B; W updated in place  expressivity (breaks
                                                               frozen-base contract)
DoRA        m * (V+BA)/||V+BA||_c    m (k), A, B               quality at LoRA size
LoRA-XS     W + U S R V^T            R (r x r) /module         storage, SVD basis
TinyLoRA    R = sum_i v_i P_i        v (u scalars, TIED)       storage -> 13 numbers
                                                               ONLY under RL elicitation

Whole Qwen3-1.7B all-linear r=16:  LoRA 17.43M | LoRA-FA 9.18M | VeRA 0.58M
  DoRA 17.95M | LoRA-XS 50k | TinyLoRA u=13 tied = 13 total (SFT: 83% vs RL: 91%)
```

## Decision table

| Your binding constraint | First candidate | Why / watch-out |
|---|---|---|
| LoRA quality plateau, compute-bound | LoRA+ (tune $\lambda$ 2–16), then DoRA | Same artefact class; $\lambda$ is tuned, not maximised |
| Base model does not fit / one GPU only | QLoRA (NF4 + double quant) | Saves frozen-weight storage only; dequant overhead; eval quantisation impact |
| Activation memory at long context / big batch | LoRA-FA (+ gradient correction) | Adapter activations only; frozen random A caps expressivity |
| Thousands of per-tenant/per-task adapters to store/swap | VeRA, then LoRA-XS | Check serving-stack support or merge path; re-earn quality parity on your task |
| Quality at fixed rank, mergeable, no serving change | DoRA | +~3% parameters, small training overhead, no memory win |
| Maximum expressivity, single tenant, no adapter swapping | Delta-LoRA (cautiously) or full FT | Breaks frozen-base contract; weakest evidence base in the family |
| RL with verifiable reward, strong base, elicitation task | TinyLoRA-class tiny updates | Math/verifiable-reward evidence only; SFT at same size fails (83% vs 91%) |
| Teaching new knowledge/behaviour via SFT | LoRA/DoRA at sane rank; fix data/eval first | Tiny-update regime is the wrong tool; bottleneck is usually data, not parameters |
| Multi-adapter serving at scale | Plain LoRA/DoRA/VeRA (mergeable or supported form) | Delta-LoRA disqualified; verify runtime support per [0395](0395-multi-lora-serving.html) |

## Code sketch (PEFT configs; illustrative — verify against your PEFT version)

```python
from peft import LoraConfig, VeraConfig, TinyLoraConfig, get_peft_model
from transformers import BitsAndBytesConfig
import torch

TARGETS = ["q_proj", "k_proj", "v_proj", "o_proj",
            "gate_proj", "up_proj", "down_proj"]

# Baseline LoRA / DoRA (use_dora flips the parameterisation, same targets)
lora = LoraConfig(r=16, lora_alpha=32, target_modules=TARGETS,
                  task_type="CAUSAL_LM")
dora = LoraConfig(r=16, lora_alpha=32, target_modules=TARGETS,
                  use_dora=True, task_type="CAUSAL_LM")

# QLoRA: 4-bit NF4 frozen base + bf16 adapters (same model, less storage)
bnb = BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4",
                         bnb_4bit_use_double_quant=True,
                         bnb_4bit_compute_dtype=torch.bfloat16)
# model = AutoModelForCausalLM.from_pretrained(..., quantization_config=bnb)
# model = get_peft_model(model, lora)

# VeRA: shared frozen basis; rank is cheap because only d grows with r
vera = VeraConfig(r=256, target_modules=TARGETS, task_type="CAUSAL_LM")

# TinyLoRA: r=2 SVD core parameterised by u tied scalars.
# weight_tying / projection_seed / save_projection are the load-bearing knobs:
# full tying is what makes u=13 the WHOLE-MODEL count. RL elicitation only.
tiny = TinyLoraConfig(r=2, u=13, target_modules=TARGETS,
                      task_type="CAUSAL_LM")  # set tying per PEFT docs

# LoRA+ : identical config, asymmetric optimiser param groups
#   groups = [{"params": A_params, "lr": eta},
#             {"params": B_params, "lr": lam * eta}]   # lam ~ 2..16, tuned

# LoRA-FA: freeze A so only Ax (r values/token) is stored for B's gradient
#   for n, p in model.named_parameters():
#       if "lora_A" in n: p.requires_grad = False

# Delta-LoRA: no PEFT config found; manual loop after warmup K, dropout off:
#   W += lam * (alpha / r) * (B_new @ A_new - B_old @ A_old)  # W itself moves
```

## Traps

- **Quoting per-matrix counts as whole-model counts.** VeRA "6,160" and LoRA "131k" are per adapted matrix; whole-model all-linear they are 576,576 and 17,432,576 on Qwen3-1.7B. Always state modules adapted, layers, and tying.
- **"Fine-tune a 7B model by updating 13 numbers" without the RL condition.** The result is GRPO on GSM8K from a 76% base; SFT at 13 parameters is 83%, and there is no evidence 13 parameters inject new knowledge. The caveat belongs in the hook, not the footnotes.
- **QLoRA as a smaller model or 4× total memory.** Same model, 4-bit frozen-weight storage; activations/optimiser/KV unchanged, dequantisation can slow steps.
- **LoRA-FA's 128× as total activation memory.** It is the adapter activation for one module; overall memory reduction reported is up to 1.4× versus LoRA.
- **VeRA b ∈ R^r.** Wrong dimension, copied across social posts: $b$ is output-dimensional and dominates the count; $d$ is the rank-dimensional vector.
- **Delta-LoRA as a drop-in adapter.** $W$ moves; you lose removable/swappable adapters on a shared frozen base, plus rollback and per-tenant deletion stories.
- **DoRA magnitude as a per-neuron scalar.** It is a per-input-column vector $m \in \mathbb{R}^k$ with a normalisation denominator; that denominator is the mechanism.
- **Skipping LoRA-XS.** TinyLoRA is LoRA-XS with $R$ reparameterised by tied scalars through random projections; without the SVD step the mechanism reads as magic and gets misdescribed (e.g. as a shared full-size random tensor — a copy-cluster error).
- **Confusing trainable parameters with training cost.** TinyLoRA still pays full RL rollout/generation compute, LR sweeps and eval; LoRA+ saves wall-clock, QLoRA can cost it.
- **Mixing baselines.** TinyLoRA's GSM8K 76→91 experiment and the harder-math table (base/full-FT rows from SimpleRL, GSM8K base 88.2 under a different protocol) are different setups; do not average or compare across them.
- **Adopting for storage without a serving path.** VeRA/TinyLoRA forms need runtime support or a merge step; check [0395](0395-multi-lora-serving.html) and [0499](0499-harness-adapter-serving-runtime-lora-vs-merge-vs-gguf-decode-overhead-and-kv-cache-effects.html) constraints before the storage win is real.

## Follow-ups

- **"Can I SFT our support model with 13 parameters?"** No evidence supports that: SFT at 13 parameters reached 83% where RL reached 91% on a task the base already solved at 76%. For SFT behaviour/knowledge change, use LoRA/DoRA at sane rank and spend the effort on data and eval; revisit tiny updates only for verifiable-reward RL elicitation.
- **"VeRA or LoRA-XS for 10,000 tenant adapters?"** Both collapse storage (VeRA ≈1.15 MB, LoRA-XS r=16 ≈0.10 MB per adapter here, versus LoRA ≈34.9 MB). Decide on measured quality on your task and serving-stack support: VeRA's basis is random/shared, LoRA-XS's is the model's own SVD basis; neither parity claim transfers without your eval.
- **"Does QLoRA make training 4× cheaper?"** It makes the frozen base ~4× smaller in storage, which can move you from multi-GPU to one GPU — that is the saving. Per-step compute is unchanged or slower due to dequantisation; activations and optimiser state are untouched.
- **"LoRA+ or DoRA first?"** They stack conceptually (optimiser asymmetry plus magnitude/direction split) but change different things: LoRA+ is free at serving time and attacks convergence; DoRA attacks quality at fixed rank with small training overhead. Try LoRA+ first if runs are compute-bound, DoRA first if quality at fixed rank is the gap, and measure both against your LoRA baseline rather than paper deltas.
- **"Why does TinyLoRA work at all?"** Because RL elicitation appears to need only a low-dimensional steering signal — the capability is already in the base model (76% GSM8K before training), the reward is sparse and clean, and each module's own SVD basis turns the same 13 coefficients into different, structured updates. It is a finding about elicitation geometry, not a compression trick for arbitrary fine-tuning.
- **"What breaks first at production scale?"** Usually not parameter count: adapter versioning/routing, eval gates per adapter, base-model upgrades invalidating every adapter, and serving cache thrash — the system-design companions in Sources cover that layer.

## Cheat sheet

- LoRA+ = optimiser asymmetry ($\eta_B = \lambda\eta_A$, $\lambda$ ~2–16 tuned); same parameters, faster/better convergence.
- QLoRA = 4-bit NF4 frozen base + bf16 adapters; ~4× frozen-weight storage, not total memory, not speed, not a smaller model.
- LoRA-FA = freeze A, train B; adapter activation $x \to Ax$ (2,048 → 16 per token here); up to 1.4× overall memory vs LoRA.
- VeRA = shared frozen random basis, train per-module $b$ (output-dim) + $d$ (rank-dim); high rank is cheap; whole-model 576,576 here, not 6,160.
- Delta-LoRA = adapter delta also written into $W$ (scaled, warmed up, dropout off); expressivity up, frozen-base contract gone, weakest evidence.
- DoRA = per-column magnitude $m$ + LoRA direction with normalisation; quality up at ~LoRA size, mergeable, no memory win.
- LoRA-XS = train only $R \in \mathbb{R}^{r\times r}$ inside frozen SVD basis; the step TinyLoRA builds on.
- TinyLoRA = $R = \sum_i v_i P_i$, $v$ tied across all modules; 13 total parameters **only** as GRPO/verifiable-reward elicitation (76→91% GSM8K, full FT ~95%; SFT 83%). Not generic fine-tuning.
- Always convert per-matrix claims to whole-model counts with modules, layers and tying stated; name which budget (storage / activations / optimiser / compute) a variant actually saves.

## Mastery check

Given any variant claim, you can write its update equation, state what is frozen/shared/trained, compute its whole-model trainable count for a named model and target-module set, and name which of the six budgets it moves and by how much. You can reproduce the Qwen3-1.7B all-linear r=16 table (LoRA 17,432,576; LoRA-FA 9,175,040; VeRA 576,576; DoRA 17,948,672; LoRA-XS 50,176; TinyLoRA 13 tied / 2,548 untied) and explain why per-matrix percentages mislead. You can state the TinyLoRA result exactly — GRPO, GSM8K, Qwen2.5-7B-Instruct, 76→91% at 13 parameters, ~95% full FT, SFT 83% — and refuse the generic fine-tuning framing with the elicitation-versus-knowledge distinction. And given a constraint (one GPU, long context, 10,000 tenants, quality plateau, verifiable-reward RL), you can pick the variant that attacks that constraint and name its failure mode before adopting it.

## Sources

- Seed trigger: Lan Chu, 2026-12-30, https://lnkd.in/p/dyZ-yg8V — per-matrix arithmetic verified; RL/SFT framing, QLoRA "smaller base", Delta-LoRA scaling, DoRA magnitude and whole-model counts corrected above; LoRA-XS added. Author claims unverified beyond the checks shown.
- Primary: TinyLoRA — Morris et al., "Learning to Reason in 13 Parameters", arXiv:2602.04118 https://arxiv.org/abs/2602.04118v1 · full text https://arxiv.org/html/2602.04118v1 · PEFT TinyLoraConfig https://github.com/huggingface/peft/blob/HEAD/docs/source/package_reference/tinylora.md
- Primary: LoRA-XS — Bałazy et al., arXiv:2405.17604 https://arxiv.org/html/2405.17604v3 · LoRA — Hu et al., arXiv:2106.09685 https://arxiv.org/abs/2106.09685
- Primary: LoRA+ — Hayou, Ghosh, Yu, ICML 2024, arXiv:2402.12354 https://arxiv.org/html/2402.12354v2 · QLoRA — Dettmers et al., NeurIPS 2023, arXiv:2305.14314 https://arxiv.org/abs/2305.14314 · https://github.com/artidoro/qlora
- Primary: LoRA-FA — Zhang et al., arXiv:2308.03303 https://arxiv.org/html/2308.03303v2 · VeRA — Kopiczko, Blankevoort, Asano, ICLR 2024, arXiv:2310.11454 https://arxiv.org/abs/2310.11454 · https://dkopi.github.io/vera/
- Primary: Delta-LoRA — Zi et al., arXiv:2309.02411 https://arxiv.org/abs/2309.02411 · DoRA — Liu et al., ICML 2024, arXiv:2402.09353 https://arxiv.org/html/2402.09353v4 · https://github.com/NVlabs/DoRA
- Primary: Qwen3-1.7B config (hidden 2048, intermediate 6144, 28 layers) https://huggingface.co/Qwen/Qwen3-1.7B/blob/main/config.json
- Cross-links in this site: [parameter-efficient fine-tuning (LoRA, QLoRA, adapters)](0164-parameter-efficient-fine-tuning-lora-qlora-adapters.html), [fine-tuning: SFT, LoRA/QLoRA and evaluation](0268-fine-tuning-sft-lora-qlora-evaluation.html), [multi-LoRA serving](0395-multi-lora-serving.html), [harness adapter serving runtime vs merge](0499-harness-adapter-serving-runtime-lora-vs-merge-vs-gguf-decode-overhead-and-kv-cache-effects.html).
- Cross-site companions: https://atharvagondkar.github.io/ai-pm-syllabus/0529-adapter-economics-as-a-product-decision-how-small-can-adaptation-get-per-tenant-cost-lock-in.html · https://atharvagondkar.github.io/ai-interview-questions/0342-vendor-claims-13-parameter-adapter-matches-lora-fine-tuning-diligence-the-claim.html · https://atharvagondkar.github.io/ai-interview-questions/0343-choose-lora-variant-under-memory-activation-quality-constraints-qlora-lora-fa-vera-dora-tinylora.html · https://atharvagondkar.github.io/system-design-syllabus/
