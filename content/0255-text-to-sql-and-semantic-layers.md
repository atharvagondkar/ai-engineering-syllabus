---
title: Text-to-SQL and semantic layers
group: Latest — Dec 2026 update
order: 255
---
# Text-to-SQL and semantic layers

> L4. RAG & retrieval engineering (2026)

## Definition

Text-to-SQL translates natural-language questions into executable SQL over structured data. A semantic layer (dbt Semantic Layer/MetricFlow, Cube, LookML-style models) sits between questions and tables, defining metrics, dimensions, joins, and business logic once, so the model composes governed measures instead of inventing joins and definitions per query. Together they answer aggregation and exact-filter questions that document retrieval cannot: "revenue by region last quarter, excluding refunds" is a computation, not a lookup.

## Intuition

Asking RAG to sum a column from retrieved chunks is asking it to hallucinate arithmetic. Structured questions need structured execution. The catch: raw schemas are hostile — cryptic table names, ambiguous joins, five columns that might mean revenue. Semantic layers encode the business's agreed definitions so "revenue" resolves to one governed expression, and text-to-SQL over that layer inherits correctness that prompt engineering over raw DDL never reaches.

## How it works / Formal theory

Pipeline: schema linking (select relevant tables/columns for the question, via retrieval over schema metadata plus descriptions), SQL generation with dialect awareness, validation (parse, check referenced objects exist, enforce read-only, row/time limits), execution in a sandbox with least-privilege credentials, result verification (sanity ranges, empty-result handling), and answer rendering with the SQL shown for audit. Self-correction loops feed execution errors back for repair, capped at 2–3 attempts.

```
question -> schema linking (top tables/columns + metric definitions)
         -> generate SQL (dialect, governed metrics)
         -> validate: parse tree, allowlisted tables, no DDL/DML, LIMIT, timeout
         -> execute read-only -> verify result shape/ranges -> answer + show SQL
```

Semantic layer mechanics: metrics defined as expressions over models with dimensions and entities; the layer compiles metric+dimension requests into correct joins (fan-out-safe aggregation is the hard part it solves — joining orders to line items must not double-count order totals). The model then selects metrics/dimensions/filters rather than writing raw joins, shrinking the error surface. Where no semantic layer exists, curated schema documentation, example queries (few-shot from real analyst SQL), and value dictionaries (distinct values for status columns) partially substitute.

Guardrails: read-only roles, statement timeouts, row caps, cost limits (bytes scanned on warehouse), PII column masking, and row-level security inherited from the asker's identity. Ambiguity handling: "top customers" by revenue or orders? Clarify or state the assumption in the answer. Result verification: cross-check totals against known aggregates, flag empty or single-row results for broad questions, and never let the model narrate numbers not in the result set.

## Diagram

```text
  text-to-SQL:
  question --> [LLM + schema/semantic layer: metrics, joins,
                definitions] --> SQL --> [validate: read-only,
                allowlisted tables, LIMIT, cost cap] --> run
        --> answer + SQL shown for audit
  semantic layer stops every query reinventing "revenue"
```

## Worked example

Hypothetical: finance copilot over a warehouse with 340 tables. Raw text-to-SQL baseline: execution accuracy (correct result vs golden SQL) 58%; errors dominated by wrong joins (fan-out double-counting), wrong revenue definition (gross vs net), and fiscal-calendar mistakes. Interventions: semantic layer defining 40 governed metrics including net_revenue with refund exclusion and fiscal calendar dimension; schema linking restricted to certified models; few-shot examples from analyst query history; validation with parse checks and row caps. Accuracy rises to 84%; remaining errors mostly ambiguous questions, handled by clarifying prompts when metric choice is uncertain. Every answer shows generated SQL and metric definitions used; analysts audit a sample weekly, feeding failures into metric definitions and examples. Query cost guardrail: estimated bytes scanned above threshold requires confirmation.

## Comparisons & trade-offs

| Approach | Accuracy driver | Flexibility | Risk |
|---|---|---|---|
| Raw text-to-SQL over DDL | Model SQL skill | Any query | Wrong joins/definitions, fan-out |
| Text-to-SQL + schema docs/examples | Context quality | High | Docs drift from schema |
| Semantic layer + metric selection | Governed definitions | Bounded by modelled metrics | Modelling effort, coverage gaps |
| Prebuilt dashboards/reports | Analyst correctness | Fixed questions | Cannot answer ad-hoc |
| RAG over documents | Text evidence | Narrative questions | Arithmetic hallucination |
| Hybrid router (SQL vs RAG) | Question-class fit | Both | Misrouting aggregations to RAG |

## Failure modes & traps

- Fan-out double-counting from one-to-many joins; the classic silent wrong number. Semantic layers or join-aware validation required.
- Definition drift: "active user", "revenue" defined differently per query. Governed metrics or nothing.
- Write access: generated SQL with UPDATE/DELETE privileges, or injection via question text. Read-only roles, parse-tree allowlists.
- Unbounded scans: a generated query scanning terabytes. Cost estimation, timeouts, row caps before execution.
- Narrating beyond results: model adds trends/causes not in the data. Constrain narration to returned rows, show SQL.
- Schema linking failures on large schemas: relevant table not retrieved, model invents columns. Curate certified models, index schema metadata.

## Interview follow-ups

**Q1. Why a semantic layer instead of raw text-to-SQL?** Governed metric definitions, fan-out-safe joins, and a smaller error surface: the model selects metrics/dimensions instead of inventing business logic per query.

**Q2. How do you validate generated SQL?** Parse-tree checks (allowlisted tables, SELECT-only), read-only credentials, timeouts/row caps/cost limits, result sanity checks, and showing SQL in the answer for audit.

**Q3. Execution accuracy vs exact-match accuracy?** Execution accuracy compares result sets against golden queries — the metric that matters. Exact string match penalises equivalent SQL.

**Q4. Ambiguous question handling?** Clarify when metric/dimension choice materially changes the answer; otherwise state assumptions explicitly in the response.

**Q5. Text-to-SQL or RAG for a question?** Aggregations, filters, exact values → SQL. Narrative, policy, document evidence → RAG. Route by question class, sometimes both with citations plus computed figures.

## Deep dive — derivations, edge cases and decision rules

Fan-out is the canonical silent error, and its arithmetic shows why semantic layers exist. Suppose orders join to line items one-to-many, averaging 3.2 items per order. Summing an order-level column such as order total after the join counts each order once per line item, inflating revenue by a factor near the average fan-out — not a rounding error but a 3.2-fold overstatement that still looks like a plausible number. Correct approaches aggregate at the right grain before joining, or use distinct-count and sum-over-distinct constructs with care, but a model writing raw SQL must rediscover the grain of every table on every query. A semantic layer encodes grain once: measures declare their aggregation and entity, dimensions declare their join paths, and the compiler generates fan-out-safe SQL by pre-aggregating each measure at its native grain before combining. The model's job shrinks from inventing joins to selecting governed metrics, dimensions, and filters — a classification-like task with a far smaller error surface. Schema linking then operates over metric and dimension descriptions, which are written in business vocabulary, rather than over cryptic column names.

If the join fans each order out to an average of $f$ rows, naive summation reports

$$\text{reported revenue} \approx f \times \text{true revenue}$$

with $f$ varying by segment, so even ratios between segments are distorted, not just totals.

Quantify with a hypothetical retail analytics copilot over 210 warehouse tables. Baseline raw text-to-SQL scores 57% execution accuracy on 400 golden questions; error analysis attributes 38% of failures to join and fan-out mistakes, 27% to metric-definition choices, 18% to date and fiscal-calendar logic, and the rest to schema linking and syntax. Introducing a semantic layer covering the 35 most-used metrics, which serve about 80% of question volume, lifts accuracy on covered questions to 86%, while uncovered questions routed to raw SQL with schema documentation reach 63%. Blended accuracy is $0.8 \times 86 + 0.2 \times 63 = 81.4\%$. Sensitivity check: expand coverage from 35 to 90 metrics so 93% of volume is governed, but assume the long-tail metrics are less carefully modelled and score 78% on their slice. Blended accuracy becomes $0.8 \times 86 + 0.13 \times 78 + 0.07 \times 63 \approx 83.4\%$ — still a gain, but each additional metric buys less, and modelling effort per point rises steeply. The stopping rule is economic: model metrics in descending volume order until marginal accuracy per modelling week falls below what better clarification or few-shot examples would buy.

Edge cases survive good architecture. Ambiguous questions — "top customers", "recent churn" — have no correct SQL until a definition is chosen; clarifying or stating the assumption beats silent selection. Time zones and fiscal calendars shift boundaries so that correct-looking SQL answers a neighbouring question. Slowly changing dimensions require as-of joins; joining to the current dimension row rewrites history. Null semantics surprise: averages ignore nulls, counts of columns skip them, and not-in subqueries with nulls return empty results. Generated SQL can be valid, safe, and catastrophically expensive, scanning terabytes for a question a dashboard answers from a summary table; cost estimation and bytes-scanned caps belong before execution. Row-level security must come from the asker's identity in the warehouse, not from filters the model is asked to include. Finally, narration can outrun the result set, inventing causes for a trend the query merely displayed.

Rules with thresholds: if a metric is asked about weekly or feeds decisions, then it belongs in the semantic layer with an owner and tests, not in prompt examples. If estimated bytes scanned exceed a set budget, then require confirmation or redirect to aggregated models before executing. If two plausible metric definitions differ materially, then clarify; if they differ trivially, then state the assumption and answer. If execution accuracy on the golden set is below roughly 80% for covered metrics, then audit definitions and join paths before changing models. If a question needs narrative evidence plus numbers, then route to both retrieval and SQL and keep citations separate from computed figures. If generated SQL touches tables outside the allowlist or lacks a limit on exploratory queries, then block it in validation regardless of how reasonable it looks.

### Sources

- dbt Semantic Layer documentation: https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl
- Spider: A Large-Scale Human-Labeled Dataset for Complex and Cross-Domain Semantic Parsing and Text-to-SQL: https://arxiv.org/abs/1809.08887

## Cheat sheet

- Semantic layer governs metrics/joins; model selects, layer compiles fan-out-safe SQL.
- Pipeline: schema linking → generate → validate (parse, allowlist, limits) → execute read-only → verify → answer with SQL shown.
- Guardrails: read-only role, timeouts, row/cost caps, PII masking, row-level security.
- Measure execution accuracy against golden queries; audit samples, feed failures back.
- Ambiguity: clarify or state assumptions; never narrate beyond the result set.
