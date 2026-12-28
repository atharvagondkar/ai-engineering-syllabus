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

## Deep dive — derivations, edge cases and decision rules

### Contamination and harness effects as mixture problems

A public score can be decomposed into genuine task ability, familiarity with leaked items, and harness assistance. If a fraction $c$ of items were effectively memorised and those items are answered with probability $m$, while unseen items are answered with probability $a$, the observed accuracy is a mixture. Even modest contamination can manufacture a leaderboard gap when true ability is close.

$$
p_{\mathrm{observed}}=(1-c)a+c\,m, \qquad \mathrm{SE}(\hat{p}_1-\hat{p}_2)\approx\sqrt{\frac{p_1(1-p_1)}{n_1}+\frac{p_2(1-p_2)}{n_2}}
$$

Harness choices act like an unreported treatment: extra retries, tool access, self-consistency voting, larger context, or a better agent scaffold can raise scores without changing base weights. Comparisons therefore estimate a system, not a model in isolation. Saturation compresses differences at the ceiling, while item difficulty mix can reverse rankings through Simpson-style effects when subsets are weighted differently. Private benchmarks avoid public leakage but introduce their own selection effects. Tasks contributed by enthusiastic teams, tasks with easy automated checks, and tasks that survived because previous models failed them all skew the distribution. Refreshing the suite solves staleness yet breaks longitudinal comparability unless a stable anchor subset is retained and versioned.

### A second, quantified scenario

Imagine two models evaluated on a private suite of 850 operational tasks. Model X resolves $73\%$ and Model Y resolves $69\%$, a four-point gap. Treating the runs as independent, the standard error of the difference is about $\sqrt{0.73(0.27)/850+0.69(0.31)/850}\approx0.022$, so a rough 95% interval for the gap spans approximately $-0.3$ to $8.3$ points. Paired analysis on identical tasks could narrow that interval, but the headline alone is weaker than it looks. Sensitivity to suite size is stark: at $n=200$, the same rates give a standard error near $4.6$ points, making the four-point gap well within noise. Contamination arithmetic is equally sobering. If true unseen-item accuracy is $68\%$, memorised items are answered at $98\%$, and contamination is $15\%$, observed accuracy becomes $0.85 \times 0.68+0.15 \times 0.98=0.725$. A model can therefore appear four to five points stronger without any improvement on fresh work.

### Traps beyond the headline number

Exact-match scoring punishes equivalent answers, while judge scoring imports judge bias and version drift. Multiple-choice accuracy can rise through test-taking heuristics that do not transfer to open-ended production tasks. Benchmarks with public solutions invite scaffold overfitting, where prompts encode item-specific tricks. Cost is often omitted, so a system using ten samples and a verifier is compared with a single greedy call as if compute were free. Latency distributions matter similarly: a benchmark allowing thirty minutes per task says little about an interactive assistant. Private suites can leak internally through prompt examples, fine-tuning data, or engineers repeatedly tuning against failures. Once that happens, the suite measures familiarity with the suite. Rotating fresh tasks and keeping an untouched audit set are structural defences, not bureaucratic extras.

### Rules for reading and building benchmarks

- If a claimed gap is smaller than twice its standard error, then describe it as unresolved and demand paired results or more items before switching models.
- If harness, retry count, tools, or sampling budget differ, then compare total system cost and latency alongside score and do not attribute the gap to the base model alone.
- If frontier scores exceed $90\%$ with shrinking spread, then treat the benchmark as saturated for selection and move to harder or private tasks.
- If private-suite tasks have been used for prompt tuning, then retire or quarantine them and validate on a fresh holdout before gating a release.
- If a cheaper model trails by under three points but costs under half per successful task, then prefer routing or the cheaper model unless a critical slice shows a larger deficit.

### Sources

- [Measuring Massive Multitask Language Understanding](https://arxiv.org/abs/2009.03300)
- [GPQA: A Graduate-Level Google-Proof Q&A Benchmark](https://arxiv.org/abs/2311.12022)

## Cheat sheet

- Benchmark claim = dataset + harness + scoring + subset + n. Interrogate all five.
- SE ≈ sqrt(p(1-p)/n): small gaps on small n are noise.
- Public benchmarks shortlist; private task benchmarks decide and gate CI.
- Hold out and rotate private tasks; include cost per success and latency.
- Pin model snapshots; re-run private suite on every provider update.
