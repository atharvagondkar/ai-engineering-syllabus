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

## Deep dive — derivations, edge cases and decision rules

### Power: how big an online delta can you even see?

Offline evals fail by unrepresentativeness; online evals fail by noise. For a binary online metric with baseline rate $p$, detecting an absolute improvement $\delta$ at 80% power and 5% significance needs roughly, per arm,

$$
n \approx \frac{16\,p(1-p)}{\delta^{2}}.
$$

At $p=0.30$ (say, task completion) and $\delta=0.01$, $n\approx16\times0.21/0.0001=33{,}600$ sessions per arm. A product with 2,000 sessions daily needs about a month for that read, by which time the model, prompts and user mix have drifted. This arithmetic forces the loop design: offline evals must be sensitive enough to kill most bad changes, because online tests can only adjudicate large effects or accumulate over long windows. It also explains why offline–online correlation, not offline score alone, is the asset to manage. Track pairs of (offline delta, online delta) across releases; if the sign agreement is poor, your offline set measures the wrong thing and adding more cases of the same kind will not fix it. Variance reduction helps online: CUPED-style adjustment using pre-period covariates, and paired designs where the same user or task sees both variants, can cut required $n$ substantially when covariate correlation is high.

Offline sample size has the same structure: a 500-case set with pass rate near 0.8 has standard error $\sqrt{0.8\times0.2/500}\approx0.018$, so release-to-release wiggles under about 3.5 points are indistinguishable from noise unless cases are paired across versions, which they should be — same cases, both models, McNemar-style analysis on discordant pairs.

### A second quantified example (hypothetical)

Suppose, hypothetically, a support copilot ships a new retriever. Offline, 800 golden cases improve from 71.0% to 74.5% pass, with 92 cases flipping fail-to-pass and 64 flipping pass-to-fail. The net gain is $28/800=3.5$ points, but McNemar's statistic is $(92-64)^2/(92+64)=5.03$, significant at roughly $p=0.025$ — real but modest, and 64 regressions hide inside the improvement. Online, deflection rate moves from 30.0% to 30.6% over 18,000 sessions per arm; the standard error of the difference is about $\sqrt{2\times0.21/18000}\approx0.0048$, so the 0.6-point move is well inside noise. Sensitivity check: had the team pre-registered "ship if offline gain exceeds 2 points with no critical-category regression", the decision is clean; without pre-registration, the ambiguous online number invites motivated reasoning. The 64 regressed cases, clustered by topic, turn out to matter more than either headline: they concentrate in billing disputes, a high-severity slice the aggregate dilutes.

### Edge cases and failure modes

Offline sets leak into training or prompt-tuning, inflating scores while online reality stalls. Online metrics get gamed by the system itself — shorter answers raise satisfaction clicks while resolution falls. Seasonality and marketing launches confound before/after comparisons that lack randomisation. Guardrail metrics (latency, cost, refusal rate) regress while the primary metric improves. Feedback loops: online thumbs-down data, used naively for training, over-represents angry users and easy-to-judge failures. Finally, eval-loop latency: if offline runs take a day, engineers stop running them and the loop exists only on slides.

### Decision rules

- If required online $n$ for your minimum meaningful $\delta$ exceeds two weeks of traffic, then gate on paired offline evals and use online only for guardrails and large effects.
- If offline and online deltas have disagreed in sign on two of the last five releases, then rebuild offline cases from recent production failures before trusting either.
- If a change regresses any critical slice by more than its pre-set tolerance, then block release regardless of aggregate gain.
- If offline pass-rate deltas are under twice the paired standard error, then call it a tie and decide on cost, latency or simplicity.
- If production failure sampling is not feeding new offline cases monthly, then treat the golden set as stale and discount its verdicts.

### Sources

- [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045)
- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)

## Cheat sheet

- Offline = controlled gate; online = reality detector; the loop converts failures into tests.
- Paired comparisons offline; stratified sampled scoring online.
- Refresh golden sets from production; retire stale cases; hold out a private slice.
- Sanitise production data before it enters eval sets.
- Know your minimum detectable effect before reacting to metric moves.
