---
title: Diffusion models for image generation at concept level
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 26
---
# Diffusion models for image generation at concept level

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition
Diffusion models generate images by learning to reverse a gradual noising process. Training adds Gaussian noise to images over many steps until pure noise; a neural network learns to predict the noise (or denoised image) at each step, conditioned on text or other guidance. Generation starts from random noise and iteratively denoises into a coherent image. Latent diffusion (Stable Diffusion family) performs this in a compressed latent space for efficiency.

## Intuition
Sculpture by subtraction: start with static, remove a little noise at a time, each step nudging toward images matching the prompt. Early steps decide global composition, late steps refine texture and detail. The iterative nature explains both quality (many chances to correct) and cost (dozens of network evaluations per image, unlike one-pass GANs).

## How it works / Formal theory
Forward process: q(x_t|x_{t−1}) = N(√(1−β_t)·x_{t−1}, β_t I), with closed form x_t = √ᾱ_t·x_0 + √(1−ᾱ_t)·ε, ε∼N(0,I). Training objective (simplified DDPM):
```
L = E[ || ε − ε_θ(x_t, t, c) ||² ]    # predict the noise, given step t and condition c (text)
```
Sampling reverses: x_{t−1} = (x_t − √(1−ᾱ_t)·ε_θ)/√ᾱ_t + noise term. Classifier-free guidance steers toward prompt: ε_guided = ε_uncond + w·(ε_cond − ε_uncond), guidance scale w typically 5–12; higher w = stronger prompt adherence, less diversity, more artefacts. Samplers (DDIM, DPM-Solver, Euler) cut steps from 1000 to 20–50; distillation/turbo models reach 1–8 steps with quality trade-offs. Latent diffusion: VAE compresses 512×512×3 image to 64×64×4 latent (48× fewer values), diffusion U-Net/transformer (DiT) denoises there, VAE decoder renders pixels. Text conditioning via CLIP/T5 encoders, cross-attention into denoiser. Control methods: ControlNet (pose/edges/depth), inpainting/outpainting masks, image-to-image strength parameter, LoRA style/identity adapters.

Evaluation is slippery: FID compares feature distributions vs reference set; CLIPScore measures prompt alignment; human preference ratings dominate product decisions. Known weaknesses: text rendering in images, hands/anatomy, counting, spatial relations, consistent characters across generations.

Cost arithmetic: 30 steps × U-Net forward on GPU ≈ 2–6 s per 1024² image typical; batching and step reduction trade quality for throughput. Video diffusion extends denoising across frames with temporal attention — orders of magnitude more compute, consistency challenges.

Safety/provenance: training-data copyright disputes, memorisation of training images, deepfake misuse; mitigations include prompt/output filters, watermarking/provenance standards (C2PA), and licence-aware training sets. Product teams must plan content policy alongside generation quality.

## Diagram

```text
+---------------------------+
| Text prompt + noise       |
+---------------------------+
              |
              v
+---------------------------+
| Iterative denoising steps |
+---------------------------+
              |
              v
+---------------------------+
| Conditioned on prompt     |
+---------------------------+
              |
              v
+---------------------------+
| Decoded image             |
+---------------------------+
              |
              v
+---------------------------+
| Safety + quality check    |
+---------------------------+
```

## Worked example
Hypothetical: marketing asset generation, 10,000 images/month. Base latent diffusion, 30 steps, guidance 7.5: ~4 s/image GPU, cost dominated by GPU seconds. Prompt-adherence review: 78% usable without edit; failures concentrated in text-in-image (logos, signage) and hands. Workflow redesign: generate backgrounds/scenes with diffusion, composite real product photos and typeset text programmatically — usable rate 94%, brand compliance controlled. LoRA adapter trained on brand style (200 approved images) improves consistency; seed pinning + prompt templates make outputs reproducible for approval workflows. Human review remains for customer-facing assets; internal concepting runs unreviewed.

Editing workflows extend generation: inpainting regenerates masked regions while preserving the rest, outpainting extends canvas, image-to-image with low strength restyles while preserving composition. These controls, plus seed reproducibility and prompt templates, turn a stochastic generator into a production tool with approval workflows. Consistency techniques — reference images, identity adapters, character sheets — remain active limitations; campaign-level consistency usually needs compositing and human art direction rather than prompt hope. Resolution strategy matters: generate at native model resolution, upscale with dedicated models, and inspect at final display size, since artefacts invisible in thumbnails dominate billboards.

Accessibility review applies to generated imagery too: alt text, representation in people imagery, and avoidance of stereotyped depictions belong in the review checklist for customer-facing generation.

Version pinning for model, sampler settings, and seed completes reproducibility for approved assets.

## Comparisons & trade-offs
| Approach | Steps | Strength | Weakness |
|---|---|---|---|
| GAN | 1 | Fast, sharp | Training instability, mode collapse |
| Diffusion (pixel) | 20–1000 | Quality, diversity, control | Slow, compute-heavy |
| Latent diffusion | 20–50 | Efficient, ecosystem (LoRA/ControlNet) | VAE artefacts, text weakness |
| Autoregressive image tokens | Hundreds | Unified with LLM stack | Sequential cost |
| Flow matching variants | Fewer steps | Faster sampling, quality | Newer ecosystem |

## Failure modes & traps
Prompt-only brand control (use adapters/templates/compositing); text rendered inside images for customer-facing copy; guidance scale cranked until artefacts; evaluating by cherry-picked samples instead of usable-rate on representative prompts; ignoring licence/provenance of model and training data; deepfake/impersonation misuse without policy and detection; inconsistent characters/products across a campaign. Also seed/version drift: model updates change outputs for identical prompts — pin versions for approved workflows.

## Interview follow-ups
**Q1. Diffusion training objective?** Predict noise added at step t given noisy image, timestep, condition; MSE loss.
**Q2. Classifier-free guidance effect?** Extrapolates conditional vs unconditional prediction; higher scale, stronger adherence, less diversity.
**Q3. Why latent space?** VAE compression makes denoising compute tractable at high resolution.
**Q4. Fewer sampling steps trade-off?** Speed vs detail/artefacts; advanced samplers/distillation narrow the gap.
**Q5. Productise safely?** Filters, provenance/watermarking, human review tiers, licence checks, usable-rate evaluation.

## Deep dive — derivations, edge cases and decision rules

Diffusion training is tractable because the forward noising process has a closed form. With variance schedule $\beta_t$ and $\alpha_t=1-\beta_t$, $\bar\alpha_t=\prod_{s=1}^{t}\alpha_s$, repeated Gaussian composition gives $q(x_t\mid x_0)=\mathcal{N}(\sqrt{\bar\alpha_t}\,x_0,(1-\bar\alpha_t)I)$, so any noise level can be sampled in one step during training. The reverse step is also Gaussian when $\beta_t$ is small, and its mean can be reparameterised through the noise prediction $\epsilon_\theta(x_t,t,c)$:

$$
\mu_\theta(x_t,t)=\frac{1}{\sqrt{\alpha_t}}\left(x_t-\frac{\beta_t}{\sqrt{1-\bar\alpha_t}}\epsilon_\theta(x_t,t,c)\right).
$$

Minimising $\mathbb{E}\|\epsilon-\epsilon_\theta(x_t,t,c)\|^2$ is thus not a heuristic proxy; it is a reweighted variational bound on log-likelihood, with the weighting emphasising perceptually important noise levels. Score-based views say the same thing differently: $\epsilon_\theta$ estimates the score $\nabla_{x_t}\log p(x_t)$ up to scale, and sampling follows that gradient field from noise toward data density. Classifier-free guidance extrapolates between unconditional and conditional predictions, $\hat\epsilon=\epsilon_\theta(x_t,t,\varnothing)+w\,[\epsilon_\theta(x_t,t,c)-\epsilon_\theta(x_t,t,\varnothing)]$, where guidance weight $w$ trades prompt fidelity against diversity and artefact risk; very large $w$ oversaturates colour and collapses variation.

Latent diffusion moves the process into an autoencoder's compressed space, typically downsampling spatial dimensions by a factor of 8, so a $512\times512$ image becomes a $64\times64$ latent — 64 times fewer spatial positions for attention. Sampler choice then governs cost: ancestral DDPM sampling may need hundreds of steps, DDIM and later ODE solvers reach comparable quality in 20--50 steps, and distilled models in a handful, each step being a full network evaluation. Negative prompts, ControlNet-style conditioning, and inpainting masks all enter as extra conditioning $c$, which is why diffusion became a general image-editing substrate rather than only a text-to-image generator.

**Second worked example (hypothetical).** A marketing team generates 20,000 product-background images monthly. At 30 sampler steps and 0.9 seconds per image on one GPU, generation takes 5 GPU-hours; raising steps to 60 for marginally cleaner edges doubles that to 10 hours, while a distilled 8-step model at 0.25 seconds needs about 1.4 hours. Human review is the real bottleneck: if reviewers reject 18% for distorted logos, warped hands, or illegible text, effective cost per accepted image is generation plus review of the rejects. Sensitivity: tightening the prompt template and adding a logo-safe blank region cuts rejection to 9% in this scenario, which saves more than any sampler optimisation. Guidance weight shows a similar knee — moving $w$ from 5 to 7.5 improves prompt adherence in review scores, but $w=12$ increases saturation complaints without improving acceptance.

Edge cases are structural, not incidental. Diffusion models struggle with exact text rendering, counting, spatial relations ("the cup left of the book"), and consistent identity across images, because none of these are enforced by the denoising objective. Memorisation can reproduce near-copies of training images, raising copyright and privacy exposure, and prompt-based generation of people raises consent, likeness, and deepfake concerns that provenance standards such as content credentials try to address. Inpainting can silently alter evidence-bearing regions of a document image, so generative editing must never touch records whose integrity matters. Distribution bias shows up as stereotyped depictions when prompts are underspecified.

Decision rules: use diffusion for creative, illustrative, and background imagery where variation is acceptable and a human approves output; avoid it where exact text, logos, measurements, or identity fidelity are contractual requirements, preferring templates, rendering, or photography. Fix sampler steps and guidance by acceptance-rate experiments on your prompts, not by aesthetic demos, and track cost per accepted asset. Log prompts, seeds, and model versions for reproducibility, apply provenance marking where available, and keep a rights review for any output resembling real people or protected works.

### Sources
- Ho, Jain & Abbeel, *Denoising Diffusion Probabilistic Models* — https://arxiv.org/abs/2006.11239
- Rombach et al., *High-Resolution Image Synthesis with Latent Diffusion Models* — https://arxiv.org/abs/2112.10752

## Cheat sheet
- Forward: add noise; learn ε_θ(x_t,t,c); sample by iterative denoising.
- Guidance w 5–12 typical; steps 20–50 typical; latent diffusion for efficiency.
- ControlNet/LoRA/inpainting for control; composite text/products programmatically.
- Evaluate usable-rate + prompt alignment, not cherry-picked samples.
- Provenance, licence, deepfake policy are product requirements.
