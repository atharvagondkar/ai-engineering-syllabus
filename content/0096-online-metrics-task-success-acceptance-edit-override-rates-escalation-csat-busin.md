---
title: Online metrics (task success, acceptance/edit/override rates, escalation, CSAT, business outcome)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 96
---
# Online metrics (task success, acceptance/edit/override rates, escalation, CSAT, business outcome)

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Online metrics measure an AI system in production with real users: task success (did the user achieve their goal), acceptance rate (suggestions taken as-is), edit rate and edit distance (how much users change outputs), override rate (recommendations rejected), escalation rate (handoffs to humans), CSAT (satisfaction scores), and business outcomes (conversion, resolution cost, retention, revenue). They are the ground truth offline evals approximate — and they arrive noisy, delayed, and confounded, which is their own discipline.

## Intuition

Offline scores say the system can answer; online metrics say users succeed. The behavioural signals are the honest ones: a user who accepts a draft unchanged, edits two words, or deletes it entirely is voting with effort. Escalation and override rates reveal where trust ends. CSAT adds stated satisfaction, biased toward extremes. Business outcomes close the loop — an assistant that delights users while doubling support cost has failed its actual job.

## How it works / Formal theory

Define each metric with an explicit numerator, denominator, and attribution window, or teams will argue definitions instead of improving the product. Task success needs a proxy per product: ticket resolved without reopen in 7 days, booking completed, code suggestion merged and not reverted. Acceptance/edit metrics suit copilot patterns; edit distance normalised by output length distinguishes polish from rewrite.

```text
acceptance_rate = outputs used unchanged / outputs shown
edit_rate       = outputs edited before use / outputs shown   (+ median edit distance)
escalation_rate = sessions handed to human / total sessions
containment     = 1 - escalation_rate  (only meaningful with success held constant)
report sliced by segment/intent; compare via A/B or phased rollout, not before/after alone
```

Interpretation requires guardrails against perverse optimisation. Containment rises if escalation is made hard — while users suffer. Acceptance rises if suggestions get blander. CSAT rises if unhappy users stop responding. Pair every efficiency metric with a quality metric: containment with resolution and reopen rate, acceptance with downstream error/revert rate, speed with accuracy. Watch leading indicators (acceptance, edit distance, rephrase rate) for fast iteration and lagging outcomes (retention, cost per resolution) for truth.

Experiment design: randomise at user level for consistency, pre-register primary and guardrail metrics, run long enough for weekly cycles, and segment analysis by intent and user type. Novelty effects inflate early engagement; give new features a burn-in before judging.

## Diagram

```text
+---------------------------+
| Live users                |
+---------------------------+
              |
              v
+---------------------------+
| Task success / acceptance |
+---------------------------+
              |
              v
+---------------------------+
| Edit + escalation rates   |
+---------------------------+
              |
              v
+---------------------------+
| CSAT + business outcome   |
+---------------------------+
              |
              v
+---------------------------+
| Sliced by segment         |
+---------------------------+
```

## Worked example

Hypothetical: an email-drafting copilot. Baseline: acceptance unchanged 22%, edited-then-sent 51% with median edit distance 18% of draft length, discarded 27%. A model upgrade lifts acceptance to 29% and cuts median edit distance to 12% in an A/B test — but reply rate to sent emails (business outcome) is flat, and a slice shows formal/legal emails' discard rate up 8 points. Decision: ship for general mail, route legal-category drafts to the previous model, and add legal cases to the offline suite. Acceptance alone would have shipped a regression to the highest-stakes segment.

## Comparisons & trade-offs

| Metric | Signal speed | What it proves | Gaming / bias risk |
|---|---|---|---|
| Task success | Medium | Users achieve goals | Proxy definition choices |
| Acceptance rate | Fast | Output usable as-is | Blandness rewarded |
| Edit rate / distance | Fast | Effort to fix output | UI friction confounds |
| Override rate | Fast | Trust boundary location | Defaults and placement effects |
| Escalation / containment | Medium | Automation coverage | Hiding the escape hatch |
| CSAT | Slow, sparse | Stated satisfaction | Extreme-response and nonresponse bias |
| Business outcome | Slowest | Actual value | Attribution, seasonality, confounders |

## Failure modes & traps

- Containment without success: trapping users in automation and calling it efficiency. Always pair with resolution, reopen, and CSAT.
- Before/after comparisons: seasonality, marketing campaigns, and user-mix shifts masquerading as model effects. Randomise or phase with controls.
- Average-only dashboards: a segment — language, tier, intent — degrading inside a healthy total.
- CSAT over-trust: 2% response rates from the delighted and furious. Triangulate with behaviour.
- Metric definition drift: success redefined mid-quarter, trends incomparable. Version definitions like schemas.
- Optimising acceptance into blandness: suggestions so generic nobody edits or values them. Pair with outcome metrics.

## Interview follow-ups

**Q1. Which online metrics for a support assistant?** Resolution without reopen, escalation/containment paired with CSAT, rephrase and abandonment rates, cost per resolution — sliced by intent and language.

**Q2. Acceptance rate rose but business outcome is flat. Interpretation?** Outputs may be more usable but not more effective, or acceptance rewards blandness; check edit distance, segment slices, and downstream outcomes before celebrating.

**Q3. How do you avoid perverse incentives with containment?** Pair with success, reopen, and satisfaction guardrails; make escalation easy and measure its quality, not just its rate.

**Q4. How do you attribute changes to the model?** Randomised A/B or phased rollout with pre-registered metrics; before/after alone confounds seasonality and mix shifts.

**Q5. Leading versus lagging indicators?** Acceptance, edit distance, rephrase rate for fast iteration; retention, revenue, cost per resolution for ground truth on a slower cadence.

## Cheat sheet

- Define numerator, denominator, window for every metric; version definitions.
- Behaviour beats opinion: acceptance, edit distance, override, escalation.
- Pair efficiency with quality: containment + resolution; acceptance + outcome.
- Slice by intent, language, tier; totals hide segment regressions.
- Randomise for attribution; beware novelty and seasonality.
- CSAT is sparse and biased — triangulate, never rule by it alone.
