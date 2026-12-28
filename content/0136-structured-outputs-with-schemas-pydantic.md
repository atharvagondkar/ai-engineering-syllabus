---
title: Structured outputs with schemas/Pydantic
group: TRACK C — AI Engineering (builder track)
order: 136
---
# Structured outputs with schemas/Pydantic

> C4. LLM application engineering [P1/L3]

## Definition
Structured outputs constrain a language model's response to a defined schema — typically JSON matching a Pydantic model — so downstream code can parse, validate, and act on it reliably. Mechanisms range from prompt instructions and JSON mode, through provider-enforced schema modes using constrained decoding, to function/tool calling where arguments follow a schema. Pydantic supplies the schema definition, validation, and typed objects in Python.

## Intuition
Free text is a terrible interface between software components. “The customer seems unhappy, maybe escalate” cannot drive a workflow; `{"sentiment": "negative", "escalate": true, "confidence": 0.82}` can. Structured output moves the model from author to component: its job is filling fields correctly, and the schema defines the contract. The engineering then shifts to schema design — field names, types, enums, and optionality — because the schema is effectively a prompt the model must satisfy.

## How it works / Formal theory
A Pydantic `BaseModel` declares fields with types, constraints, defaults, and descriptions; its JSON Schema is sent to the provider. In strict schema modes, the provider constrains token generation toward the schema grammar; exact guarantees and supported schema features are provider-dependent — verify current provider docs. In looser modes, the model attempts JSON and the client validates, retrying with the validation error fed back. Validation layers: syntactic (valid JSON), schema (types, required fields, enum values), semantic (dates parse, totals reconcile, IDs exist), and policy (values within allowed ranges). Design principles: prefer enums over free strings for categories, flat structures over deep nesting, explicit nullable fields over omitted ones, and field descriptions that teach the model what belongs there. Numeric constraints and string patterns in the schema help only if the provider enforces them; client validation remains mandatory.

## Diagram

```text
+----------------------------+
| Pydantic schema            |
+----------------------------+
               |
               v
+----------------------------+
| Provider strict mode       |
+----------------------------+
               |
               v
+----------------------------+
| Generated JSON             |
+----------------------------+
               |
               v
+----------------------------+
| Validate + semantic checks |
+----------------------------+
               |
               v
+----------------------------+
| Typed object               |
+----------------------------+
```

## Worked example
Hypothetical: extracting invoice fields — vendor, invoice number, date, line items, total, currency — from OCR text. Prompt-only JSON parses successfully 91% of the time and matches schema 84%. Provider strict-schema mode reaches 100% parse and schema validity, but semantic checks still catch 3.1% of invoices where line items do not sum to the total and 1.2% where the date is impossible. Those route to human review with the discrepancy highlighted. The lesson: schema enforcement solves syntax, not truth; reconciliation rules solve a different layer and both are needed.

## Comparisons & trade-offs
| Method | Strength | Weakness | Use when |
|---|---|---|---|
| Prompt asks for JSON | Works anywhere | Parse failures, drift | Prototypes only |
| JSON mode | Valid JSON intended (provider-dependent) | No schema guarantee | Simple shapes, tolerant consumers |
| Strict schema mode | Grammar-enforced structure | Provider support varies, schema subset limits | Production extraction/classification |
| Tool/function calling | Natural for actions, typed args | Model may not call or may hallucinate args | Agent actions, API invocation |
| Client validation + retry | Catches semantic errors, portable | Extra latency/cost on retries | Always, as the final layer |
| Regex/grammar constrained decoding (local) | Full control self-hosted | Setup complexity | Open-weight deployments |

## Failure modes & traps
- **Schema too clever:** deeply nested optional structures confuse models; flatten and simplify.
- **Free-text category fields** producing “Negative”, “negative ”, and “NEG” as distinct values; use enums.
- **Trusting schema validity as correctness:** a well-formed hallucinated invoice number passes every structural check.
- **No retry budget:** infinite validation loops burn tokens; cap attempts and route to fallback or human review.
- **Descriptions omitted:** field names alone under-specify meaning; descriptions are instructions to the model.
- **Version drift:** schema changes without versioning break stored outputs and downstream consumers; version the contract.

## Interview follow-ups
**Q1: JSON mode versus strict schema mode?** JSON mode aims for parseable JSON; strict mode enforces your schema via constrained decoding where supported — verify current provider docs and validate client-side regardless.
**Q2: How do you handle validation failures?** Retry with the error message appended, cap attempts, then fall back to a safe default or human queue; log failure rates by field.
**Q3: Schema design tips for extraction?** Enums for categories, explicit nulls, flat nesting, descriptive field documentation, and separate confidence or evidence fields where useful.
**Q4: Does structured output reduce hallucination?** It reduces format errors, not factual ones; semantic validation and source grounding remain necessary.
**Q5: Pydantic's role beyond schema generation?** Runtime validation, type coercion rules, serialisation, and a single source of truth shared by API, storage, and prompts.

## Deep dive — derivations, edge cases and decision rules

**Mechanism: constrained decoding renormalises the distribution.** A language model produces logits $z_i$ over its vocabulary; ordinary sampling uses $p_i = e^{z_i}/\sum_j e^{z_j}$. Schema-constrained decoding computes, at each position, the set $A$ of tokens that keep the partial output a valid prefix of some schema-conforming document, masks everything else, and renormalises:

$$p'_i = \frac{e^{z_i}}{\sum_{j \in A} e^{z_j}} \quad \text{for } i \in A, \qquad p'_i = 0 \text{ otherwise}$$

This guarantees syntactic and schema validity where the provider implements it fully, but notice what it does to semantics: probability mass that wanted to express something outside the schema — an unlisted category, a caveat, a missing value — is forcibly redistributed among allowed tokens. The model does not become more truthful; it becomes unable to say "none of the above" unless the schema provides that escape. Pydantic's role is the contract layer around this: one model definition generates the JSON Schema sent to the provider, validates what returns, and gives typed objects to the rest of the codebase. Validation then has layers with different owners — syntax and schema can be enforced by decoding, but semantic rules (totals reconcile, dates are possible, referenced IDs exist) and policy rules (amounts within authority) can only be checked by your code after generation.

**Second worked example (hypothetical).** A ticket-triage extractor processes 100,000 tickets monthly. Prompt-only JSON is schema-valid on the first attempt 92% of the time; one retry with the validation error appended succeeds for 75% of failures, giving overall validity of $92\% + 8\% \times 75\% = 98\%$, leaving 2,000 tickets for human handling at $1.50 each, or $3,000. Expected model calls are 1.08 per ticket; at $0.02 per call that is $2,160, for a total of $5,160. A strict-schema mode at $0.025 per call costs $2,500 with no syntax retries, but semantic checks still route 1% to humans, adding $1,500, for $4,000 total — strict wins. Sensitivity: if human handling costs only $0.50, prompt-only totals $2,160 + $1,000 = $3,160 against strict at $2,500 + $500 = $3,000, nearly a tie decided by latency and complexity instead. If first-attempt validity drops to 80% on messier input, prompt-only validity after retry is $80\% + 20\% \times 75\% = 95\%$, human cost rises to $7,500, and strict mode wins decisively. The crossover depends on failure rate and human cost, both measurable before committing.

**Edge cases and failure modes.** Enums without an "other" or "unknown" value force confident misclassification of novel cases. Nullable fields omitted versus explicitly null mean different things to downstream code; decide and enforce one. Pydantic coercion can silently destroy information — an identifier "00123" coerced to integer 123 no longer matches the source system. Providers support different subsets of JSON Schema, and unsupported keywords such as some numeric bounds or patterns may be ignored rather than rejected, so client validation remains mandatory. Deeply nested or recursive schemas raise failure rates and latency. Field order matters: asking for a conclusion before the evidence fields denies the model its own reasoning in the output. Very large schemas consume prompt tokens on every request and dilute attention from the actual input.

**Decision rules.** Use strict schema mode where available for machine-consumed output, and validate client-side regardless — trust is not a layer. Design schemas flat, with enums for categories plus an explicit escape value, explicit nulls for genuinely optional data, and evidence or confidence fields only if something downstream acts on them. Put reasoning or evidence fields before verdict fields. Cap retries at one or two with the error fed back, then route to a human queue or safe default; log failure rate by field to find schema defects. Measure semantic-check failure separately from schema failure — if semantic failures exceed roughly 2%, the problem is grounding or schema design, not formatting. Version the schema with the prompt, since changing either changes behaviour.

### Sources
- [Pydantic documentation](https://docs.pydantic.dev/latest/)
- [JSON Schema specification](https://json-schema.org/specification)

## Cheat sheet
- Schema is a contract: enums, flat structures, explicit nulls, rich descriptions.
- Strict modes guarantee shape, never truth.
- Validate in layers: syntax, schema, semantics, policy.
- Retry with error feedback, capped; route persistent failures to humans.
- Version schemas like APIs.
- Measure field-level accuracy, not just parse success.

## Practical checklist
Build an evaluation set of representative inputs with known correct extractions, and score per-field precision and recall before launch. Include adversarial inputs: missing fields, ambiguous values, documents in other languages, and text that tries to inject instructions. Log raw model output beside validated objects so schema or prompt changes can be replayed against history. Decide in advance which fields may be null, which trigger human review, and which block downstream automation entirely.

Structured output is also an observability gift: field-level failure rates show exactly where prompts, schemas, or source documents need work.
Measure those rates continuously, by schema version and document type, rather than discovering breakage from downstream complaints.
