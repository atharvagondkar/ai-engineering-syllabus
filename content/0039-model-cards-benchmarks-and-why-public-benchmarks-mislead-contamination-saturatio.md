---
title: Model cards, benchmarks (and why public benchmarks mislead — contamination, saturation, task mismatch) and building your own task benchmark
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 39
---
# Model cards, benchmarks (and why public benchmarks mislead — contamination, saturation, task mismatch) and building your own task benchmark

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
A model card is a structured disclosure of a model's intended use, training data provenance, evaluation results, limitations, and ethical or safety considerations. A benchmark is a fixed dataset plus scoring rule used to compare models. Public benchmarks mislead when test items leaked into training (contamination), scores cluster near the ceiling (saturation), or the benchmark task differs from the deployment task (task mismatch). Your own task benchmark is a private, representative eval set drawn from the real workload, with labels, slices, and a scoring rubric you control.

## Intuition
A leaderboard score is like a car's top speed on a test track: real, but weakly predictive of commute time in rain with passengers. MMLU-style multiple choice measures knowledge recall under one prompt format; your support assistant must refuse out-of-scope requests, cite policy, and stay under a latency budget. The gap between those is where products fail. Model cards tell you what the maker claims and discloses; your benchmark tells you what happens on your distribution.

## How it works / Formal theory
Read a model card for: intended and out-of-scope uses, training data cutoff and sources, context length, licence, known failure modes, and evaluations with prompt format, shot count, temperature, and sample size. A score without those conditions is not reproducible. Contamination inflates scores because memorised answers bypass generalisation; detection uses n-gram overlap against training corpora (when available), canary strings, perplexity gaps between original and paraphrased items, and performance collapse on freshly written variants. Saturation compresses differences: at 92% versus 93% on 1,000 items, the standard error of a proportion is roughly sqrt(p(1-p)/n) ≈ 0.85 percentage points, so the gap is within noise.

```
SE(p) = sqrt(p(1-p)/n)
n for ±2pp at p=0.8, 95% CI ≈ (1.96^2 * 0.8*0.2)/0.02^2 ≈ 1,537 items
paired comparison: use McNemar / bootstrap on per-item diffs, not two independent CIs
```

Building your own benchmark: sample 300–1,500 real or realistic cases, stratify by intent, difficulty, language, and risk slice; write gold answers or rubrics; freeze a held-out split never used for prompt tuning; version it; report slice scores, not only the mean. Refresh 10–20% quarterly to fight internal overfitting, because teams optimise prompts against a fixed set until it becomes a training set in effect.

## Diagram

```text
+----------------------------------+
| Public benchmark                 |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Check contamination + saturation |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Build own task benchmark         |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Model card + limits              |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Selection decision               |
+----------------------------------+
```

## Worked example
Hypothetical: two models score 88% and 86% on a public reasoning benchmark. On your 800-case claims-triage benchmark, model A scores 81.2% and B scores 84.0%, with B better on the high-risk slice (fraud indicators) by 6 points. Per-item paired bootstrap gives a 95% interval for the difference of +1.1 to +4.6 points for B. Decision: choose B despite the leaderboard, because the private set matches task, format, and risk weighting, and the paired test shows the gap is unlikely to be noise.

## Comparisons & trade-offs
| Source | Strength | Weakness | Use for |
|---|---|---|---|
| Public benchmark | Comparable, cheap, broad | Contamination, saturation, mismatch | Shortlisting |
| Model card | Provenance, limits, licence | Self-reported, selective | Risk review |
| Private task benchmark | Matches distribution and rubric | Costly, can be overfit | Selection, regression |
| Live A/B test | Real outcomes | Slow, confounded, risky | Final validation |

## Failure modes & traps
- Quoting a benchmark without prompt format, shot count, or decoding settings; few-shot versus zero-shot can move scores several points.
- Treating a 1-point leaderboard gap on a few hundred items as decisive; check the standard error first.
- Building a private set only from easy, clean examples, then being surprised by typos, mixed language, and adversarial users.
- Tuning prompts on the full benchmark and reporting the same number as evidence; keep a sealed split.
- Ignoring licence, data-residency, and cutoff date in the card because accuracy looked good.
- Averaging away a catastrophic slice: 95% overall can hide 60% on the regulated slice that matters.

## Interview follow-ups
**Q1: How do you detect contamination?** Look for suspiciously high scores on public items versus paraphrased or newly authored equivalents, n-gram overlap where corpora are disclosed, and canary leakage. The practical defence is a private, refreshed benchmark.
**Q2: How many eval cases do you need?** Power it: ±2 points at 80% accuracy needs roughly 1,500 items for a single proportion; paired designs need fewer because per-item correlation reduces variance.
**Q3: Benchmark saturates at 95%+. What now?** Add harder slices, adversarial variants, and process metrics such as citation correctness; switch the headline metric to the slice with headroom.
**Q4: Model card says "not for medical advice" but you want a health feature. Response?** That is an out-of-scope use: you need your own validation, clinical review, guardrails, and legal sign-off; the vendor disclaimer transfers risk to you.
**Q5: Why report slices?** Means hide tail risk. Slice by intent, language, and harm category so a regression in a small critical group is visible.

## Cheat sheet
- SE = sqrt(p(1-p)/n); 1,000 items at p=0.9 → SE ≈ 0.95pp.
- Contamination, saturation, mismatch: the three reasons public scores mislead.
- Private benchmark: representative, stratified, rubric-scored, sealed split, refreshed.
- Always record prompt format, shots, temperature, model version, date.
- Paired bootstrap/McNemar beats comparing two independent confidence intervals.
