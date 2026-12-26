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

## Cheat sheet

- Lead with outcome metric versus baseline/target; activity is supporting detail.
- Consistent metric set across updates; trends build credibility.
- Risks/blockers with owners and dates; decisions with options and recommendation.
- Demo on real unseen cases; show escalation and a known limitation.
- Separate measured results from projections, always.
- Every update ends with asks, owners, and dates.
