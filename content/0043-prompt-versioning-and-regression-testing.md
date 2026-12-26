---
title: Prompt versioning and regression testing
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 43
---
# Prompt versioning and regression testing

> B4. Prompt and context engineering [P0/L2, P1/L3]

## Definition
Prompt versioning treats prompts (including system text, exemplars, schemas, and model/settings they pair with) as versioned artefacts with identifiers, changelogs, and rollback. Regression testing runs a fixed eval suite against a candidate prompt version and blocks promotion if quality, safety, format, or cost metrics degrade beyond set thresholds.

## Intuition
A prompt edit feels like tweaking wording; in production it is a code deploy that can change thousands of answers at once. Versioning plus regression tests give prompts the same safety net as software: you can say which version produced an answer, reproduce a bug, and revert in minutes instead of archaeology through chat logs.

## How it works / Formal theory
Store prompts in git or a prompt registry with semantic versions, owner, linked eval results, and the model version and decoding parameters they were validated with — a prompt is only meaningful paired with those. Each request logs prompt_version, model_version, and trace ID. CI pipeline: on prompt change, run the golden dataset (200–1,000 cases) plus safety and format suites; compare against current production version with paired statistics; gate on thresholds such as overall score not down more than 1 point, no critical slice down more than 3 points, parse rate ≥99.5%, cost per request within budget.

```
promote if: delta_overall >= -1.0pp AND min_slice_delta >= -3pp
            AND safety_failures == 0 new AND p95 latency within SLO
canary: 5% traffic -> compare live metrics -> 25% -> 100%, auto-rollback on breach
```

Because model providers update models, pin model versions where possible and re-run the suite on provider upgrades even if the prompt is unchanged. Keep a changelog entry per version stating intent and measured effect; "improved tone" without numbers is not a changelog.

## Diagram

```text
+---------------------------+
| Prompt change vN          |
+---------------------------+
              |
              v
+---------------------------+
| Regression suite + slices |
+---------------------------+
              |
              v
+---------------------------+
| Gate: no slice collapse?  |
+---------------------------+
              |
              v
+---------------------------+
| Canary rollout or block   |
+---------------------------+
              |
              v
+---------------------------+
| Monitor + rollback ready  |
+---------------------------+
              |
            `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: a support prompt v14 adds "be empathetic and thorough". Offline suite: overall score 86.1% → 85.7% (within gate), but the refund-policy slice drops 7 points because thorough answers now volunteer exceptions that contradict policy, and average output length rises 38%, lifting cost. Gate blocks promotion. v15 keeps empathy in the opening line but restates policy constraints after the context; slice recovers to baseline, length +6%. The suite caught a regression that spot-checking five chats would have praised.

## Comparisons & trade-offs
| Practice | Benefit | Cost |
|---|---|---|
| Git-stored prompts | Diff, review, rollback | Deploy needed for changes |
| Prompt registry/CMS | Non-eng edits, fast rollout | Weaker review discipline |
| Golden-set CI gate | Catches regressions pre-release | Suite maintenance, runtime |
| Canary release | Real-traffic validation | Slower rollout, metric plumbing |
| Pinning model version | Reproducibility | Misses provider improvements |

## Failure modes & traps
- Editing prompts directly in a vendor console with no record; incidents become unreproducible.
- Eval set too small or stale, so gates pass while real quality falls; refresh from production failures.
- Testing prompt change and model upgrade simultaneously, confounding attribution.
- Thresholds set so loose they never fire, or so tight normal variance blocks everything; use paired tests and realistic bands.
- Logging answers without prompt/model version, making audits impossible.
- Exemplars updated without version bump because "they are just examples".
- No rollback rehearsal; the revert path fails when first needed.

## Practical playbook
Separate prompt storage from application code when non-engineers need to propose changes, but keep the promotion path identical: proposal, eval run, review, canary. A registry with environments (dev, staging, production) and immutable versions gives that separation without losing control. Record approver identity for production promotions in regulated settings; auditors will ask who approved the wording that produced a customer-facing answer on a given date, and "the team" is not an answer.

Budget eval runtime realistically. A 1,000-case suite at a few cents per case is cheap in money but can take tens of minutes serially; parallelise with concurrency limits and cache results for unchanged cases so iteration stays fast. Tier the suites: a 100-case smoke set on every commit, the full golden set before promotion, and the safety/adversarial set on any change touching refusal or policy language. Track suite health itself — flaky cases where the gold label is debatable should be fixed or removed, because a noisy gate trains teams to ignore red results, which is worse than no gate at all.

## Interview follow-ups
**Q1: What exactly gets versioned?** System/developer/user templates, exemplars, schema, retrieval settings, model version, temperature — the full recipe that produced the output.
**Q2: How big should the regression set be?** Enough to detect the smallest drop you care about: detecting 2pp needs on the order of 1,000+ paired cases; smaller sets catch only gross breakage.
**Q3: Provider silently updates the model. Defence?** Pin versions contractually where possible, run scheduled evals against production, alert on slice drift, keep a fallback model.
**Q4: Who can edit production prompts?** Named owners, peer review, CI gate passing; emergency path exists but is logged and time-boxed.
**Q5: Offline suite passes, live metrics dip. Next?** Check slice mix shift, canary comparison, and trace samples; roll back first if harm is plausible, diagnose after.

## Cheat sheet
- Prompt + model + settings + schema = one versioned artefact.
- Log prompt_version and model_version on every request.
- Gate: overall, worst slice, safety, parse rate, cost, latency.
- Paired comparison beats eyeballing two percentages.
- Canary 5% → 25% → 100% with auto-rollback.
