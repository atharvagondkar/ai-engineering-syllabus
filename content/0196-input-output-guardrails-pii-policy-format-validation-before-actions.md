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

## Deep dive — derivations, edge cases and decision rules

Treat a guardrail stack as a sequence of imperfect filters, not as a wall. If layer $i$ independently catches a fraction $r_i$ of a given harm class, the fraction surviving all $n$ layers is $\prod_{i=1}^{n}(1-r_i)$, so combined recall is $1-\prod_{i=1}^{n}(1-r_i)$. The independence assumption is the whole game: a regex, a checksum and a classifier fail for different reasons, whereas two prompt-based judges reading the same text tend to share blind spots, so their combined recall is far below the product formula. The same algebra governs false positives. If each layer wrongly blocks a fraction $f_i$ of legitimate traffic and any single block stops the request, the legitimate pass rate is $\prod_{i=1}^{n}(1-f_i)$; five layers each blocking $0.4\%$ of good requests jointly block about $2\%$, which users experience as a flaky product even though every layer looked acceptable in isolation. This is why ordering matters operationally: cheap, high-precision checks (length, schema, checksum-validated identifiers) run first and short-circuit, expensive semantic judges run last on the reduced stream, and redact-and-continue is preferred over block wherever the harm is removable, because redaction converts a false positive from a failed request into a slightly degraded one.

$$
R_{\text{combined}} = 1 - \prod_{i=1}^{n}(1-r_i), \qquad P_{\text{legit pass}} = \prod_{i=1}^{n}(1-f_i)
$$

Consider a hypothetical lending copilot handling 80,000 chats a day. Suppose $0.9\%$ of inbound messages contain a genuine card number, a regex-plus-Luhn detector recalls $99\%$ of them at a $0.05\%$ false-positive rate, and an NER layer behind it recalls $85\%$ of what remains while false-flagging $0.6\%$ of clean messages. Leaked card numbers reaching the model fall to $80{,}000 \times 0.009 \times 0.01 \times 0.15 \approx 1.1$ per day, down from 720 unguarded. The cost side: the NER layer alone interrupts roughly $80{,}000 \times 0.006 \approx 480$ legitimate chats daily if configured to block, versus near-zero user impact if configured to redact spans and continue. Sensitivity check: if an attacker population pushes genuine card prevalence from $0.9\%$ to $4\%$ during a fraud campaign, leakage scales linearly to about $4.8$ numbers a day, while false-positive pain is unchanged — so prevalence shifts argue for tightening recall (lower thresholds, block instead of redact for checksum-valid hits) precisely when traffic looks hostile, not for a static configuration year-round.

Edge cases cluster where representation changes faster than detectors. Numbers spelled out in words, split with spaces or zero-width characters, base64-encoded, or photographed into an uploaded image all defeat naive patterns while remaining perfectly readable to the model. Multilingual traffic breaks classifiers tuned on English; code-switching mid-sentence is common in exactly the markets where support bots deploy first. Streaming output creates a time-of-check problem: a card number emitted token by token is invisible to a scanner that inspects chunks smaller than the number itself, so hold-back buffers must exceed the longest protected pattern. Tool arguments are the most dangerous output channel because they convert text into state change, yet teams often scan only the user-visible reply. Finally, the guardrail service itself is a dependency: timeouts under load tempt engineers to fail open globally, silently disabling the layers that matter most.

Decision rules should be written per harm class before launch. If an identifier passes a checksum (Luhn, IBAN mod-97, Verhoeff), then redact before the model call and log, never merely warn. If a classifier score sits between the redact threshold and the block threshold, then redact the flagged span and continue; above the block threshold, refuse with a safe completion. If the same account triggers three blocks within an hour, then route to human review and rate-limit, because repetition signals probing rather than accident. If output schema validation fails twice after feedback retries, then serve a deterministic template instead of a third model attempt. If the PII or policy service is unreachable, then fail closed for regulated data paths and fail open only for style or tone checks, with an alert either way. If weekly false-positive rate for any category exceeds $1\%$ of legitimate requests, then that category's threshold is re-tuned before any new category is added.

### Sources

- [OWASP GenAI Security Project — LLM Top 10](https://genai.owasp.org/llm-top-10/)
- [Greshake et al., Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173)

## Cheat sheet

- Input: PII/secrets, injection, policy, size/rate. Output: schema, PII, policy, groundedness, URLs.
- Structured IDs: regex + checksum (Luhn, IBAN mod-97). Format: constrained decoding + semantic checks.
- Every check has a failure action: block, redact, retry, fallback, escalate.
- Fail closed for PII/policy; monitor block rates to catch over-blocking.
- Tool arguments are outputs — validate before actions, every time.
