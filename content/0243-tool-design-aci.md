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

## Deep dive — derivations, edge cases and decision rules

Why does interface design move agent performance so much? Model each step as a product of conditional probabilities: the agent must pick the right tool, fill its arguments correctly, and interpret the result correctly, and it must do this at every step of a multi-step task. If per-step success is $q$ and a task needs $n$ steps, end-to-end success scales like

$$P(\text{task}) \approx q^{n}$$

which is brutally sensitive to $q$. ACI design attacks each factor separately. Discriminative names and when-to-use descriptions raise selection probability. Enums, patterns, and bounded integers shrink the argument space so that whole classes of invalid fills become unrepresentable rather than merely discouraged. Compact, truncation-flagged results raise interpretation probability by keeping the decisive fields inside the attention budget instead of burying them in a dump. Error messages that name the corrective action convert a failed step from a dead end into a retry with higher conditional success. None of this changes the model's reasoning ability; it changes the number of coin flips the model must win.

Take a hypothetical warehouse agent resolving stock discrepancies in about 7 tool steps. With overlapping tools and free-text parameters, suppose per-step success is 0.86: task success is $0.86^7 \approx 0.35$, so roughly two of three tasks need human rescue. Redesign the interface — merged duplicates, enum locations, capped result sets with counts — and per-step success rises to 0.95, giving $0.95^7 \approx 0.70$. Now the sensitivity check: hold the redesigned interface fixed but let task length grow to 14 steps, as happens when a second warehouse is added to the workflow. Success falls to $0.95^{14} \approx 0.49$, wiping out most of the redesign gain. The implication is that interface quality and task decomposition are substitutes: when workflows lengthen, either raise $q$ further, insert verification checkpoints that reset the exponent by catching errors mid-task, or split the job so a human or a second agent confirms state at the seam. A checkpoint that detects 80% of accumulated errors effectively restarts the product, which is often cheaper than another round of description tuning.

Edge cases hide in the seams between tools. Two tools can each be well designed yet jointly ambiguous — `get_customer` and `get_account` where customers and accounts overlap — and only a confusion matrix on golden prompts reveals which pairs collide. Forgiving input parsing can silently misinterpret: accepting both `03/04/2026` conventions means some dates land a month off with no error raised. Pagination defaults create a subtler failure: if the first page returns 20 of 1,240 rows and the truncation flag is present but the description never mentions it, models routinely conclude the 20 are exhaustive. Idempotency keys only help if the model actually supplies stable ones; a fresh random key per retry defeats deduplication, so derive keys from task and arguments server-side where possible. Finally, descriptions rot: when backend behaviour changes and the description does not, the model follows the description, and the resulting errors look like model failures in logs.

Use thresholds to decide where to spend effort. If selection accuracy on golden prompts is below about 90%, then fix names, overlap, and tool count before touching the model or prompt. If argument errors dominate the failure breakdown, then tighten schemas with enums and patterns; if interpretation errors dominate, then shrink and structure results instead. If a task needs more than roughly 10 dependent steps, then add checkpoints or decompose, because $q^n$ decay will dominate any single-tool improvement. If a tool is destructive or spends money, then require dry-run or confirmation plus server-derived idempotency regardless of measured accuracy. If a new tool's description cannot state when to use it instead of its nearest sibling in one sentence, then merge it or do not ship it.

### Sources

- SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering: https://arxiv.org/abs/2405.15793
- OpenAI function calling guide: https://platform.openai.com/docs/guides/function-calling

## Cheat sheet

- ACI: interface design where the user is a model. Names discriminate, descriptions say when.
- Constrain parameters (enums, bounds, patterns); paginate and flag truncation.
- Errors instruct recovery; writes are idempotent with dry-run where destructive.
- Measure selection accuracy, argument correctness, recovery rate, calls per task.
- Fewer, task-shaped tools beat CRUD sprawl and generic query tools.
