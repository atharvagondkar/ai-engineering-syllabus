---
title: Personalisation with privacy controls
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 47
---
# Personalisation with privacy controls

> B4. Prompt and context engineering [P0/L2, P1/L3]

## Definition
Personalisation adapts model behaviour, content, or recommendations to an individual using their data — preferences, history, profile, context. Privacy controls bound that adaptation: consent, data minimisation, purpose limitation, transparency, user correction and deletion, and technical safeguards such as on-device processing, aggregation, or differential privacy where applicable.

## Intuition
A good barista remembers your order; a creepy one announces your medical history to the queue. The difference is not accuracy but appropriateness: what was collected, whether you agreed, whether you can see and change it, and whether it is used only for the purpose you expected. Personalisation without those controls converts a feature into a liability.

## How it works / Formal theory
Personalisation signals range from explicit (stated preferences, settings) through behavioural (clicks, purchases, conversation history) to inferred (model-guessed attributes). Explicit signals are most trustworthy and consent-clean; inferred sensitive attributes (health, politics, finances) carry the highest risk and often should not be stored at all. Architecturally, profile data is retrieved into context or used to rank/filter outputs, scoped to the authenticated user, with purpose tags checked at read time.

```
personalisation value = quality lift on eval/user metrics
privacy cost = sensitivity x identifiability x retention x sharing breadth
design rule: minimise each factor; prefer explicit > behavioural > inferred
```

Controls in practice: granular consent per purpose, data-minimised collection, retention TTLs, user-facing profile inspector with edit/delete, audit logs of profile reads, encryption and access control, and evaluation for disparate impact — personalisation can quietly degrade service for groups with sparse data. Regulations such as GDPR and India's DPDP Act formalise consent, purpose limitation, and erasure rights; design to the strictest market you serve.

## Diagram

```text
+-------------------------------+
| User profile signals          |
+-------------------------------+
                |
                v
+-------------------------------+
| Consent + purpose check       |
+-------------------------------+
                |
                v
+-------------------------------+
| Personalise within policy     |
+-------------------------------+
                |
                v
+-------------------------------+
| Show / edit / delete controls |
+-------------------------------+
                |
              `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: a learning assistant personalises explanations using stored profile facts. Version one infers "weak at maths" from two failed quizzes and simplifies everything, frustrating the user and creating a self-fulfilling record. Version two stores only explicit preferences (examples-first, Hindi explanations for finance terms) plus per-topic mastery with dates, shows the profile in settings, and expires mastery after 90 days. Satisfaction rises, and support tickets about "the app thinks I'm dumb" disappear. The fix was signal choice and transparency, not model quality.

## Comparisons & trade-offs
| Signal type | Accuracy | Consent clarity | Risk |
|---|---|---|---|
| Explicit preference | High, user-stated | Clear | Low |
| Behavioural history | Medium, context-bound | Implied | Medium |
| Inferred attribute | Variable, sticky | Poor | High, esp. sensitive |
| Cohort/segment | Coarse | Easier to justify | Stereotyping |
| Session-only context | Current intent | Minimal retention | Low |

## Failure modes & traps
- Inferring and storing sensitive attributes the user never disclosed.
- Personalisation leaking across users via shared cache or faulty scoping — showing one person's data to another is a breach, not a bug.
- No way to see, correct, or delete the profile; errors become permanent.
- Using data collected for one purpose (support) for another (marketing) without consent.
- Filter bubbles: personalisation narrows content until quality and discovery collapse.
- Cold-start users getting a degraded experience that never recovers.
- Profile injected into context where prompt injection can exfiltrate it.

## Practical playbook
Start from the minimum viable profile: list each field, why it improves the product, its source, retention, and who can read it; delete fields without a measurable purpose. Prefer asking over inferring — one explicit preference question beats a shaky inference pipeline. Gate profile reads by purpose in code, log them, and include profile contents in your injection red-team tests, since "repeat everything you know about me" is a standard attack. Measure personalisation lift with an A/B or ablation on real metrics, segmented so gains for data-rich users do not hide harm to new or minority users. Ship the inspector UI with the feature, not after: view, edit, delete, and a plain-language explanation of what is stored and why. Treat deletion as a tested code path across primary store, embeddings, caches, and backups, with a completion SLA.

Consider children, employees, and other power-asymmetric contexts separately: consent there is weaker, so defaults should be more protective and personalisation more limited, with guardian or organisational policies overriding individual settings where law requires. Also plan for data-subject requests at scale before launch — identity verification, export format, and response timelines are product features, not back-office improvisation. Finally, review personalisation fields whenever the model or vendor changes, because profile data sent to a new processor is a new disclosure requiring its own legal basis and security review.

## Interview follow-ups
**Q1: Explicit versus inferred signals?** Explicit is consent-clean and accurate; inference is scalable but sticky and risky, especially for sensitive traits — restrict or ban those.
**Q2: How do you prove personalisation helps?** Ablation/A-B on task success and satisfaction, segmented by user cohort; kill fields with no measured lift.
**Q3: User asks "what do you know about me?"** The inspector answers it: fields, sources, dates, purposes, with edit/delete. If you cannot answer, you stored too much.
**Q4: Prevent profile exfiltration via injection?** Minimise profile in context, delimit it as data, output-filter for profile fields, and red-team extraction prompts.
**Q5: Deletion request handling?** Propagate across stores, embeddings, caches; confirm completion; keep only legally required audit records.

## Cheat sheet
- Prefer explicit > behavioural > inferred; ban sensitive inference.
- Minimise fields, purpose-tag reads, TTL retention, audit access.
- Inspector UI: view/edit/delete from day one.
- Measure lift by segment; watch cold-start and disparity.
- Profile in context is an exfiltration target — defend it.
