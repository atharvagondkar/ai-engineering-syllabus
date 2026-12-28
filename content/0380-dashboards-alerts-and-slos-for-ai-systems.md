---
title: Dashboards, alerts and SLOs for AI systems
group: Latest — Dec 2026 update
order: 380
---
# Dashboards, alerts and SLOs for AI systems

## Definition

Dashboards, alerts and SLOs for AI systems extend service reliability practice to probabilistic quality: service level indicators (SLIs) covering quality (sampled judge/human scores, task success, acceptance rate), latency (TTFT/TPOT percentiles), cost (spend rate, cost per successful task), errors (tool/provider failure rates) and safety (guardrail-hit rate, refusal rate, policy-violation detections); SLOs set targets over windows with error budgets; alerts fire on burn rate — how fast the budget is being consumed — with runbooks attached. The distinctive challenge versus conventional SRE is quality degradation without errors: the system returns 200s with worse answers, so quality SLIs and their sampling design are first-class reliability signals.

## Intuition

An AI feature can be up, fast and cheap while becoming useless — model snapshot changed, index went stale, a prompt edit broke a slice. Conventional uptime dashboards show green throughout. Reliability for AI means defining "working" to include answer quality and safety behaviour, measuring them continuously on sampled production traffic, and paging humans when burn rate says users are being harmed at a pace that exhausts the budget. Dashboards organise this for humans; SLOs decide what matters; alerts decide when to interrupt someone. Each layer fails without the others: dashboards nobody watches, SLOs nobody measures, alerts without runbooks.

## How it works / Formal theory

SLI catalogue, dimensioned by feature/intent/model/prompt version:

```
Quality:  sampled judge score pass rate, task success, acceptance/edit rate,
          escalation rate, negative-feedback rate
Latency:  TTFT p95, TPOT p95, end-to-end p95 by intent
Cost:     spend/hour vs budget, cost per successful task, tokens per task
Errors:   provider error/timeout rate, tool failure rate, format-invalid rate
Safety:   guardrail-hit rate, refusal rate (and over-refusal proxy),
          injection-detection rate, PII-redaction hits
SLO example: 95% of sampled responses pass quality rubric over 28 days;
             TTFT p95 < 1.5s; cost per successful task < budget X
Burn-rate alert: budget consumption 14x sustainable over 1h (page),
                 3x over 6h (ticket) — multi-window, volume-gated
```

Sampling design for quality SLIs: stratified sample of production traces scored by calibrated judge, with human audit subsample to detect judge drift; sample size set so SLI confidence intervals are narrower than alert thresholds. Alert hygiene: every alert has owner, runbook, and a defined first diagnostic (version-split view, slice breakdown, recent changes). Quality-drop-with-no-errors runbook: check version attribution (prompt/model/index changes), input-mix drift, slice concentration, provider status; mitigate by rollback of the implicated version or routing change; confirm via SLI recovery. Dashboard design: top row SLO status and burn, then quality/latency/cost/safety panels split by version and intent, exemplars linking to traces.

## Diagram

```text
+--------------------------------------------------------------------+
| Dashboards, alerts and SLOs for AI systems                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. SLIs: quality (sampled), latency TTFT/TPOT, cost per success,   |
| errors, safety rates                                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. SLOs with error budgets; burn-rate multi-window alerts, volume- |
| gated                                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Quality-drop-no-errors is the signature AI incident - runbook   |
| starts with version splits                                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Stratified quality sampling; judge calibrated with human audits |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: claims assistant SLOs — quality pass rate ≥92% sampled over 28 days, TTFT p95 <2s, cost per resolved claim within budget, guardrail-hit rate monitored with anomaly alerts. Tuesday 10:00 burn-rate alert: quality budget consuming at 9× sustainable over 2 hours, error rates normal, latency normal. Dashboard version split: prompt v47 deployed 09:30; quality pass rate v47 84% vs v46 93%, concentrated in coverage-question intent. Runbook executed: rollback to v46, quality recovers within an hour, incident review finds v47 removed a citation instruction, causing unsupported claims the judge penalised. Error budget consumed: 6% — no freeze required, but v47 re-enters only through eval gates with a coverage slice added. The system was never "down"; reliability practice caught it anyway.

## Comparisons & trade-offs

| Signal class | Detects | Latency to detect | Cost | Blind spot |
|---|---|---|---|---|
| Uptime/errors | Outages | Minutes | Low | Silent quality decay |
| Latency/cost SLOs | Performance/economic harm | Minutes–hours | Low | Wrong-but-fast answers |
| Sampled quality SLI | Quality regression | Hours (sampling) | Judge spend | Judge bias/drift |
| User feedback rates | Real-user impact | Hours–days | Low | Self-selection bias |
| Safety/guardrail rates | Attack/policy shifts | Minutes–hours | Low | Novel attack classes |

## Failure modes & traps

- **Green-dashboard syndrome:** uptime/latency panels without quality SLIs certify a decaying system. Quality belongs on the top row.
- **Unsampled quality claims:** judge scoring on convenience samples (only thumbs-downs) cannot estimate population quality. Stratified sampling with known denominators.
- **Alert without runbook/owner:** pages that teach ignoring. Every alert: owner, first diagnostic, mitigation options.
- **Thresholds inside noise:** SLI sampling error wider than alert bands → flapping. Size samples and windows to the decision.
- **Refusal-rate naivety:** rising refusals may mean attack wave or over-refusal regression; pair with benign-traffic success and guardrail categories before acting.

## Interview follow-ups

**Q: What SLOs do you set first?** A: Quality pass rate on sampled traffic, TTFT/total latency percentiles, error rate, and cost per successful task — each with window, budget and owner. Safety rates as anomaly alerts until baselines stabilise.

**Q: Quality SLI drops, errors flat — response?** A: Version-split and slice-split views, recent change review (prompt/model/index/provider), sample failing traces, rollback implicated version, verify recovery, add regression cases.

**Q: How do you size quality sampling?** A: From required detection speed and SLI precision: enough scored traces per window that intervals are narrower than burn thresholds, stratified by intent/version.

**Q: Error budget exhausted — then what?** A: Freeze risky changes, prioritise reliability/quality work, tighten gates until budget recovers. Budgets only matter if exhaustion has consequences.

**Q: Cost SLO breach vs quality SLO breach priority?** A: Pre-agree with product: usually quality/safety page first, cost alerts ticket unless burn threatens budget materially. Routing degradations must respect quality floors.

## Deep dive — derivations, edge cases and decision rules

An SLO is a ratio over a defined population, so the first derivation is accounting rather than chart design. If $G$ events are good and $V$ are valid, the service-level indicator is $G/V$; events excluded as invalid must be named in advance, or every incident can be reclassified away. For target $S$, the error budget fraction is $1-S$. Burn rate compares the current bad fraction $e$ with the budget rate: a burn of 1 exactly exhausts the budget over the SLO window, while burn $B$ exhausts it in roughly $\text{window}/B$. Quality SLIs add estimator variance because a judge usually scores a sample, not every answer. With sampled pass rate $\hat q$ from $m$ judged cases, uncertainty scales as $\sqrt{\hat q(1-\hat q)/m}$, and that uncertainty belongs on the dashboard beside the point estimate.

$$\mathrm{SLI}=\frac{G}{V},\qquad B=\frac{e}{1-S},\qquad T_{\mathrm{exhaust}}\approx\frac{T_{\mathrm{window}}}{B},\qquad \mathrm{SE}(\hat q)\approx\sqrt{\frac{\hat q(1-\hat q)}{m}}$$

**Second hypothetical (distinct from the worked example).** Consider a research assistant with a 95% judged-quality SLO over 28 days, hence a 5% bad-answer budget. A bad deploy makes 11% of sampled answers fail for six hours, so $B=0.11/0.05=2.2$ and, if sustained, the budget lasts about $28/2.2=12.7$ days; six hours consumes $2.2\cdot6/(28\cdot24)\approx2.0\%$ of the monthly budget. If the judge samples 20,000 answers per day, the standard error near 95% is only about 0.15 percentage points, so 89% passing is unmistakably real. Sensitivity flips at low volume: with 300 judged answers, the same standard error is roughly 1.26 points, and a dip to 92% could be sampling noise plus judge variance. Latency needs the same discipline: p95 time-to-first-token over all requests can improve while a long-context cohort breaches, because the cohort is too small to move the global percentile.

Failure modes are often definitional. A composite “healthy” score can hide a guardrail regression behind faster responses. Judge drift after a judge-model upgrade can manufacture an incident or erase one, while delayed human labels make the freshest window look artificially clean. Cost per request falls if the system starts refusing hard questions, so cost SLOs must be paired with resolution or pass rate. Alerts on raw error percentage page for statistically meaningless wiggles at night and sleep through slow budget leaks during peak traffic. Dashboards that split by model version but not by prompt, retriever index, tool schema and traffic cohort leave the responder with a red graph and no lever.

Use multi-window burn rules rather than a single threshold. If burn exceeds about 14 over one hour and remains elevated over five minutes, then page immediately, because roughly 2% of a 28–30 day budget is being spent in that hour. If burn exceeds 6 over six hours with a confirming 30-minute window, then page during working hours or escalate according to user impact. If burn stays above 1 for three days, then create a reliability ticket and slow risky launches even though no single hour looks dramatic. If judged quality falls but the sample is under roughly 1,000 cases or the judge version changed inside the window, then verify with a frozen judge and human spot-check before rollback. If latency, quality and cost move in opposite directions, then decide from the paired SLOs, never from the metric that happens to flatter the release.

Dashboards should separate the paging view from the diagnostic view. The paging view answers three questions in under a minute: which SLO is burning, since when, and which release or cohort changed. The diagnostic view can then expose judge-score distributions, retrieval hit rates, tool-error classes, token-cost percentiles and exemplar traces. Percentiles deserve the same care as ratios: p95 time-to-first-token computed over five minutes at low traffic may be the second-slowest of forty requests, so display request count beside every percentile. Annotate deploys, index rebuilds, judge changes and traffic campaigns directly on the graph, because an unannotated step change invites responders to blame the model for a marketing launch.

### Sources

- [Google SRE Workbook — alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [OpenTelemetry — semantic conventions](https://opentelemetry.io/docs/specs/semconv/)

## Cheat sheet

- SLIs: quality (sampled), latency TTFT/TPOT, cost per success, errors, safety rates.
- SLOs with error budgets; burn-rate multi-window alerts, volume-gated.
- Quality-drop-no-errors is the signature AI incident — runbook starts with version splits.
- Stratified quality sampling; judge calibrated with human audits.
- Every alert: owner, runbook, first diagnostic. No exceptions.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
