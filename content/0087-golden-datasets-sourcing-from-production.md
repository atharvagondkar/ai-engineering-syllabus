---
title: Golden datasets: sourcing from production
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 87
---
# Golden datasets: sourcing from production

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Sourcing golden datasets from production means building evaluation cases from real usage — logged inputs, outputs, user feedback, support tickets, and incidents — rather than inventing them. Production sourcing captures the true distribution of phrasing, intent, messiness, and failure that synthetic cases miss. Done well, it is a pipeline: sample, de-identify, label, deduplicate, stratify, and version, running continuously so the eval set tracks the product users actually experience.

## Intuition

Invented test cases reflect what the team imagines users ask; production logs show what they actually ask, including typos, half-finished thoughts, three questions in one message, and uses nobody designed for. Every mature AI team discovers its eval set was flattering it until production cases arrived. The logs are also where failures already labelled themselves — thumbs-down, escalations, rephrasings, abandoned sessions — waiting to be harvested.

## How it works / Formal theory

The pipeline has five stages. Capture: log inputs, retrieved context, outputs, model/prompt versions, and outcome signals with consent and retention rules. Sample: draw stratified samples — random traffic for representativeness, plus deliberate oversampling of failures, rare segments, new features, and high-value flows. Clean: de-identify PII, remove secrets and credentials users pasted, dedupe near-identical cases, and drop cases whose expected behaviour is genuinely unknowable. Label: assign expected behaviour or rubric scores, ideally by reviewers who did not build the feature. Version: freeze snapshots for launch comparisons while the living set keeps growing.

```text
sampling plan: 70% random representative | 20% failure-signal oversample | 10% rare/high-risk segments
each case keeps: source, timestamp, segment, versions, label provenance, consent basis
refresh cadence: continuous intake, monthly frozen snapshot for trend reporting
```

Sampling bias is the central statistical trap. Failure-oversampled sets are excellent for regression testing and terrible for estimating overall quality — report strata separately and weight back to production proportions when estimating headline metrics. Feedback signals are also biased: dissatisfied users and power users over-report; silent success leaves no label. Complement explicit feedback with implicit signals (rephrase, abandon, escalate, copy/edit behaviour) and random-sample human review to estimate the silent majority.

Privacy and legality gate everything: minimise what is logged, redact before labelling, respect deletion requests by removing cases, and never let eval data become a backdoor copy of user data with weaker controls. Access to raw production cases should be narrower than access to aggregated scores.

## Diagram

```text
+----------------------------+
| Production traces          |
+----------------------------+
               |
               v
+----------------------------+
| Sample: random + failures  |
+----------------------------+
               |
               v
+----------------------------+
| Redact + label             |
+----------------------------+
               |
               v
+----------------------------+
| Eval cases with provenance |
+----------------------------+
               |
               v
+----------------------------+
| Refresh snapshot           |
+----------------------------+
```

## Worked example

Hypothetical: a shopping assistant's team-built eval set shows 93% pass. They then sample 500 production conversations: 350 random, 100 with negative feedback or escalation, 50 from a newly launched language. Human labelling finds random-sample pass of 84%, failure-oversample pass of 31% (expected — these are known-bad), and new-language pass of 68%, dragged down by size/unit conversions. Weighted headline quality is about 82%, not 93%. The gap came from real phrasing — misspellings, mixed-language queries, price constraints stated indirectly — none of which the invented set contained. Fixes target those clusters, and the production-sourced set becomes the launch gate.

## Comparisons & trade-offs

| Source | Realism | Bias / risk | Best use |
|---|---|---|---|
| Random production sample | Highest | Labelling cost, PII handling | Headline quality estimate |
| Failure-signal oversample | High for failures | Overstates failure rate | Regression, fix verification |
| Support tickets / incidents | High severity | Skewed to worst cases | Gate cases, taxonomy building |
| Synthetic generation | Medium-low | Distribution mismatch | Coverage expansion, phrasing variants |
| Team-written cases | Low-medium | Imagination limits | Cold start before launch |

## Failure modes & traps

- Estimating quality from a failure-oversampled set: the number looks catastrophic and nobody trusts it. Weight strata back to production mix for headline metrics.
- PII and secrets in eval data: users paste passwords and account numbers; unredacted cases spread that exposure to every engineer with repo access. Redact before labelling, restrict raw access.
- Feedback-only labelling: thumbs-down cases without random samples teach the set that everything fails; silent successes never appear.
- Stale snapshots: a frozen set from launch quarter certifying a product that has since changed features, policy, and users.
- Label leakage of the old output: labellers anchoring on the production answer instead of judging expected behaviour, baking past mistakes into gold labels.
- Consent and retention drift: cases kept after users delete data or beyond retention policy. Deletion must propagate to eval sets.

## Interview follow-ups

**Q1. Why source eval cases from production?** Real distribution of phrasing, intent, and failure; invented cases flatter the system and miss actual usage, languages, and misuse.

**Q2. How do you sample without biasing quality estimates?** Stratified sampling with known proportions: random sample for headline metrics, failure oversample for regression, reported separately and weighted when combined.

**Q3. How do you handle PII in production cases?** Minimise logging, redact/de-identify before labelling, restrict raw-case access, honour deletion and retention in the eval store itself.

**Q4. What signals identify failure cases?** Explicit feedback, escalation, rephrasing, abandonment, edit/override behaviour, and low judge scores on sampled traffic — each biased, so triangulate.

**Q5. How often do you refresh?** Continuous intake of new failures, monthly frozen snapshots for trend comparability, and immediate additions after incidents.

## Cheat sheet

- Pipeline: capture → stratified sample → de-identify/dedupe → label → version.
- Random sample estimates quality; failure oversample drives regression. Never blend unweighted.
- Implicit signals (rephrase, abandon, escalate) complement sparse explicit feedback.
- Redact before labelling; deletion requests propagate to eval data.
- Keep provenance: source, segment, versions, label origin per case.
- Frozen snapshots for trends; living set for coverage.
