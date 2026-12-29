---
title: 'FDE business-value delivery for engineers: baselining the customer''s current process, outcome instrumentation, value reporting and the renewal/expansion evidence pack'
group: Latest — Dec 2026 update
order: 532
---

# FDE business-value delivery for engineers: baselining the customer's current process, outcome instrumentation, value reporting and the renewal/expansion evidence pack

> L20. Forward Deployed Engineering (FDE) syllabus (2026) · Agent Engineer course

## Definition

FDE business-value delivery for engineers is the delivery layer a build-only agent course does not teach: baselining the customer's current process before building (volume, cycle time, error rate, cost per case, who feels the pain), instrumenting outcomes in the product from day one (completed jobs, acceptance/override, time saved, quality delta versus baseline), reporting value in the customer's units with honest attribution, and assembling the renewal/expansion evidence pack — baseline to pilot to production deltas, adoption by team, risks retired, next-value backlog. The engineer owns the instrumentation; the PM/FDE owns the commercial conversation. Without the baseline, every later value claim is theatre.

> Evidence note: Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled.

## Intuition

Agents demo on capability and renew on evidence. The failure mode is familiar: a pilot that everyone calls successful, followed by a finance review asking what changed, in what units, compared with what — and nobody can answer because the 'before' was never measured and the product emits usage logs, not outcome events. Baselining feels slow before the build and is the only thing that makes the after legible. Attribution honesty is the other half: seasonality, volume mix and concurrent process changes confound naive before/after deltas, and an evidence pack that admits confounders survives scrutiny that a inflated ROI claim does not. This framing comes from the seed poster's FDE angle, not from the course itself, which has no discovery, pilot or adoption module.

## How it works / Formal framework

- **Baseline before building.** Measure the current process in the customer's units: cases per week, cycle time distribution, error/rework rate, cost per case, where pain concentrates. Agree the baseline and the target metric with the customer before the pilot; retrofitted baselines are negotiated fiction.

- **Outcome instrumentation from day one.** Emit events for completed jobs, acceptance/override by operators, time saved per case, quality delta on sampled review — joined to tenant, team and case type. Usage (logins, calls) is not value; verified completed work is.

- **Honest attribution.** Report deltas with confounders named: volume/mix shifts, seasonality, concurrent changes, selection effects in pilot teams. Use comparison cohorts or phased rollout where possible; state what the evidence cannot prove.

- **Value reporting in customer units.** Hours returned, cycle-time reduction, error-rate change, cost per resolved case — in the units finance already budgets. Translate model metrics (accuracy, containment) into those units or do not present them as value.

- **Renewal/expansion evidence pack.** Baseline -> pilot -> production deltas, adoption by team, risks retired (security, compliance, operational), support burden, and the next-value backlog ranked by measured pain. Assemble continuously, not in the renewal month.

- **Engineer/FDE split.** Engineers own event design, data quality and reproducible queries; FDE/PM owns stakeholder agreement on baseline, targets and the commercial narrative. Both sign the evidence pack; neither inflates it.

$$ \text{value} = (\text{baseline cost per case} - \text{current cost per case}) \times \text{verified completed cases} - \text{run cost} $$

## Diagram

```text
Baseline (volume, cycle time, errors, cost/case) agreed pre-pilot
  -> instrument outcomes (completed jobs, acceptance, time saved)
  -> report deltas in customer units, confounders named
  -> evidence pack: adoption, risks retired, next-value backlog
```

## Worked example

Hypothetical worked example (illustrative only). Before building a claims-triage agent, the team baselines two weeks: median cycle time, rework rate and cost per claim by type, agreed with operations. Instrumentation emits completed-triage events with operator acceptance/override and sampled quality review. Pilot report: cycle time down on in-scope claim types, flat on a comparison type the agent does not touch, override concentrated in one ambiguous category that becomes the next backlog item. Finance accepts the delta because the comparison cohort and confounders are shown, not hidden. Renewal pack reuses the same queries at production scale. Invented scenario; baseline-first, outcome events and honest attribution are the transferable discipline.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|

| Baseline + outcome events | Renewable evidence; finance-legible | Upfront measurement effort | Any pilot meant to convert |

| Usage dashboards only | Easy; looks alive | No value proof at renewal | Internal tools, no commercial gate |

| Vendor ROI calculator | Fast sales artefact | Unverifiable; collapses under scrutiny | Never as evidence |

| Before/after without cohort | Simple story | Confounded by mix/seasonality | Only with confounders stated |

## Failure modes & traps

- Building first and baselining later — the 'before' becomes unrecoverable.

- Reporting usage or model accuracy as business value.

- Attributing every improvement to the agent while hiding mix/seasonality confounders.

- Pilot teams cherry-picked for enthusiasm, then generalised to the whole org.

- Assembling the evidence pack in the renewal month from logs never designed for it.

## Interview follow-ups

**1. What if the customer will not baseline?**

Shrink the pilot to a measurable slice, instrument from day one, and state plainly that value claims will be bounded by the missing baseline.

**2. Which outcome event matters most?**

Verified completed jobs accepted by operators, joined to case type and team — the unit finance can price.

**3. How do you handle confounders?**

Comparison cohorts/phased rollout, mix-adjusted deltas, confounders named in the report.

**4. Who owns what?**

Engineer: events, data quality, reproducible queries. FDE/PM: baseline agreement, targets, commercial narrative.

**5. What goes in the expansion case?**

Measured pain remaining, adoption headroom by team, risks already retired, next-value backlog ranked by evidence.

## Mastery check

- Write a baseline + value-report template for one deployment.

- Design outcome events (completed, accepted, overridden) with tenant/team joins.

- Produce a delta report with a comparison cohort and confounders named.

- Assemble a mock renewal evidence pack from pilot data.

## Sources

- Seed post, Hossein Hashemi, 2026-12-28 — https://lnkd.in/p/dBBcBPmF (exact wording unverified in public search; FDE/business-value framing is the poster's, not the course's)

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md
