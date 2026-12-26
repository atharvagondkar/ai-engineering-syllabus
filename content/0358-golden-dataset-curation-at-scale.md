---
title: Golden dataset curation at scale
group: Latest — Dec 2026 update
order: 358
---
# Golden dataset curation at scale

## Definition

A golden dataset is a versioned, labelled set of evaluation cases that acts as the ground truth for offline quality decisions: inputs representative of real usage plus edge and adversarial cases, expected outputs or scoring rubrics, and metadata slices (intent, difficulty, language, risk tier) enabling sliced analysis. Curation at scale is the operational discipline around it — sourcing from production and synthesis, deduplication, labelling guidelines, inter-rater quality control, coverage management, refresh and retirement — so the set stays representative as the product and its traffic evolve, rather than fossilising at launch.

## Intuition

Every eval conclusion inherits the biases of its dataset. A golden set built from demo queries certifies demo performance. The craft is coverage: knowing which slices of real traffic exist, in what proportions, which are high-risk regardless of frequency, and ensuring each is present in numbers sufficient to detect regressions. Think of it as test-suite design for a probabilistic system — representative cases catch common regressions, edge cases catch boundary breakage, adversarial cases catch safety failures, and production-mined cases catch the failures you failed to imagine.

## How it works / Formal theory

Sourcing mix (typical): production queries (sanitised, sampled stratified by intent/volume), failure-mined cases from incidents and low-satisfaction sessions, expert-authored edge/adversarial cases, and synthetic generation for coverage gaps — each source tagged so its share can be audited. Labelling: written guidelines with examples, expected behaviour defined as rubric or reference answer, dual labelling with adjudication on a sample to measure agreement. Structure each case as:

```
case = {id, input, context/fixtures, expected behaviour or rubric,
        slices: [intent, difficulty, language, risk], source, created, version}
```

Coverage matrix: slices × counts, reviewed against traffic distribution; deliberate oversampling of rare-but-critical slices (safety, money movement) with weights noted so aggregate scores can be reported both raw and traffic-weighted. Versioning: dataset changes are code changes — changelog, diff review, and score comparability notes, because a score jump caused by easier cases is fraud against yourself. Refresh cadence: add production failures continuously, review slice proportions quarterly, retire cases whose expected behaviour policy has changed (with tombstones, not silent deletion).

## Diagram

```text
+--------------------------------------------------------------------+
| Golden dataset curation at scale                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Golden set = versioned cases + expected behaviour + slice       |
| metadata                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Mix sources: production, failure-mined, expert                  |
| edge/adversarial, synthetic gap-fill - tagged                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Coverage matrix vs traffic; oversample rare-but-critical,       |
| report weighted and raw                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Deduplicate, hold out a private partition, retire policy-stale  |
| cases with tombstones                                              |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: banking assistant golden set grows from 200 launch cases to 1,500 over a year. Coverage audit finds: balance/transaction queries 55% of set vs 40% of traffic (over-weighted), dispute queries 3% of set vs 12% of traffic and highest complaint severity, Hindi-language queries absent despite 8% of traffic, adversarial prompt-injection cases only 15. Curation sprint: mine 200 dispute cases from resolved tickets (sanitised), commission 120 Hindi cases with native-speaker labelling, expand injection suite to 80 variants, deduplicate 140 near-identical balance queries. Result: aggregate score drops from 91% to 86% — not a regression, a more honest measurement — and the next prompt change is gated on dispute-slice performance specifically.

Scale also introduces governance questions that small sets dodge. Who may add cases, who approves label changes, and how are disputes resolved when product policy itself is ambiguous? Mature programmes treat the golden set like a regulated artefact: named owner, change review, access control (cases often derive from real user data), retention rules, and an audit trail linking each case to its source and labelling history. Coverage should also be reviewed against risk, not only traffic: a slice representing 0.1% of queries but involving money movement, safety advice or legal exposure deserves case counts far beyond its traffic share, because the cost of a regression there dwarfs its frequency. Conversely, slices the product has deliberately deprecated should be retired so the set measures the product you ship, not the one you used to ship. Documenting these decisions in a dataset card — sources, proportions, known gaps, labelling process, version history — lets new team members interpret scores correctly instead of treating the number as self-explanatory.

## Comparisons & trade-offs

| Source | Representativeness | Cost | Risk |
|---|---|---|---|
| Production sampling | High | Sanitisation + labelling | Privacy, label noise |
| Failure mining | High for weaknesses | Triage effort | Over-weighting rare failures |
| Expert-authored | Edge/adversarial strength | Expert time | Imagined, not real, distribution |
| Synthetic generation | Gap-filling | Cheap | Generator bias, unrealistic phrasing |
| Public benchmarks | Low for your product | Free | Contamination, wrong distribution |

## Failure modes & traps

- **Near-duplicate inflation:** 300 paraphrases of one easy query make scores look precise while measuring one thing. Deduplicate by embedding similarity plus manual review of clusters.
- **Label rot:** policy changed, expected answers did not; the set now punishes correct behaviour. Tie cases to policy versions and review on policy change.
- **Leakage into training/prompts:** cases used for few-shot examples or fine-tuning stop measuring generalisation. Maintain a held-out partition never used for development.
- **Unlabelled difficulty:** without difficulty slices, score moves cannot be interpreted — improvement on easy cases masks collapse on hard ones.
- **Silent dataset edits:** changing cases and comparing scores across versions as if nothing changed. Version, changelog, and re-baseline.

## Interview follow-ups

**Q: How many cases do you need?** A: Enough per critical slice to detect regressions you care about — compute from score variance and desired detectable effect. In practice hundreds overall, dozens minimum per important slice, growing via failure mining.

**Q: How do you keep it representative?** A: Periodic coverage audits against traffic distribution, stratified production sampling, slice quotas with deliberate oversampling of high-risk rarity, and refresh/retirement discipline.

**Q: Who labels, and how do you trust labels?** A: Trained annotators with guidelines and examples, dual labelling with adjudication on samples, agreement metrics tracked, gold-seed cases inserted to detect drift.

**Q: Synthetic cases — yes or no?** A: Yes for coverage gaps and adversarial breadth, tagged by source, human-audited on a sample, and never allowed to dominate the set or replace production cases.

## Cheat sheet

- Golden set = versioned cases + expected behaviour + slice metadata; changes are code changes.
- Mix sources: production, failure-mined, expert edge/adversarial, synthetic gap-fill — tagged.
- Coverage matrix vs traffic; oversample rare-but-critical, report weighted and raw.
- Deduplicate, hold out a private partition, retire policy-stale cases with tombstones.
- Score drops after curation usually mean measurement got honest.
