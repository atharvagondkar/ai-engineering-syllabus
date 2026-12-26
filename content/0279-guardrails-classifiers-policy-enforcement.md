---
title: Guardrails: classifiers & policy enforcement
group: Latest — Dec 2026 update
order: 279
---
# Guardrails: classifiers & policy enforcement

> L7. AI security, safety & governance engineering (2026)

## Definition
Guardrails are the enforcement layer around a model: input and output classifiers, policy engines and deterministic validators that allow, block, transform or escalate requests and responses according to rules the model does not control. They cover safety categories (harm, harassment, illicit behaviour), privacy (PII, secrets), scope (off-topic, competitor mentions), format and business policy (pricing claims, regulated advice). Formal or executable policy approaches express rules as code or logic that can be tested, versioned and audited, rather than as prose in a prompt.

## Intuition
A system prompt asking the model to behave is a poster on the wall. Guardrails are the locks, the bouncer and the till that will not open without a code: mechanisms that work even when someone persuasive argues otherwise. Classifiers are trained bouncers with judgement and error rates; deterministic validators are turnstiles that never negotiate. Mature systems layer both, and measure the bouncer's false positives as carefully as the incidents they prevent, because blocking legitimate customers is also a failure.

## How it works
Pipeline placement: input guardrails screen user content and retrieved/tool content (injection, PII, disallowed requests) before the model sees it; output guardrails screen responses before users or downstream systems consume them; tool-call guardrails validate arguments before execution. Classifier options: small fine-tuned models (fast, cheap, narrow), LLM-as-judge (flexible, slower, itself injectable — isolate its input), provider moderation APIs, and rule/regex systems for exact patterns. Each classifier outputs scores; thresholds are tuned on labelled data to a chosen false-positive/false-negative operating point per category and action: allow, allow-with-transform (redact), block with safe completion, or escalate to human. Streaming complicates output checks: buffer-and-check adds latency, incremental checking risks emitting a violation before detection; choose per risk. Policy as code: rules in a versioned engine (for example OPA/Rego-style or typed Python) evaluated outside the model, with unit tests and change review. Red-teaming continuously probes the whole stack — jailbreaks, encoding tricks, multilingual attacks, multi-turn escalation — and findings become regression tests. Metrics: block rate, false-positive rate on legitimate traffic, bypass rate in red-team suites, latency added, escalation outcomes.

```
decision = policy(category_scores, thresholds, context)
  max score < t_allow -> allow
  t_allow..t_block    -> transform or escalate
  > t_block           -> block + safe completion + log
tune thresholds on labelled set; report FPR/FNR per category, per language
```

Guardrail logs feed eval sets: sampled blocked and allowed traffic is human-reviewed to recalibrate thresholds as attack patterns and legitimate use evolve.

## Diagram

```text
  guardrails & policy enforcement:
  input --> [classifiers: PII, injection, policy, format]
        --> [model] --> [output classifiers + schema validation]
        --> [action gate: deterministic policy in code]
  classifiers are probabilistic: tune thresholds on labelled
  data, monitor false-positive cost, never sole control for money
```

## Worked example (hypothetical)
Hypothetical: a retail bank assistant. Input classifier flags injection and credential-sharing; output checks block account numbers, unapproved rate claims and personalised financial advice, routing advice-seekers to a licensed-human path. Initial thresholds block 2.8% of legitimate queries — mostly customers quoting their own statements containing numbers that resemble cards. Tuning with context features (numbers the user provided about themselves vs model-generated) and a redact-instead-of-block action cuts false positives to 0.4% while red-team bypass stays under 1% on a 500-case suite. Latency added is 60 ms median using small classifiers in parallel with retrieval. Policy rules for rate claims live in code referencing the approved-rates service, so marketing updates propagate without prompt edits. Quarterly red-team exercises add new attack families to the regression suite.

## Comparisons & trade-offs
| Mechanism | Strength | Weakness | Use |
|---|---|---|---|
| Rules/regex/validators | Deterministic, auditable | Brittle to paraphrase | Formats, secrets, exact policy |
| Small classifiers | Fast, cheap, calibrated scores | Narrow, need labelled data | Safety/PII/scope screening |
| LLM judge | Nuanced, quick to adapt | Latency, cost, injectable | Complex policy, offline eval |
| Provider moderation API | Managed, broad categories | Generic policy, data sharing | Baseline safety layer |
| Policy-as-code engine | Testable, versioned, exact | Engineering effort | Business/regulatory rules |

## Failure modes & traps
Guardrails only on user input while injection arrives via documents and tool outputs. Judge models reading untrusted content without isolation, so the payload instructs the judge to approve. Thresholds copied from a vendor default, never tuned to your false-positive cost. Blocking with a generic refusal that leaks which rule fired, teaching attackers to probe. No multilingual evaluation while users attack in other languages. Streaming output that emits the violation before the checker runs. Treating guardrail pass as proof of correctness — factuality needs grounding checks, not safety classifiers.

## Interview follow-ups
**Q: Why not rely on the system prompt for policy?** A: Prompts are advisory and extractable; enforcement must live outside the model in classifiers, validators and policy code with tests.
**Q: How do you tune classifier thresholds?** A: Labelled validation set per category/language, choose operating point by relative cost of false positives vs misses, monitor drift and recalibrate.
**Q: How do you guard streaming output?** A: Incremental checks with small buffer for high-risk categories, or full buffering where harm cost outweighs latency; state the trade-off explicitly.
**Q: How do you stop the judge being injected?** A: Isolate untrusted content as data with delimiters, restrict judge tools to none, use structured verdict schemas, and combine with deterministic checks.
**Q: What does red-teaming add beyond classifiers?** A: It finds bypass families before attackers do and converts them into regression tests; guardrails without adversarial testing decay silently.

## Cheat sheet
- Enforce outside the model: input, output and tool-call checkpoints.
- Layer deterministic validators, small classifiers, judges, policy-as-code.
- Tune thresholds per category/language; report FPR and bypass rate together.
- Actions: allow, redact/transform, block with safe completion, escalate.
- Red-team findings become CI regression tests; log and review sampled decisions.
