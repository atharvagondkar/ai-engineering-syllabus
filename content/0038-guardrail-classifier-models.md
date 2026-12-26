---
title: Guardrail/classifier models
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 38
---
# Guardrail/classifier models

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
Guardrail/classifier models are specialised models that screen inputs, outputs, or actions for policy violations and quality risks: toxicity/hate, harassment, sexual content, self-harm, violence, PII leakage, prompt injection/jailbreak attempts, off-topic requests, hallucination/groundedness, and domain-specific compliance. They sit before (input guardrails), after (output guardrails), or around (action/tool guardrails) the main model.

## Intuition
The generator optimises helpfulness; guardrails optimise boundaries. Separating concerns lets each be tuned, evaluated, and updated independently: policy changes update classifier thresholds/categories without retraining the main model, and small fast classifiers screen every request while expensive judgement applies selectively.

## How it works / Formal theory
Architectures: encoder classifiers (fast, calibrated, per-category scores), LLM-as-judge guardrails (flexible, slower, costlier), rule/regex layers (exact patterns: card numbers, banned terms), embedding-similarity screens. Multi-label category scores with per-category thresholds tuned to precision/recall economics:
```
Decision: block / allow / redact / escalate-to-human / safe-complete, per category score vs threshold
Metrics: per-category precision/recall, false-positive rate on benign traffic, latency added, bypass rate on red-team set
```
Input guardrails catch injection, abuse, out-of-scope; output guardrails catch policy-violating generations, PII regurgitation, ungrounded claims; action guardrails validate tool calls against policy. Defence in depth: system prompt + input classifier + output classifier + human review queues + monitoring/logging for policy tuning. Threshold governance: false positives (over-blocking legitimate users, dialect/cultural bias in toxicity classifiers) vs false negatives (harm, compliance breach) — measured per category and demographic/language slice. Guardrail latency budget: encoder classifiers 5–30 ms; LLM judges hundreds of ms — apply selectively by risk tier.

Evaluation: curated policy test sets, red-team adversarial sets, benign-traffic false-positive measurement, multilingual/code-mixed slices. Policy taxonomy design precedes modelling: categories, severity levels, action mapping, appeal/human-review paths. Streaming outputs complicate output guardrails: buffer-and-check adds latency, incremental checking risks partial harmful content reaching users; choose by risk tier and disclose behaviour in UX.

## Diagram

```text
+-----------------------------------+
| Input / output                    |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Guardrail classifiers             |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Policy thresholds                 |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Allow / redact / block / escalate |
+-----------------------------------+
                  |
                `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: customer-facing assistant, 1M requests/day. Input encoder guardrail (12 categories, 18 ms p95): blocks injection/abuse, routes self-harm signals to safe-completion + resources flow. Output guardrail: PII detector (regex + NER) redacts account numbers model should not echo; groundedness classifier flags answers unsupported by retrieved docs for regeneration/escalation. Results: policy-violating outputs 0.42% → 0.05% on sampled human review; false-positive block rate on benign traffic 0.6% initially, concentrated in Hinglish slang misread as abuse — threshold + training-data fix reduces to 0.15%. Added latency p95 +35 ms total, cost ~4% of generation spend. Weekly review of blocked/escalated samples tunes categories and thresholds; every threshold change versioned with eval evidence.

Policy operations are continuous: new abuse patterns, languages, and product surfaces require taxonomy updates, fresh labelling, and red-team refreshes; a guardrail frozen at launch decays as attackers adapt. Appeal and feedback channels for blocked users generate labelled false positives and preserve trust. Guardrail decisions should be explainable internally — category, score, threshold version, model version logged per decision — for audit and incident reconstruction, with sensitive content access-controlled. Cost governance applies too: tiered screening (rules → encoder → LLM judge → human) reserves expensive judgement for ambiguous/high-risk traffic, keeping total safety spend proportional to risk.

Guardrail metrics belong on the same dashboard as product quality metrics, reviewed jointly; safety and helpfulness trade-offs should be explicit decisions, not accidental threshold drift.

Red-team sets must refresh with observed bypass attempts from production monitoring, closing the loop.

Severity-tiered actions — allow, warn, redact, block, escalate — beat binary allow/block for most categories.

Document policy rationale per category so threshold debates reference intent, not only metrics.

Appeal outcomes feed labelling; overturned blocks are high-value training examples.

Multilingual guardrail coverage must be tested explicitly, including code-mixed and transliterated text.

Version guardrail models and thresholds together; either alone is uninterpretable in audits.

## Comparisons & trade-offs
| Layer | Speed/cost | Strength | Weakness |
|---|---|---|---|
| Rules/regex | Instant, free | Exact patterns, auditable | Brittle, evadable |
| Encoder classifier | 5–30 ms, cheap | Calibrated category scores | Taxonomy-bound, bias slices |
| LLM judge | 100s ms, costly | Nuanced policy reasoning | Variance, injection surface |
| Human review | Slow, expensive | Judgement, appeals | Scale, consistency |
| Main-model alignment | Built-in | General harmlessness | Not policy-specific/tunable |

## Failure modes & traps
Over-blocking legitimate/dialect speech (fairness, churn); guardrail bypass via paraphrase/encoding/multilingual attacks; LLM judge prompt-injected by content it screens; thresholds tuned without benign-traffic false-positive measurement; policy categories undefined so labels inconsistent; guardrails logging sensitive content insecurely; single-layer defence with no monitoring of bypass trends. Also latency/cost creep from judging every request with frontier models where encoders suffice.

## Interview follow-ups
**Q1. Input vs output guardrails?** Input: injection/abuse/scope before generation. Output: policy/PII/groundedness after. Action: tool-call policy. Layer all three by risk.
**Q2. Threshold tuning?** Per-category cost trade-off, benign FPR measurement, slice analysis, versioned changes with eval evidence.
**Q3. Encoder vs LLM judge?** Encoder for volume/latency/calibration; LLM judge for nuance/selective escalation; rules for exact patterns.
**Q4. Bias in toxicity classifiers?** Dialect/identity-term false positives; slice evaluation, representative training data, appeal paths.
**Q5. Evaluate guardrails?** Policy test sets, red-team bypass rate, benign FPR, latency added, human-review sampling of decisions.

## Cheat sheet
- Guardrails screen input, output, and actions; generator ≠ boundary enforcer.
- Encoder classifiers for volume, LLM judges selectively, rules for exact patterns.
- Per-category thresholds from precision/recall economics; measure benign FPR by slice.
- Defence in depth + human review + monitoring; version policy/threshold changes.
- Over-blocking is a product harm; measure it like under-blocking.
