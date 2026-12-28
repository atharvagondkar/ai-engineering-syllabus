---
title: Structured outputs and JSON mode
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 36
---
# Structured outputs and JSON mode

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
Structured outputs constrain LLM generation to a specified schema (typically JSON Schema): fields, types, enums, required keys. JSON mode is intended to return syntactically valid JSON and schema-constrained decoding to enforce schema conformance; exact guarantees are provider- and mode-dependent, so verify current provider docs and still validate client-side. This turns free-text generation into a typed interface other software can consume safely.

## Intuition
Free text is for humans; systems need contracts. Asking a model nicely to "return JSON" mostly works until it doesn't — markdown fences, trailing commas, missing fields, numbers as strings — at 3 a.m. in production. Constrained decoding enforces the contract during generation by masking tokens that would violate the grammar/schema.

## How it works / Formal theory
Mechanisms: (1) Prompt-only: instructions + examples, parse + repair + retry. (2) JSON mode: decoder constrained to valid JSON syntax. (3) Schema-constrained decoding: finite-state/grammar compilation of JSON Schema; at each step, logits of tokens that cannot lead to valid completion are masked to −∞. (4) Function/tool calling schemas for action arguments. Validation layers remain essential: schema-valid ≠ semantically correct (amount can be valid number, wrong value). Design schemas: flat over deeply nested, enums for categorical fields, explicit null/unknown options to avoid forced fabrication, descriptions per field guiding extraction, versioned schemas with backward-compatibility rules.
```
Pipeline: generate (constrained) → parse → schema-validate → semantic-validate (ranges, cross-field, DB checks) → accept / repair / retry / escalate
```
Retry strategy: feed validation error back for correction, cap attempts (2–3), fall back to human/default. Measure: schema-valid rate, field accuracy, retry rate, latency/cost overhead. Constrained decoding can slightly affect quality (forcing format tokens) and provider implementations differ in supported schema features (pattern, format, recursion limits) — test exact schemas per provider/model.

Streaming structured output: partial JSON parsing for progressive UI; ensure consumers handle incomplete objects. Security: schema constrains shape, not content safety; string fields can still carry injection payloads for downstream systems — sanitise/parameterise as usual. Confidence fields can be included in schema to route low-confidence extractions to review, provided calibration is checked rather than assumed.

## Diagram

```text
+----------------------------+
| Prompt + JSON Schema       |
+----------------------------+
               |
               v
+----------------------------+
| Constrained generation     |
+----------------------------+
               |
               v
+----------------------------+
| Parse JSON                 |
+----------------------------+
               |
               v
+----------------------------+
| Schema + semantic validate |
+----------------------------+
               |
               v
+----------------------------+
| Accept / repair / retry    |
+----------------------------+
```

## Worked example
Hypothetical: invoice extraction API, fields vendor (string), invoice_date (date), total (number), currency (enum), line_items (array). Prompt-only baseline: valid JSON 94%, schema-valid 89%, field accuracy 92% — 11% requests need repair/retry, p95 latency inflated. Schema-constrained decoding: schema-valid 100%, field accuracy 92.5%, retries only for semantic validation failures (total ≠ sum line items within tolerance: 3% flagged for review). Unknown handling: nullable tax_id with explicit null instead of hallucinated values; null rate monitored as data-quality signal. Schema versioned v3; adding optional field backward-compatible, renaming field requires consumer migration plan.

Schema design quality determines extraction quality: field descriptions act as instructions, examples in schema/prompt anchor formats, and ordering fields logically (identifiers before amounts, evidence before conclusion) can improve accuracy by letting the model reason in a useful sequence. For classification-style fields, enum plus rationale field ordering matters — rationale before label often improves judgement, label before rationale improves parse simplicity; evaluate both. Cost/latency overhead of constrained decoding is usually modest but provider-dependent; measure tokens/second and time-to-first-token with production schemas, especially large enums or deeply nested arrays. Fallback design when provider structured-output service errors: degrade to prompt-only with strict validation and human review, never to unvalidated free text feeding downstream systems.

Contract tests between schema producers and consumers should run in CI with golden payloads, catching breaking changes before deployment rather than in production parse errors.

Log raw model output alongside parsed result during rollout; parse-failure forensics need the original text.

Prefer schemas that mirror downstream domain objects, reducing translation layers where fields get dropped or mistyped.

Include schema version in stored payloads so historical records remain interpretable after evolution.

Test schemas against provider limits early; unsupported keywords fail late otherwise.

Measure field-level accuracy continuously in production via sampled human audit, not only at launch.

Alert on null-rate and retry-rate shifts; they signal upstream format changes.

## Comparisons & trade-offs
| Approach | Guarantee | Cost/complexity | Risk |
|---|---|---|---|
| Prompt-only JSON | None | Minimal | Parse failures, format drift |
| JSON mode | Valid syntax | Low | Schema violations remain |
| Schema-constrained | Schema conformance | Provider/schema limits | Semantic errors untouched |
| Tool/function schema | Argument conformance | Integration design | Wrong tool/values possible |
| Fine-tuned format | High compliance | Training/maintenance | Schema change = retrain |

## Failure modes & traps
Schema-valid treated as correct; forced non-null fields causing fabrication where unknown is truth; over-complex nested schemas degrading extraction quality; enum values missing real-world cases (add other/unknown with review path); numbers/dates as free strings breaking downstream types; retry loops without caps burning cost; schema changes deployed without consumer versioning. Also prompt examples contradicting schema, confusing the model.

## Interview follow-ups
**Q1. JSON mode vs structured outputs?** Syntax validity vs full schema conformance via constrained decoding.
**Q2. Constrained decoding mechanism?** Grammar/state machine masks invalid tokens during generation.
**Q3. Still validate after constrained decoding?** Yes: semantic checks, ranges, cross-field consistency, business rules.
**Q4. Avoid forced fabrication?** Nullable fields, unknown enum, confidence/escalation paths.
**Q5. Schema evolution?** Version, additive optional fields, consumer contract tests, migration windows.

## Deep dive — derivations, edge cases and decision rules

Constrained decoding works by intersecting the model's distribution with a grammar. A JSON Schema is compiled into a finite-state machine or pushdown automaton whose state $s$ tracks what has been emitted — inside a string, expecting a comma, choosing an enum value. At each step the set of admissible next tokens $A(s)$ is computed, and sampling uses the renormalised distribution

$$p'(x \mid s) = \frac{p(x)\, \mathbb{1}[x \in A(s)]}{\sum_{x' \in A(s)} p(x')}$$

equivalently masking inadmissible logits to $-\infty$. Two consequences follow. First, syntactic validity becomes a property of the decoder, not a hope about the model, provided generation completes and the schema features used are actually supported by the provider's compiler. Second, renormalisation distorts the model's preferences: if the model wanted to emit a token the grammar forbids — say, an explanation before the JSON, or a value outside an enum — probability mass is redistributed among allowed tokens, which can push it toward a plausible-looking but wrong allowed value. This is why schema design is semantic design: an enum without an `unknown` or `other` option forces fabrication on out-of-taxonomy inputs, and a required numeric field forces a number even when the document contains none. JSON mode is the weaker cousin: it constrains output to syntactically valid JSON but not to your schema, so fields can still be missing, renamed or mistyped.

**Second worked example (hypothetical).** An invoice extractor has 12 fields. Prompt-only generation yields parseable, schema-valid output 92% of the time; with independent retries the expected number of attempts is $1/0.92 \approx 1.09$, and capping at 3 attempts leaves $0.08^3 \approx 0.05\%$ hard failures — but failures are rarely independent, because the same ambiguous invoice tends to break the same way, so real residual failure is higher and retries mostly add latency. Schema-constrained decoding makes validity near 100% (refusals and truncation aside), shifting the problem to field accuracy. If each field is independently correct with probability 0.98, the whole record is correct with probability $0.98^{12} \approx 78.5\%$; raising per-field accuracy to 0.995 lifts record accuracy to $0.995^{12} \approx 94.2\%$. Sensitivity to field count is the lesson: a 30-field schema at 0.98 per field yields only $0.98^{30} \approx 54.5\%$ fully correct records, so wide schemas need per-field validation, confidence flags, or decomposition into smaller extractions. Cross-field rules — line items summing to the total, end date after start date — cannot be expressed in most schema subsets and belong in a semantic validation layer that can trigger targeted re-extraction of just the offending fields.

Edge cases cluster at the boundaries of the guarantee. Output-token limits truncate mid-object, producing invalid JSON despite constrained decoding; budget output length for the largest valid instance, including long string fields. Refusals and safety interruptions return non-schema payloads by design and need their own branch. Provider schema subsets differ: pattern, format, recursion, numeric bounds and `additionalProperties` support vary, and an unsupported keyword may be silently ignored rather than rejected, so test the exact schema against the exact model. Numbers are treacherous — identifiers with leading zeros must be strings, money needs minor units or decimal handling rather than binary floats, and dates need format validation beyond string type. Streaming consumers must tolerate partial JSON and must not act on a field until its value is closed. Finally, extracted text is untrusted: a field faithfully copied from a malicious document can carry injection payloads into downstream prompts or SQL if consumers treat it as trusted.

Decision rules: (1) use schema-constrained decoding whenever software, not a human, consumes the output, and JSON mode only as a fallback; (2) design schemas flat, with enums plus explicit `unknown`/null options, field descriptions that state units and formats, and versioned changes treated as API changes; (3) always validate client-side in three layers — parse, schema, semantics — and cap repair retries at 2–3 with error feedback; (4) measure schema-valid rate, per-field accuracy and whole-record accuracy separately, because they fail for different reasons; (5) if whole-record accuracy targets exceed what per-field rates allow, split the schema or add verification passes rather than prompting harder. The guarantee buys you a typed interface; correctness still has to be engineered.

### Sources
- OpenAI, Structured model outputs: https://developers.openai.com/api/docs/guides/structured-outputs?api-mode=chat
- JSON Schema project, specification: https://json-schema.org/specification

## Cheat sheet
- Prompt-only < JSON mode < schema-constrained decoding guarantees.
- Valid shape ≠ correct values: semantic validation + review paths remain.
- Nullable/unknown options prevent hallucinated field values.
- Cap repair retries; measure valid rate, field accuracy, retry rate.
- Version schemas like APIs.
