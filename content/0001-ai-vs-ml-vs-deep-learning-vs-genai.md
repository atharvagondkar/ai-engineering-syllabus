---
title: AI vs ML vs deep learning vs GenAI
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 1
---
# AI vs ML vs deep learning vs GenAI

> B1. AI/ML foundations [P0/L2]

## Definition
Artificial intelligence (AI) is the broad engineering goal: systems that perceive, reason, decide, or act toward an objective. Machine learning (ML) is a subset in which behaviour is fitted from data rather than fully hand-coded. Deep learning (DL) is ML using multi-layer neural networks that learn hierarchical representations. Generative AI (GenAI) is the subset — usually DL-based — that models a distribution and samples new artefacts: text, images, audio, code. The nesting is AI ⊃ ML ⊃ DL, with GenAI mostly inside DL but not identical to it: a discriminative image classifier is DL but not generative; a rule-based chess engine is AI but not ML.

## Intuition
Ask where the knowledge lives. In classic AI it lives in rules a human wrote (`if amount > limit and country != home: flag`). In ML it lives in parameters fitted to examples. In DL those parameters also learn the features themselves, so you stop hand-designing edges, n-grams, or velocity counters. In GenAI the output space is open-ended: instead of choosing among fixed labels, the model assigns probability to every possible continuation and samples one. That single difference — closed label set versus open generation — drives most downstream engineering: evaluation, safety, latency, and cost all change.

## How it works / Formal theory
A supervised ML model approximates a function f(x) ≈ y by minimising loss over parameters θ:

```
θ* = argmin_θ (1/n) Σ_i L(f_θ(x_i), y_i) + λ·Ω(θ)
```

A deep network composes layers, h₁ = σ(W₁x+b₁), h₂ = σ(W₂h₁+b₂), …, so features are learned jointly with the task. A generative language model factorises sequence probability autoregressively:

```
P(x₁..x_T) = Π_t P(x_t | x_<t)
```

Training maximises log-likelihood of observed tokens; generation samples token by token. Discriminative models estimate P(y|x) directly (logistic regression, BERT classifier); generative classifiers model P(x,y) or P(x|y)P(y) (naive Bayes, diffusion, LLM). Scale matters quantitatively: classical ML thrives on 10³–10⁶ tabular rows; DL typically needs 10⁵+ examples or pretraining; frontier GenAI pretraining uses 10¹²–10¹³ tokens. Inference cost also differs by orders of magnitude: a gradient-boosted tree scores in microseconds on CPU, an LLM call generating 500 tokens takes seconds and costs per token.

## Diagram

```text
+-----------------------+
| AI systems            |
+-----------------------+
            |
            v
+- [Rule-based AI]
+- [ML: fitted from data]
+- [DL: learned features]
`- [GenAI: sampled output]
```

## Worked example
Hypothetical: a payments team must (a) block fraudulent transactions in 80 ms, (b) summarise dispute notes for agents. For (a), labelled history is plentiful, output is a score in [0,1], latency budget is tight: gradient boosting (ML, not DL, not GenAI) fits — say 2 ms scoring, AUC 0.96 offline. An LLM would add ~800 ms and non-determinism for no gain. For (b), output is free text of variable length with no fixed label set: GenAI is the only sensible choice, accepting ~2 s latency and per-token cost, mitigated by caching and a small model. Same company, same word "AI", opposite engineering. Misclassifying the problem type is the expensive error: using GenAI where a classifier suffices buys cost and variance; using rules where patterns shift buys brittleness.

## Comparisons & trade-offs
| Dimension | Rule-based AI | Classical ML | Deep learning | GenAI (LLM/diffusion) |
|---|---|---|---|---|
| Knowledge source | Human rules | Fitted parameters, hand features | Fitted parameters + learned features | Pretrained distribution, then adapted |
| Output space | Deterministic actions | Fixed labels / numbers | Fixed labels / embeddings | Open-ended artefacts |
| Data need | None, but expert time | 10³–10⁶ rows | 10⁵+ or pretraining | Pretrained; prompts/few-shot to adapt |
| Latency/cost | Microseconds | µs–ms, CPU | ms–100s ms, often GPU | 100s ms–seconds, per token |
| Failure style | Brittle at rule edges | Drift, leakage | Data-hungry, opaque | Hallucination, variance, injection |
| Evaluation | Unit tests | Accuracy/AUC on holdout | Same, plus slice analysis | Rubrics, judges, human review |

## Failure modes & traps
Calling everything "AI" in a design doc hides the decision that matters: output space and error cost. Traps include: deploying an LLM as a fraud scorer (latency, cost, uncalibrated probabilities, prompt-injection surface from transaction memos); hand-writing rules for a pattern that shifts weekly; assuming DL beats boosting on small tabular data — it usually does not; assuming GenAI output is factual because it is fluent; and ignoring that generative sampling means the same input can yield different outputs, which breaks naive regression tests and audit expectations unless temperature, seed, and model version are pinned and logged.

## Interview follow-ups
**Q1. Is an LLM doing classification ML or GenAI?** Both: architecturally generative (next-token), functionally a classifier if constrained to label tokens. Engineering implications follow the architecture: cost, variance, calibration weakness.
**Q2. When is rule-based AI still right?** Hard constraints and compliance logic — sanctions lists, limits, eligibility — where correctness is definitional, auditability is mandatory, and patterns do not drift. Often rules wrap ML: model scores, rules decide.
**Q3. Why does DL need more data?** It must learn representations plus the task; more parameters, higher variance. Pretraining transfers representations, cutting labelled-data needs by orders of magnitude.
**Q4. Discriminative vs generative — which for spam?** Discriminative (P(spam|x)) usually wins on accuracy per compute; generative helps with scarce labels, synthetic data, or when you must also produce explanations.
**Q5. What breaks first moving ML → GenAI in production?** Evaluation: no single ground-truth label, so you need rubrics, sampled human review, and guardrails; then cost/latency budgeting per token.

## Deep dive — derivations, edge cases and decision rules

The sharpest formal cut is not "neural versus not" but what probability object is estimated. A discriminative model estimates $P(y\mid x)$ and is trained by conditional likelihood; a generative model estimates $P(x,y)=P(y)P(x\mid y)$ or, for sequences, the joint $P(x_1,\ldots,x_T)$. Bayes' rule connects them, $P(y\mid x)=P(x\mid y)P(y)/P(x)$, yet the estimation burden differs: the discriminative route never models how inputs themselves are distributed, so it can ignore irrelevant variation in $x$, while the generative route spends capacity on $P(x)$ and is rewarded with sampling, imputation, and anomaly scores $\log P(x)$. Classic analysis (Ng and Jordan) shows generative classifiers can reach their asymptotic error with far fewer examples when their assumptions hold, but that asymptote is usually worse; discriminative models need more data and then overtake. Deep learning changes where features come from: with $h^{(l)}=\sigma(W^{(l)}h^{(l-1)}+b^{(l)})$, gradients $\partial L/\partial W^{(l)}$ flow through every layer, so representation and decision boundary are optimised jointly rather than in separate pipeline stages. GenAI adds a sampling decision on top of a learned distribution. For an autoregressive model trained by maximum likelihood,

$$\mathcal{L}(\theta)=-\sum_{t=1}^{T}\log P_\theta(x_t\mid x_{<t}),\qquad P_\theta(x_t=v\mid x_{<t})=\frac{\exp(z_v/\tau)}{\sum_u \exp(z_u/\tau)}$$

where temperature $\tau$ reshapes the distribution at inference without retraining: $\tau\to0$ approaches greedy argmax decoding, $\tau=1$ samples the learned distribution, and $\tau>1$ flattens it toward uniform, raising entropy $H=-\sum_v p_v\log p_v$ and therefore novelty and error together. This is why "the model said X" is incomplete without decoding parameters, and why a GenAI component cannot be regression-tested like a deterministic function.

Hypothetical sensitivity analysis: a support operation handles 20,000 tickets/day and considers replacing a gradient-boosted intent classifier (2 ms, \$0.00002/ticket, macro-F1 0.86) with an LLM prompted to emit one of 14 labels (900 ms median, 600 input and 5 output tokens). At a hypothetical \$0.15 per million input tokens and \$0.60 per million output tokens, LLM cost is about $20{,}000\times(600\times0.15+5\times0.60)/10^6\approx\$1.86$/day — trivial. The real sensitivity is elsewhere: if label accuracy rises only to F1 0.88, misroutes fall by roughly $20{,}000\times0.02=400$/day, but p95 latency during provider congestion might reach 4 s, breaching a 2 s chat first-response budget, and a provider model update can shift label wording ("billing_refund" versus "refund") and silently break downstream routing unless outputs are constrained to an enum and schema-validated. Conversely, for drafting replies (open output, human sends), the same LLM at 400 output tokens costs about \$4.86/day and saves agent minutes, so the economics flip entirely with output shape, not with model quality.

Edge cases blur every boundary. An LLM constrained to label tokens is architecturally generative yet functionally discriminative, but its label probabilities are typically poorly calibrated compared with a trained classifier, so thresholding them as if they were $P(y\mid x)$ misleads. A diffusion model is generative but not autoregressive; its failure mode is slow iterative denoising, not token drift. Rule-based systems can outperform ML where the rule is the definition (sanctions screening, tax slabs) and ML would only approximate a known exact function with error. Small tabular data (under roughly $10^4$ rows, strong engineered features) routinely favours boosting over deep nets; raw pixels, audio, and text favour DL because hand features discard structure. Hybrid stacks are the norm: rules enforce hard constraints, ML scores risk, GenAI drafts text, and each layer needs its own evaluation.

Decision rules: (1) If the output space is a fixed small label set or a number, and labelled data exist, start classical ML; require GenAI to beat it on a labelled holdout by a margin that pays for latency, cost, and variance. (2) If output is open-ended artefacts, use GenAI, but budget evaluation (rubrics, sampled human review) before building. (3) If correctness is definitional or audit requires exact reproducibility, rules lead and ML advises. (4) If latency budget is under ~50 ms or volume exceeds ~$10^6$ calls/day, per-token generation needs explicit justification and caching. (5) Never let a generative component emit unconstrained values into a system expecting enums, amounts, or account identifiers; constrain, parse, and validate.

### Sources
- Brown et al., "Language Models are Few-Shot Learners" (GPT-3): https://arxiv.org/abs/2005.14165
- LeCun, Bengio and Hinton, "Deep Learning", Nature 2015: https://doi.org/10.1038/nature14539

## Cheat sheet
- Nesting: AI ⊃ ML ⊃ DL; GenAI ≈ generative DL with open output space.
- Discriminative: P(y|x). Generative: P(x) or P(x₁..x_T)=ΠP(x_t|x_<t).
- Closed labels + tight latency → classical ML. Open text/image → GenAI. Definitional logic → rules.
- Costs: tree µs/CPU; LLM seconds/per-token. Pin model version + temperature for reproducibility.
- Fluency ≠ truth; generation variance is a feature to budget, not a bug to ignore.
