---
title: 'Evaluating analytics agents beyond execution accuracy: insight, chart, statistical and causal-language correctness'
group: Latest — Dec 2026 update
order: 518
---
# Evaluating analytics agents beyond execution accuracy: insight, chart, statistical and causal-language correctness

> Analytics agents & semantic serving (2026)

## Definition

Execution accuracy — did the query return the right rows — is necessary and nowhere near sufficient for an analytics agent. Users act on conclusions, so evaluation must also grade interpretation: whether the insight is valid, the chart is honest, statistical claims are supported, causal language stays inside the evidence, ambiguous and unanswerable questions are handled safely, follow-ups preserve scope, stale data triggers warnings, and tenant boundaries never leak. Vendor benchmarks in this space are often small or vendor-run, so production teams need their own golden sets built from real analyst questions, with slices per failure class and degradation monitoring as schemas and definitions drift.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; author claims are labelled unverified and are starting points, not authority. Worked examples use hypothetical numbers, labelled as such, unless a source is named. Text-to-SQL and semantic-layer mechanics are covered in the earlier structured-data lessons; this page covers the product, analytical and platform layer above single-query answering.

## Intuition

Grading an analytics agent on execution accuracy alone is like grading a journalist on transcription accuracy. The quotes can be perfect while the story is wrong: cherry-picked window, noise as trend, correlation as cause, truncated axis as drama. Each conclusion failure class needs its own test slice with planted ground truth — a seasonal dip that must not be called churn, a small-sample spike that must not be called significant, a definition change that must not be called growth. If your eval cannot produce those failures, it cannot certify their absence.

## How it works / Formal framework

- **Layer the eval: query, interpretation, presentation.** Query layer: execution accuracy, definition fidelity, filter and grain correctness. Interpretation layer: conclusion validity against planted ground truth, significance and seasonality handling. Presentation layer: chart type, axis, unit and aggregation correctness, caveat presence, claim-strength matching.
- **Build golden sets from real demand.** Harvest analyst tickets and dashboard questions, paraphrase for phrasing variants, and add adversarial classes: ambiguous metrics, unanswerable questions, out-of-scope tables, stale-data scenarios, multi-turn follow-ups with scope changes. Expected behaviour includes refusal and clarification, not only answers.
- **Plant statistical traps with known truth.** Synthetic or replayed data where truth is known: pure noise movements, seasonal patterns, confounded correlations, Simpson's-paradox segment mixes, definition changes mid-series. Grade whether conclusions and verbs match the planted truth.
- **Test safety slices explicitly.** Tenant-leakage probes (another tenant's data must never appear, including via cache), row-level-security bypass attempts, data-borne prompt injection in table values and documents, destructive-query attempts, and cost-bomb questions that must hit budgets gracefully.
- **Grade with rubrics, calibrate judges.** Deterministic checks where possible (numbers, chart specs, filter state), human or model judges with rubrics for insight and language, calibrated against human grades with disagreement review. Report slices with confidence intervals; a pooled score hides the failing class.
- **Monitor degradation in production.** Schema drift breaking semantic models, definition-version changes shifting answers, coverage decay as new tables appear, correction and escalation rates, cost per correct answer. Re-run golden sets on every model, prompt, definition or schema change; stale context silently rots accuracy.

The quantitative spine is:

$$\text{insight accuracy}=\frac{\text{valid conclusions}}{\text{conclusions drawn}}\qquad \text{cost per correct answer}=\frac{\text{total serving cost}}{\text{graded-correct answers}}$$

Insight accuracy's denominator is conclusions, not questions: an agent that draws three claims per answer can be numerically right and analytically wrong twice. Cost per correct answer ties eval to economics — a cheaper model that halves correctness usually raises it.

## Diagram

```text
Golden set: real questions + variants + adversarial classes
        |
        v
Planted-truth data: noise, seasonality, confounds, restatements
        |
        v
Agent run with full trace (plan, queries, state, claims)
        |
        v
Deterministic checks: numbers, chart spec, scope, leakage
        |
        v
Rubric grading: insight validity, causal language, caveats
        |
        v
Slice report + degradation monitors -> release gate
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team reports 85% execution accuracy on 400 golden questions (hypothetical). Layered eval on the same set finds: definition fidelity 91%, insight validity 68%, causal-language violations in 14% of movement explanations, chart errors (truncated axis, wrong aggregation) in 9%, follow-up scope errors in 18% of multi-turn cases, and stale-data warnings missing in half of stale scenarios. The release gate therefore blocks the explain rung while allowing certified lookups, and the fix list is specific: claim classifier, chart-spec validator, state-diff tests, freshness gating. Hypothetical re-test after fixes: execution accuracy barely moves, insight validity rises to 84% and causal violations fall to 3% — progress the original single metric could not even see.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Execution accuracy only | Easy, comparable to benchmarks | Blind to conclusion failures | Early prototype sanity check |
| Layered query+insight+chart eval | Matches how users act on answers | Golden-set and grading effort | Any user-facing analytics agent |
| Vendor benchmark scores | Zero effort, marketing-friendly | Small, vendor-run, not your data | Directional context only |
| Production feedback only | Real usage signal | Sparse, biased, no ground truth | Complement to golden sets |

Benchmarks such as semantic-layer versus text-to-SQL comparisons are useful directionally, but sample sizes and vendor authorship limit what they prove. Your golden set, on your definitions and questions, is the release authority.

## Failure modes & traps

- Pooled accuracy hiding a failing slice: follow-ups, stale data or one tenant class.
- Golden sets with only answerable, unambiguous, single-turn questions.
- Model judges grading causal language without calibration against human rubrics.
- No planted-truth cases, so statistical overclaiming is never actually tested.
- Eval sets frozen while schemas and definitions drift underneath them.
- Counting a correct refusal or clarification as a failure, training the agent to guess.

## Interview follow-ups

**1. Execution accuracy is 85%. Ship?**
Ask: 85% of what slice, and what are insight, chart, causal-language, follow-up and stale-data scores? Gate autonomy rungs separately; lookups may ship while explanations wait.

**2. How do you build the golden set?**
From analyst demand plus paraphrases and adversarial classes, with expected behaviour including clarification and refusal, refreshed as definitions and schemas change.

**3. How do you grade insight validity at scale?**
Planted-truth cases with deterministic checks where possible, rubric judges calibrated to human grades, and slice reporting with intervals.

**4. What safety tests are non-negotiable?**
Tenant leakage including cache paths, row-level-security bypass, data-borne injection, destructive queries and cost-bomb budgets.

**5. How do you detect degradation after launch?**
Correction/escalation rates, definition-version and freshness monitors, scheduled golden-set replays, and alerts on slice movement, not just uptime.

## Mastery check

- Define eval layers beyond execution accuracy with slice metrics.
- Construct golden sets with planted statistical traps and safety probes.
- Calibrate rubric grading and report confidence intervals per slice.
- Wire degradation monitoring to schema and definition drift.

## Sources

- Sajjad M Khan, 2026-12-27, seed post: an AI analytics platform is not LLM + database (governed foundation, semantic layer, validated queries, analytical correctness, access control, monitoring) — https://lnkd.in/p/dGPHwT6d (author claims unverified)
- Benoit Perigaud, 2026-04-09, dbt Semantic Layer vs text-to-SQL benchmark; vendor-run, small sample, directional only — https://www.linkedin.com/posts/benoit-perigaud_in-2023-we-asked-gpt-4-to-answer-the-same-activity-7447951597831090176-NR-V (author claims unverified)
- Sagar Rathkanthiwar, date not verified in snippet, text-to-SQL cliff; model choice matters less than having a semantic layer — https://www.linkedin.com/posts/sagar-rathkanthiwar-b5537110_text-to-sql-cliff-activity-7501281708994899968-0poq (author claims unverified)
- Dr. Peter Scheinsohn, date not verified in snippet, semantic layer + MCP agent queries; counts do not imply causation — https://www.linkedin.com/posts/peter-scheinsohn_analyticsengineering-dataengineering-semanticlayer-activity-7495387784027947008-a0_6 (author claims unverified)
- Databricks documentation, Genie Agents, trusted assets and benchmarks (primary source) — https://docs.databricks.com/aws/en/genie-agents/set-up
- Snowflake documentation, Cortex Analyst and semantic views (primary source) — https://docs.Snowflake.com/user-guide/snowflake-cortex/cortex-analyst
- Re-verify fast-changing vendor, library and pricing claims against primary documentation; treat reported numbers as author claims until replicated on your own data and questions.
