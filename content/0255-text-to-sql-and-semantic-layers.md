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

## Cheat sheet

- Semantic layer governs metrics/joins; model selects, layer compiles fan-out-safe SQL.
- Pipeline: schema linking → generate → validate (parse, allowlist, limits) → execute read-only → verify → answer with SQL shown.
- Guardrails: read-only role, timeouts, row/cost caps, PII masking, row-level security.
- Measure execution accuracy against golden queries; audit samples, feed failures back.
- Ambiguity: clarify or state assumptions; never narrate beyond the result set.
