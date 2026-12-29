---
title: 'Multi-step analytics agent engineering: plan, explore, query, verify and drill down'
group: Latest — Dec 2026 update
order: 517
---
# Multi-step analytics agent engineering: plan, explore, query, verify and drill down

> Analytics agents & semantic serving (2026)

## Definition

A single-question text-to-SQL pipeline answers once; an analytics agent works a problem over multiple steps: it plans an analysis, explores what data exists, queries governed metrics, verifies results, and drills into drivers across conversational turns. Engineering that loop means explicit state (metric, filters, timeframe and population inherited across follow-ups), a clarification policy that asks when ambiguity is material and states assumptions when it is not, deterministic statistics and charting tools the model calls instead of improvising, and step, token and query-cost budgets with stopping rules. The semantic layer remains the contract: the agent proposes structured metric queries, deterministic code compiles and validates them, and every intermediate result is inspectable.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; author claims are labelled unverified and are starting points, not authority. Worked examples use hypothetical numbers, labelled as such, unless a source is named. Text-to-SQL and semantic-layer mechanics are covered in the earlier structured-data lessons; this page covers the product, analytical and platform layer above single-query answering.

## Intuition

A good analyst given 'why did revenue drop?' does not run one query and narrate. They check the definition and freshness, compare against seasonal expectation, decompose by segment and product, test whether the movement is noise, and only then hypothesise. The agent loop encodes that discipline as machinery: plan steps with purposes, exploration bounded by the catalogue, verification queries that cross-check totals, and drill-down that follows contribution rather than curiosity. Without the loop, multi-turn analytics degenerates into a chatbot that re-rolls SQL each turn and forgets what population it was discussing.

## How it works / Formal framework

- **Plan before querying.** Decompose the question into typed steps: resolve metric and population, establish baseline and comparison window, decompose by candidate dimensions, run statistical checks, synthesise with claim strength matched to evidence. The plan is logged and budget-checked; steps that cannot change the conclusion are cut.
- **Explore through the catalogue, not raw schema dumps.** Schema and metric retrieval over governed definitions, synonyms, example queries and value profiles. Exploration queries are cheap, bounded and read-only: distinct values, row counts, null rates, date coverage. The agent learns what exists from metadata and profiles, never by scanning production tables freely.
- **Maintain conversational state explicitly.** Structured state carries metric, dimensions, filters, timeframe, population and definition version across turns; follow-ups modify state visibly ('same, but enterprise only') and the answer restates the inherited scope. State resets and contradictions are detected, not silently merged.
- **Clarify by materiality.** Ask when competing interpretations change the answer materially (which revenue definition, which population); assume-and-state when they do not ('using shipped orders, net of refunds — say if you meant gross'). Clarification rate and override rate are tuned metrics, not vibes.
- **Verify with independent checks.** Totals reconcile to certified dashboards, segment sums match the headline, row counts and freshness pass gates, and a second formulation of the query agrees. Verification failures downgrade claim strength or escalate; they never get narrated away.
- **Drill down by contribution, with budgets.** Decomposition ranks segments by contribution to the movement, then recurses only where contribution and sample size justify it. Step caps, per-question query-cost budgets, timeouts and result-size limits stop runaway exploration; partial answers label what was not checked.

The quantitative spine is:

$$\text{contribution}_s=\frac{\Delta \text{metric}_s}{\Delta \text{metric}_{total}}\qquad \text{cost}_{question}=\sum_{steps}(\text{tokens}+\text{bytes scanned}+\text{latency})$$

Contribution share tells the loop where to dig: a segment explaining 70% of a drop deserves the next query; twenty segments explaining 1% each deserve a sentence. The cost sum is budgeted per question, because an agent that runs forty warehouse queries to answer a lookup has failed economically even if it is right.

## Diagram

```text
Question + conversational state (metric, filters, window)
        |
        v
Planner: typed steps, budgets, stopping rules
        |
        v
Catalogue exploration: definitions, values, coverage
        |
        v
Structured metric query -> deterministic compile + validate
        |
        v
Execute read-only with cost/timeout limits -> verify totals
        |
        v
Stats/chart tools -> drill down by contribution -> synthesis
```

## Worked example

Hypothetical worked example (illustrative numbers only). A user asks 'why did revenue drop last week?' The agent resolves certified net revenue, checks freshness (as-of Sunday 23:00, SLA met), and establishes the seasonal baseline: revenue is down 8% week on week but only 1.5% versus the same week last year, and the week contains a public holiday. Decomposition (hypothetical) attributes 62% of the drop to one region where a large customer's orders shifted by three days, 20% to holiday effects across regions, and the remainder is within noise. Verification reconciles segment sums to the headline and matches the certified dashboard. The synthesis reports observed decomposition, labels the order-shift as associated pending confirmation from the account team, and declines a causal claim. Total cost (hypothetical): 9 bounded queries, inside the per-question budget, with every step logged for replay.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Single-shot text-to-SQL | Simple, cheap, fast | No verification, state or drill-down | Certified lookups with defined metrics |
| Planned multi-step agent | Decomposition, checks, follow-ups | Cost, latency, loop failure modes | Why-questions and investigations |
| Free-form agent with raw SQL tool | Flexible exploration | Ungoverned definitions, runaway cost | Analyst-assist in sandboxed data |
| Fixed analysis templates | Predictable, auditable | Brittle to novel questions | Recurring executive packs |

Chart generation belongs in deterministic code from result data: chart type chosen by data shape rules, axes and units from metric metadata, never model-drawn numbers. The model writes the caption; code draws the evidence.

## Failure modes & traps

- State amnesia: follow-ups silently reverting filters or timeframe to defaults.
- Clarifying everything (unusable) or nothing (confidently wrong population).
- Model mental maths for percentages, tests and forecasts instead of deterministic tools.
- Drill-down without contribution ranking: forty queries, no conclusion, large bill.
- Verification that re-runs the same formulation and calls agreement independence.
- Exploration queries against raw production tables without bounds or allowlists.

## Interview follow-ups

**1. How does the agent handle 'and for enterprise?'**
It modifies structured state (population filter), restates inherited metric/window in the answer, and reuses verified definitions; state diff is logged and shown.

**2. When do you ask a clarifying question?**
When interpretations diverge materially in result or definition authority; otherwise assume, state the assumption in the answer, and offer one-tap correction.

**3. How do you stop runaway loops?**
Step caps, per-question token and bytes-scanned budgets, contribution thresholds for recursion, timeouts, and partial-answer labelling when budgets exhaust.

**4. Why-questions without inventing causes?**
Decompose observed contribution, run stats and seasonality checks, label associations, and state what evidence (experiment, cohort, external confirmation) would support causality.

**5. How is chart correctness ensured?**
Deterministic chart specs from result data and metric metadata, validated for axis, unit, aggregation and truncation rules before rendering.

## Mastery check

- Design the plan-explore-query-verify-drill loop with typed steps and budgets.
- Specify conversational state and materiality-based clarification.
- Rank drill-down by contribution share with stopping rules.
- Separate model narration from deterministic stats and chart tools.

## Sources

- Sajjad M Khan, 2026-12-27, seed post: an AI analytics platform is not LLM + database (governed foundation, semantic layer, validated queries, analytical correctness, access control, monitoring) — https://lnkd.in/p/dGPHwT6d (author claims unverified)
- Nilesh Tiwari, date not verified in snippet, designing an AI analytics assistant: schema + metric retrieval, why basic text-to-SQL fails — https://www.linkedin.com/pulse/designing-ai-analytics-assistant-top-sql-database-nilesh-tiwari-yl7cc (author claims unverified)
- Dr. Peter Scheinsohn, date not verified in snippet, semantic layer + MCP agent queries; counts do not imply causation — https://www.linkedin.com/posts/peter-scheinsohn_analyticsengineering-dataengineering-semanticlayer-activity-7495387784027947008-a0_6 (author claims unverified)
- Adarsh Goyal, date not verified in snippet, semantic layer as grammar engine; structured JSON in, deterministic SQL out; isolate layers per business unit — https://www.linkedin.com/posts/adarsh-goyal-3a240280_two-big-mistakes-that-data-teams-make-when-activity-7489841655852781568-XbLk (author claims unverified)
- dbt documentation, MetricFlow and the Semantic Layer (primary source) — https://docs.getdbt.com/docs/build/about-metricflow
- Databricks documentation, Genie Agents, trusted assets and benchmarks (primary source) — https://docs.databricks.com/aws/en/genie-agents/set-up
- Re-verify fast-changing vendor, library and pricing claims against primary documentation; treat reported numbers as author claims until replicated on your own data and questions.
