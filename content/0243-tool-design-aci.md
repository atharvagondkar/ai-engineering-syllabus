---
title: Tool design / ACI
group: Latest — Dec 2026 update
order: 243
---
# Tool design / ACI

> L2. Protocols: MCP, A2A, AG-UI (2026)

## Definition

Tool design, or agent–computer interface (ACI) design in Anthropic's term, is designing the functions an agent can call so that a language model uses them correctly: names and descriptions that make selection unambiguous, parameters that are hard to fill wrongly, results sized for a context window, and errors that teach recovery. The premise: tools are a user interface whose user is a model, and like human interfaces, they should be designed, tested, and iterated — Anthropic's SWE-bench work found ACI design mattered as much as model choice.

## Intuition

Models do not read your API docs; they read a name, a paragraph, and a schema, in a list of possibly dozens of similar tools, while mid-task. Every ambiguity you leave is a coin flip they must win repeatedly. Good ACI removes coin flips: `search_customers_by_email` instead of `query`, an enum instead of free-text status, absolute paths instead of relative ones the model must track, results that say "showing 20 of 1,240, use cursor to continue" instead of silently truncating.

## How it works / Formal theory

Principles with teeth: (1) Name for discrimination — verb_noun_scope, distinct from siblings; if two tools overlap, models will confuse them, so merge or sharpen boundaries in descriptions ("use X when id is known, Y when searching by name"). (2) Describe when, not just what: trigger conditions, return shape, limits, and one example call. (3) Constrain parameters: enums, numeric bounds, formats, required vs optional with sensible defaults; make illegal states unrepresentable. (4) Forgive format slips: accept dates flexibly but normalise server-side; coerce where safe, error clearly where not. (5) Paginate and cap results; return counts and truncation flags. (6) Errors as instructions: "customer_id must be like cus_123; you passed an email — use search_customers_by_email first." (7) Idempotency keys on writes; dry-run modes for destructive tools. (8) Keep the tool count small: selection accuracy degrades as the list grows and overlaps multiply.

```json
{
  "name": "list_invoices",
  "description": "List invoices for ONE customer, newest first. Use when customer_id is known; to find a customer by email use search_customers_by_email. Returns max 50; check 'truncated' and pass 'cursor' for more.",
  "parameters": {
    "customer_id": {"type":"string","pattern":"^cus_[0-9]+$"},
    "status": {"enum":["open","paid","overdue","all"],"default":"open"},
    "limit": {"type":"integer","minimum":1,"maximum":50,"default":20},
    "cursor": {"type":"string"}
  }
}
```

Measure ACI quality directly: tool selection accuracy and argument correctness on golden prompts, error-recovery rate after induced failures, and calls-per-task. Iterate descriptions like copy: change one thing, re-run the eval, keep what moves the numbers. Poking at the interface yourself — reading exactly what the model sees — catches most defects before evals do.

## Diagram

```text
  tool design (agent-computer interface):
  good tool:  search_tickets(query, status, limit<=50)
              -> compact structured results + next-step hints
  bad tool:   do_stuff(action, data) -> 50k tokens of raw dump
  principles: few orthogonal tools, forgiving inputs, strict
  outputs, errors that teach, token budget per result
```

## Worked example

Hypothetical: an ops agent with tools `run_query`, `get_data`, and `fetch_records` — three overlapping names, free-text parameters. Golden eval (80 prompts): selection accuracy 61%, frequent full-table scans, arguments hallucinated. Redesign into `search_orders(customer_id, status enum, limit≤50)`, `get_order(order_id)`, `search_customers_by_email(email)`, each description stating when-to-use and return limits; errors suggest the right tool. Same model, same backend: selection 93%, argument accuracy 90%, average calls per task drops from 4.1 to 2.6 because results include counts and cursors instead of provoking re-queries. The backend did not change at all — only the interface the model sees.

## Comparisons & trade-offs

| Choice | Model success | Flexibility | Risk |
|---|---|---|---|
| Few task-shaped tools | High selection accuracy | Lower | Missing capability → workarounds |
| Many CRUD tools | Degrades with count/overlap | High | Wrong-tool calls, unsafe combos |
| Generic SQL/shell tool | Covers everything | Maximal | Injection, scans, destruction |
| Strict schemas (enums, patterns) | Fewer invalid calls | Less forgiving | Model blocked by over-tight rules |
| Forgiving parsing + normalisation | Recovers from format slips | — | Silent misinterpretation |
| Verbose results | Complete information | — | Context flooding, cost |
| Capped + paginated results | Focused context | Extra calls for tail data | Model misses unshown rows |
| Actionable error messages | High recovery rate | — | Leaking internals if careless |

## Failure modes & traps

- Overlapping tools with near-identical descriptions; the confusion matrix will show it, if you measure.
- Parameters that require bookkeeping the model cannot maintain (relative paths, session handles it must echo perfectly). Prefer absolute, self-contained arguments.
- Silent truncation: returning 50 of 5,000 rows with no flag; the model concludes the 50 are all there is.
- Error messages written for developers ("NullPointer at line 42") instead of for the model ("order_id not found; verify via search_orders").
- Destructive tools with no dry-run, confirmation, or idempotency; one duplicated call, two refunds.
- Descriptions that promise more than the tool does, or stale descriptions after behaviour changes — the model trusts the description over reality.
- Testing tools only via unit tests; selection and argument behaviour only appear with a model in the loop.

## Interview follow-ups

**Q1. What makes a tool description good?** When to use it (and when to use its sibling instead), what it returns including limits, parameter meanings with examples, and constraints. Written for a reader who sees nothing else.

**Q2. Selection accuracy is low. First moves?** Confusion matrix to find overlapping pairs, merge or rename, sharpen when-to-use lines, reduce tool count, add examples — then re-eval. Not a bigger model first.

**Q3. How do you design errors for agents?** State what was wrong, the expected format/constraint, and the corrective next step or alternative tool. Recovery rate after errors is a metric worth tracking.

**Q4. Strict schema or forgiving inputs?** Strict on semantics (enums, ranges, patterns) to prevent invalid calls; forgiving on surface format (date formats, casing) with server-side normalisation where unambiguous.

**Q5. How many tools is too many?** When selection accuracy measurably degrades — often beyond ~15–25 overlapping tools in one context. Scope tool sets per task/role, or route to specialist agents with subsets.

## Cheat sheet

- ACI: interface design where the user is a model. Names discriminate, descriptions say when.
- Constrain parameters (enums, bounds, patterns); paginate and flag truncation.
- Errors instruct recovery; writes are idempotent with dry-run where destructive.
- Measure selection accuracy, argument correctness, recovery rate, calls per task.
- Fewer, task-shaped tools beat CRUD sprawl and generic query tools.
