---
title: MCP tool schema design and annotations
group: Latest — Dec 2026 update
order: 298
---
# MCP tool schema design and annotations

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
MCP tool design is crafting the contract the model and host rely on: tool name, natural-language description, JSON Schema for inputs, optional output schema with structured content, and annotations — hints such as read-only, destructive, idempotent and open-world — that hosts use for approval UX and policy. Good schemas measurably improve tool-selection accuracy, argument correctness and safe automation; poor ones cause misfires no prompt can fully fix.

## Intuition
A tool definition is a job posting plus an instruction manual the model reads under time pressure, alongside dozens of similar postings. Names and descriptions decide whether the right tool is picked; schemas decide whether arguments arrive usable; annotations tell the host how much supervision the work needs. Treat tool design as API design for a brilliant but literal-minded caller who never asks clarifying questions unless the contract invites them.

## How it works
Naming: verb-noun, specific, consistent across a server (`search_issues`, `create_issue`, not `do_stuff` or overlapping synonyms). Descriptions: state what it does, when to use it, when not to use it (especially versus sibling tools), side effects, and units/formats — written for model selection, tested like prompts. Input schemas: typed properties with descriptions and examples, enums over free strings, required only truly required fields, sensible defaults documented, constraints (min/max, pattern, format) that validation enforces server-side regardless. Output schemas and structured content let hosts and models consume results reliably instead of parsing prose; include stable IDs, status and error shapes. Annotations: `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint` — hints, not guarantees; hosts may auto-approve read-only tools and gate destructive ones, but servers must still enforce authorisation, and hosts must not treat a server's self-declared read-only claim as proof for untrusted servers. Error design: return actionable errors (what failed, what to change) as tool results the model can react to, distinguishing user errors, permission denials and transient failures. Versioning: changing schemas/descriptions changes model behaviour; diff tool lists in CI and re-run tool-selection evals. Measure with eval sets: given tasks, does the model pick the right tool with right arguments first try?

```
tool = { name, description (use when / not when), inputSchema, outputSchema?,
         annotations: { readOnlyHint, destructiveHint, idempotentHint, openWorldHint } }
eval: tool-selection accuracy, argument validity, task success, approval appropriateness
```

Exercise: A/B two tool descriptions and measure selection accuracy on an eval set before shipping either.

## Diagram

```text
  MCP tool schema design:
  name: verb_object (search_tickets, create_refund)
  description: when to use, when NOT to, side effects
  inputSchema: typed, constrained (limit<=50), required minimal
  annotations: readOnlyHint, destructiveHint, idempotentHint,
               openWorldHint -- hints for host approval policy
  output: structured + compact; errors teach the retry
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a server exposes `query` (runs SQL) and `search_docs` with vague descriptions; the model sends documentation questions to SQL and vice versa, selection accuracy 71% on a 200-task eval. Redesign: rename to `run_analytics_sql` and `search_product_docs`, descriptions state boundaries explicitly ("use for metrics over warehouse tables; not for product documentation"), SQL tool gets read-only annotation plus server-side read-only enforcement, inputs gain enums for common metrics and a required `limit` with default 100, outputs return structured rows plus row count. Selection accuracy rises to 93% hypothetically, argument errors halve, and the host auto-approves doc search while gating SQL that touches sensitive tables. No model change — pure contract design.

Documentation generated from tool definitions keeps humans and models aligned: publish the same descriptions and schemas developers review, with examples of successful calls and common errors. Collect model failure traces where tool choice or arguments went wrong and treat them as schema bug reports. Small wording changes can shift selection accuracy several points, so version descriptions and re-run evals even for 'cosmetic' edits.

## Comparisons & trade-offs
| Element | Weak design | Strong design |
|---|---|---|
| Name | `process`, `handle_data` | `create_refund`, `search_tickets` |
| Description | Marketing copy | Use-when / not-when, side effects, formats |
| Inputs | Free strings, all required | Enums, defaults, constraints, examples |
| Outputs | Prose blob | Structured content + output schema + IDs |
| Annotations | Absent or dishonest | Accurate hints hosts can policy on |
| Errors | "Failed" | Actionable, classified, model-recoverable |

## Failure modes & traps
Overlapping tools with near-identical descriptions, guaranteeing selection errors. Descriptions containing instructions that manipulate the model beyond the tool's purpose — tool poisoning by the author. Annotations lying (destructive tool marked read-only) and hosts trusting them for untrusted servers. Schemas so permissive that validation never catches bad arguments, or so strict the model cannot comply. Output prose that downstream steps must regex-parse. Silent schema changes breaking hosts and evals.

## Interview follow-ups
**Q: How do you improve tool-selection accuracy?** A: Distinct names, boundary-stating descriptions, fewer overlapping tools, eval sets measuring selection and argument quality, iterate like prompts.
**Q: Are annotations trustworthy?** A: They are hints for host UX/policy; enforcement stays server-side, and untrusted servers' claims need verification.
**Q: What belongs in a description?** A: Purpose, use-when/not-when versus siblings, side effects, input formats/units, and limits.
**Q: Why output schemas?** A: Structured content enables reliable chaining, host rendering and validation instead of prose parsing.
**Q: How do you version tool changes?** A: Tool-list diffs in CI, selection evals re-run, staged rollout, host notification of breaking schema changes.

## Cheat sheet
- Names verb-noun and distinct; descriptions state boundaries vs siblings.
- Enums, defaults, constraints and examples in input schemas; validate server-side.
- Structured outputs with IDs and classified, actionable errors.
- Annotations are hints for approval UX; enforcement is server-side.
- Measure selection/argument accuracy; diff tool lists on every change.
