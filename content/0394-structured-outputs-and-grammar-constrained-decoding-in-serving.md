---
title: Structured outputs and grammar-constrained decoding in serving
group: Latest — Dec 2026 update
order: 394
---
# Structured outputs and grammar-constrained decoding in serving

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Structured-output serving constrains generation so the model can only emit tokens that keep the output valid under a JSON Schema, regular expression, context-free grammar or enum. Engines integrate grammar state into decoding: at each step a mask of allowed tokens is computed from the parser state and applied to logits before sampling.

## Intuition

Prompting "return JSON" is a request; constrained decoding is a guarantee about syntax. The model still chooses content, but the grammar removes tokens that would break structure — closing braces appear only when legal, enum fields take only listed values, numbers cannot contain letters. Downstream parsers stop being a source of random failures.

## How it works / Formal theory

Libraries such as XGrammar, Outlines and Guidance compile schemas/grammars into finite-state machines or pushdown automata. Per sequence, the engine tracks parser state, computes a vocabulary mask (bitmask over ~100k+ tokens) for the next position, and applies it during sampling. Efficient implementations precompute token classifications, cache masks for recurring states, and overlap mask computation on CPU with GPU decode.

```text
allowed_tokens(state) = { t : parser can consume t and reach a valid completion }
logits_masked[t] = logits[t] if t in allowed else -inf
overhead/step = mask_compute_time + mask_apply_time (must hide under GPU step)
```

Costs: schema compilation time (cache by schema hash), per-step mask computation scaling with batch and grammar complexity, and possible quality effects — forcing structure early can distort content choices, especially when the model must commit to a field before reasoning. Mitigations include reasoning/free-text fields before structured fields, or two-pass extraction. Validity is syntactic, not semantic: schema-valid JSON can still contain wrong values, hallucinated IDs or out-of-range numbers unless constraints encode them (enums, patterns, numeric bounds where supported).

## Diagram

```text
+--------------------------------------------------------------------+
| Structured outputs and grammar-constrained decoding in serving     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Grammar automaton + per-step logit mask = syntactic guarantee   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Cache compiled schemas by hash                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Validity is not correctness; keep semantic validation           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Give the model reasoning room before forced fields when         |
| accuracy matters                                                   |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: invoice extraction, schema with 14 fields, enums for currency/tax type, regex for invoice number. Prompt-only baseline: 96.5% parseable JSON, retries cost 3.5% extra calls and add tail latency. Constrained decoding: 100% parseable, validity of enum/regex fields guaranteed, field accuracy unchanged within noise in this hypothetical eval. Overhead measured at batch 64: mask computation adds 1.2 ms/step against a 28 ms step (~4%) when cached; uncached complex schemas spike first-request latency by 200 ms compilation, solved by schema-hash caching and warmup. The win is reliability engineering, not model intelligence.

## Comparisons & trade-offs

| Approach | Guarantee | Overhead | Flexibility | Failure style |
|---|---|---|---|---|
| Prompt + parse + retry | None | Retry calls, tail latency | Any format | Random parse failures |
| JSON mode (vendor) | Valid JSON only | Low | JSON, loose schema | Schema violations remain |
| Schema-constrained decoding | Schema-valid output | Mask compute, compile cache | JSON Schema subset supported | Semantic errors only |
| Regex/grammar (CFG) | Exact language | Higher for complex grammars | DSLs, code, formats | Grammar bugs block valid outputs |
| Post-hoc repair | Best effort | CPU repair logic | Broad | Silent data corruption risk |

## Failure modes & traps

- Schema features unsupported by the grammar backend (certain `anyOf`, recursion, numeric constraints) silently weakened or rejected at runtime.
- Over-constrained schemas forcing the model into wrong-but-valid values; enums missing a real category guarantee misclassification.
- No free-text reasoning field before decisions, degrading accuracy on hard cases versus unconstrained chain-of-thought then extraction.
- Mask computation on CPU becoming the bottleneck at large batch with many distinct schemas per request.
- Assuming validity equals correctness: validate semantics (totals, IDs exist, dates sane) in application code.
- Schema compilation per request without caching, adding hundreds of ms to TTFT for new tenants.

## Interview follow-ups

**Q1. How does constrained decoding work mechanically?** Model answer: compile schema to automaton, track parser state per sequence, mask logits to tokens that keep a valid completion reachable, sample, advance state.

**Q2. Quality impact?** Model answer: syntax guaranteed; content can improve (no format drift) or worsen if structure forces premature commitment. Test task accuracy, add reasoning field or two-pass design if needed.

**Q3. Overhead at scale?** Model answer: mask compute per step per distinct grammar state; caching, bitmask efficiency and CPU/GPU overlap decide. Benchmark at production batch and schema diversity.

**Q4. JSON mode vs schema constraint?** Model answer: JSON mode guarantees parseable JSON; schema constraint additionally enforces fields, types, enums and patterns.

**Q5. What still needs validation?** Model answer: semantic checks — referential integrity, arithmetic, ranges, business rules — plus refusal/empty cases the schema may not represent.

## Cheat sheet

- Grammar automaton + per-step logit mask = syntactic guarantee.
- Cache compiled schemas by hash; warm up common ones.
- Validity is not correctness; keep semantic validation.
- Give the model reasoning room before forced fields when accuracy matters.
- Benchmark mask overhead at real batch/schema mix.
- Check backend support for your schema features before committing.

Operationally, log schema hash, grammar backend, mask overhead and validity outcomes per route, and include a small set of adversarial schemas in load tests: deeply nested objects, large enums, long regex patterns and many distinct schemas arriving simultaneously. Average-case benchmarks with one simple schema hide exactly the tail behaviour — compilation spikes, mask bottlenecks, cache evictions — that production tenants will eventually trigger. Treat schema diversity as a load dimension alongside request rate and token length, and set per-tenant limits on schema size and complexity before a pathological grammar becomes a denial-of-service vector against shared replicas.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
