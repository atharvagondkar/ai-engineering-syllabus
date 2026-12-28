---
title: Output formatting and schema enforcement
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 42
---
# Output formatting and schema enforcement

> B4. Prompt and context engineering [P0/L2, P1/L3]

## Definition
Output formatting is specifying the shape of a model's response; schema enforcement is guaranteeing that shape mechanically, via constrained decoding, structured-output modes, function-calling arguments, or post-hoc validation with repair. A schema (typically JSON Schema) declares fields, types, enums, required keys, and constraints such as ranges or patterns.

## Intuition
Asking a model nicely for JSON is like asking a colleague to "use the template": usually fine, occasionally a merged cell ruins your import. Schema enforcement moves the template into the machinery — the decoder literally cannot emit a token that would break the structure, the way a form with dropdowns cannot contain free text in a date field.

## How it works / Formal theory
Three layers, strongest first. (1) Constrained decoding: at each step, tokens that would violate the grammar/schema are masked out, so output is syntactically valid by construction; providers expose this as structured outputs or JSON mode with schema. (2) Tool/function calling: arguments are generated against a declared parameter schema, similar guarantee. (3) Validation and repair: parse, validate against schema, on failure retry with the error message or run a deterministic fixer; bounded retries (2–3) with fallback. Schema design matters: flat structures parse more reliably than deeply nested ones; enums constrain classification to known labels; nullable fields with explicit null beat omitted keys; descriptions on fields act as micro-prompts guiding content.

```
illustrative only: prompt-only valid rates vary by model/task; schema-constrained decoding targets syntactic validity (provider-dependent)
semantic validity (right values) still needs evals: schema != correctness
retry cost: E[attempts] = 1/(1-p_fail); p_fail=0.05 -> 1.05 attempts
```

Watch schema complexity limits: very large schemas, recursive types, or unsupported keywords (some providers reject pattern, format, or oneOf subsets) cause API errors or silent weakening. Version schemas with the prompt; a schema change is a breaking API change for downstream consumers.

## Diagram

```text
+----------------------+
| Model output         |
+----------------------+
            |
            v
+----------------------+
| Constrained decoding |
+----------------------+
            |
            v
+----------------------+
| Parse                |
+----------------------+
            |
            v
+----------------------+
| Schema validate      |
+----------------------+
            |
            v
+----------------------+
| Semantic validate    |
+----------------------+
            |
            v
+----------------------+
| Accept / retry       |
+----------------------+
```

## Worked example
Hypothetical: an invoice-extraction feature prompts for JSON in prose; 4% of 50,000 monthly responses fail parsing, mostly trailing commas, markdown fences, and amounts as strings ("1,200.00"). Switching to structured outputs with a schema (amount: number, currency: enum, due_date: string-or-null) drops parse failures to near zero. Remaining errors are semantic: 1.8% wrong amounts, caught partly by a validation rule that line items must sum to total within 0.01, triggering human review. Engineering time shifts from parser band-aids to accuracy work.

## Comparisons & trade-offs
| Approach | Guarantee | Flexibility | Typical use |
|---|---|---|---|
| Prose instruction | None, ~95–99% | Highest | Human-read text |
| JSON mode (no schema) | Valid JSON only | High | Quick integrations |
| Structured outputs/schema | Valid + shape-conformant | Medium | APIs, extraction |
| Function calling | Argument schema | Medium | Tool invocation |
| Validate + repair loop | Eventual, with retries | High | Legacy models, strict rules |

## Failure modes & traps
- Confusing syntactic validity with correctness: perfectly shaped wrong numbers pass parsing.
- Overly strict schema forcing hallucination: if a field is required but absent in source, the model invents it; make it nullable.
- Huge enums or nested arrays that degrade accuracy and hit provider limits.
- No validation of semantic rules (sums, date order, ID existence) after parsing.
- Retry loops without cap or idempotency, multiplying cost on pathological inputs.
- Schema and prompt drifting apart: prompt describes fields the schema renamed.
- Streaming partial JSON to consumers that cannot handle incomplete objects.

## Practical playbook
Design schemas from the consumer backwards. List every downstream field, its type, allowed values, and what happens when it is absent; that list becomes the schema, and anything not consumed should not be generated, because each extra field is cost and a new way to be wrong. Prefer enums over free text wherever the value set is closed, integers over strings for counts, and ISO-8601 strings for dates with a validator checking real calendar validity. Include a short evidence or source-span field for extraction tasks when auditability matters; it slightly increases tokens but makes errors reviewable.

Test schemas like APIs: contract tests in CI that send representative inputs and assert validation passes, plus negative tests with missing or contradictory source data asserting nulls rather than inventions. Monitor production parse-failure and validation-failure rates as separate metrics with alerts; a rising validation rate often signals upstream document format change before users complain. When a provider changes structured-output behaviour or limits, the contract tests catch it in staging rather than in customer data. Keep a deterministic fallback — a smaller model, a regex extractor, or human queue — for the residual failure rate, and make its trigger explicit in code rather than an unhandled exception.

## Interview follow-ups
**Q1: JSON mode versus structured outputs?** JSON mode aims for parseable JSON, not your fields; structured outputs enforce the declared schema during decoding where the provider supports it — verify current provider docs.
**Q2: Schema-valid but wrong values — mitigations?** Semantic validators, cross-field checks, grounding against source, confidence flags, and human review for high-value fields.
**Q3: Required field missing in source document?** Nullable type plus instruction to emit null; required-and-non-null manufactures hallucination.
**Q4: How do you handle provider schema limits?** Flatten, split into two calls, simplify keywords, and test the exact schema against the provider in CI.
**Q5: Retry strategy on validation failure?** Feed back the specific error, cap at 2–3 attempts, then fallback path; log failure classes to fix prompt/schema root causes.

## Deep dive — derivations, edge cases and decision rules

Constrained decoding turns a schema into a per-token mask. At step $t$ the model produces logits $z_t$ over the vocabulary; the grammar or schema compiler computes the set $A_t$ of tokens that can still lead to a valid document, and sampling proceeds over the renormalised distribution

$$P'(v)=\frac{\exp(z_{t,v})\,\mathbb{1}[v\in A_t]}{\sum_{w\in A_t}\exp(z_{t,w})}$$

Two consequences follow. First, syntactic validity is guaranteed only for completed, non-refusal generations that finish within the token limit — truncation mid-object still yields unparseable output, so `max_tokens` and finish-reason checks remain mandatory. Second, renormalisation distorts semantics: if the model's preferred continuation is forbidden, mass flows to the next-best allowed token, which may be a wrong enum value rather than an admission of uncertainty. A schema with `{"status": {"enum": ["approved", "rejected"]}}` and no `unknown` option forces a decision on inputs where neither applies. Schema design is therefore partly epistemic design: include explicit escape values (`null`, `"unknown"`, `"not_applicable"`) wherever the real world can fail to supply a field, or the decoder will fabricate the least-bad allowed value with full syntactic confidence.

Field ordering inside the schema also matters because generation is autoregressive. Placing a short `evidence` or `reason_code` field before `decision` lets the model condition its decision on its own stated grounds; placing `decision` first commits it before any justification exists. Conversely, long free-text fields early in the object consume budget and can drift, while numeric fields emitted as strings invite formatting variance — declare them `number` or `integer` so the grammar restricts the character set. Descriptions on properties act as micro-prompts and should carry units, timezone conventions and boundary rules ("amount in paise, integer, excluding tax"), since the schema is often the only specification the model sees at generation time.

Hypothetical worked example: an extraction endpoint handles 2 million calls a month. Prompt-only JSON fails parsing on 2.8% of calls; a validate-and-retry loop with failure probability $p=0.028$ needs $E[\text{attempts}]=1/(1-p)\approx1.029$ attempts on average, but the tail matters more than the mean: about 0.08% of calls need a third attempt, and each retry re-bills the full input. Moving to schema-constrained decoding removes parse failures, yet semantic error only falls from 6.1% to 5.7%, because most errors were wrong values in valid shapes. Adding an `"unknown"` enum value and a required `source_quote` field then cuts wrong-value errors to 4.3%, as abstentions replace guesses. The ordering of investments is the point: grammar first for shape, escape values and evidence fields for truth.

Edge cases cluster at the boundaries of provider support. Recursive schemas, deep nesting, `pattern` regular expressions, `format` assertions and some `oneOf` constructions may be rejected, silently weakened, or compiled with first-request latency. Very wide schemas with hundreds of optional properties degrade accuracy even when accepted, because the model must track which keys remain. Streaming consumers must not parse partial objects as final. Refusals and safety stops bypass the schema entirely and need their own branch. Downstream, a schema change is an API change: renaming a field or narrowing an enum breaks consumers exactly as a code change would, so version the schema, keep additive changes backward-compatible, and contract-test consumers against recorded outputs.

Decision rules: use constrained decoding whenever output feeds code, and reserve prompt-only formatting for human-read text. Keep schemas flat where possible, cap nesting depth, prefer enums over free text for closed sets, and make every field required-but-nullable rather than optional, so absence is explicit. Validate semantics after parsing — ranges, cross-field consistency, referential checks against source data — because the grammar cannot know that an end date precedes a start date. Set retry budgets by cost: if $p_{\text{fail}}$ after repair exceeds roughly 1%, fix the schema or prompt instead of paying for loops. Track three rates separately in production: parse failure, schema failure, and semantic error; conflating them hides which layer is actually broken.

### Sources

- JSON Schema specification — https://json-schema.org/specification
- OpenAI, "Structured model outputs" — https://developers.openai.com/api/docs/guides/structured-outputs?api-mode=chat

## Cheat sheet
- Constrained decoding: invalid tokens masked; syntax guaranteed, semantics not.
- Flat > nested; enums for labels; nullable for possibly-absent fields.
- Field descriptions are prompts; write them carefully.
- Always add semantic validation after parse.
- Version schema with prompt; treat changes as breaking.
