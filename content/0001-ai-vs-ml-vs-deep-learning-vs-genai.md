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

## Cheat sheet
- Nesting: AI ⊃ ML ⊃ DL; GenAI ≈ generative DL with open output space.
- Discriminative: P(y|x). Generative: P(x) or P(x₁..x_T)=ΠP(x_t|x_<t).
- Closed labels + tight latency → classical ML. Open text/image → GenAI. Definitional logic → rules.
- Costs: tree µs/CPU; LLM seconds/per-token. Pin model version + temperature for reproducibility.
- Fluency ≠ truth; generation variance is a feature to budget, not a bug to ignore.
