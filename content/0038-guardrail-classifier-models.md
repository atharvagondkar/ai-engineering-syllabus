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

## Deep dive — derivations, edge cases and decision rules

A guardrail classifier is a decision under asymmetric costs and low base rates, and both facts drive threshold choice. For a category with prevalence $\pi$, sensitivity $Se$ and specificity $Sp$, the probability that a flagged item is truly violating is, by Bayes' rule,

$$\text{PPV} = \frac{Se\,\pi}{Se\,\pi + (1-Sp)(1-\pi)}$$

At the low prevalences typical of production abuse, even excellent classifiers produce mostly false alarms, which is why a single global threshold and a single "accuracy" number are meaningless. Thresholds should instead be set per category from costs: if a calibrated score $p$ estimates violation probability, blocking is justified when the expected cost of allowing exceeds the expected cost of blocking, $p\,C_{FN} > (1-p)\,C_{FP}$, i.e. when $p > C_{FP}/(C_{FP}+C_{FN})$. Categories with catastrophic false negatives (child safety, imminent harm) get thresholds near zero and mandatory human review; categories where false positives destroy the product (blocking legitimate medical, legal or journalistic content) get high thresholds and safe-completion paths. Between block and allow sits a review band whose width is set by human-review capacity: the band must generate a queue the team can actually clear, or it becomes a silent allow.

**Second worked example (hypothetical).** A harassment classifier has sensitivity 95% and specificity 98%. On general traffic where true violations are 0.1% of messages, $\text{PPV} = (0.95\cdot0.001)/(0.95\cdot0.001 + 0.02\cdot0.999) \approx 4.5\%$: of every 100,000 messages, about 95 true violations are caught but roughly 1,998 benign messages are flagged, so auto-blocking would punish twenty innocent users per genuine case. The same classifier on a reported-content queue with 5% prevalence gives $\text{PPV} = (0.95\cdot0.05)/(0.95\cdot0.05+0.02\cdot0.95) \approx 71.4\%$, where aggressive action is defensible. Sensitivity analysis on costs: if a missed violation costs \$500 in harm and handling while a false block costs \$2 in support and churn, the calibrated threshold is $2/502 \approx 0.4\%$, effectively "flag almost anything for review"; if false blocks cost \$50 because the users are paying professionals, the threshold rises to $50/550 \approx 9.1\%$. The classifier did not change — the decision did. This is also why precision–recall curves, not ROC curves, are the honest summary at low prevalence: ROC can look superb while precision is unusable.

Edge cases test whether the guardrail understands context or merely vocabulary. Reclaimed slurs, quoted speech, counterspeech, clinical discussion and dialect features are classic false-positive sources, and toxicity classifiers are known to score some dialects and identity mentions as more toxic; measure false-positive rate per language and demographic slice, not just overall. Adversaries adapt: leetspeak, homoglyphs, code-switching, splitting a request across turns, and encoding payloads in images or documents all probe the seams between input, output and action guardrails. Multi-turn harm accumulates below per-message thresholds, so conversation-level scoring must complement message-level scoring. PII detection splits into pattern-exact types (card numbers, emails) where regex and checksum validation beat ML, and contextual types (a rare diagnosis plus a small town) where only judgement works. The guardrail itself is an attack surface: text crafted to make the classifier output "safe" is prompt injection against the judge, especially for LLM-as-judge designs, which also add latency and nondeterminism. Finally, guardrails that block without explanation or appeal path create regulatory and trust exposure of their own.

Decision rules: (1) set per-category thresholds from explicit false-positive and false-negative costs, with a human-review band sized to real queue capacity; (2) report precision, recall and false-positive rate per category, language and slice at production prevalence — never accuracy alone; (3) layer cheap deterministic checks (patterns, allowlists) under encoder classifiers, reserving LLM judges for ambiguous, high-stakes cases within a latency budget; (4) red-team with coded language, multi-turn escalation and judge-targeted injection before launch and after every threshold change; (5) log scores, thresholds and decisions so policy tuning is replayable, and monitor score distributions for drift. A guardrail is a policy instrument with measurable error rates, not a safety guarantee.

### Sources
- Inan et al., Llama Guard: https://arxiv.org/abs/2312.06674
- Gehman et al., RealToxicityPrompts: https://arxiv.org/abs/2009.11462

## Cheat sheet
- Guardrails screen input, output, and actions; generator ≠ boundary enforcer.
- Encoder classifiers for volume, LLM judges selectively, rules for exact patterns.
- Per-category thresholds from precision/recall economics; measure benign FPR by slice.
- Defence in depth + human review + monitoring; version policy/threshold changes.
- Over-blocking is a product harm; measure it like under-blocking.
