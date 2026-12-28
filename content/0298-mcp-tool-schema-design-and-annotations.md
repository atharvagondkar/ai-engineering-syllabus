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

## Deep dive — derivations, edge cases and decision rules

Tool selection is a classification problem, and its difficulty scales combinatorially. With $T$ tools in the catalogue, there are $\binom{T}{2}$ pairs that could be confused with each other; doubling the catalogue roughly quadruples the confusion surface while only doubling the token cost of definitions. That is why description quality matters more as servers accumulate: each description must discriminate its tool from its nearest neighbours, not merely describe it in isolation. The highest-value sentence in a description is usually the negative one — "not for product documentation; use `search_product_docs` instead" — because it directly attacks the dominant confusion pair. Evals should therefore report a confusion matrix, not just top-line accuracy, so authors can see which pair to disambiguate next:

$$
\text{confusion pairs}=\binom{T}{2}=\frac{T(T-1)}{2}, \qquad \text{definition cost per turn}=T\times d\ \text{tokens}
$$

Schema design has a similar measurable structure. Every required field is a chance for the model to omit or hallucinate a value; every free-text field where an enum would do is a chance for a near-miss string the server must reject. Constraining inputs — enums, patterns, numeric bounds, defaults for the common case — converts model errors into either impossible or recoverable. Output design completes the contract: structured content with stable identifiers lets the next step chain without re-parsing prose, and error messages that name the offending argument and the acceptable range turn a failed call into a corrected retry instead of a loop.

Consider a hypothetical operations server grown to $T=48$ tools averaging $d=160$ definition tokens: the catalogue costs 7,680 tokens per turn and presents $\binom{48}{2}=1{,}128$ confusion pairs. An eval of 300 tasks shows 88% selection accuracy, with most errors concentrated in three pairs. Sensitivity check: merging or retiring 12 rarely used tools cuts the catalogue to 36 tools, definition cost to 5,760 tokens, and confusion pairs to 630 — a 44% reduction in confusion surface from a 25% reduction in tools. Alternatively, rewriting just the six descriptions involved in the top confusion pairs, adding explicit not-when boundaries, might lift accuracy several points at zero token cost. The quantitative lesson is to spend effort where the confusion matrix points, and to treat tool count itself as a cost centre with quadratic side effects.

Edge cases: annotations that lie, whether through sloppiness or malice, poison host policy — a destructive tool marked read-only may be auto-approved, so hosts should treat annotations from untrusted servers as claims to verify, and servers must enforce safety regardless of their own hints. Schemas with `additionalProperties` left open invite the model to invent parameters that are silently ignored, masking misunderstandings. Defaults that differ between description text and server behaviour teach the model wrong expectations. Renaming a tool breaks prompts, evals and user habits simultaneously; treat renames as breaking API changes with a deprecation window. Very long descriptions crowd out siblings and can contain instructions that manipulate the model beyond the tool's purpose, which is tool poisoning by the author.

Decision rules: if two tools are confused in more than about 2% of eval tasks, then rewrite both descriptions with mutual boundaries or merge the tools. If a field has fewer than roughly twenty legitimate values, then make it an enum. If a tool is destructive or irreversible, then annotate it honestly and require host approval, whatever the selection evals say. If catalogue definitions exceed about 10% of the context window, then prune, merge or load tools per task. If a schema or description changes, then diff the tool list in CI and re-run selection evals before release, including for supposedly cosmetic edits.

Finally, treat tool definitions as published API documentation for two audiences at once: the model selecting among them today, and the human reviewer deciding whether the server's capabilities are acceptable. A description that is precise enough for the model is usually precise enough for the reviewer, and vagueness that frustrates one should alarm the other. Publishing the same definitions in developer docs keeps both audiences reading a single contract instead of drifting copies.

### Sources
- [MCP specification: Tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)
- [JSON Schema Validation specification](https://json-schema.org/draft/2020-12/json-schema-validation)

## Cheat sheet
- Names verb-noun and distinct; descriptions state boundaries vs siblings.
- Enums, defaults, constraints and examples in input schemas; validate server-side.
- Structured outputs with IDs and classified, actionable errors.
- Annotations are hints for approval UX; enforcement is server-side.
- Measure selection/argument accuracy; diff tool lists on every change.
