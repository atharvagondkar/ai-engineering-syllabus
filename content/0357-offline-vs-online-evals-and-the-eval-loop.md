---
title: Offline vs online evals and the eval loop
group: Latest — Dec 2026 update
order: 357
---
# Offline vs online evals and the eval loop

## Definition

Offline evaluation scores a system against a fixed, labelled dataset (golden set) before release: deterministic, comparable across versions, and able to block bad changes in CI. Online evaluation measures the deployed system on real traffic: task success, acceptance/edit/override rates, escalation, CSAT, latency, cost, plus sampled automated scoring of live outputs. The eval loop is the discipline connecting them — production failures discovered online are curated into offline cases, fixes are validated offline, shipped, and then watched online to confirm the fix and catch the next failure class. Neither half alone is sufficient.

## Intuition

Offline evals are a wind tunnel: controlled, repeatable, and blind to weather you did not simulate. Online metrics are flight data: real, but noisy, confounded, and expensive to learn from if users absorb the failures. Teams that only do offline ship systems that ace last quarter's test set while failing on this quarter's real queries. Teams that only watch online dashboards cannot tell whether a change helped, because traffic mix shifts swamp the signal. The loop — mine production for failures, freeze them into tests, gate changes on tests, verify in production — is what converts incidents into permanent quality.

## How it works / Formal theory

Offline side: golden sets with representative, edge and adversarial slices; scoring by exact match, rubric judges, or human labels; regression gates comparing candidate vs current version on identical cases (paired comparison removes case-difficulty variance). Online side: product metrics (success, acceptance, edits, overrides, escalations), system metrics (latency percentiles, cost per task, error rates), guardrail metrics (refusal rate, policy hits), and sampled quality scoring (LLM judge or human review on a traffic sample, stratified by slice). Loop mechanics:

```
1. Detect: online anomaly or sampled-scoring failure cluster
2. Capture: save trace + inputs (privacy-filtered) as candidate eval case
3. Label: expected behaviour defined by human/policy
4. Add: case enters golden set with slice tags; verify it fails on current version
5. Fix + gate: change must pass new case without regressing suite
6. Ship + watch: canary, compare online metrics, confirm cluster shrinks
```

Cadence matters: failure mining weekly, golden-set refresh as distribution shifts, and retirement of cases that no longer reflect product behaviour. Sample sizes must support decisions — a 1-point online move on 200 sessions is noise; know your minimum detectable effect before reacting.

## Diagram

```text
+--------------------------------------------------------------------+
| Offline vs online evals and the eval loop                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Offline = controlled gate; online = reality detector            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Paired comparisons offline; stratified sampled scoring online   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Refresh golden sets from production                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Sanitise production data before it enters eval sets             |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: support copilot offline score 88% on 600 golden cases. Online, acceptance rate drops from 71% to 64% over two weeks while offline score is unchanged. Sampled scoring of live traces shows a new failure cluster: questions about a recently launched product the golden set predates — retrieval returns old-product docs, answers are fluent and wrong. Loop response: 40 real failing queries (sanitised) become golden cases; the fix (index the new product docs, add recency boost) is validated offline — new slice 45% → 90%, overall suite no regression — then canaried; acceptance recovers to 72% within a week. The golden set now permanently guards that failure class, and a freshness slice is added to weekly monitoring.

## Comparisons & trade-offs

| Dimension | Offline evals | Online evals |
|---|---|---|
| Data | Fixed labelled set | Real traffic |
| Comparability | Exact, paired | Confounded by mix shift |
| Coverage | Only imagined cases | Everything users actually do |
| Risk | Blind spots, overfitting to set | Users experience failures |
| Speed | Minutes in CI | Days for statistical signal |
| Cost | Labelling + judge calls | Instrumentation + sampling review |
| Role | Gate changes | Detect reality drift |

## Failure modes & traps

- **Golden-set fossilisation:** the set reflects launch-era queries; scores stay green while production rots. Refresh from live traffic continuously and track set age/coverage.
- **Overfitting to the set:** tuning prompts until the 600 cases pass, degrading general behaviour. Hold out a private slice; rotate cases; watch online metrics after each "improvement".
- **Vanity online metrics:** thumbs-up rate rises because answers got shorter and more confident, not more correct. Pair satisfaction with sampled correctness scoring.
- **Privacy leakage into eval sets:** production traces contain personal data; sanitise, consent-check and access-control eval data like production data.
- **No owner for the loop:** detection without curation, or curation without gating, breaks the cycle. Assign the loop as a named responsibility with a cadence.

## Interview follow-ups

**Q: Offline scores up, online metrics down — what happened?** A: Distribution shift (new query types), golden-set overfitting, or online metric confounding. Sample live failures, cluster them, and check slice-level offline coverage before trusting either number.

**Q: How do you sample online traffic for scoring?** A: Stratified random sampling by intent/slice plus oversampling of signals (edits, escalations, low confidence), with weights recorded so population estimates stay honest.

**Q: What gates a release?** A: Offline regression thresholds on the full suite and critical slices, then canary with online guardrails and automatic rollback triggers. Neither gate alone.

**Q: How big must the golden set be?** A: Big enough that the minimum detectable effect is smaller than changes you care about — compute from variance; hundreds of cases for coarse gates, thousands for 1-point decisions, or use paired comparisons to cut required size.

## Cheat sheet

- Offline = controlled gate; online = reality detector; the loop converts failures into tests.
- Paired comparisons offline; stratified sampled scoring online.
- Refresh golden sets from production; retire stale cases; hold out a private slice.
- Sanitise production data before it enters eval sets.
- Know your minimum detectable effect before reacting to metric moves.
