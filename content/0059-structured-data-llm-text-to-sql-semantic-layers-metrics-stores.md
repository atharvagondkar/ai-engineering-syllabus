---
title: Structured data + LLM (text-to-SQL, semantic layers, metrics stores)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 59
---
# Structured data + LLM (text-to-SQL, semantic layers, metrics stores)

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
Text-to-SQL lets users query structured data in natural language by generating SQL with an LLM. A semantic layer defines business metrics, dimensions, and joins once — revenue, active users, churn — so models and BI tools reference governed definitions instead of inventing calculations. Metrics stores materialise those definitions for consistent, fast querying.

## Intuition
Asking an LLM to write SQL against raw tables is like asking a new analyst to guess which of five revenue columns finance actually uses. A semantic layer is the finance-approved dictionary: define "net revenue" once, with its filters and grain, and every question reuses it. The model then translates intent into governed building blocks rather than improvising arithmetic.

## How it works / Formal theory
Pipeline: schema linking (identify relevant tables/columns from a large schema, often via retrieval), generation with schema context, validation (parse, check referenced objects exist, enforce read-only and row limits), execution in a sandbox with timeouts and cost caps, and result presentation with the SQL shown for verification. Accuracy is measured by execution match — does the query return the right result — not string match, since many SQL forms are equivalent.

```
safety: read-only role, statement timeout, row/byte caps, no DDL/DML, allowlisted schemas
semantic layer: metric = aggregation + filters + grain + dimensions + owner
ambiguity handling: clarify when metric, timeframe, or grain is underspecified
```

Semantic layers (dbt Semantic Layer, Cube, LookML-style models) compile metric requests to SQL, guaranteeing identical definitions across dashboards and LLM answers. The LLM's job shrinks to mapping language to metrics/dimensions/filters, a far more reliable task than free-form SQL over hundreds of tables.

## Diagram

```text
+---------------------------+
| Question                  |
+---------------------------+
              |
              v
+---------------------------+
| Semantic layer metric def |
+---------------------------+
              |
              v
+---------------------------+
| Generate SQL              |
+---------------------------+
              |
              v
+---------------------------+
| Read-only validate + caps |
+---------------------------+
              |
              v
+---------------------------+
| Execute, explain result   |
+---------------------------+
              |
            `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: "How did enterprise churn change last quarter?" Free-form text-to-SQL picks a churn flag column, includes trial accounts, and uses calendar quarters inconsistently, returning 4.1%. Through the semantic layer, churn_rate is defined as churned enterprise accounts over start-of-quarter enterprise accounts, excluding trials, on fiscal quarters, owned by finance. The model selects metric, segment, and period; compiled SQL returns 2.8%, matching the board dashboard. The discrepancy was definitional, not computational — the common case.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| Raw text-to-SQL | Flexible, any question | Wrong definitions, unsafe SQL |
| Semantic layer + LLM | Governed metrics, consistency | Coverage limited to modelled metrics |
| Template/parameterised queries | Safe, predictable | Rigid question space |
| BI tool natural language | Integrated governance | Vendor lock-in, opacity |
| Analyst-in-the-loop | Judgement on ambiguity | Slow, does not scale |

## Failure modes & traps
- Plausible SQL with wrong joins silently double-counting revenue.
- No execution guardrails: full table scans, runaway cost, accidental writes.
- Metric definitions invented per query, diverging from finance numbers.
- Ambiguous questions answered confidently instead of clarified.
- Row-level security bypassed because the LLM service account sees everything.
- Results presented without SQL or definitions, so errors are undetectable.

## Practical playbook
Start with the top 30–50 business questions and model those metrics properly in the semantic layer with owners and definitions; let free-form SQL handle only exploratory, clearly-labelled cases. Enforce execution safety in infrastructure, not prompts: read-only credentials scoped per user entitlements, query timeouts, byte caps, and audit logging of generated SQL. Build an execution-match eval set from real questions with verified results, refreshed as schemas evolve, and gate model or prompt changes on it. Show users the interpreted metric, filters, and timeframe alongside results, with one-click correction; interpretation transparency catches definitional errors faster than any validator. Handle ambiguity explicitly: when timeframe, grain, or metric variant is missing, ask or state the assumption prominently.

Schema context management decides generation quality at scale: retrieve relevant tables rather than dumping thousands of columns, include column descriptions and sample values for enums, and encode join paths in the semantic model so the LLM does not guess relationships. Track question failure classes — schema linking, definition, ambiguity, execution — to direct investment.

Adoption depends on trust calibration: analysts will test the system against numbers they know, and one confident wrong figure can end usage. Launch with a defined question scope where accuracy is measured and high, label exploratory answers as unverified, and make correction easy so failures become eval cases. Publish accuracy by question category internally, including known limitations, rather than marketing a single headline number. Trust earned through transparency compounds; trust lost through silent errors rarely returns.

## Interview follow-ups
**Q1: Why a semantic layer?** Single governed definitions; LLM maps intent to metrics instead of inventing calculations per query.
**Q2: Measure text-to-SQL quality?** Execution match against verified results on real questions, sliced by complexity.
**Q3: Safety controls?** Read-only scoped credentials, timeouts, caps, allowlisted schemas, audit logs — enforced in infrastructure.
**Q4: Ambiguous question handling?** Clarify or state assumptions; silent guessing on metric/timeframe is the top error source.
**Q5: Double-counting joins — prevention?** Modelled join paths and grain declarations in the semantic layer; validation queries in evals.

## Deep dive — derivations, edge cases and decision rules

### Why execution accuracy is the metric, and where errors actually live

Text-to-SQL correctness is semantic, not syntactic: `WHERE status='active'` and `WHERE status <> 'inactive'` may return identical rows today and diverge tomorrow, while two very different-looking queries can be equivalent. Evaluation therefore uses execution accuracy — does the generated query return the same result set as the gold query on the actual database — supplemented by checking that equivalence is not accidental on empty or tiny results. Error analysis consistently decomposes failures into schema linking (wrong table or column chosen), join path errors (missing or extra joins changing row grain), aggregation and grouping mistakes, filter value errors (the right column, the wrong literal), and temporal reasoning slips. Grain errors deserve emphasis because they are silent and multiplicative: joining orders to order_items and then summing an order-level amount double-counts by the average items per order,

$$\text{reported} = \sum_{\text{joined rows}} \text{order\_amount} = \sum_{\text{orders}} \text{order\_amount}\times(\text{items in order}),$$

producing a plausible number that is wrong by a factor nobody notices without a sanity check. A semantic layer attacks exactly these classes by construction: metrics declare their aggregation, grain, filters and permitted dimensions once, joins are defined between governed entities, and the model selects metric-plus-dimensions-plus-filters instead of composing raw SQL, shrinking the space of expressible errors to selection mistakes rather than arithmetic ones.

Schema linking at enterprise scale is itself a retrieval problem: with thousands of tables, the relevant few must be found before generation, typically by embedding table and column descriptions and retrieving candidates, which reintroduces recall ceilings familiar from document RAG. Value linking is its underappreciated sibling — mapping "the Mumbai region" to the literal stored in the column, which may be `MUM`, `Mumbai Metro` or a code — and sampling distinct values into context, with permission care, often decides success more than model size.

### Sensitivity analysis (hypothetical)

Hypothetically, benchmark 400 business questions over a warehouse with 300 tables. Raw text-to-SQL with retrieved schema reaches execution accuracy of 0.61; errors split roughly into schema linking 35%, grain/join 25%, filter values 20%, aggregation 12%, other 8%. Restricting generation to a semantic layer covering the 80 most-used metrics lifts accuracy on covered questions to 0.89, while uncovered questions routed to raw SQL stay at 0.58 — so blended accuracy depends entirely on coverage, and reporting only the covered number overstates the product. Adding value sampling for categorical columns gains 5 points on filter errors. Self-consistency — generating three candidate queries and executing all — helps when candidates disagree on result sets, flagging ambiguity for clarification; it gains little when all three share the same wrong schema link, which is the common case. Cost sensitivity runs the other way: an unconstrained query scanning a fact table can cost orders of magnitude more than the governed metric query with partition filters, so byte caps are an accuracy-adjacent safety feature, not mere frugality.

### Edge cases and failure analysis

Ambiguity is intrinsic: "revenue last quarter" hides choices of fiscal versus calendar quarter, gross versus net, booking versus recognition date, and a system that guesses silently will be confidently wrong for half its users — clarification or explicit stated assumptions are the correct behaviours. Row-level security must be enforced by the warehouse role, not by hoping the model adds the right filter; a generated query is untrusted code and needs a read-only role, statement timeout, row and byte caps, and an allowlist of schemas. Prompt injection through data is real: a text column containing instructions can steer a model that reads result rows back into context. Temporal tables and slowly changing dimensions punish naive joins with duplicated history. Personally identifiable columns require masking at the semantic layer so the model cannot select what it should never see.

### Decision rules

- Prefer semantic-layer metric selection over free-form SQL wherever a governed metric exists; route uncovered questions explicitly and label them as such.
- Enforce safety in the execution environment — read-only role, timeouts, byte and row caps, schema allowlists — never in the prompt alone.
- Show the generated SQL or metric definition with every answer, plus data freshness, so verification is one glance away.
- Clarify or state assumptions when metric, timeframe or grain is underspecified; silent guessing is a defect.
- Measure execution accuracy split by covered versus uncovered questions and by error class; invest where the largest class lives.
- Version metric definitions with owners and change notes, and record which version produced each answer for audit.

### Sources

- dbt Labs, "dbt Semantic Layer" documentation — https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl
- Yu et al., "Spider: A Large-Scale Human-Labeled Dataset for Complex and Cross-Domain Semantic Parsing and Text-to-SQL" — https://arxiv.org/abs/1809.08887

## Cheat sheet
- Semantic layer: metric = aggregation + filters + grain + owner.
- Execution match, not string match, measures quality.
- Read-only, capped, audited execution; per-user entitlements.
- Show interpretation and SQL; clarify ambiguity.
- Model top questions first; free-form SQL is exploratory only.
