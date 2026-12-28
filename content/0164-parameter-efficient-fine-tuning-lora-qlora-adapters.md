---
title: Parameter-efficient fine-tuning (LoRA, QLoRA, adapters)
group: TRACK C — AI Engineering (builder track)
order: 164
---
# Parameter-efficient fine-tuning (LoRA, QLoRA, adapters)

## Definition
Parameter-efficient fine-tuning (PEFT) adapts a pretrained model by training a small number of added or selected parameters while freezing the base weights. LoRA injects trainable low-rank matrices into attention and MLP projections; QLoRA combines LoRA with a 4-bit quantised frozen base so large models fit on one GPU; adapters insert small bottleneck modules between layers. The result is a tiny checkpoint (megabytes, not gigabytes) that can be swapped per task while sharing one base model in memory.

## Intuition
Full fine-tuning repaints the whole house for each tenant; LoRA hangs removable panels that change how each room feels. The base model's knowledge stays untouched — which is why forgetting is rarer — and each task's adaptation is a small file you can version, A/B test, roll back, or serve to one customer and not another. The bet is that task adaptation lives in a low-dimensional subspace, and empirically that bet usually pays.

## How it works / Formal theory
For a frozen weight matrix W (d×k), LoRA learns ΔW = BA where B is d×r, A is r×k, and rank r is small (8–64 typical). Forward pass: h = Wx + (α/r)·BAx. Trainable parameters drop from d×k to r(d+k): for d=k=4096 and r=16, that is about 131k versus 16.8M — under 1%. A is initialised randomly, B at zero, so training starts exactly at the base model. QLoRA quantises the frozen base to 4-bit NormalFloat (NF4) with double quantisation and paged optimisers, letting a 65B model fine-tune on a single 48GB GPU in the original paper's setup. Adapters instead add serial bottleneck layers; they work well but add inference latency unless merged, whereas LoRA can be merged into W for zero added latency, or kept separate for hot-swapping.

```text
params_lora  = r * (d + k)        per targeted matrix
memory_qlora ≈ 0.5 bytes/param base (4-bit) + LoRA + optimiser states
```

Target modules matter: adapting attention only (q, v) is cheap; adding MLP projections (gate, up, down) usually improves quality for knowledge-heavy tasks at modest cost.

## Diagram

```text
  frozen base weight W (d x k)        LoRA adapter (trainable, small)
  +------------------------+          A (r x k) --> B (d x r)
  |  W  (no gradients)     |               |  r << d,k
  +-----------+------------+               v
              +-------> h = Wx + (alpha/r) * B(Ax) --> output
  QLoRA: W stored 4-bit NF4, adapters trained in higher precision
  params trained = r*(d+k) per matrix, not d*k
```

## Worked example
Hypothetical: adapting a 13B model for legal-clause extraction. Full fine-tuning would need roughly 13B × (2 bytes weights + 2 grads + 8 optimiser) ≈ 156GB across GPUs. QLoRA with r=32 on all linear layers: base at 4-bit ≈ 6.5GB, LoRA parameters ~80M, total fits a single 24GB GPU. Training on 9,000 examples took 3 hours; extraction F1 reached 0.91 versus 0.92 for a full fine-tune baseline and 0.84 for prompting — capturing most of the gain at a fraction of infrastructure cost, with a 160MB adapter to deploy.

## Comparisons & trade-offs
| Method | Trainable params | Memory | Serving | Quality ceiling |
|---|---|---|---|---|
| Full fine-tune | 100% | Highest | One model per task | Highest, esp. domain shift |
| LoRA | ~0.1–1% | Medium | Merge or hot-swap adapters | Near-full for most tasks |
| QLoRA | ~0.1–1% | Lowest (4-bit base) | Dequantise or merged export | Slight quantisation cost |
| Adapters | ~1–3% | Medium | Extra latency unless fused | Good, less tooling support |

## Failure modes & traps
Rank too low for a genuinely new domain or language, underfitting where full tuning would succeed. Learning rate copied from full fine-tuning — LoRA typically wants higher, around 1e-4 to 2e-4. Forgetting that merged adapters bake in behaviour: merging then quantising can degrade quality more than quantising the base first. Adapter soup: stacking adapters trained on different bases or templates. Serving many adapters without batching support, so each request serialises. And evaluating the adapter on a different base checkpoint than it was trained on after a base upgrade — adapters are not portable across base versions.

## Interview follow-ups
**Q: Why does low rank work?** A: Task adaptation has low intrinsic dimensionality; ΔW is well approximated by a rank-8–64 update for most behaviour changes.
**Q: LoRA vs full fine-tuning decision?** A: LoRA default for cost, forgetting, and multi-task serving; full when domain shift is large, rank saturates, or data is abundant.
**Q: What does QLoRA add?** A: 4-bit NF4 frozen base plus LoRA, cutting memory enough for single-GPU tuning of large models with minimal quality loss.
**Q: Merge or hot-swap?** A: Merge for single-task latency; hot-swap for many tenants/tasks sharing one base, with adapter-aware batching.
**Q: Key hyperparameters?** A: Rank r, alpha scaling, target modules, LR ~1e-4–2e-4, epochs; validate on held-out data.

## Implementation notes
Start with r=16, alpha=32, all linear layers targeted, and scale rank up only if validation plateaus below target. Keep the base model version pinned and recorded with each adapter; treat adapter-plus-base as the deployable unit. For multi-tenant serving, use an inference engine supporting per-request adapter selection and measure throughput with realistic adapter-switching patterns, not a single adapter. Store adapters in a registry with training data version, eval scores, and owner — small files proliferate and become ungovernable without metadata. Test merged exports separately if you merge for deployment; numerical differences are small but real. When quality stalls, check data quality and target modules before raising rank, and consider that the task may need retrieval or full tuning instead. PEFT also enables cheap experimentation: a sweep of adapters costs less than one full run, so use it to find the right data recipe before committing.

## Deep dive — derivations, edge cases and decision rules

**Mechanism and derivation.** LoRA constrains the weight update to $\Delta W = (\alpha/r)BA$ with $B \in \mathbb{R}^{d\times r}$ and $A \in \mathbb{R}^{r\times k}$, so trainable parameters per matrix fall from $dk$ to $r(d+k)$. The scaling $\alpha/r$ decouples update magnitude from rank: doubling $r$ while holding $\alpha$ fixed halves the scale, which is why rank sweeps that ignore $\alpha$ confound capacity with step size. Initialising $B=0$ makes $\Delta W=0$ at step zero, so training starts exactly at the base model and gradients flow first into $B$. Memory follows from what is trainable: Adam keeps two fp32 moments per trainable parameter, so optimiser state is about 8 bytes per LoRA parameter, trivial next to the frozen base. QLoRA additionally stores that base in 4-bit NormalFloat, roughly 0.5 bytes per parameter plus quantisation scales, and dequantises on the fly; the adapter still trains in higher precision, which is why quality loss is usually small but nonzero.

$$\Delta W = \frac{\alpha}{r}BA, \qquad \text{params} = r(d+k) \ll dk, \qquad M_{\mathrm{base}} \approx 0.5\,\text{bytes/param (NF4)}$$

**Second worked example (hypothetical).** Consider a 40-layer model, hidden size 4,096, adapting seven matrices per layer, each approximated as $4096\times4096$. At $r=16$, each matrix gets $16 \times 8192 = 131{,}072$ trainable parameters; across $7 \times 40 = 280$ matrices that is about 36.7M parameters, versus $280 \times 16.8\text{M} \approx 4.7$B for full tuning of the same matrices — 0.78%. Adam moments plus gradients and fp32 master weights at roughly 16 bytes per trainable parameter total about 590MB. Sensitivity: $r=64$ quadruples adapters to about 147M parameters and 2.4GB of optimiser-side memory, still small; if validation F1 moves only 0.908 to 0.911 between $r=16$ and $r=64$, the bottleneck is data, not rank. Targeting only query/value projections cuts parameters to about 10.5M but in this hypothetical costs 1.5 F1 points on extraction, so all-linear targeting wins. Dropping $\alpha$ from 32 to 16 at $r=16$ halves update scale and mimics a learning-rate cut.

**Edge cases and failure modes.** Genuinely new languages or token distributions need embedding and LM-head training that standard LoRA skips, so behaviour plateaus. Very high rank with abundant data can overfit and forget almost like full tuning, losing PEFT's safety advantage. Merging an adapter into a quantised base, then re-quantising, compounds rounding error versus serving adapter-on-quantised-base. Adapters trained against one chat template misbehave under another. Multi-adapter serving without grouped batching serialises requests and destroys throughput. Dropout and weight decay settings copied from full fine-tuning recipes often under-regularise or over-regularise adapters.

**Decision rules.** Default to $r=16$, $\alpha=32$, all linear layers, learning rate $1$–$2\times10^{-4}$, and raise rank only when training and validation both plateau below target with clean data. If $r=64$ still underfits a domain shift, switch to full fine-tuning or add embedding training rather than pushing $r$ to 256. Use QLoRA when the base does not fit with optimiser state, and re-evaluate quality after any merge-and-quantise step. Pin adapter to exact base checkpoint and template version in the registry. For multi-tenant serving, require adapter-aware batching and load-test with realistic adapter-switching rates before promising latency.

**Serving note.** Adapter economics cut both ways at inference. A merged adapter costs nothing extra per token, while hot-swapped adapters require the engine to group requests by adapter or apply per-request low-rank branches, which can reduce batching efficiency if tenant traffic is fragmented. Measure tokens per second with the real tenant mix, not a single adapter, before promising multi-tenant latency. Storage and governance also scale with adapter count: hundreds of small files, each bound to a base version, template, and dataset version, need a registry with owners and eval scores, or nobody can tell which adapter is safe to serve. Cheap to train must not become expensive to govern.

### Sources
- Hu et al., LoRA: Low-Rank Adaptation of Large Language Models: https://arxiv.org/abs/2106.09685
- Dettmers et al., QLoRA: Efficient Finetuning of Quantized LLMs: https://arxiv.org/abs/2305.14314

## Cheat sheet
- ΔW = BA, rank 8–64; <1% trainable params; B starts at zero.
- QLoRA: 4-bit NF4 frozen base + LoRA → big models on one GPU.
- LR ~1e-4–2e-4 for LoRA, higher than full FT.
- Merge for latency, hot-swap for multi-task serving.
- Adapter is bound to its exact base checkpoint version.
