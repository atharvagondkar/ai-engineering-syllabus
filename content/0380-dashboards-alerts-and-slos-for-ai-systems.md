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

## Cheat sheet

- SLIs: quality (sampled), latency TTFT/TPOT, cost per success, errors, safety rates.
- SLOs with error budgets; burn-rate multi-window alerts, volume-gated.
- Quality-drop-no-errors is the signature AI incident — runbook starts with version splits.
- Stratified quality sampling; judge calibrated with human audits.
- Every alert: owner, runbook, first diagnostic. No exceptions.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
