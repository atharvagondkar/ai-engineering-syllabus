---
title: Drift and quality monitoring
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 98
---
# Drift and quality monitoring

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Drift is change over time in the inputs, outputs, or quality of an AI system relative to the conditions it was evaluated under. Quality monitoring is the continuous measurement that detects it: tracking input distributions, output characteristics, judge scores on sampled production traffic, user behaviour signals, and operational metrics, with alerts when they move beyond expected variation. Drift is inevitable — users, data, policies, providers, and the world change — so monitoring is not optional maintenance; it is how a launched system stays launched safely.

## Intuition

An AI feature is not a bridge; it is a garden. The model may be frozen while everything around it moves: a marketing campaign brings new user types, a policy update makes yesterday's correct answers wrong, a provider tweaks a model snapshot, seasonal queries surge. Quality decays silently because nothing crashes — answers remain fluent while becoming less right. Monitoring watches for that quiet decay, distinguishing real change from daily noise.

## How it works / Formal theory

Monitor four layers. Input drift: query topic mix, language distribution, length, embedding-space shift of incoming requests versus a reference window. Output drift: response length, refusal rate, format compliance, citation rate, tool-call patterns. Quality drift: judge scores and human audit results on sampled production traffic, acceptance/edit/escalation rates. Operational drift: latency, error rates, cost per request, provider version changes.

Statistical tools quantify distribution shift. Population Stability Index (PSI) compares binned distributions: below 0.1 roughly stable, 0.1–0.25 moderate shift, above 0.25 large. KL divergence and embedding-centroid distance serve similar roles for continuous data. Control-chart thinking separates signal from noise: alert on sustained movement beyond baseline variation (for example, beyond 3 sigma or a CUSUM accumulation), not single-day wiggles.

```text
PSI = sum over bins of (actual% - expected%) * ln(actual% / expected%)
monitor: input mix | output characteristics | sampled judge quality | user signals | ops
alert if: sustained shift beyond baseline band, sliced by segment — then diagnose via traces
```

Diagnosis follows detection: slice by segment, intent, version, and time to find where movement concentrates; pull traces from the shifted slice; classify cause — user-mix change (often benign), data/policy change (update knowledge and eval labels), provider change (pin or re-evaluate), or genuine quality regression (fix or roll back). Responses range from refreshing golden datasets, to re-tuning prompts, to retraining, to rolling back — matched to cause, not reflex.

## Diagram

```text
+-------------------------------+
| Production stream             |
+-------------------------------+
                |
                v
+-------------------------------+
| Input/output/quality monitors |
+-------------------------------+
                |
                v
+-------------------------------+
| Drift vs baseline band        |
+-------------------------------+
                |
                v
+-------------------------------+
| Diagnose via traces           |
+-------------------------------+
                |
                v
+-------------------------------+
| Fix, re-baseline              |
+-------------------------------+
                |
              <-- repeat until stop condition / budget
```

## Worked example

Hypothetical: a shopping assistant's acceptance rate slides from 31% to 26% over three weeks; no deploys. Monitoring slices show input drift: queries mentioning a newly launched product category rose from 2% to 14% of traffic after a campaign, and acceptance in that category is 15% because the catalogue knowledge and examples predate it. PSI on topic mix is 0.31 — large shift. The fix is content and eval coverage for the new category, not model surgery; hypothetical acceptance recovers to 30% overall with the category at 27%. Without drift monitoring, the team might have "fixed" the prompt globally and degraded the categories that were fine.

## Comparisons & trade-offs

| Drift type | Example cause | Detection signal | Typical response |
|---|---|---|---|
| Input / covariate | New users, campaign, seasonality | Topic/language mix, PSI, embedding shift | Expand eval coverage, adapt content |
| Concept / label | Policy or facts changed | Judge scores fall on known topics | Update knowledge, relabel evals |
| Provider / model | Silent snapshot change | Behaviour shift at a timestamp, version field | Pin version, re-run evals, canary |
| Output / behaviour | Prompt or retrieval change | Length, refusal, citation-rate shifts | Investigate change, roll back if harmful |
| Feedback / user | Expectations rise, novelty fades | CSAT/acceptance trend, mix held constant | Product improvement, not just model fix |

## Failure modes & traps

- Alerting on noise: daily wiggles paging the team until alerts get ignored. Baseline bands and sustained-shift rules.
- Monitoring only operational metrics: latency and errors green while answer quality rots. Sampled judge/human quality is essential.
- No reference window: "drift" without a baseline distribution is a vibe. Freeze reference periods and version them.
- Aggregate-only monitoring: segment drift diluted in totals. Slice by language, intent, tier, version.
- Treating all drift as bad: user-mix change may be growth; diagnosis precedes intervention.
- Judge drift confounding quality drift: the measuring instrument changed. Pin judge versions; audit with humans.

## Interview follow-ups

**Q1. What kinds of drift affect LLM systems?** Input mix, concept/policy change, provider model changes, output behaviour shifts, and user expectation change — each with different detection and response.

**Q2. How do you detect quality drift without ground truth?** Sampled production traffic scored by calibrated judges plus human audits, triangulated with behavioural signals like acceptance, edits, and escalation.

**Q3. What is PSI and how do you use it?** Population Stability Index compares binned distributions to a reference; ~0.1 moderate, ~0.25 large shift — a trigger to diagnose by slicing, not an automatic verdict.

**Q4. Acceptance dropped 5 points with no deploy. Walk through diagnosis.** Slice by segment/intent/version/time, check input mix and provider versions, pull traces from the shifted slice, classify cause, then respond proportionally.

**Q5. How do you avoid alert fatigue?** Baseline variation bands, sustained-shift rules, severity tiers, and alerts that link to sliced evidence and example traces.

## Deep dive — derivations, edge cases and decision rules

Drift monitoring is distribution comparison under noise, and the Population Stability Index is best understood through its relationship to divergence. For bins $i$ with reference shares $r_i$ and current shares $p_i$,

$$\mathrm{PSI}=\sum_i (p_i-r_i)\ln\frac{p_i}{r_i} = D_{\mathrm{KL}}(p\|r)+D_{\mathrm{KL}}(r\|p),$$

the symmetrised KL divergence between the two binned distributions (the Jeffreys divergence). Each bin's term is non-negative, so bins cannot cancel — a topic that grows and another that shrinks both add to PSI, which is correct for detecting mix change but means PSI alone cannot say whether the shift is harmful. PSI is also binning-dependent: finer bins inflate it, empty bins need smoothing, and thresholds like 0.1/0.25 are banking folklore calibrated on scorecards, not universal constants; the defensible procedure is to bootstrap PSI between two reference-period samples to learn its null distribution for your traffic volume and binning, then alert at a high percentile of that null. For quality signals over time, exponentially weighted moving averages, $z_t=\lambda x_t+(1-\lambda)z_{t-1}$, and CUSUM accumulators detect sustained small shifts faster than thresholding daily values, at the price of tuning $\lambda$ or the reference value to the shift size worth catching.

**Hypothetical sensitivity analysis.** Reference topic mix is $[0.50,0.30,0.20]$; current mix is $[0.35,0.35,0.30]$. PSI $=(-0.15)\ln(0.70)+(0.05)\ln(1.167)+(0.10)\ln(1.50)\approx 0.0535+0.0077+0.0405\approx 0.102$ — right at the conventional "moderate" boundary, driven mostly by the shrinking first topic. Now hold the proportions fixed and vary volume: with 500 requests per window, sampling noise alone gives bin-share standard errors near $\sqrt{0.5(0.5)/500}\approx 2.2$ points, and PSI values around 0.02–0.04 arise from pure noise; with 50,000 requests, the same PSI of 0.102 is overwhelmingly real. Thresholds divorced from $n$ either cry wolf on small slices or sleep through shifts on large ones. A second sensitivity: if acceptance falls 31% to 26% while mix PSI is 0.31, decompose before acting — reweighting current per-topic acceptance at reference mix separates "users changed" from "system worsened," and the two causes demand opposite responses (content coverage versus rollback).

Edge cases: concept drift where $P(y\mid x)$ changes but $P(x)$ does not — a policy update making yesterday's correct answer wrong — is invisible to input monitors and only sampled quality scoring catches it. Label delay means the freshest quality data describes last week's system. Judge drift masquerades as quality drift when the provider updates the judge; pin judge versions and run a frozen audit set through the judge on a schedule so instrument change is measured separately. Seasonality and weekly cycles make naive day-over-day comparisons alarm every Monday; compare against same-weekday baselines or model the cycle. Embedding-centroid drift can be dominated by a few outlier inputs; robust distances and per-cluster shares behave better. Alerting on dozens of sliced monitors without multiplicity control guarantees daily false pages and trained indifference.

Decision rules: monitor four layers — input mix, output characteristics, sampled judge/human quality, operational signals — each sliced by intent, language, tier, and version; calibrate PSI and quality thresholds against bootstrapped null distributions per slice volume rather than importing 0.1/0.25 blindly; require sustained breach (for example EWMA beyond three baseline sigmas, or CUSUM exceedance) before paging, with single-window spikes creating tickets, not pages; on detection, classify cause — user mix, policy/facts, provider change, own release, expectation shift — from sliced traces before intervening, and re-baseline reference windows only after a diagnosed, accepted change, versioning the new baseline so trend history stays interpretable.

### Sources

- Gama et al., *A Survey on Concept Drift Adaptation* — https://doi.org/10.1145/2523813
- Evidently AI, *documentation* — https://docs.evidentlyai.com/

## Cheat sheet

- Monitor inputs, outputs, sampled quality, user signals, ops — sliced.
- PSI: <0.1 stable, 0.1–0.25 moderate, >0.25 large; diagnose before acting.
- Alert on sustained shift beyond baseline noise, not daily wiggles.
- Causes differ: user mix, policy/facts, provider, own changes, expectations.
- Pin model and judge versions; silent changes are drift too.
- Responses: refresh evals/content, re-tune, re-evaluate, roll back — matched to cause.
