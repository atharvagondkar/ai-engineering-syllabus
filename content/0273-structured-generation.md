---
title: Structured generation
group: Latest — Dec 2026 update
order: 273
---
# Structured generation

> L6. Models, post-training & inference (2026)

## Definition
Structured generation constrains a language model's output to a machine-readable schema — JSON, typed objects, function-call arguments — using JSON mode, schema-enforced decoding, or grammar-constrained decoding, followed by validation and repair. The goal is that downstream code can parse and trust the shape of output on every request, not most requests. It separates two problems: syntactic validity (parses, matches schema) and semantic correctness (values are right), which need different defences.

## Intuition
Free-text output is a handwritten form: usually legible, occasionally missing fields, sometimes containing a paragraph where a number belongs. Constrained decoding is a form with dropdowns and input masks — the pen physically cannot write outside the boxes. The model still chooses what goes in each box, so it can write a wrong account number in perfect format. Engineers who conflate "valid JSON" with "correct answer" ship systems that fail confidently and parse beautifully.

## How it works
Approaches in increasing strength. Prompt-only: instruct format, parse leniently, retry on failure — fragile at scale. JSON mode: provider guarantees syntactically valid JSON but not your schema. Schema mode / structured outputs: the provider compiles your JSON Schema into a decoding constraint. Grammar-constrained decoding (GBNF, regex, context-free grammars in engines like SGLang, vLLM guided decoding, Outlines, XGrammar) masks the token distribution at each step so only tokens that keep the output within the grammar are allowed:

```
allowed_tokens(prefix) = { t : exists completion of prefix+t in language(grammar) }
sample from softmax(logits) restricted to allowed_tokens, renormalised
```

Schema design matters: flat structures beat deep nesting; enums beat free strings for categories; require fields in a reasoning-friendly order (evidence before verdict) because generation is left-to-right; set additionalProperties false; bound string lengths and array sizes; use nullable fields rather than forcing the model to invent values. Validation layers after generation: schema validation (Pydantic/Zod), semantic checks (dates plausible, totals reconcile, IDs exist), then a bounded repair loop that feeds the validation error back for at most 1–2 retries before escalating to a stronger model or human. For tool calling, arguments are structured generation with side effects, so validation must include authorisation and idempotency checks before execution. Measure format-validity rate, semantic accuracy, repair rate and latency overhead separately; constrained decoding can slightly slow generation and, with poorly designed schemas, distort quality by forcing premature commitment.

## Diagram

```text
  structured generation:
  schema (JSON Schema / grammar) --> constrained decoding:
  at each step, mask logits to tokens that keep output valid
        --> guaranteed-parseable JSON / tool args / enums
  still validate semantics after: valid JSON can be wrong data;
  schema design = API design (names, enums, required fields)
```

## Worked example (hypothetical)
Hypothetical: extracting payment instructions from emails into {payee, amount, currency, value_date, reference}. Prompt-only baseline: 93% parseable, 89% fully correct fields, failures concentrated in dates written as words. JSON mode: 100% parseable, 90% correct. Schema-constrained with enums for currency, ISO date pattern, and evidence field first: 100% schema-valid, 94% correct. Adding semantic validation — amount greater than zero, value_date not in the past, payee matched against a known-payee list — catches half the remaining errors, triggering one repair retry that fixes most date issues, reaching 97% correct with 2.1% of items routed to human review. Latency rises 8% from constraint overhead; cost falls because downstream manual fixing drops sharply. All numbers hypothetical, illustrating that each layer fixes a different failure class.

Streaming structured output needs thought: partial JSON can be rendered progressively with tolerant parsers, but downstream actions must wait for complete validation. For very large schemas, consider decomposing extraction into staged calls with smaller schemas each, trading extra calls for reliability and easier debugging. Cache schema compilations where providers support it, and test schema changes against recorded model outputs before deployment.

## Comparisons & trade-offs
| Method | Guarantee | Quality effect | Portability |
|---|---|---|---|
| Prompt + lenient parse | None | Best reasoning freedom | Universal |
| JSON mode | Valid JSON only | Neutral | Most providers |
| Schema-constrained decoding | Schema-valid output | Can help or hurt by schema design | Provider/engine dependent |
| Grammar/regex constrained | Arbitrary formal language | Strong control, design effort | Self-hosted engines, some APIs |
| Post-validation + repair | Catches semantic errors | Extra calls/latency | Universal, combine with above |

## Failure modes & traps
Treating schema-valid as correct and removing human checks on high-stakes fields. Schemas so complex the provider rejects them or decoding slows drastically; unsupported keywords silently ignored. Forcing non-nullable fields so the model hallucinates values instead of admitting absence. Field order that demands the conclusion before the evidence, degrading reasoning. Repair loops without bounds, burning tokens on unfixable inputs. Enum values that do not cover reality, pushing the model into the nearest wrong category; include an "other" with a free-text companion where appropriate. Versioning schema and prompt independently so cached outputs no longer validate.

## Interview follow-ups
**Q: JSON mode vs structured outputs?** A: JSON mode guarantees parseable JSON; structured outputs guarantee conformance to your schema via constrained decoding — different failure classes.
**Q: Can constrained decoding hurt quality?** A: Yes if schema forces premature commitment or forbids reasoning; mitigate with evidence-first field order, an optional reasoning field, or two-pass generate-then-extract.
**Q: How do you handle semantic errors?** A: Deterministic validators, cross-field reconciliation, reference-data lookups, bounded repair retries, confidence-based human routing.
**Q: What schema design rules do you follow?** A: Flat, enums over strings, nullable over forced invention, bounded lengths, additionalProperties false, order fields as the model should reason.
**Q: How does this relate to tool calling?** A: Tool arguments are schema-constrained generation; add authorisation, idempotency and confirmation before executing side effects.

## Cheat sheet
- Validity layers: syntax → schema → semantics → authorisation; test each separately.
- Constrained decoding masks tokens to grammar-legal continuations each step.
- Evidence before verdict; enums, nullable fields, bounded arrays/strings.
- Repair loop: max 1–2 retries with error feedback, then escalate.
- Track parse rate, schema rate, semantic accuracy, repair and human-review rates.
