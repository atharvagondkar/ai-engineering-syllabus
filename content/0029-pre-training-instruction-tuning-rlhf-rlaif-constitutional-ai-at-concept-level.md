---
title: Pre-training, instruction tuning, RLHF/RLAIF, constitutional AI at concept level
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 29
---
# Pre-training, instruction tuning, RLHF/RLAIF, constitutional AI at concept level

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
Pre-training teaches a base model language/world patterns via next-token prediction on massive corpora. Instruction tuning (supervised fine-tuning, SFT) trains on (instruction, desired response) pairs so the model follows requests. RLHF (reinforcement learning from human feedback) optimises against a reward model learned from human preference rankings. RLAIF substitutes AI-generated preference feedback. Constitutional AI uses a written set of principles to generate critiques/revisions and preference data, reducing reliance on human labels for harmlessness.

## Intuition
Base model = brilliant autocomplete that may continue your question with more questions. SFT teaches the assistant format: answer helpfully, in style. Preference optimisation teaches judgement among plausible answers: more helpful, honest, harmless. Each stage uses far less data than the previous but shapes behaviour disproportionately — alignment is leverage on top of capability.

## How it works / Formal theory
Pipeline: (1) Pre-training: trillions of tokens, cross-entropy loss, scaling laws govern size/data/compute. (2) SFT: 10k–1M curated instruction examples, loss on response tokens. (3) Reward modelling: humans rank response pairs (y_w ≻ y_l); Bradley–Terry model P(y_w≻y_l)=σ(r(x,y_w)−r(x,y_l)). (4) Policy optimisation: PPO-style RL maximising reward with KL penalty to SFT reference:
```
max_π E[r(x,y)] − β·KL(π(·|x) || π_ref(·|x))
```
β prevents reward hacking/degeneration. DPO (direct preference optimisation) skips explicit reward model/RL, optimising policy directly on preference pairs with a classification-style loss — simpler, widely adopted. RLAIF: a strong model judges pairs against criteria, scaling feedback beyond human annotation capacity, with bias inheritance risks. Constitutional AI: model critiques/revises its own outputs against principles (e.g., honesty, non-harm), generating SFT and preference data for harmlessness. Red-teaming, safety fine-tuning, and refusal training layer on top.

Alignment tax: safety tuning can reduce raw capability/helpfulness (over-refusal); evaluation balances helpfulness, honesty, harmlessness benchmarks plus product evals. Preference data quality — annotator guidelines, diversity, disagreement handling — caps alignment quality; reward models overfit to length/style if unchecked (verbosity bias).

## Diagram

```text
+----------------------------+
| Pretrain next-token        |
+----------------------------+
               |
               v
+----------------------------+
| Instruction tuning SFT     |
+----------------------------+
               |
               v
+----------------------------+
| Preference data RLHF/RLAIF |
+----------------------------+
               |
               v
+----------------------------+
| Aligned model              |
+----------------------------+
               |
               v
+----------------------------+
| Eval + red-team            |
+----------------------------+
```

## Worked example
Hypothetical: adapting an open base model into a support assistant. Base model completes prompts erratically. SFT on 40k curated (question, answer-with-citation, escalation-when-unsure) examples: format compliance 62%→96%, grounded accuracy +14 points on eval set. Preference stage: 12k ranked pairs favouring concise, cited, appropriately escalating answers over verbose uncited ones; DPO training: human win-rate vs SFT model 58%, over-refusal monitored (legitimate queries refused 1.8%→2.3%, acceptable), answer length −22%. Constitutional-style self-critique pass added for policy-sensitive topics. Total adaptation data (~52k examples) is rounding error vs pre-training tokens, yet determines product behaviour — the leverage point to explain in interviews.

For product teams adapting models, the practical ladder is: prompt engineering with evals first, retrieval for knowledge, SFT for format/behaviour consistency, preference optimisation when ranked-pair data exists and style/judgement gaps persist. Each rung adds data, cost, and maintenance obligations; skipping rungs without evidence wastes resources, while refusing to climb when evals plateau wastes capability. Safety evaluation — refusal behaviour, jailbreak resistance, bias slices — must rerun after every adaptation stage, since fine-tuning can erode prior alignment.

Annotator welfare and labour conditions in preference-data production are part of responsible alignment practice, including exposure limits for harmful-content labelling.

Preference data should include disagreement analysis: where annotators split, guidelines or task definition usually need repair before more labels help.

Release notes for adapted models should state base model, adaptation data summary, and known behavioural changes, enabling downstream teams to re-validate integrations.

Small, high-quality preference sets often beat large noisy ones; invest in guideline clarity and annotator calibration.

Track helpfulness and harmlessness jointly; optimising either alone distorts the assistant.

## Comparisons & trade-offs
| Stage | Data | Teaches | Risk |
|---|---|---|---|
| Pre-training | Trillions of tokens | Capability, knowledge | Bias, contamination, cutoff |
| SFT/instruction tuning | 10k–1M pairs | Format, instruction following | Narrow style, forgetting |
| RLHF (PPO) | Human rankings | Preference judgement | Reward hacking, complexity |
| DPO | Preference pairs | Same, directly | Sensitive to pair quality |
| RLAIF | AI rankings | Scalable feedback | Judge bias inheritance |
| Constitutional AI | Principles + self-critique | Harmlessness at scale | Principle ambiguity |

## Failure modes & traps
Reward hacking: model exploits reward-model blind spots (verbosity, sycophancy, formatting tricks); over-refusal harming legitimate use; preference annotators unrepresentative of user population/culture; SFT data containing errors teaching confident wrongness; alignment evaluated only on generic benchmarks, not product tasks; assuming open base model + light SFT equals frontier assistant safety. Also jailbreak robustness is empirical, never proven — defence in depth with system prompts, filters, monitoring.

## Interview follow-ups
**Q1. Base vs instruct model?** Base: raw completion. Instruct: SFT + preference tuning for assistant behaviour; same pre-training lineage.
**Q2. Why KL penalty in RLHF?** Keeps policy near SFT reference, preventing reward-model exploitation and language degeneration.
**Q3. DPO vs PPO?** DPO: direct loss on preference pairs, no reward model/RL loop; simpler/stable, still pair-quality bound.
**Q4. RLAIF/constitutional value?** Scales feedback beyond human labelling; principles make harmlessness criteria explicit/auditable.
**Q5. Sycophancy/verbosity biases?** Preference data artefacts; mitigate with annotator guidelines, length-controlled evaluation, diverse judges.

## Deep dive — derivations, edge cases and decision rules

The alignment pipeline is a sequence of distribution-shaping steps with sharply decreasing data and increasing leverage. Pretraining fits $P_\theta(x_t\mid x_{<t})$ on trillions of tokens. SFT then fits the same loss only on response tokens of curated demonstrations, teaching format and task stance. Preference optimisation starts from comparisons: given prompt $x$ and responses $y_w\succ y_l$, the Bradley--Terry model posits a latent reward $r(x,y)$ with

$$
P(y_w\succ y_l\mid x)=\sigma\bigl(r(x,y_w)-r(x,y_l)\bigr),
$$

and the reward model is trained by maximum likelihood on human rankings. RLHF then optimises the policy against that reward with a KL leash to the SFT reference, $\max_\pi \mathbb{E}[r(x,y)]-\beta\,\mathrm{KL}(\pi\|\pi_{\mathrm{ref}})$. The KL term is doing real work: without it, the policy exploits reward-model blind spots — verbosity, sycophancy, formatting tricks — a Goodhart failure called reward hacking, where measured reward rises while human judgement falls. Direct Preference Optimisation derives a closed form showing the optimal policy itself encodes the reward, $\hat r(x,y)=\beta\log\frac{\pi(y\mid x)}{\pi_{\mathrm{ref}}(y\mid x)}$, letting preference pairs train the policy directly without a separate reward model or RL loop, though it inherits the same data-quality limits.

RLAIF replaces human rankers with a model judging against a rubric, and constitutional AI makes the rubric an explicit list of principles: the model critiques and revises its own outputs, generating preference data for harmlessness without humans labelling harmful content at scale. Both scale feedback cheaply but import the judge model's biases; agreement with human preferences must be measured, not assumed, especially across languages and cultures where the judge is weakest.

**Second worked example (hypothetical).** A team aligning a support model collects 20,000 preference pairs at \$0.60 per pair fully loaded — \$12,000 — and finds inter-rater agreement of 78% on helpfulness but only 61% on tone. Training a reward model on all pairs yields a policy that becomes longer and more apologetic, because length correlates with winning in the data; held-out human win rate improves 4 points while average response length grows 35% and cost per answer rises. Sensitivity: filtering pairs where raters disagreed, and adding a length penalty to reward, recovers most of the win-rate gain at 8% length growth in this scenario. Doubling pairs to 40,000 without fixing the rubric buys less than rewriting the rubric with concrete examples of concise-but-complete answers. The lesson generalises: preference data quality and rubric specificity dominate raw pair count once a basic threshold is passed.

Failure modes include sycophancy (agreeing with the user's false premise because raters reward agreeableness), refusal overreach (declining benign requests near a sensitive topic), and alignment tax (capability loss on coding or reasoning after heavy preference tuning). Reward models generalise poorly out of distribution, so RL against them on novel prompts can degrade behaviour precisely where evaluation is thinnest. SFT data containing subtle errors teaches confident wrongness in house style. Constitutional principles can conflict — honesty versus kindness, obedience versus harmlessness — and the resolution ordering is a policy decision that should be explicit and versioned, not emergent from training noise.

Decision rules: invest in SFT quality first, since preference optimisation cannot easily teach capabilities absent from demonstrations. Write the preference rubric as observable criteria with examples, measure inter-rater agreement per criterion, and audit winning responses for length and style confounds. Keep the KL budget or DPO $\beta$ under experimental control with held-out human evaluation, not reward score alone. Version principles, rubrics, and datasets together so behaviour changes are attributable. For most product teams, buying an aligned model and shaping behaviour with system prompts, retrieval, and evals beats running RLHF; reserve custom preference tuning for measured, persistent behaviour gaps that prompting cannot close.

### Sources
- Ouyang et al., *Training language models to follow instructions with human feedback* (InstructGPT) — https://arxiv.org/abs/2203.02155
- Bai et al., *Constitutional AI: Harmlessness from AI Feedback* — https://arxiv.org/abs/2212.08073

## Cheat sheet
- Pre-train capability → SFT format → preference optimisation judgement.
- Reward model: Bradley–Terry on ranked pairs; PPO with KL penalty β; DPO direct alternative.
- RLAIF/constitutional AI scale feedback via AI judges + written principles.
- Alignment data is tiny vs pre-training but behaviourally decisive; quality caps results.
- Watch reward hacking, over-refusal, verbosity/sycophancy biases.
