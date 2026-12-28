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

## Deep dive — derivations, edge cases and decision rules

Personalisation value and privacy risk scale with different variables, and conflating them produces bad trade-offs. Value comes from relevance of the signal to the current task; risk grows with sensitivity, identifiability, retention and sharing breadth. A useful decomposition is to ask, for each stored attribute, what quality lift it buys on measured outcomes versus which risk factor it inflates. Explicit preferences ("examples first", "Hindi glosses for finance terms") typically buy most of the lift at the lowest risk, because the user stated them for this purpose. Behavioural history buys less per unit risk, since its meaning is context-bound. Inferred attributes buy the least reliable lift at the highest risk: the inference may be wrong, the user never agreed to it, and sensitive inferences — health, politics, financial distress, sexuality — can cause harm merely by existing in a profile that leaks, is subpoenaed, or is shown back at the wrong moment.

Where aggregate statistics about users are needed, differential privacy gives a formal dial. A mechanism is $\epsilon$-differentially private if for neighbouring datasets $D, D'$ differing in one person and any output set $S$,

$$P[M(D)\in S]\le e^{\epsilon}\,P[M(D')\in S]$$

Smaller $\epsilon$ means stronger privacy and, via mechanisms such as adding Laplace noise scaled by sensitivity over $\epsilon$, noisier outputs. The equation's practical lesson is that privacy loss composes: ten queries at $\epsilon=0.5$ are not $\epsilon=0.5$ overall. Personalisation of an individual's own experience is usually not a differential-privacy problem — the user is meant to see their own data reflected — but analytics, model improvement and any cross-user learning are, and budgets must be tracked across releases rather than per query.

Consent and purpose limitation are architectural, not copywriting. Each profile attribute should carry purpose tags, and the read path checks purpose at retrieval time, so data collected to personalise explanations cannot silently be reused for advertising ranking or credit-like decisions. Revocation must propagate: deleting a profile fact means removing it from the store, the embedding index, caches and derived summaries, and stopping its influence on future context assembly. Retention TTLs bound the blast radius of both breaches and stale inferences; mastery estimates, mood-like signals and location history decay in validity quickly and should expire by default, while user-stated preferences persist until changed.

Hypothetical sensitivity analysis: a learning assistant tests three profile designs on 20,000 users. Explicit-preferences-only lifts task completion by 3.1 points with near-zero complaints. Adding behavioural history (topics attempted, error patterns, 90-day TTL) lifts completion 4.4 points. Adding inferred attributes (ability band, inferred first language, inferred income tier for pricing examples) lifts it only to 4.7 points while generating a complaint rate forty times higher and one regulatory inquiry about the income inference. The marginal 0.3 points cost disproportionate risk, so the inferred tier is removed and the behavioural tier kept with its TTL and an inspector UI. Note how the decision required measuring complaint and risk rates alongside lift; a quality-only dashboard would have shipped all three tiers.

Edge cases include shared devices and family accounts where personalisation exposes one person's profile to another, minors' data with stricter rules, and personalisation that degrades service for sparse-data groups — new users or minority-language users receiving worse defaults because the model leans on profile signals they lack. Evaluate quality by cohort, including the no-profile cohort, so personalisation does not quietly become a tax on privacy-conscious users who opt out.

Decision rules: prefer explicit over behavioural over inferred signals, and refuse to store inferred sensitive attributes at all unless a named, consented purpose requires them. Minimise retention with per-attribute TTLs, tag purposes and enforce them at read time, and ship a profile inspector with edit and delete before shipping new signal collection. Measure lift, complaint rate and cohort gaps together; if a signal's marginal lift is within measurement noise, delete the signal. Design to the strictest applicable regime among your markets — GDPR and India's DPDP Act both formalise consent, purpose limitation and erasure — rather than retrofitting after expansion.

### Sources

- Regulation (EU) 2016/679 (GDPR), official text — https://eur-lex.europa.eu/eli/reg/2016/679/oj
- NIST Privacy Framework — https://www.nist.gov/privacy-framework

## Cheat sheet
- Prefer explicit > behavioural > inferred; ban sensitive inference.
- Minimise fields, purpose-tag reads, TTL retention, audit access.
- Inspector UI: view/edit/delete from day one.
- Measure lift by segment; watch cold-start and disparity.
- Profile in context is an exfiltration target — defend it.
