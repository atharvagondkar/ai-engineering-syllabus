---
title: ORPO and KTO: preference alignment beyond RLHF/DPO
group: Latest — Dec 2026 update
order: 465
---
# ORPO and KTO: preference alignment beyond RLHF/DPO

> L6. Models, post-training & inference (2026)

## Definition

ORPO (Odds Ratio Preference Optimisation) and KTO (Kahneman–Tversky Optimisation) are preference-alignment methods for post-training language models that relax the data and pipeline requirements of RLHF and DPO. ORPO folds preference learning into supervised fine-tuning (SFT) in a single stage: the model learns to imitate chosen responses while an odds-ratio penalty pushes it away from rejected ones, with no separate reference model. KTO learns from binary desirable/undesirable labels on individual outputs, without needing chosen–rejected pairs for the same prompt. Both target the practical bottleneck in open-model post-training: paired, high-quality preference data and multi-stage pipelines are expensive and unstable.

## Intuition

DPO asks, for each prompt, "which of these two answers is better?" and increases the margin between them relative to a frozen reference model. That is clean, but somebody must produce matched pairs, and you must first run SFT, then keep a reference model in memory during preference training. ORPO's intuition is that SFT already teaches the model what good looks like; adding a term that penalises the rejected answer's odds, relative to the chosen answer's odds, teaches discrimination at the same time, so one pass does both jobs. KTO's intuition comes from prospect theory: humans react asymmetrically to gains and losses relative to a reference point. If you only have thumbs-up and thumbs-down signals scattered across different prompts — the natural shape of production feedback — KTO can still use them, weighting desirable and undesirable examples so the model improves without collapsing towards saying nothing.

## How it works / Formal theory

In DPO, for prompt $x$, chosen response $y_w$ and rejected response $y_l$, with policy $\pi_\theta$ and reference $\pi_{ref}$, the loss is $-\log \sigma(\beta[(\log \pi_\theta(y_w|x)-\log \pi_{ref}(y_w|x))-(\log \pi_\theta(y_l|x)-\log \pi_{ref}(y_l|x))])$. It needs pairs and a reference model, and it can reduce the likelihood of both responses while increasing the margin.

ORPO replaces this with two terms on the same pair. The SFT term is the negative log-likelihood of the chosen response. The odds-ratio term uses $\mathrm{odds}_\theta(y|x)=\pi_\theta(y|x)/(1-\pi_\theta(y|x))$ and penalises $-\log \sigma(\log(\mathrm{odds}_\theta(y_w|x)/\mathrm{odds}_\theta(y_l|x)))$, scaled by a weight $\lambda$. The total loss is the SFT loss plus $\lambda$ times the odds-ratio loss. Because the SFT term anchors the chosen response, there is no reference model and no separate alignment stage; the rejected response is suppressed relative to the chosen one in odds space, which behaves better than raw probability ratios when probabilities are near zero or one.

KTO instead defines, for a single output $y$ labelled desirable or undesirable, an implicit reward from the log-ratio $r_\theta(x,y)=\log(\pi_\theta(y|x)/\pi_{ref}(y|x))$, and compares it with a reference point $z_0$, estimated from a batch of mismatched prompt–output pairs (the KL term). The loss applies a value function that is concave for gains and steeper for losses, mirroring prospect theory: desirable examples push $r_\theta$ above $z_0$, undesirable examples push it below, with weights controlling the balance between the two classes. KTO therefore keeps a reference model but drops the pairing requirement; unpaired binary feedback, including logs where each prompt has only one rated output, becomes usable.

Stability differs accordingly. ORPO's SFT anchor resists the likelihood displacement seen in pure margin losses, but $\lambda$ that is too large can distort language modelling. KTO is sensitive to the desirable-to-undesirable ratio and to the estimate of $z_0$; badly imbalanced data needs class weights, or the model learns mostly to avoid rather than to answer well.

## Diagram

```text
RLHF : SFT -> reward model -> PPO (4 models in play)
DPO  : SFT -> paired preference loss (policy + reference)
ORPO : SFT + odds-ratio penalty in ONE stage (policy only)
KTO  : SFT -> binary desirable/undesirable loss (policy + reference)

Data shape:
  DPO/ORPO need:  prompt -> (chosen, rejected) pair
  KTO can use:    prompt -> output -> thumbs up / thumbs down
```

## Worked example

Suppose, hypothetically, a team post-training an open model has 20,000 instruction examples for SFT, 6,000 prompts with chosen–rejected pairs, and 80,000 production outputs with binary ratings but no pairs. A DPO run can use only the 6,000 pairs after SFT, and must hold policy plus reference in memory; for a hypothetical 8-billion-parameter model in 16-bit precision that is roughly 16 GB of weights per model before optimiser state, so the reference alone is a real constraint on a single accelerator. ORPO could train on the 6,000 pairs in the same run as SFT-style learning on chosen responses, removing the reference model and one pipeline stage, at the cost of tuning $\lambda$. KTO could additionally exploit the 80,000 binary ratings, provided the desirable/undesirable balance is handled with class weights. A sensible hypothetical bake-off trains all three from the same base checkpoint with matched token budgets, then evaluates on a held-out set of, say, 1,000 preference prompts never used in training, reporting win rate against the SFT baseline, plus guardrails: perplexity or task accuracy on a general set, response length, and refusal rate, so a method cannot "win" by becoming terse or evasive. These numbers are illustrative, not measured results.

## Comparisons & trade-offs

| Method | Data required | Reference model | Stages | Main risk |
|---|---|---|---|---|
| RLHF (PPO) | Pairs, then online sampling | Yes, plus reward model | Three or more | Instability, cost, reward hacking |
| DPO | Chosen–rejected pairs | Yes | SFT, then DPO | Likelihood displacement, pair scarcity |
| ORPO | Chosen–rejected pairs | No | Single combined stage | $\lambda$ tuning; couples SFT and alignment |
| KTO | Binary labels, unpaired | Yes | SFT, then KTO | Class imbalance; reference-point estimation |

## Failure modes & traps

Treating any of these as a guarantee of quality is the first trap: all inherit biases and label noise from their data, and all can overfit to superficial cues such as length or formatting. ORPO-specific traps include setting $\lambda$ so high that the model suppresses rejected-style tokens at the expense of fluency, and assuming single-stage means no evaluation between SFT quality and alignment quality. KTO traps include feeding heavily imbalanced feedback without weights, using outputs from a very different policy than the reference (off-policy staleness), and ignoring that binary labels from production are confounded by which prompts users bother to rate. Shared traps: evaluating only on training-style preference prompts, leaking held-out prompts into training, comparing methods at unmatched compute or token budgets, and reporting win rate without length and refusal guardrails. Finally, preference alignment does not fix missing knowledge or reasoning; it reshapes which outputs the model prefers among those it can already produce.

## Interview follow-ups

**1. Why does ORPO not need a reference model?** Because the SFT term on the chosen response anchors learning, and the odds-ratio term only needs the policy's own odds for chosen versus rejected; there is no implicit-reward comparison against a frozen model to regularise.

**2. When would KTO beat DPO?** When feedback exists as unpaired binary signals — thumbs up/down, accepted/rejected suggestions — and constructing matched pairs would discard most of the data or require expensive new annotation.

**3. What can go wrong with DPO's margin objective?** The margin can grow while both chosen and rejected likelihoods fall, sometimes degrading the chosen behaviour; length and style artefacts can also be exploited.

**4. How would you design a fair bake-off?** Same base checkpoint, matched training tokens and tuning budget, disjoint held-out preference set, blind pairwise evaluation, and guardrail metrics for general capability, length and refusals, with seeds repeated to separate method effects from noise.

**5. How do you handle class imbalance in KTO?** Weight desirable and undesirable terms inversely to their frequency within sensible bounds, monitor both losses separately, and check that the model is not merely learning avoidance.

## Mastery check

- Write the DPO, ORPO and KTO objectives from memory and name each term's role.
- Given a dataset description, choose a method and justify it from data shape and memory constraints.
- Design a held-out evaluation that could distinguish genuine preference gains from length or refusal artefacts.
- Explain one failure mode per method and the metric that would reveal it.

## Sources

- Source: Kalyan KS — https://www.linkedin.com/posts/kalyanksnlp_llms-interviewpreparation-mlengineers-activity-7407050395052797952-fnmt
