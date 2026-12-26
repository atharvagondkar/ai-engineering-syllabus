---
title: Input/output guardrails (PII, policy, format validation before actions)
group: TRACK C — AI Engineering (builder track)
order: 196
---
# Input/output guardrails (PII, policy, format validation before actions)

> C10. AI security engineering [P1/L2]

## Definition

Guardrails are the deterministic and classifier-based checks wrapped around a model call: input guardrails screen what goes in (PII, secrets, injection attempts, policy-violating requests, oversized or malformed payloads), and output guardrails screen what comes out (PII leakage, disallowed content, schema/format conformance, groundedness) before it is shown to a user or converted into an action. They are the application's policy enforcement points, distinct from the model's own alignment training.

## Intuition

Model alignment is like hiring someone with good judgement; guardrails are the building's security desk, the form validator and the compliance officer combined. Judgement fails occasionally and cannot be audited; a checkpoint either passes or blocks, logs its decision, and applies the same rule to every request. Guardrails also catch what the model cannot know: that this string is a real card number, that this tenant may not see that document, that this JSON field must be an integer under 10,000.

## How it works / Formal theory

A typical pipeline:

```
user input
 -> input checks: length/rate, language, PII/secret detection (redact or block),
    injection classifier, topic/policy classifier
 -> context assembly: ACL-filtered retrieval, redacted history
 -> model call (structured output / tool schema where possible)
 -> output checks: schema validation, PII/secret scan, policy classifier,
    groundedness/citation check, URL/domain allowlist
 -> action gate: validate tool args vs server state; approval if high-risk
 -> response (or safe fallback / human handoff)
```

Detection techniques layer by precision: regex + checksum validation for structured identifiers (Luhn check for card numbers, IBAN mod-97, email/phone patterns), named-entity recognition for names/addresses, small classifier models for toxicity/injection/policy categories, and LLM-as-judge for nuanced policy — used sparingly because it adds latency, cost and its own injection surface. Every check needs a defined failure action: block, redact-and-continue, retry with feedback to the model, degrade to a safe template, or escalate to a human. Thresholds are tuned on labelled data with precision/recall targets per category; a PII detector blocking 5% of legitimate messages is a product outage, while missing card numbers is a compliance incident, so thresholds differ by harm.

Format validation deserves emphasis: prefer constrained decoding / structured outputs so malformed JSON is impossible rather than detected; then validate semantics (ranges, enums, cross-field invariants) in code. Guardrails must run on every path — streaming responses need incremental scanning or buffered release, and tool arguments are outputs too.

## Diagram

```text
  input --> [PII/policy/format checks] --> [model] --> [output checks:
              | block/redact                 schema, PII, policy,
              v                              groundedness]
        safe refusal                              | pass
                                                  v
                                        [action layer re-validates
                                         before executing anything]
  guardrails advise; deterministic code at the action boundary decides
```

## Worked example

Hypothetical: a claims assistant extracts data from customer messages and drafts replies. Input guardrail detects a card number (regex + Luhn) and an Aadhaar-like 12-digit pattern; the card is redacted before the model ever sees it, and the event is logged. The model drafts a reply as structured JSON `{summary, next_step, amount}`; schema validation rejects an amount of "about five hundred" (wrong type) and triggers one retry with the error message. Output PII scan finds the customer's full account number echoed from context; the reply is blocked and regenerated with the number masked. A policy classifier flags a sentence promising claim approval — outside the assistant's authority — so that sentence is stripped and replaced with approved wording. Each layer caught a different failure class; none relied on the model behaving.

## Comparisons & trade-offs

| Guardrail type | Precision | Latency/cost | Best for |
|---|---|---|---|
| Regex + checksum | Very high for structured IDs | Negligible | Cards, IBANs, emails, API keys |
| NER models | Medium-high | Low | Names, addresses, free-text PII |
| Small classifiers | Medium | Low-medium | Toxicity, injection, topic policy |
| LLM-as-judge | High on nuance | High; itself injectable | Groundedness, subtle policy |
| Schema/constrained decoding | Exact | Low | Format, types, enums |
| Human review queue | Highest | Minutes-hours | High-value, low-volume decisions |

## Failure modes & traps

- **Guardrails only on the happy path:** streaming, retries, fallback models or a second endpoint bypass the checks.
- **Redacting after the model saw it:** if PII entered context, it may already be in logs/traces; redact at ingestion.
- **Over-blocking:** aggressive classifiers refuse legitimate requests (medical, legal, security topics), quietly destroying utility; monitor block rate by category.
- **Judge injection:** an LLM judge reading attacker-controlled output can be talked into passing it; give judges structured inputs and treat verdicts as one signal.
- **Format-valid but semantically wrong:** JSON parses, amount is an integer — and 100x too large. Semantic invariants are separate checks.
- **Silent failures:** guardrail service down = fail open. Decide per category: PII/policy fail closed, style checks fail open.

## Interview follow-ups

1. **Where do guardrails sit relative to alignment?** Alignment reduces how often the model tries; guardrails enforce application-specific policy deterministically and auditably, including rules the model cannot know.
2. **How do you tune a PII detector?** Labelled eval set, precision/recall per entity type, checksum validation for structured IDs, and separate thresholds for redact vs block based on harm.
3. **Streaming responses — how do you guardrail them?** Scan incrementally with a hold-back buffer, or stream only after a fast pre-check and be able to truncate; never stream unvalidated tool actions.
4. **What happens when output validation fails repeatedly?** Cap retries (e.g. 2), then fall back to a safe template or human handoff; log the failure class for prompt/model fixes.
5. **How do you keep guardrail latency acceptable?** Run cheap checks first, parallelise classifiers, cache verdicts for repeated inputs, reserve LLM judges for high-risk paths.

## Cheat sheet

- Input: PII/secrets, injection, policy, size/rate. Output: schema, PII, policy, groundedness, URLs.
- Structured IDs: regex + checksum (Luhn, IBAN mod-97). Format: constrained decoding + semantic checks.
- Every check has a failure action: block, redact, retry, fallback, escalate.
- Fail closed for PII/policy; monitor block rates to catch over-blocking.
- Tool arguments are outputs — validate before actions, every time.
