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

## Cheat sheet

- Mix ≈ 60–70% representative, 20–30% edge, ~10% adversarial; adjust by risk.
- Metadata per case enables slicing; thresholds per stratum, not one average.
- Seed representative cases from real usage language.
- Adversarial = your threat model: injection, exfiltration, false premises.
- Hold out a split; never tune on the full set and report it as quality.
- Version the dataset; scores across versions are not comparable.
