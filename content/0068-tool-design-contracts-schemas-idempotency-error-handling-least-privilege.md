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

## Deep dive — derivations, edge cases and decision rules

Idempotency is the property that applying an operation twice equals applying it once: for state transition $f$,

$$f(f(s)) = f(s).$$ Distributed execution makes this necessary rather than nice, because networks deliver at-least-once semantics in practice — a timeout leaves the caller unsure whether the request landed, so retries are mandatory, and only deduplication converts at-least-once delivery plus retries into effectively-once effect. The mechanism is a key scoped to (caller, operation) stored atomically with the result: the first request executes and records its outcome under the key; a retry with the same key returns the recorded outcome without re-executing. Two details decide correctness. The key must be bound to a hash of the parameters, so reusing a key with different arguments is an error rather than a silent replay of the wrong operation. And the check-and-record must be atomic with the side effect, or two concurrent retries can both pass the "not seen" check and both execute — the race that naive implementations ship.

Schema design has an information-theoretic reading: every constraint shrinks the space of expressible calls. A free-text currency field admits unbounded strings, of which three-letter ISO codes are a vanishing fraction; an enum of supported currencies admits only valid values, so constrained decoding can guarantee syntactic validity and validation only has to check semantics. The same logic favours IDs over names (names collide and change), minor units over floats for money (no rounding ambiguity), and explicit units in field names (`timeout_ms`, not `timeout`). Error design completes the contract: a useful error partitions failures into retryable (rate limit, transient 5xx), fixable-by-model (invalid enum value, missing field, with the valid alternatives listed), and terminal (permission denied, not found), because each class demands a different loop behaviour — backoff, corrected retry, or escalation — and a bare "error" forces the model to guess which.

**Second worked example (hypothetical).** A refunds tool processes 50,000 calls a day; 2% time out ambiguously, i.e. 1,000 calls where the caller cannot tell whether the refund landed. If half of those actually executed and the agent retries all of them without idempotency keys, roughly 500 duplicate refunds a day result — at an average refund of $\$40$, $\$20{,}000$ daily in double payments plus support load. With keys retained 24 hours and parameter hashing, duplicates fall to zero and the cost is storing 50,000 small records a day. Approval-threshold sensitivity: suppose amounts above $T$ need human approval, approval takes 4 minutes of staff time at $\$30$/hour ($\$2$), and the model's error rate on large refunds is 1% with average loss $\$400$ when wrong. Expected loss per unapproved large refund is $\$4$, exceeding the $\$2$ approval cost, so gating pays; if error rate were 0.2%, expected loss $\$0.80$ would argue for raising $T$ until the marginal refund's expected loss equals approval cost. Thresholds should be derived this way, per tool, and revisited as measured error rates move.

Edge cases: key expiry shorter than the retry horizon reopens the duplicate window, so retention must exceed maximum client retry duration plus clock skew. Keys generated per attempt instead of per logical operation defeat the mechanism entirely — the key must be minted once when the intent is formed and reused across retries, ideally derived from a business identifier like the order-plus-refund-reason. Adding an enum value is a breaking change for agents whose prompts enumerate the old set; version schemas and run selection evals on change. Least privilege has a blast-radius reading: a read-only tool compromised by injection leaks data, but a write tool with broad credentials converts injection into action, so scope credentials per tool and per user, and never let one tool's token call another's API. Pagination cursors must be opaque and stable under concurrent writes, or the model will assemble answers from overlapping pages.

Decision rules: classify every tool as read, reversible write, irreversible write, or financial, and attach controls by class — idempotency keys and confirmation for all writes, approval thresholds derived from expected-loss arithmetic for financial tools, audit logging everywhere. Require enums, IDs, and unit-suffixed fields wherever the domain allows; validate server-side regardless of schema promises. Return projected, paginated results with explicit truncation flags. Monitor per-tool error classes and retry rates as design feedback: a fixable-by-model error dominating volume means the schema or description is wrong, not that the model is careless.

### Sources

- Stripe, "Idempotent requests" API reference — https://docs.stripe.com/api/idempotent_requests?lang=java
- JSON Schema project, specification — https://json-schema.org/specification

## Cheat sheet
- Typed schemas, enums, examples; descriptions drive selection.
- Separate read/write; writes get confirmation + idempotency keys.
- Structured actionable errors; projected, paginated returns.
- Least-privilege per-tool credentials, user-bound.
- Version tools; eval agent behaviour on changes.
