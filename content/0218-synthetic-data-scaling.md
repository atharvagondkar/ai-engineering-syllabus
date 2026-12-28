---
title: Synthetic-data scaling
group: TRACK C — AI Engineering (builder track)
order: 218
---
# Synthetic-data scaling

> C12. Frontier and advanced awareness [P2/L1]

## Definition

Synthetic-data scaling is generating training/evaluation data with models, simulators or programmatic methods to supplement scarce real data — instruction-tuning examples, reasoning traces, code with test outcomes, simulated user interactions, rare-event scenarios. It is a primary lever as high-quality human data becomes the bottleneck, provided generation is paired with filtering, verification and diversity control.

## Intuition

Real data is ore: finite, uneven, expensive to mine. Synthetic data is alloy you manufacture to specification — unlimited in principle, but only as good as your recipe and quality control. Done well, it teaches skills real data underrepresents (rare edge cases, step-by-step reasoning, minority languages). Done carelessly, the model trains on its own echo, amplifying its biases and errors while real-world performance quietly rots.

## How it works / Formal theory

Generation methods:

- **Model-generated:** a strong teacher model creates instructions/responses/reasoning traces (distillation); self-instruct pipelines bootstrap from seed examples; rejection sampling keeps only traces reaching verified answers.
- **Programmatic/simulated:** code execution labels generated programs; simulators produce labelled scenarios (games, robotics, finance stress cases); templates with randomised parameters create structured extraction/classification data.
- **Augmentation:** paraphrase, translation, perturbation and format variation of real examples to improve robustness.
- **Adversarial:** generating hard negatives, attack payloads and failure cases for guardrails and evals.

Quality pipeline is where value is made: deduplication (exact and near-duplicate), diversity enforcement (coverage across topics/difficulty/personas), verification (unit tests, answer checking, simulators, classifier/judge filtering), decontamination against eval sets, and mixing ratios with real data. Research on recursive training warns of model collapse when models train predominantly on prior model output without fresh real data: tails of the distribution vanish first — rare but important cases disappear. Mitigations: keep real data in the mix, verify synthetics against ground truth where possible, and track performance on untouched real-world evals.

```
value(synthetic) ≈ coverage_gain x verification_strength x diversity
risk grows with: synthetic share, teacher error rate, eval contamination
```

## Diagram

```text
  seed data + spec --> [generator models] --> candidate examples
        --> [filters: verify, dedup, difficulty, diversity]
        --> [mix with real data] --> train --> eval on REAL held-out
  scaling synthetic data without verification = model collapse risk:
  tails shrink, errors amplify, evals must stay anchored in reality
```

## Worked example

Hypothetical: a team fine-tunes a support model but has only 4,000 labelled conversations, skewed to common issues. They generate 60,000 synthetic conversations with a teacher model, seeded by issue taxonomy and persona variation, then filter: deduplicate, drop conversations failing policy checks, verify resolution steps against the knowledge base, and cap any single issue type at 5% of the mix. Final training mix is 70% synthetic, 30% real (real examples upweighted). Held-out real-conversation accuracy rises from 76% to 85%, with rare-issue accuracy up from 52% to 74%. A second iteration generating synthetics from the fine-tuned model itself, without fresh real data or verification, drops rare-issue accuracy back to 63% — a small, concrete taste of model collapse that convinces the team to keep teacher generation plus verification.

Practical pipelines also separate generation from selection. Generating ten candidate examples and keeping the best two by verifier score usually beats generating two directly, because selection pressure is where quality comes from — the same reason rejection sampling works for reasoning traces. Difficulty calibration matters too: synthetic examples that are all easy teach fluency without capability, while all-hard examples destabilise training; a curriculum mixing difficulties, with hard cases concentrated where the current model fails, yields more gain per example. Cost accounting should include teacher inference, filtering compute and human spot-checks, compared against the price of labelling real data to the same standard. Often synthetic wins on rare slices and loses on common ones, which argues for targeted generation aimed at measured weaknesses rather than blanket volume. Tracking downstream performance by slice after each synthetic batch closes the loop and prevents the common failure of generating ever more data that does not move the metric that matters.

## Comparisons & trade-offs

| Source | Strength | Weakness |
|---|---|---|
| Real human data | Ground truth distribution | Scarce, costly, privacy constraints |
| Teacher-model synthetic | Scale, targeted coverage | Teacher errors/biases inherited |
| Verified synthetic (tests/sim) | Correctness guaranteed per item | Only where verification exists |
| Simulation | Rare/dangerous scenarios safely | Sim-to-real gap |
| Augmentation of real data | Cheap robustness gains | Limited new information |
| Self-generated (recursive) | No teacher needed | Model collapse risk |

## Failure modes & traps

- **Model collapse:** recursive training on own output erodes distribution tails and rare-case performance.
- **Eval contamination:** synthetic data accidentally including benchmark items, inflating measured quality.
- **Diversity collapse:** millions of near-identical examples teaching narrow patterns; deduplicate and enforce coverage.
- **Unverified reasoning traces:** fluent but wrong chains teaching bad reasoning; verify final answers and steps where possible.
- **Bias amplification:** teacher stereotypes scaled into the student; audit slices before training.
- **Privacy leakage:** synthetic data memorising real PII from teacher prompts; scan and filter.

## Interview follow-ups

1. **When is synthetic data the right lever?** Scarce/imbalanced real data, rare edge cases, verifiable domains, privacy constraints — with filtering and real-data mixing.
2. **What is model collapse?** Degradation from recursively training on model-generated data, losing distribution tails; mitigated by real data, verification and diversity control.
3. **How do you quality-control synthetic data?** Deduplication, diversity/coverage checks, verification (tests/answers/simulators), judge filtering, decontamination, slice audits.
4. **Distillation vs self-instruct?** Distillation learns from a stronger teacher; self-instruct bootstraps from the model itself — cheaper, higher collapse/error risk.
5. **How do you prove synthetic data helped?** Held-out real-world evals, especially rare slices, comparing mixes; never judge on synthetic test data.

## Deep dive — derivations, edge cases and decision rules

### The arithmetic of tails, mixtures, and recursive training

Synthetic data helps when it increases coverage of regions where the model is weak; it harms when it narrows the distribution the model sees. A simple lens is the effective sample size after deduplication. If generated examples cluster into near-duplicates with average cluster size $s$, then $N$ generated rows carry roughly $N/s$ independent pieces of information, and training compute spent beyond that mostly rehearses the same patterns. Mixture proportion matters similarly. Let $r$ be the real-data fraction and suppose a rare behaviour occurs with probability $\pi$ in real data but only $\pi' < \pi$ in synthetic data, because generators underproduce tails. The behaviour's frequency in training is $r\pi + (1-r)\pi'$, which shrinks toward $\pi'$ as synthetic share grows. Recursive training compounds this: each generation trained largely on the previous generation's output applies the same tail-trimming repeatedly, so rare-event mass decays roughly geometrically across generations. Verification interrupts the decay by re-injecting ground truth — a unit test, an answer key, a simulator — which is why verified synthetics behave qualitatively differently from unverified ones. Rejection sampling adds selection pressure: generate $k$ candidates per prompt, keep those passing verification, and the kept set's quality rises with $k$ while diversity falls, because easy prompts yield many passes and hard prompts yield none unless sampling is stratified by difficulty.

A compact planning relation captures the trade-off:

$$
\text{gain} \approx \text{coverage of weak slices} \times \text{verification strength} - \text{tail loss} \times \text{synthetic share}
$$

Neither term is directly observable; both must be estimated from slice-level evals on real held-out data.

### A second scenario: teaching a classifier rare intents

Consider a hypothetical intent classifier with 42 intents, where the rarest five together make up 1.8% of 90,000 real labelled messages and score 41% recall. The team generates 30,000 synthetic messages targeted at those intents, verifies them with a rule-based checker plus a judge model, deduplicates aggressively (removing 38%), and mixes the surviving roughly 18,600 examples with all real data. Rare-intent recall on a real held-out set rises to 68%, while overall accuracy moves only from 91.2% to 91.9% — exactly the signature of targeted generation working. Sensitivity: if deduplication is skipped, near-duplicates inflate the rare intents' effective weight, recall still rises to about 65%, but precision on neighbouring common intents drops by 3 points as the decision boundary shifts; if synthetic share is doubled again without new verification, rare recall plateaus near 70% while calibration worsens, because the model grows confident on generator-flavoured phrasing that real users rarely produce. The optimum is a measured interior point, not maximum volume.

### Failure modes that hide in aggregate metrics

Generator artefacts become shortcuts: synthetic examples may share formatting tics, vocabulary, or length distributions that the student learns instead of the intended skill, and performance collapses on real phrasing. Judge filtering can encode the judge's blind spots, systematically removing valid but unusual examples. Contamination runs both ways — eval items leak into generation prompts, and synthetic items leak into future eval sets built from logs. Privacy fails quietly when teachers memorise and regurgitate real personal data present in seed prompts. Cost accounting often omits the filtering and spot-checking labour that makes synthetics trustworthy, overstating the saving versus labelling.

### Decision rules

- If a slice's real-data recall lags the average by more than about 15 points, then targeted verified generation for that slice is a strong candidate.
- If deduplication removes over roughly a third of generated rows, then fix generation diversity before generating more volume.
- If synthetic share would exceed about 70% of training tokens, then require verified examples and a real-data anchor, with tail slices monitored per generation.
- If gains appear on synthetic tests but not on real held-out slices, then stop scaling and audit for artefacts and contamination.
- If no verifier exists for the domain, then cap synthetic share lower and budget human spot-checks as part of the pipeline cost.

### Sources

- Shumailov et al., AI models collapse when trained on recursively generated data: https://doi.org/10.1038/s41586-024-07566-y
- Wang et al., Self-Instruct: Aligning Language Models with Self-Generated Instructions: https://arxiv.org/abs/2212.10560

## Cheat sheet

- Synthetic data scales coverage; verification and diversity create the value.
- Mix with real data; beware recursive training and model collapse.
- Deduplicate, decontaminate evals, audit bias/PII slices.
- Verified synthetics (tests, simulators, answer checks) are gold.
- Judge impact on untouched real evals, especially rare cases.
