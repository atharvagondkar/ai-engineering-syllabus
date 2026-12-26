---
title: Tool design (contracts, schemas, idempotency, error handling, least privilege)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 68
---
# Tool design (contracts, schemas, idempotency, error handling, least privilege)

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
Tool design defines the interface through which models act on systems: function contracts with typed schemas, clear descriptions, idempotency guarantees, structured error handling, and least-privilege permissions. Well-designed tools are safe for a probabilistic caller: narrow in scope, explicit about side effects, forgiving of malformed input through validation, and informative when they fail.

## Intuition
Design tools as if the caller is a smart but occasionally confused intern with no memory: label everything, constrain choices, make dangerous actions require confirmation, and ensure pressing the same button twice does not charge the customer twice. The model supplies judgement; the tool supplies guardrails.

## How it works / Formal theory
Each tool declares name, purpose, parameters with types, enums, required fields, and examples; descriptions state when to use it and when not to, since model tool selection is driven by description quality. Read tools and write tools are separated, with writes requiring confirmation and idempotency keys so retries are safe. Errors return structured, actionable information — error class, what was wrong, valid alternatives — enabling model recovery instead of blind retries.

```
contract: {name, description, params schema, returns schema, side_effects, auth scope}
idempotency: same key + same params -> same result, no duplicate side effect
least privilege: per-tool credentials scoped to minimal data/actions, user-context bound
```

Tool granularity matters: too many overlapping tools confuse selection; too few mega-tools with mode flags invite parameter errors. A practical range is a focused set per agent, with namespaced groups and routing when the catalogue grows. Return values should be projected to what the model needs next, with pagination for large results.

## Diagram

```text
+---------------------------+
| Tool contract + schema    |
+---------------------------+
              |
              v
+---------------------------+
| Validate arguments        |
+---------------------------+
              |
              v
+---------------------------+
| Idempotency key           |
+---------------------------+
              |
              v
+---------------------------+
| Execute least-privilege   |
+---------------------------+
              |
              v
+---------------------------+
| Structured result / error |
+---------------------------+
```

## Worked example
Hypothetical: a refunds tool originally accepts free-text amount and reason, executes immediately, and returns "error" on failure. Incidents: duplicate refunds on retry, wrong-currency amounts, silent failures. Redesign: typed parameters (amount in minor units, currency enum, order ID validated), idempotency key required, amounts above a threshold require human approval, dry-run mode returns the exact effect for confirmation, errors specify cause and remedy. Duplicate refunds drop to zero and model recovery from errors becomes routine. None of this required a better model.

## Comparisons & trade-offs
| Design choice | Benefit | Cost |
|---|---|---|
| Narrow typed tools | Fewer parameter errors | More tools to maintain |
| Enums over free text | Constrained, validatable | Schema updates for new values |
| Idempotency keys | Safe retries | Storage, key management |
| Dry-run/confirmation | Prevents bad writes | Extra interaction step |
| Rich error messages | Model self-recovery | Design effort per tool |
| Projected returns | Context efficiency | May omit needed detail |

## Failure modes & traps
- Write tools with no confirmation, idempotency, or audit trail.
- Descriptions that overlap, so the model picks the wrong tool confidently.
- Free-text parameters where enums or IDs belong.
- Errors as bare codes or stack traces the model cannot act on.
- Over-privileged credentials shared across users and tools.
- Huge unpaginated returns flooding context.
- Tool behaviour changed without versioning, breaking agent evals silently.

## Practical playbook
Write tool descriptions as user documentation for the model: purpose, when to use, when not to, parameter meanings, and one example call. Validate parameters server-side regardless of schema, because model output is untrusted input. Classify tools by risk — read, reversible write, irreversible write, financial — and attach controls per class: approval thresholds, rate limits, audit logging, and kill switches. Test tools with adversarial model behaviour: malformed parameters, repeated calls, out-of-scope requests, and injection through returned data. Version tools and run agent eval suites on changes, since description edits alone can shift selection behaviour. Monitor tool-level metrics: call volume, error classes, retry rates, and approval outcomes, reviewing the top error classes as design feedback.

Keep a tool registry with owners and deprecation policy as the catalogue grows across teams; unowned tools become unpatched attack surface.

Documentation and ownership complete the picture: every tool needs an owner, an SLA, example calls, and a changelog, discoverable in a registry that agent builders actually consult. Deprecate tools with notice periods and usage telemetry so removals do not break running agents silently. Treat tool descriptions as prompts under version control with review, because a careless description edit can reroute model behaviour across every agent using that tool. The registry is where tool governance becomes real rather than aspirational.

Sandboxing completes tool safety for code-executing or browsing tools: isolated environments, network egress controls, and resource limits ensure a confused or manipulated model cannot reach internal systems or exfiltrate data through tool channels.

## Interview follow-ups
**Q1: Idempotency why?** Retries are inevitable; same key must not duplicate side effects like payments or refunds.
**Q2: Least privilege in tools?** Per-tool scoped credentials bound to user context, minimal data and actions.
**Q3: Error design for models?** Structured, actionable errors naming the problem and valid alternatives, enabling recovery.
**Q4: Tool granularity?** Focused tools with distinct descriptions; too many overlapping tools degrade selection.
**Q5: Write-tool controls?** Confirmation with exact parameters, thresholds for approval, audit logs, dry-run.

## Cheat sheet
- Typed schemas, enums, examples; descriptions drive selection.
- Separate read/write; writes get confirmation + idempotency keys.
- Structured actionable errors; projected, paginated returns.
- Least-privilege per-tool credentials, user-bound.
- Version tools; eval agent behaviour on changes.
