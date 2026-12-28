---
title: Feedback capture linked to traces
group: Latest — Dec 2026 update
order: 379
---
# Feedback capture linked to traces

## Definition

Feedback capture linked to traces attaches user and system quality signals — thumbs up/down, star ratings, edits, regenerations, copy actions, escalations to humans, task completion/abandonment, explicit corrections — to the trace ID of the run that produced the output. The linkage is the point: a thumbs-down alone is a mood; a thumbs-down joined to the full span tree, versions, retrieved evidence and tool calls is a debuggable, curatable eval case. Feedback pipelines validate and deduplicate signals, join them to traces in the observability store, aggregate by slice/version, and route negative examples into failure review and golden-set curation.

## Intuition

Users are the largest evaluation workforce you will ever have, and their signals are wasted if they land in a spreadsheet divorced from system context. Most products collect ratings and then cannot answer "show me the failing runs" because the rating stored no trace reference, or the trace was sampled away. Designing capture so every feedback event carries trace ID, timestamp, signal type and optional free text — and retaining traces that receive feedback regardless of sampling — converts ambient user sentiment into a failure-mining asset and a launch-quality metric.

## How it works / Formal theory

Signal taxonomy by strength: explicit negative with comment (highest value, rarest), explicit negative bare, edits/regenerations (implicit dissatisfaction with effort signal), escalation to human, abandonment mid-task, explicit positive, copy/share (implicit positive). Capture mechanics: client sends trace/run ID returned with the response; feedback endpoint validates ownership (feedback only from the run's user/session), rate-limits, and writes an event linked to the trace — in OTel terms, an event/log record or evaluation-result style annotation carrying score and label. Pipeline:

```
capture (trace_id, signal, comment?, timestamp, user cohort)
 -> join to trace store; force-retain linked traces
 -> aggregate rates by version/slice/intent with volume denominators
 -> triage negatives: cluster by failure type (judge-assisted + human review)
 -> curate confirmed failures into golden set (sanitised)
 -> verify fixes against those cases; watch signal rates post-release
```

Bias awareness: feedback is self-selected — unhappy users and delighted users over-report; rates are comparable across versions/slices, not absolute quality. Denominators matter: negative-feedback rate per 1,000 completed tasks, split by intent, beats raw counts. Edit distance between model output and user-corrected version is a rich signal for writing/coding assistants. Privacy: comments may contain personal data; treat feedback store with production-data controls, sanitise before eval-set entry.

## Diagram

```text
+--------------------------------------------------------------------+
| Feedback capture linked to traces                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Every feedback event carries trace ID                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Rates per completed task by slice/version - never raw counts    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Cluster negatives, curate confirmed failures into golden set,   |
| verify fixes                                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Feedback is self-selected: compare across versions, not as      |
| absolute quality                                                   |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: writing assistant with thumbs and edit tracking. After a prompt change, thumbs-down rate rises 1.9% → 2.6% overall; version-split aggregation shows the rise concentrated in formal-email intent (4.1%), while other intents are flat. Linked traces for 60 negative formal-email runs: judge-assisted clustering finds tone too casual in 70% — the conciseness prompt removed formality markers. Curated cases enter the golden set as a tone slice; prompt revised with intent-conditional formality; offline tone slice recovers, online negative rate returns to 1.8% within a week of canary. Without trace linkage, the team would have seen a vague satisfaction dip and debated anecdotes.

## Comparisons & trade-offs

| Signal | Volume | Specificity | Bias | Best use |
|---|---|---|---|---|
| Thumbs/ratings | Low–moderate | Low without comment | Self-selection | Version/slice trend rates |
| Comments/corrections | Low | High | Vocal minority | Failure discovery |
| Edits/regenerations | Moderate–high | Moderate | Task-dependent | Implicit quality, effort |
| Escalation/abandonment | Moderate | Moderate | Workflow confounds | Task-success proxy |
| Sampled judge scoring | Controlled | High | Judge bias | Calibrated quality estimate |

## Failure modes & traps

- **Unlinked feedback:** ratings stored without trace IDs are unactionable. Return run IDs with responses; require them on feedback submission.
- **Sampled-away traces:** feedback arrives for a trace retention already dropped. Force-retain on feedback; keep structure longer than payloads.
- **Rate without denominator:** counts rise with traffic growth and panic teams. Rates per completed task, by slice, with volume minimums.
- **Gaming and abuse:** feedback brigading or accidental clicks; validate ownership, rate-limit, and weight explicit-with-comment signals in triage.
- **Privacy leakage into eval sets:** comments and traces sanitised before curation; access controls follow the data.

## Interview follow-ups

**Q: How do you make feedback actionable?** A: Trace linkage, slice/version aggregation with denominators, clustering of negatives, and a staffed path from cluster to golden-set case to verified fix. Collection without the loop is decoration.

**Q: Thumbs-down rate vs judge scores — which do you trust?** A: Judge sampling for calibrated quality levels; feedback rates for real-user impact and failure discovery. Divergence between them is itself a finding.

**Q: How do you encourage useful feedback?** A: Low-friction signals at the moment of use, optional comment prompts on negative, and visible responsiveness. Never gate task completion on rating.

**Q: Edit signals in coding/writing tools?** A: Acceptance rate and edit distance per suggestion, by task type; large edits after acceptance indicate near-miss quality that thumbs miss.

**Q: Retention policy?** A: Feedback-linked traces retained through triage and curation; aggregates long-term; payloads under standard sensitive-data retention.

## Deep dive — derivations, edge cases and decision rules

Treat feedback as a sampled, self-selected measurement, not as a census of quality. Let $N$ be completed tasks in a window, $n$ the tasks receiving any explicit signal, and $x$ the negative signals. Two different rates answer different questions: the conditional negativity $p=x/n$ describes people who bothered to react, whereas the population burden $r=x/N$ estimates how often a served task provokes a complaint. Confusing them makes a user-interface change that merely makes the thumbs button more prominent look like a quality collapse, because $n$ rises while underlying failures stay fixed. For the conditional rate, sampling uncertainty is approximately $\sqrt{p(1-p)/n}$, so a slice with few reactions cannot support the same conclusion as the global stream even if its percentage looks dramatic.

$$r=\frac{x}{N},\qquad \hat p=\frac{x}{n},\qquad \mathrm{SE}(\hat p)\approx\sqrt{\frac{\hat p(1-\hat p)}{n}},\qquad \text{negatives per 1,000 tasks}=1000r$$

**Second hypothetical (distinct from the worked example).** Suppose a support copilot completes 400,000 tasks in a week, 0.8% receive feedback, and 12% of that feedback is negative. Then $n=3{,}200$, $x=384$, and the burden is $0.96$ negatives per 1,000 tasks. A billing slice with 20,000 tasks, 160 reactions and 32 negatives has $\hat p=20\%$, but its standard error is $\sqrt{0.2\cdot0.8/160}\approx3.2$ percentage points, giving a rough 95% interval of 13.8% to 26.2%. That is still separated from 12%, so investigation is warranted, yet ranking billing against another slice at 17% would be noise-chasing. Sensitivity is dominated by propensity: if a new prompt solicits feedback mainly after long answers, $n$ may double and $\hat p$ may fall without any model improvement, while $r$ can rise simply because more unhappy users were invited to speak. Always report $N$, $n$, $x$, coverage $n/N$, and the rate together, segmented by solicitation surface.

Edge cases begin with identity and timing. A trace identifier returned to a browser is a capability if the feedback endpoint does not check that the caller owns that run; attackers can then poison another tenant's metrics or enumerate valid runs. Duplicate taps, retries, edited comments and a user changing thumbs-down to thumbs-up need an idempotency key and a last-write rule, otherwise one angry session becomes twenty failures. Late feedback is equally treacherous: a correction arriving after trace retention expires joins to nothing, while an edit made for personal style is not necessarily evidence that the original answer was wrong. Regeneration can mean “give me another variant”, abandonment can mean a phone call interrupted the task, and copy can precede pasting into a complaint. Free-text comments may contain credentials or personal data, so promotion into a golden set requires redaction and a check that the linked trace itself is legally retainable.

Decision rules should combine magnitude, volume and corroboration. If a slice has $n<100$ reactions in the window, then aggregate it over a longer period and do not page on its percentage. If negatives per 1,000 tasks rise by at least 50% relative to a matched baseline, the confidence interval for $\hat p$ excludes that baseline, and coverage changed by less than 20%, then open a quality incident and pull linked traces. If coverage jumps first, then treat the movement as instrumentation change until a holdout surface confirms it. If explicit negatives cluster on traces sharing a prompt, retriever or tool version, then freeze that version's rollout before debating global averages. If comments allege safety, privacy or financial harm, then route single cases immediately regardless of rate, because severity is not diluted by a large denominator.

A further refinement is to weight signals by diagnostic value rather than counting every click equally. A bare thumbs-down says something failed; an edit with a large normalised edit distance shows where; an escalation after three regenerations reveals effort already spent. A practical triage score can rank traces by severity, novelty of the failure cluster and slice importance, so reviewers see a representative queue instead of the loudest recent complaints. Track the conversion from feedback to confirmed defect: if hundreds of negatives produce almost no reproducible cases, the capture surface may be collecting taste, latency frustration or misunderstanding of the product boundary. That distinction decides whether the fix belongs in the model, the interface copy or the onboarding flow.

### Sources

- [Langfuse — evaluation scores attached to traces](https://langfuse.com/docs/evaluation/scores/overview)
- [OpenTelemetry — semantic conventions](https://opentelemetry.io/docs/specs/semconv/)

## Cheat sheet

- Every feedback event carries trace ID; linked traces force-retained.
- Rates per completed task by slice/version — never raw counts.
- Cluster negatives, curate confirmed failures into golden set, verify fixes.
- Feedback is self-selected: compare across versions, not as absolute quality.
- Sanitise comments/traces before eval use; production-grade access control.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
