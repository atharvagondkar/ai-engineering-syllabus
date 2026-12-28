---
title: "Tiered CI/CD eval gates: thresholds, paired tests and mutation meta-gates"
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 477
---
# Tiered CI/CD eval gates: thresholds, paired tests and mutation meta-gates

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

An eval gate is a check in the delivery pipeline that can actually block a merge or release when measured quality falls below a pre-agreed bar — as opposed to a dashboard someone may glance at after shipping. Tiered gates order checks by cost and signal: fast deterministic tests first (schema, format, retrieval sanity, unit-style assertions), then mocked-tool integration tests, then judged trajectory and quality suites over repeated runs with explicit thresholds on completion, faithfulness, context recall, and run-to-run variance, plus security scanning, and finally human approval informed by a readable report. Two statistical ideas make gates trustworthy: paired tests, which compare candidate and baseline on the *same* cases so case difficulty cancels out, and mutation meta-gates, which deliberately corrupt known-good outputs and require the suite to notice — testing the tests themselves.

## Intuition

Dashboards inform; gates decide. Without a non-zero exit code wired into CI, eval scores decay into decoration that everyone ignores under deadline pressure. But a naive gate — "score must exceed 85%" — is noisy: the same system passes and fails on sampling luck, engineers learn to re-run until green, and the gate loses authority. Pairing fixes the comparison, thresholds fixed in advance fix the politics, and mutation testing answers the uncomfortable question every eval owner should ask: if quality genuinely collapsed, would this suite actually go red?

## Formal framework

Let baseline and candidate be scored on the same $n$ cases, giving paired binary outcomes. Only discordant pairs carry signal: $b$ cases where baseline passes and candidate fails, $c$ where candidate passes and baseline fails. McNemar's test uses

$$\chi^2 = \frac{(b-c)^2}{b+c}$$

(or an exact binomial test on $b$ versus $b+c$ for small counts) to judge whether the change is real rather than noise; concordant pairs, however numerous, say nothing about the delta. Absolute thresholds complement relative ones: gate on the lower confidence bound, $\hat{p} - z\sqrt{\hat{p}(1-\hat{p})/n} \geq p_{\text{target}}$, so small suites cannot certify strong claims. Replay gates are stricter still: any case the baseline passed that the candidate fails blocks, appropriate for zero-tolerance classes such as safety refusals. Variance is itself gated for agents: repeated runs of the same task yield a success-rate spread, and a candidate whose mean holds but whose variance doubles is a reliability regression. Suite identity is pinned by a content digest over cases, rubrics, judge model, and prompts, so "the eval changed" is distinguishable from "the system changed". The mutation meta-gate applies corruptions $m$ (truncate answers, swap entities, inject unsupported claims, break citations) to accepted outputs and requires the verdict to flip on at least a fraction $\tau$ of them:

$$\text{mutation score} = \frac{\#\{\text{corruptions detected}\}}{\#\{\text{corruptions applied}\}} \geq \tau$$

Flaky cases — verdicts that flip across identical reruns — are quarantined and counted separately, never silently retried into green.

## Diagram

```text
 pull request
     |
     v
 Tier 1 deterministic: schema, format, retrieval checks   (seconds)
     | pass
     v
 Tier 2 integration: mocked tools, contract tests         (minutes)
     | pass
     v
 Tier 3 judged suite: quality + trajectory + variance,
        paired vs baseline (McNemar), thresholds on
        lower confidence bound, security scan             (tens of min)
     | pass
     v
 Tier 4 human approval with report: deltas, failures,
        flaky count, suite digest
     |
     +--> merge / deploy        meta-gate (scheduled):
                                  mutate good outputs,
                                  suite must go red
```

## Worked example (hypothetical)

Hypothetical: a prompt change is evaluated on 400 golden cases against the production baseline. Candidate pass rate is 87.0% versus baseline 88.5% — a 1.5-point drop that looks alarming on a dashboard. Paired analysis shows $b=26$ regressions and $c=20$ improvements, so $\chi^2 = 36/46 \approx 0.78$, far from significance: the delta is consistent with noise, and the gate correctly allows merge while logging the discordant cases for review. Contrast a second change with the same headline drop but $b=18$, $c=2$: $\chi^2 = 256/20 = 12.8$, a real regression concentrated in previously passing cases, and the gate blocks. Meanwhile the monthly mutation meta-gate corrupts 100 accepted answers; the suite detects only 71 corruptions because the judge waves through swapped entity names. Mutation score 0.71 against a $\tau=0.9$ bar forces judge-rubric repair before the next release train — the gate caught its own blindness.

## Comparisons & trade-offs

| Gate style | Strength | Weakness |
|---|---|---|
| Absolute threshold | Simple, encodes a quality floor | Noisy at small n; ignores baseline |
| Lower-confidence-bound gate | Honest about sample size | Needs larger suites for tight bars |
| Paired test (McNemar) | Cancels case difficulty, sensitive | Needs same cases for both versions |
| Replay / no-regression | Protects promised behaviour | Brittle if baseline had lucky passes |
| Variance gate | Catches reliability regressions | Requires repeated runs, cost |
| Mutation meta-gate | Validates the suite itself | Corruptions must resemble real failures |

## Failure modes & traps

- **Dashboard theatre**: scores computed but nothing blocks; under pressure, red is ignored and the suite rots.
- **Re-run until green**: stochastic suites plus unlimited retries guarantee eventual passes; fix retry policy and count flakes.
- **Thresholds negotiated after results**: bars moved to fit the candidate destroy gate credibility; set them in advance.
- **Unpaired comparisons on different case sets**: difficulty differences masquerade as quality deltas.
- **Judge or rubric changed mid-comparison**: candidate and baseline must face identical measurement; pin by digest.
- **Meta-gate skipped**: a suite that cannot detect corrupted outputs certifies nothing, however green it looks.
- **All checks in one slow tier**: developers bypass a 40-minute gate; tier by cost so most feedback is fast.

## Interview follow-ups

**Q1. Design CI eval gates for an agentic system.** Tier deterministic, mocked-integration, judged trajectory with variance and security scan, then human approval; each tier blocks with clear exit codes.

**Q2. Score dropped 1.5 points. Block the merge?** Run the paired test on discordant cases; block on significant regression or zero-tolerance failures, not headline noise.

**Q3. How do you test the eval suite itself?** Mutation meta-gate: corrupt accepted outputs in realistic ways and require verdicts to flip above a set rate.

**Q4. How do you handle flaky eval cases?** Measure flip rate across reruns, quarantine and fix or remove, report flake count; never retry silently into green.

**Q5. Why pin a suite digest?** So score changes attribute correctly to system versus measurement changes across cases, rubric, judge, and prompts.

## Mastery check

Given $b=14$, $c=4$ on 300 paired cases, compute McNemar's statistic, decide merge or block at the 5% level, and specify one mutation family and threshold you would add to prove the suite can detect citation fabrication.

## Sources

- Kehinde Ogunlowo — https://www.linkedin.com/posts/kehinde-ogunlowo_llmops-aievaluation-llmevals-activity-7514634100801015808-TP1-
- Shreyansh Sharma — https://www.linkedin.com/posts/sharma-shreyansh_aitesting-agenticai-llmevaluation-activity-7455116523515564032-003D
- Primary: McNemar (1947); DeMillo et al., mutation testing; NVIDIA Garak security scanning; Anthropic, demystifying evals for AI agents.
