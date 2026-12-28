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

## Deep dive — derivations, edge cases and decision rules

### Sizing slices, and why label noise caps everything

A golden set is a measurement instrument, and its resolution is set per slice, not overall. To estimate a slice pass rate within $\pm e$ at 95% confidence in the worst case ($p=0.5$) needs

$$
n_{\text{slice}} \approx \frac{1.96^{2}\times0.25}{e^{2}} \approx \frac{0.96}{e^{2}},
$$

so $\pm5$ points needs about 384 cases per slice and $\pm10$ points needs about 96. A 2,000-case set split across 20 intent slices gives 100 per slice — enough to spot catastrophes, not to rank close models per slice. Teams that report per-slice deltas of 3 points on 100 cases are reading noise. The remedy is tiering: a large cheap set for aggregate gating, plus deliberately oversampled critical slices where decisions actually hinge.

Label noise imposes a second cap. If gold labels are wrong with rate $\eta$, a perfect system scores at most $1-\eta$, and measured differences between systems shrink by roughly a factor $(1-2\eta)$ under symmetric noise. At $\eta=0.08$, a true 5-point gap appears as about 4.2 points, and chasing the last points of "improvement" means fitting annotator mistakes. Estimating $\eta$ via double-labelling a sample and adjudicating disagreements is therefore not bureaucracy; it tells you when to stop optimising against the set. Inter-annotator agreement (Cohen's $\kappa$) below about 0.6 usually signals rubric ambiguity rather than annotator carelessness, and the fix is rewriting the labelling guide with the disagreed examples, then relabelling.

### A second quantified example (hypothetical)

Imagine, hypothetically, curating 3,000 cases for a claims assistant from production logs. Stratified sampling by intent and outcome yields 22 slices; the rarest critical slice, suspected fraud referrals, is 1.5% of traffic, so proportional sampling gives only 45 cases — a $\pm15$-point margin, useless for gating. Oversampling that slice to 300 cases (and weighting aggregate scores back to traffic proportions) gives roughly $\pm5.7$ points worst case. Double-labelling 400 random cases finds 7% disagreement, adjudication shows the guide was ambiguous on "partially covered" claims; after guide revision and relabelling, disagreement falls to 3%. Sensitivity check: if oversampled slices are not reweighted in the aggregate, the headline score overstates fraud-referral difficulty and a model improving common intents looks worse than it is; if they are reweighted, slice scores must still be reported raw alongside, or the critical slice disappears into the average it was oversampled to escape.

### Edge cases and failure modes

Sampling only from successful production sessions bakes in survivorship bias; failures that users abandon leave thin logs. PII and consent constraints can silently remove exactly the sensitive slices you most need. Near-duplicate cases from templated traffic inflate effective sample size on paper while adding little information — deduplicate by semantic similarity. Temporal drift makes last year's golden set a museum: product, policy and user language move. Annotator drift is subtler: the same team labels differently in month six than month one unless calibration sets are re-scored. Finally, golden answers written by experts may be unachievable from the retrieved evidence alone, punishing systems for missing information no system could access.

### Decision rules

- If a slice drives release decisions, then size it to at least about 100 cases for catastrophe detection and 350+ for ranking close models.
- If double-labelling disagreement exceeds 5%, then fix the guide and relabel before using the set to compare models within that margin.
- If critical slices are under 5% of traffic, then oversample them and report raw slice scores plus traffic-weighted aggregates.
- If more than roughly a fifth of cases predate the last major product or policy change, then refresh from recent production before the next gate.
- If deduplication removes over 15% of cases, then your effective sample size was overstated; resize slices using post-dedup counts.

### Sources

- [Datasheets for Datasets](https://arxiv.org/abs/1803.09010)
- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)

## Cheat sheet

- Golden set = versioned cases + expected behaviour + slice metadata; changes are code changes.
- Mix sources: production, failure-mined, expert edge/adversarial, synthetic gap-fill — tagged.
- Coverage matrix vs traffic; oversample rare-but-critical, report weighted and raw.
- Deduplicate, hold out a private partition, retire policy-stale cases with tombstones.
- Score drops after curation usually mean measurement got honest.
