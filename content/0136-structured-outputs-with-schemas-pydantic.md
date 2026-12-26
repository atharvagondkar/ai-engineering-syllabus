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
