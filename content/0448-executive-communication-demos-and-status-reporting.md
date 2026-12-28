---
title: Executive communication, demos and status reporting
group: Latest — Dec 2026 update
order: 448
---
# Executive communication, demos and status reporting

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Executive communication, demos, and status reporting are how FDEs keep sponsors informed and decisions moving: narratives tied to business metrics, demos designed to prove value honestly, and status that surfaces risks and blockers early. The audience is time-poor and decision-oriented; the artefact is usually a short update, a steering-committee session, or a demo on real customer cases. Done well, it converts technical progress into continued funding, access, and expansion decisions.

## Intuition

Executives do not fund activity; they fund outcomes and risk reduction. An update listing features shipped forces them to guess why it matters, while an update leading with metric movement, decisions needed, and risks with owners lets them act in minutes. Demos carry the same burden: a polished script proves the team can rehearse, whereas live performance on the customer's own unseen cases, with failures handled transparently, proves the system can be trusted.

## How it works / Formal theory

Structure exec updates as: outcome headline (metric versus baseline and target), evidence (adoption, quality gates, impact), risks/blockers with owners and dates, decisions needed with options and recommendation, next milestones. Keep a consistent metric set across updates so trends are visible; changing metrics mid-pilot reads as hiding. Demo design: use real customer cases, ideally drawn live or randomly; show the workflow end-to-end including approval/escalation; include a known limitation and its mitigation; end with the metrics and the decision being asked. Steering committees need pre-reads, decision logs, and explicit escalation paths for blocked dependencies (data access, security review, staffing).

```text
exec update skeleton (1 page / 10 minutes):
  headline: pilot metric vs baseline vs target, on track / at risk / off track
  evidence: adoption %, quality gate results, impact (time/cost), user quotes (real)
  risks & blockers: each with owner, date, mitigation, escalation if needed
  decisions needed: options, trade-offs, recommendation, decision date
  next milestones: dated, owned, tied to go/no-go criteria
demo rules: real cases, unseen where possible; show approval + failure handling;
            report gate metrics; close with the ask
```

Honest status is a trust asset: mixed results reported early with a plan preserve credibility; surprises at the steering committee destroy it. Quantify impact in the customer's units (hours, cycle time, cost per case, risk reduced) with baselines stated, and separate measured results from projections. Tailor depth: sponsors get outcomes and decisions, working-level stakeholders get detail, and both get the same numbers.

## Diagram

```text
+--------------------------------------------------------------------+
| Executive communication, demos and status reporting                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Lead with outcome metric versus baseline/target                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Consistent metric set across updates                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Risks/blockers with owners and dates                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Demo on real unseen cases; show escalation and a known          |
| limitation                                                         |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: week-4 pilot update for a support-agent deployment with mixed results. Headline: handling time down 22% against a 30% target — at risk. Evidence: adoption 68% of eligible agents, quality gate passed (task success 91% versus 90% threshold), but refund-related cases escalate at twice the expected rate, dragging the average. Risk: integration access for the billing system, owned by customer IT, needed by week 6 or scope slips. Decision needed: approve billing-system access expedite, or accept pilot scope reduction to non-refund cases with revised target. Recommendation with trade-offs stated. Demo: three live tickets drawn from that morning's queue, one escalated correctly with reasoning shown. In this hypothetical, the sponsor expedites access in the meeting because the decision was framed with options and consequences — the update did its job, which is producing decisions, not applause.

## Comparisons & trade-offs

| Format | Strength | Weakness | Use for |
|---|---|---|---|
| 1-page written update | Async, auditable, trendable | No live Q&A | Weekly sponsor rhythm |
| Steering committee | Decisions, escalation | Scheduling cost | Milestones, blockers, go/no-go |
| Live demo on real cases | Trust, tangibility | Failure risk live | Proof points, expansion asks |
| Dashboard link | Always current | Nobody reads without narrative | Supporting evidence |
| Deep-dive session | Technical scrutiny | Exec time cost | Security/architecture reviewers |

## Failure modes & traps

- **Activity reporting**: features shipped, meetings held; no metric movement or decisions.
- **Metric switching**: new measures each update; trends and accountability vanish.
- **Scripted demo only**: executives discount it; first production surprise confirms their scepticism.
- **Risks hidden until late**: blockers surface at go/no-go when options are gone.
- **Projections as results**: forecast impact presented as measured; finance finds out.
- **No explicit ask**: update ends without decisions, owners, or dates; momentum stalls.

## Interview follow-ups

**Q1. Structure an exec update for a pilot at week 4 with mixed results.** Headline metric versus target, evidence (adoption/quality/impact), risks with owners, decisions with options and recommendation, dated milestones.

**Q2. How do you demo to executives honestly?** Real unseen cases, end-to-end workflow including escalation, known limitation shown, gate metrics reported, close with the decision ask.

**Q3. How do you report bad news?** Early, quantified, with cause analysis, mitigation plan, options, and what you need from them; never surprise a steering committee.

**Q4. Which metrics belong in every update?** The pilot's agreed set: primary impact, adoption, quality gates, guardrails — consistent across updates for trend visibility.

**Q5. Sponsor disengaged. What do you do?** Shorten to decisions and outcomes, tie to their stated priorities, use champions' results, and escalate blockers with options rather than complaints.

## Deep dive — derivations, edge cases and decision rules

Executive reporting is a forecasting exercise disguised as a status update. The sponsor needs three numbers: where the metric is, where it will land at the current rate, and what decision changes that landing point. Forecast landing as current achievement plus remaining capacity multiplied by observed delivery rate, and attach uncertainty that widens with the number of external dependencies. A red-amber-green status should be derived from that forecast rather than from mood: green when the forecast meets target, amber when it lands within an agreed tolerance, red when it misses even under optimistic assumptions. Demos carry their own arithmetic. If a single live case succeeds with probability $p$, a three-case demo succeeds cleanly with probability $p^3$; at $p=0.91$ that is about $75\%$, meaning one demo in four contains a visible failure you should be ready to narrate rather than fear.

$$P(\text{clean demo of }k\text{ cases})=p^k, \qquad \text{Forecast}=\text{actual}+\text{remaining}\times\text{rate}$$

The decision deadline is also derivable: it is the milestone date minus the lead time of the longest dependency the decision unlocks, which is why asking for access approval in the meeting where it is already late converts a manageable risk into a certain slip.

**Second hypothetical.** Suppose, hypothetically, an insurer's steering group reviews a claims-intake pilot at week six of ten, targeting $70\%$ straight-through processing. Current performance is $52\%$ on the pilot cohort, improving by roughly three percentage points a week as document types are tuned. A naive forecast gives $52+4\times3=64\%$ at week ten, inside an amber tolerance of five points below target only if the improvement rate holds. Sensitivity check: if the rate halves to $1.5$ points a week because the remaining document types are the messy handwritten ones, the forecast falls to $58\%$ and the honest status is red today, while there is still time to narrow scope to printed documents and protect the date. Presenting both rates, and naming which document mix drives the difference, lets executives choose scope rather than discover the miss at week ten.

Edge cases undermine otherwise sound updates. The sponsor who can decide may be absent, and a room full of delegates will happily note risks they cannot retire. Cherry-picked demo cases are detected quickly by operators in the room and cost more credibility than an honest failure explained well. Metrics get gamed once they become targets: handling time falls because agents close tickets prematurely, and the executive chart improves while customer outcomes rot. Averaging hides the story, since a healthy mean can combine one excellent site with one failing site that needs a different intervention. Finally, reporting only vendor-side milestones, such as features shipped, while the customer's dependency slips, produces a green report and a missed launch.

Apply thresholds consistently. If the forecast lands below $90\%$ of target, then report amber with a named recovery lever; below $80\%$, report red and bring scope options. If a decision's lead time means it must be taken this week to protect the milestone, then put the decision, its options and its consequences on the first slide, not in an appendix. If demo success probability per case is below about $0.9$, then rehearse failure narration and keep a recorded fallback, while still showing at least one unscripted case. If a metric improves while its paired quality metric worsens for two consecutive periods, then flag gaming explicitly. If no decision is needed and the forecast is green, then shorten the meeting; executive attention is a budget too.

Prepare for the questions behind the questions. When an executive asks whether the pilot is on track, they usually mean whether to keep funding it, expand it or quietly kill it, and the answer should address that decision directly. Bringing the cost of delay, the cost of expansion and the evidence that would change your own recommendation shows the update is a decision aid rather than a defence brief, and it invites the sponsor to co-own the trade-offs.

### Sources

- [Palantir — Integrated platforms: AIP, Foundry, and Apollo](https://www.palantir.com/docs/foundry/architecture-center/platforms)
- [Anthropic — Forward Deployed Engineer role](https://job-boards.greenhouse.io/anthropic/jobs/5302966008)

## Cheat sheet

- Lead with outcome metric versus baseline/target; activity is supporting detail.
- Consistent metric set across updates; trends build credibility.
- Risks/blockers with owners and dates; decisions with options and recommendation.
- Demo on real unseen cases; show escalation and a known limitation.
- Separate measured results from projections, always.
- Every update ends with asks, owners, and dates.
