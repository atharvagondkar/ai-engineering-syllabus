---
title: Building MCP servers
group: Latest — Dec 2026 update
order: 238
---
# Building MCP servers

> L2. Protocols: MCP, A2A, AG-UI (2026)

## Definition

Building an MCP server means exposing a system — database, SaaS API, internal service — as tools, resources, and prompts that any MCP host can use, with contracts tight enough that a model can call them correctly and safely. The craft is mostly API design for a non-human caller: schemas that prevent invalid calls, descriptions that prevent wrong-tool selection, errors that teach recovery, and authorisation that assumes the caller may be manipulated.

## Intuition

Your server's users are models reading your tool descriptions in a crowded context window, choosing among possibly hundreds of tools from many servers. They do not read your README. Everything they know is the name, description, and schema. A server with three well-described, narrowly-scoped tools outperforms one with thirty overlapping CRUD endpoints, because selection accuracy and argument correctness — not capability count — decide task success.

## How it works / Formal theory

Design steps: (1) Choose primitives: actions → tools, readable data → resources, reusable workflows → prompts. (2) Scope tools around tasks, not tables: `search_customers(query, limit)` beats `run_sql`. (3) Write schemas with constraints — enums, min/max, required fields, `additionalProperties: false` — so invalid calls fail validation before execution. (4) Annotate honestly: readOnlyHint, destructiveHint, idempotentHint, openWorldHint. (5) Return structured output plus a compact text rendering; cap sizes, paginate lists with cursors. (6) Errors: distinguish protocol errors from tool execution errors (`isError: true` with a message the model can act on: what failed, what to change). (7) Auth and limits: OAuth for remote, per-user scoping, rate limits, audit log of every call with caller identity.

```python
@mcp.tool()
def search_orders(customer_id: str, status: Literal["open","shipped","all"]="open",
                  limit: int = 20) -> dict:
    """Search orders for one customer. Use for order status questions.
    Returns at most `limit` (max 100) orders, newest first."""
    if not (1 <= limit <= 100): raise ToolError("limit must be 1..100")
    rows = db.query(customer_id=customer_id, status=status, limit=limit)
    return {"orders": rows, "truncated": len(rows) == limit}
```

Idempotency for writes: accept an idempotency key argument (or derive from caller + arguments) so model retries do not double-create. Least privilege: the server's credentials should be scoped to what its tools need — a read-only reporting server must not hold admin database credentials because the model might be talked into using them. Timeouts on every downstream call; a hung tool hangs the agent loop. Versioning: tool names and schemas are a public API — breaking changes need new names or a compatibility window, because hosts and prompts in the wild depend on them.

## Diagram

```text
  building an MCP server:
  define tools (schema, annotations) + resources + prompts
        |
        v
  [server: validate args, authZ per call, structured errors]
        |  stdio (local) or Streamable HTTP (remote, OAuth)
        v
  test: inspector + conformance + hostile inputs; version + pin
  treat tool descriptions as API docs the model reads literally
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example

Hypothetical: wrapping an internal billing system. First attempt exposes `query_billing(sql)` — flexible, terrifying: model writes a full-table scan, another call deletes via injected SQL. Redesign: `get_invoice(invoice_id)`, `list_invoices(customer_id, status, cursor)`, `request_refund(invoice_id, amount, reason)` where refund requires amount ≤ invoice total, creates a pending approval rather than moving money, and is idempotent on (invoice_id, amount, reason-hash). Read tools annotated read-only so hosts auto-approve; refund annotated destructive so hosts prompt. Audit log records caller, arguments, result for every call. Eval: 60 golden prompts measuring tool selection and argument accuracy — 94% after description tightening ("Use list_invoices for 'show me…' questions; get_invoice only when an invoice id is known"), up from 78% with overlapping descriptions.

## Comparisons & trade-offs

| Design choice | Upside | Downside | Guidance |
|---|---|---|---|
| Few task-shaped tools | Selection accuracy, safety | Less flexible | Default; add tools from failure data |
| Generic query/SQL tool | Covers everything | Injection, scans, data leakage | Avoid; if needed, read-only + row limits |
| Rich descriptions with examples | Fewer wrong calls | Context cost per tool | Worth it; keep under ~100 words |
| Structured output + schema | Parseable, testable | More design work | Always for data-returning tools |
| Server-side pagination/caps | Protects context window | Model may miss tail data | Return truncated flag + cursor |
| Approval-gated writes | Safety on destructive ops | Friction | Gate by annotation + host policy |
| stdio local server | Simple, no auth plumbing | Runs with user privileges | Reviewed code only, pinned versions |
| Remote HTTP server | Central, multi-user, OAuth | Ops burden | For shared/team systems |

## Failure modes & traps

- CRUD sprawl: create/read/update/delete for every table, 60 tools, model picks wrong ones. Design around the ten tasks users actually ask for.
- Descriptions that describe implementation ("calls GET /v2/orders") instead of when to use the tool and what it returns.
- Unbounded results: returning 5,000 rows into context. Cap, paginate, and say so in the result.
- Errors as stack traces or bare "failed": the model retries identically. Return actionable messages with the constraint that was violated.
- Server credentials broader than tool scope; one manipulated call becomes a breach. Scope down, split read/write servers if needed.
- No audit log: when a bad call happens, you cannot reconstruct who/what/when. Log caller, tool, arguments (redacted), outcome.
- Breaking schema changes shipped silently; hosts cache tool lists and prompts assume shapes. Version deliberately.

## Interview follow-ups

**Q1. How many tools should a server expose?** As few as cover the real tasks — often 3–12. Each added tool taxes selection accuracy and context. Grow from observed failures, not imagined completeness.

**Q2. How do you make writes safe against model retries?** Idempotency keys, state checks before mutation (refund only if not already refunded), approval gates for destructive operations, and audit logs.

**Q3. Tool error vs protocol error?** Tool execution errors return `isError` content the model reads and can recover from; protocol errors are for malformed requests the model cannot fix. Most domain failures should be the former, with guidance.

**Q4. How do you test an MCP server?** Schema/contract tests, conformance suite, golden-prompt evals for selection and argument accuracy across at least two hosts/models, and load/timeout tests on downstream dependencies.

**Q5. Local stdio or remote HTTP for a team tool?** Remote HTTP with OAuth when shared, audited, or holding sensitive credentials; stdio when it must touch local files/processes. Never distribute a stdio server that bundles shared secrets.

## Deep dive — derivations, edge cases and decision rules

Tool design is interface design for a probabilistic caller. Each additional tool competes for selection, and each ambiguous description raises the chance that a neighbouring tool is chosen. A useful mental model treats selection accuracy as falling with catalogue size and description overlap; if pairwise confusion between similar tools occurs with small probability $\epsilon$, then expected confusions grow roughly with the number of similar pairs, on the order of

$$E[\text{confusions}] \propto \binom{n}{2}\epsilon$$

for $n$ tools in a family. The quadratic term is why CRUD sprawl hurts disproportionately: adding the fortieth table-shaped tool does not add one unit of confusion, it adds thirty-nine new pairwise boundaries the model must keep straight. Task-shaped tools shrink $n$ and make boundaries semantic, such as searching versus fetching by known identifier, which descriptions can state crisply and evaluations can measure.

Schemas are the second line of defence. Enums, ranges, required fields, format constraints and closed objects convert whole classes of model error into validation failures before execution. Error messages then become teaching signals: naming the violated constraint and the acceptable alternative lets the model repair in one step, whereas a bare failure invites identical retries. Results need equal discipline, with structured content for machines, a compact rendering for context, pagination cursors for lists, and explicit truncation flags so absence of evidence is not mistaken for evidence of absence.

Imagine a hypothetical inventory server initially exposing 46 tools across tables and actions. Golden-prompt selection accuracy sits at 79%, with most errors among near-identical lookup tools. Consolidating to 13 task-shaped tools, tightening descriptions with when-to-use and when-not-to-use clauses, and adding schema constraints raises selection to 93% in this scenario. Sensitivity check: if catalogue growth later adds 20 specialised tools without removing old ones, pairwise boundaries jump from $\binom{13}{2}=78$ to $\binom{33}{2}=528$, nearly sevenfold, and selection would be expected to sag unless filtering by task context hides irrelevant families. If instead descriptions alone are polished while all 46 tools remain, gains plateau because the model still arbitrates among redundant options under time and context pressure.

Implementation traps include tools that mirror internal endpoints rather than user intents, arguments accepting free-form filters that smuggle in query languages, and write tools whose idempotency depends on the model remembering a key. Returning database rows verbatim leaks fields nobody intended to expose. Timeouts without partial-result semantics leave the model unsure whether an action happened. Audit logs that record tool names but not caller, arguments hash and outcome cannot reconstruct incidents. Versioning tools in place silently breaks hosts whose prompts and evaluations assumed prior behaviour.

Apply builder's thresholds. If two tools are confused in over 3% of golden prompts, then merge them, rename around the distinguishing condition, or state that condition first in both descriptions. If a list tool can return more than about 50 items, then paginate by default and cap page size server-side. If a write is not idempotent by construction, then add a deterministic key or an approval step before exposing it. If validation errors exceed 5% of calls, then strengthen schemas and examples rather than blaming the model. If a new tool cannot name the user task it serves in one sentence, then do not ship it; catalogue restraint is a feature.

### Sources
- Model Context Protocol, Tools Specification: https://modelcontextprotocol.io/specification/2025-06-18/server/tools
- JSON Schema Specification: https://json-schema.org/specification

## Cheat sheet

- Task-shaped tools, tight schemas (enums, bounds, no extra props), honest annotations.
- Descriptions say when to use, what returns, limits — models read nothing else.
- Cap and paginate results; structured output; actionable `isError` messages.
- Idempotent writes, least-privilege credentials, rate limits, audit every call.
- Tool schemas are a public API: version changes, eval selection accuracy.
