---
title: Benchmarks: public literacy & private task benchmarks
group: Latest — Dec 2026 update
order: 261
---
# Benchmarks: public literacy & private task benchmarks

> L5. Evals, observability & LLMOps (2026)

## Definition

Benchmark literacy is reading public AI benchmarks — MMLU, SWE-bench, τ-bench, GPQA, ARC, HumanEval and successors — with understanding of what they measure, how harnesses affect scores, and why contamination and saturation erode their meaning. Private task benchmarks are the complement: your own held-out suite of production-like tasks used for model selection and regression gating in CI, where the distribution matches your users and the answers are not in anyone's training data.

## Intuition

A public benchmark score is a claim about a specific dataset, prompt format, scoring rule, and harness — change any one and the number moves. Vendors optimise toward visible benchmarks; training data absorbs them; scores saturate near ceiling while real capability differences persist elsewhere. Public benchmarks shortlist candidates and track the frontier. Decisions about your product need measurements on your tasks, which only you can build.

## How it works / Formal theory

Reading a benchmark claim, ask: dataset provenance and contamination controls (was it public before the model's training cutoff? decontamination method?), harness details (few-shot count, prompt format, temperature, tool access, retries — SWE-bench scores swing with agent scaffold as much as model), scoring (exact match vs execution vs judge, and judge identity), subset reporting (full set or favourable slice), and variance (runs, confidence intervals — a 0.4-point gap on 500 items is noise). Saturation: when frontier models cluster above 90%, the benchmark stops discriminating; successors (harder variants, private sets like SWE-bench's held-out splits, live benchmarks refreshed from new data) take over.

```
standard error of accuracy p on n items ≈ sqrt(p(1-p)/n)
n=500, p=0.8 -> SE ≈ 1.8 points; gaps smaller than ~3.5 points are weak evidence
harness effect: same model, different scaffold/prompts -> often 5-15 point swings
  on agentic benchmarks; compare systems, not just models
```

Private benchmark construction: tasks sampled from production distribution with checkable outcomes, held out from prompts/few-shot/tuning, versioned, refreshed as product evolves, run in CI on model/prompt/harness changes with regression thresholds. Include cost/latency alongside quality; a model 2 points better at 4× cost may lose. Keep tasks executable and resettable (seeded environments, fixtures) so runs are comparable across months. Rotate in fresh tasks to prevent overfitting your own benchmark — private sets contaminate too, via your own tuning.

Model selection workflow: public benchmarks + pricing/latency/context constraints shortlist 3–5 candidates; private benchmark decides; shadow/canary on live traffic confirms. Re-run private suite on every provider model update — silent version changes behind an alias are a real failure mode; pin snapshots where possible.

## Diagram

```text
  benchmarks:
  public (MMLU/SWE-bench-style): comparable, but contaminated,
    gamed, and not your task distribution
  private task benchmark: your cases, your rubric, held out,
    refreshed -- the number that predicts production
  literacy: read methodology (n, variance, contamination) before
  quoting any leaderboard gap
```

## Worked example

Hypothetical: choosing a model for a coding assistant. Public signals: Model A leads SWE-bench Verified by 3 points; Model B is 40% cheaper with lower latency. Private benchmark: 180 tasks from the team's repos (bug fixes with test suites, feature tasks with acceptance checks), held out, run with the production harness. Results: A resolves 61%, B 58% — within noise at n=180 (SE ≈ 3.7 points) — but B's cost per resolved task is 45% lower and p95 latency half. Decision: B for interactive use, A routed for hard tasks the classifier flags (long-horizon, multi-file), where A's slice advantage is 12 points on n=45. Six months later a provider update shifts B's behaviour; CI private-benchmark gate catches a 6-point drop before rollout, pin held at previous snapshot. Public benchmarks started the conversation; private measurement made and defended the decision.

## Comparisons & trade-offs

| Source | Strength | Weakness | Role |
|---|---|---|---|
| Public benchmarks | Comparability, frontier tracking | Contamination, saturation, harness variance | Shortlisting |
| Vendor-reported scores | Latest models, detailed | Favourable harness/subsets | Claims to verify |
| Private task benchmark | Your distribution, uncontaminated | Build/refresh cost, small n | Selection + CI gating |
| Production A/B / canary | Real outcomes | Slow, risk exposure | Final confirmation |
| Human preference arenas | Broad quality signal | Style bias, distribution mismatch | Sanity check |
| Golden eval sets (feature-level) | Failure-mode precision | Narrower than full tasks | Regression gating |

## Failure modes & traps

- Comparing scores across different harnesses, prompts, or subsets as if they were the same measurement.
- Treating small gaps as decisive without sample-size arithmetic.
- Selecting models on public benchmarks alone; your distribution, tools, and constraints differ.
- Private benchmark overfitting: tuning prompts/harness against it until it stops predicting production. Hold out, rotate, refresh.
- Unpinned model aliases: provider updates shift behaviour, no gate catches it.
- Quality-only selection ignoring cost per successful task and latency distributions.

## Interview follow-ups

**Q1. A vendor claims +5 points on a benchmark. Your questions?** Dataset version and contamination controls, harness/prompts/tools, scoring and judge, subset, n and variance, and whether the comparison used identical conditions.

**Q2. Why build a private benchmark when public ones exist?** Your distribution, tools, and constraints are what users experience; private tasks are uncontaminated and gate regressions in CI.

**Q3. How do you keep a private benchmark honest?** Hold out from tuning, rotate fresh tasks, version it, include cost/latency, and validate against production outcomes periodically.

**Q4. What is harness effect?** Score swings from scaffold, prompts, tools, and retries around the same model — often larger than model gaps on agentic benchmarks. Compare systems end-to-end.

**Q5. Model alias silently updated; how do you catch it?** Pin snapshots where possible; CI private-benchmark gates on schedule and on any detected change; canary before full rollout.

## Cheat sheet

- Benchmark claim = dataset + harness + scoring + subset + n. Interrogate all five.
- SE ≈ sqrt(p(1-p)/n): small gaps on small n are noise.
- Public benchmarks shortlist; private task benchmarks decide and gate CI.
- Hold out and rotate private tasks; include cost per success and latency.
- Pin model snapshots; re-run private suite on every provider update.
