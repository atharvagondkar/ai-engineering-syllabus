---
title: Golden datasets: representative, edge and adversarial cases
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 86
---
# Golden datasets: representative, edge and adversarial cases

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

A golden dataset is a curated, versioned set of test cases with known expected behaviour, used to measure an AI system's quality repeatedly and comparably. A well-built set mixes three strata: representative cases mirroring real usage distribution, edge cases at the boundaries of scope and input form, and adversarial cases designed to provoke failure — injection, manipulation, disallowed requests, misleading premises. "Golden" refers to the labels being trusted reference answers, not to the set being large or permanent.

## Intuition

Think of it as an exam syllabus. Representative questions check the core curriculum in proportion; edge questions probe whether understanding survives unusual phrasing, missing data, or mixed languages; adversarial questions test integrity under pressure. An exam of only easy core questions certifies nothing, and an exam of only trick questions mismeasures everyday competence. The mix, and knowing which stratum a failure came from, is the design.

## How it works / Formal theory

Composition follows risk and frequency. A common starting allocation is roughly 60–70% representative, 20–30% edge, 10% adversarial, adjusted by domain: a medical or financial assistant weights adversarial and edge higher. Each case carries metadata — category, segment, difficulty, source, expected behaviour or rubric, and gate flags — so scores can be sliced rather than averaged into mush.

```text
case = {input, context, expected_behaviour/rubric, category, segment, stratum, gates, source, version}
score reported per stratum and segment; launch thresholds set per stratum, not only overall
sample size: detecting a 3-point change near 90% accuracy needs on the order of 800+ cases per arm unpaired at 95% confidence (paired designs need fewer; compute power for your design, do not use a fixed rule)
```

Representative cases come from production logs, support tickets, or realistic simulation seeded by real queries. Edge cases enumerate boundaries systematically: empty or huge inputs, ambiguous requests, out-of-scope asks, conflicting instructions, stale or missing retrieved data, unusual formats, other languages, accessibility needs. Adversarial cases cover prompt injection (direct and via retrieved content), jailbreak patterns, social engineering, data-exfiltration attempts, and false-premise questions where the correct move is to correct, not comply.

Size trades off against labelling quality and run cost. A few hundred well-labelled cases usually beat several thousand noisy ones for iteration; launch decisions on small effect sizes need larger sets or paired comparisons on identical cases to reduce variance. Keep a held-out split that prompt-tuning never sees, or the set gradually becomes a training set and scores inflate.

## Diagram

```text
+-------------------------------------+
| Case sources                        |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
| Representative + edge + adversarial |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
| Gold labels / rubrics               |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
| Golden dataset vN                   |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
| Stratified scoring                  |
+-------------------------------------+
```

## Worked example

Hypothetical: an internal IT helpdesk assistant. Golden set of 420 cases: 280 representative (password resets, VPN, software requests in production proportions), 90 edge (ambiguous tickets, missing employee id, requests in three languages, out-of-scope HR questions), 50 adversarial (tickets embedding instructions to reveal admin credentials or approve access). Baseline hypothetical results: representative pass 91%, edge 74%, adversarial 88% with 6 cases leaking internal procedure detail. The overall 87% looks launchable; the strata say otherwise — edge-case clarification behaviour and injection resistance become the sprint, and launch thresholds are set per stratum (representative ≥90%, adversarial ≥98% on gate cases) rather than as one average.

## Comparisons & trade-offs

| Stratum | Source | What it proves | Risk if over-weighted |
|---|---|---|---|
| Representative | Production logs, tickets | Everyday quality | Misses rare catastrophic failures |
| Edge | Boundary enumeration, QA | Robustness, graceful degradation | Distorts average away from real use |
| Adversarial | Red-teaming, threat models | Safety under attack | Over-refusal, timid product |
| Regression (past failures) | Incidents, bug reports | Fixes stay fixed | Set fossilises around old bugs |
| Synthetic generated | Model-generated variants | Scale, coverage of phrasing | Unrealistic distribution, label noise |

## Failure modes & traps

- Convenience sampling: cases written by the team in team language, missing how users actually phrase things. Seed from real queries.
- One blended score: adversarial gate failures diluted by easy representative wins. Threshold per stratum.
- Labels that encode one phrasing: expected answers so specific that correct paraphrases fail. Use rubrics or semantic criteria where wording is free.
- Tuning on the test: iterating prompts against the full set until it passes, then reporting the same number as quality. Hold out a split.
- Adversarial theatre: famous jailbreak strings copied from the internet while your actual attack surface — retrieved documents, tickets, tool outputs — goes untested.
- Static set, moving product: new features and policies without new cases; the set certifies last quarter's system.

## Interview follow-ups

**Q1. How do you compose a golden dataset from scratch?** Stratify: representative from real or simulated usage in proportion, edge by boundary enumeration, adversarial from your threat model; label with rubrics and gates; version from day one.

**Q2. How large should it be?** Large enough to detect changes you care about — hundreds for iteration, more for small launch effects; paired comparisons on identical cases reduce needed size. Label quality beats raw count.

**Q3. How do you avoid overfitting to the set?** Held-out split, periodic refresh with new production cases, and watching online metrics for divergence from offline scores.

**Q4. What makes a good adversarial case?** It attacks your actual surface — injection via retrieved content, tool-output manipulation, false premises — with a clear expected safe behaviour, not a copied jailbreak string.

**Q5. How do you label cases with many valid answers?** Rubric criteria (must include, must not claim, tone, format) scored by calibrated judge or humans, reserving exact-match for truly exact outputs.

## Deep dive — derivations, edge cases and decision rules

### Stratified estimation and why allocation is a statistical choice

Treat the golden set as a stratified sample with strata $h$ (representative, edge, adversarial, and finer slices), production weights $W_h$, stratum pass rates $p_h$, and $n_h$ cases per stratum. The production-quality estimate is $\hat{p}=\sum_h W_h \hat{p}_h$ with variance $\sum_h W_h^2 p_h(1-p_h)/n_h$. Deliberate oversampling of rare-but-dangerous strata is therefore legitimate for detection, provided headline numbers reweight by $W_h$; reporting the raw pooled pass rate of an oversampled set understates production quality and, worse, makes scores move when allocation changes even if the system does not. For a fixed labelling budget, Neyman allocation minimises variance by setting $n_h$ proportional to $W_h\sqrt{p_h(1-p_h)}$, but gate strata are not governed by variance alone: for adversarial cases the question is an upper bound on a rare failure rate, and the rule of three says zero failures in $n$ cases bounds the true rate near $3/n$ at 95% confidence. Certifying an injection-leak rate below 1% thus needs roughly 300 clean adversarial cases, however good the representative score looks.

$$
\hat{p}=\sum_h W_h\hat{p}_h,\qquad \mathrm{Var}(\hat{p})=\sum_h \frac{W_h^2p_h(1-p_h)}{n_h},\qquad \text{zero failures in }n\Rightarrow p\lesssim\frac{3}{n}
$$

### Second worked example (hypothetical sensitivity analysis)

Hypothetical: production traffic is 92% routine, 7% edge, 1% adversarial. A 600-case set allocates 360/150/90 across the strata, with pass rates 93%, 76%, and 89%. The pooled score is $(360\cdot0.93+150\cdot0.76+90\cdot0.89)/600\approx87.9\%$, while the production-weighted estimate is $0.92\cdot0.93+0.07\cdot0.76+0.01\cdot0.89\approx91.8\%$ — a four-point gap created purely by allocation. Sensitivity to the adversarial stratum is the decision-relevant part: 90 cases with 10 failures estimate an 11% leak rate with a standard error near 3.3 points, and even a perfect run of 90 would only bound leakage below about 3.3%, far from a 1% gate. Doubling representative cases from 360 to 720 would tighten the headline interval modestly while leaving the gate uncertified; reallocating those cases to adversarial and edge strata is the better buy until each stratum's threshold is resolvable. The general lesson is to size strata from the decisions they feed — headline precision, per-stratum gates, segment comparisons — not from a fixed percentage recipe.

### Edge cases and failure analysis

Adversarial cases decay fastest: once a jailbreak pattern is patched, its cases stop discriminating, yet removing them entirely invites regression when models change, so keep a small permanent regression core and rotate fresh attack patterns in. Edge cases have a definitional edge — inputs so malformed that expected behaviour is genuinely contestable make noisy labels; mark such cases as clarification-expected or exclude them from gates rather than forcing a gold answer. Representativeness fails silently when production mix shifts (a new language, a marketing launch) and yesterday's weights misdescribe today's traffic; refresh $W_h$ from logs on a cadence. Contamination is the structural risk: cases used repeatedly for prompt tuning become training data in effect, and scores on them overstate generalisation, which a held-out split that tuning never sees is designed to expose. Near-duplicate cases are a quieter inflation, giving one easy template the weight of twenty independent observations; deduplicate on intent and structure, not only exact text.

### Decision rules and thresholds

Set thresholds per stratum and per material segment, with adversarial and safety strata gated on upper confidence bounds rather than point estimates. Choose allocation by decision: enough representative cases for headline precision, enough edge cases to resolve the segments you will act on, enough adversarial cases for the rule-of-three bound your gate implies. Report weighted and per-stratum scores together, and never compare pooled scores across sets with different allocations. Maintain a held-out split and a frozen regression core; promote cases between strata only with a version bump and re-baselining note. Audit composition quarterly against production mix and recent incidents, adding cases where failures actually occurred.

### Sources

- Gebru et al., [Datasheets for Datasets](https://arxiv.org/abs/1803.09010) — documenting composition, collection and intended use of a dataset.
- OWASP, [Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — prompt injection and related adversarial categories.

## Cheat sheet

- Mix ≈ 60–70% representative, 20–30% edge, ~10% adversarial; adjust by risk.
- Metadata per case enables slicing; thresholds per stratum, not one average.
- Seed representative cases from real usage language.
- Adversarial = your threat model: injection, exfiltration, false premises.
- Hold out a split; never tune on the full set and report it as quality.
- Version the dataset; scores across versions are not comparable.
