---
title: Why evals are a core AI engineering skill
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 84
---
# Why evals are a core AI engineering skill

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Evals are the systematic measurement of an AI system's quality against defined criteria, using curated test cases, scoring methods, and thresholds that gate decisions. They are core because LLM behaviour is probabilistic and specification is incomplete: there is no compiler for "helpful, accurate, safe," so measurement replaces proof. Quality definition, regression safety, and launch decisions all depend on evals — without them, every prompt or model change is an unmeasured gamble.

## Intuition

Traditional software has a contract: same input, same output, tests assert equality. AI systems break both halves — outputs vary, and "correct" is often a judgement. Evals are how a team converts taste ("this feels better") into an instrument ("faithfulness rose 4 points, refusal rate unchanged, p95 latency +200 ms"). The team with evals iterates ten times while the team without argues about screenshots. That iteration speed, compounded, is the competitive advantage.

## How it works / Formal theory

An eval system has four parts. Cases: inputs representing real usage, edge conditions, and known failures, each with expected behaviour or scoring criteria. Scorers: exact checks, programmatic validators, rubric-based LLM judges, or human raters. Aggregation: metrics sliced by category, because a single average hides the segment that is on fire. Decision rules: thresholds that block a release, trigger rollback, or promote a model.

```text
quality(system) = aggregate over cases of score(output, criteria), sliced by segment
ship if: primary metric >= threshold AND no guardrail metric regresses beyond tolerance
```

Evals serve distinct jobs at distinct times. Development evals guide iteration — fast, small, run constantly. Regression suites protect fixed failures from returning. Launch evals certify readiness against pre-agreed bars. Online evaluation (A/B tests, acceptance rates, escalation) measures real users, feeding new cases back offline. Confusing these jobs — using a 30-case dev set as a launch gate, or waiting for A/B results to debug — is a common category error.

The economics are decisive. A model swap, prompt rewrite, or retrieval change can improve one segment and silently break another. Manual spot-checking samples a handful of outputs, biased toward whatever the checker tries. An eval suite of a few hundred cases runs in minutes and catches regressions before users do. Eval-building also forces the hardest product conversation early: what counts as good, for whom, and which failures are unacceptable at any average score.

## Diagram

```text
+------------------------------+
| Change prompt/model          |
+------------------------------+
                |
                v
+------------------------------+
| Run eval suite               |
+------------------------------+
                |
                v
+------------------------------+
| Compare vs thresholds        |
+------------------------------+
                |
                v
+------------------------------+
| Ship or fix                  |
+------------------------------+
                |
                v
+------------------------------+
| Production feedback to evals |
+------------------------------+
                |
              <-- repeat until stop condition / budget
```

## Worked example

Hypothetical: a team upgrades its support assistant to a newer model. Spot checks look great — answers are warmer and longer. The eval suite tells another story: resolution accuracy flat, but citation faithfulness drops from 94% to 88% and unnecessary-escalation rate rises, concentrated in billing questions. Because thresholds were set in advance, the launch is paused; investigation finds the new model paraphrases policy numbers instead of quoting them. A prompt constraint plus a numeric-claim checker restores faithfulness to 95% in this hypothetical, and the launch proceeds a week later with evidence rather than vibes. Without evals, the faithfulness regression would have surfaced as customer complaints about wrong refund amounts.

## Comparisons & trade-offs

| Approach | Speed | Reliability | Role |
|---|---|---|---|
| Spot-checking outputs | Instant | Anecdotal, biased | Sanity glance only |
| Dev eval set (50–200 cases) | Minutes | Directional | Daily iteration |
| Regression + launch suite | Tens of minutes | Decision-grade | Release gating |
| Human evaluation | Days | Gold standard | Calibration, high-stakes calls |
| Online A/B + metrics | Days–weeks | Real distribution | Business outcome proof |
| Public benchmarks | Instant | Weak proxy for your task | Model shortlisting only |

## Failure modes & traps

- Benchmark substitution: quoting MMLU-style scores as evidence your product works. Public benchmarks measure general capability, not your distribution, prompts, or tools.
- Average-only reporting: a rising mean hiding a collapsing segment — a language, a customer tier, a query type. Slice everything that matters.
- Evals written after the system: cases chosen to pass, criteria fitted to current output. Write cases from user needs and failure analysis, not from what the model already does.
- Judge without calibration: an LLM judge whose scores were never checked against human labels is an opinion generator with decimals.
- Suite rot: cases go stale as product, policy, and users change; scores rise while quality falls. Refresh discipline is part of the skill.
- No decision rule: dashboards nobody acts on. An eval that cannot block a launch is decoration.

## Interview follow-ups

**Q1. Why are evals more central in AI than in traditional software?** Outputs are probabilistic and correctness is judgement-based, so measurement substitutes for deterministic tests; every change needs evidence across segments, not a passing unit test.

**Q2. How do you start evals for a new feature with no data?** Write 30–50 cases from the spec and imagined user requests, including edge and refusal cases; score with a rubric; then replace imagined cases with production samples as traffic arrives.

**Q3. A new model scores higher overall but worse on billing. Ship?** Not without a decision: check guardrail thresholds set in advance, investigate the segment, consider routing billing to the old model, and quantify user impact rather than hiding behind the average.

**Q4. How do evals relate to launch decisions?** Pre-agreed thresholds on primary and guardrail metrics, plus rollback triggers; evals convert launch from opinion contest to evidence check.

**Q5. What makes an eval suite trustworthy?** Representative cases, calibrated scorers, sliced reporting, versioning, refresh from production failures, and a track record of catching real regressions.

## Cheat sheet

- Evals = cases + scorers + sliced aggregation + decision thresholds.
- Jobs: dev iteration, regression protection, launch gating, online proof — do not confuse them.
- Slice by segment; averages hide fires.
- Public benchmarks shortlist models; your suite certifies your product.
- Calibrate judges against human labels.
- Refresh cases from production; stale suites certify a vanished product.
- If an eval cannot block a launch, it is not yet an eval system.
