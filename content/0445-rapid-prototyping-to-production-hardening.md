---
title: Rapid prototyping to production hardening
group: Latest — Dec 2026 update
order: 445
---
# Rapid prototyping to production hardening

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Rapid prototyping to production hardening is the FDE discipline of building fast to learn — days, with real customer data and users — then systematically hardening the surviving prototype into a production system: authentication and authorisation, evaluation gates, observability, error handling, load behaviour, security controls, and supportability. Equally important is knowing what to throw away: prototype shortcuts that must be rewritten rather than patched, and prototype features users did not value.

## Intuition

A prototype answers "is this valuable and feasible?"; production answers "can strangers rely on this at scale, safely, for a year?" Confusing the two is the classic FDE failure in both directions: gold-plating a prototype nobody wants, or scaling a demo that lacks auth, evals, and error handling into a trust-destroying launch. The skill is sequencing: learn the riskiest unknowns first with the cheapest build, then harden in order of risk once value is proven.

## How it works / Formal theory

Prototype phase (days to ~2 weeks): narrow workflow slice, real but bounded data, hard-coded where safe, human-in-loop by default, success measured by user behaviour and eval signal on real cases. Explicitly log shortcuts taken (auth stubbed, single tenant, no retries) as hardening debt with owners. Hardening phase works a checklist by risk: identity and authorisation (SSO, per-user/per-agent permissions, ACL-correct retrieval), eval gates in CI, observability (traces, cost/latency/quality dashboards, alerts), reliability (timeouts, retries with backoff, idempotency, queueing for long tasks, graceful degradation when models/tools fail), data protection (PII handling, retention, deletion), load and cost testing at expected peak multiples, and supportability (runbooks, admin tooling, audit logs).

```text
hardening checklist (risk-ordered):
  [ ] authN/authZ: SSO, least privilege, ACL-correct data access
  [ ] eval gates: golden set in CI, slice thresholds, regression blocking
  [ ] observability: traces, quality/cost/latency dashboards, alerts
  [ ] reliability: timeouts, retries+jitter, idempotency, DLQ, degradation modes
  [ ] data: PII redaction, retention/deletion, encryption, audit log
  [ ] load/cost: peak x3 test, per-tenant budgets, rate-limit behaviour
  [ ] support: runbooks, kill switch, rollback, on-call ownership
throw-away test: if fixing a shortcut costs >60% of rewrite, rewrite it cleanly
```

Timeboxing protects both phases: prototype has a decision date (proceed, pivot, stop); hardening has a launch gate (checklist complete or risks explicitly accepted by named owners). Stakeholder communication keeps the distinction visible — demo applause is not launch approval, and the hardening timeline is quoted before the prototype creates unrealistic expectations.

## Diagram

```text
+--------------------------------------------------------------------+
| Rapid prototyping to production hardening                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Prototype learns value/feasibility                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Log every shortcut as hardening debt with an owner              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Harden by risk: auth/ACLs, eval gates, observability,           |
| reliability, data, load/cost, support                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Timebox both phases; launch gate decides, not demo applause     |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an FDE prototypes a procurement-contract assistant in 6 days: uploaded contracts, extraction of key clauses, Q&A with citations, tested by 8 procurement managers on real agreements. Signal is strong: clause lookup time falls from ~25 minutes to ~4, and users ask for portfolio-wide search. Hardening over the next 5 weeks: SSO with group-based ACLs so contracts are visible only to owning teams, golden set of 350 contracts with lawyer-labelled clauses gating CI at 95% extraction accuracy, traces and cost dashboards, queue-based ingestion with DLQ for parse failures, PII/redaction rules for personal data in contracts, load test at 3x month-end peak, and a kill switch plus rollback runbook. Two prototype components are discarded: the single-tenant data model and a hard-coded prompt chain, rewritten rather than patched. Launch to 120 users passes the gate review; the prototype's 6 days bought the evidence that justified 5 weeks of hardening.

## Comparisons & trade-offs

| Dimension | Prototype | Production |
|---|---|---|
| Goal | Learn value/feasibility | Reliable value at scale |
| Users | Named pilot cohort | All eligible users, self-serve |
| Auth/data | Bounded, supervised | SSO, ACLs, retention/deletion |
| Quality | Spot evals, user feedback | CI eval gates, online monitoring |
| Reliability | Happy path + manual recovery | Retries, idempotency, degradation, SLOs |
| Support | FDE in the room | Runbooks, on-call, audit logs |
| Lifespan | Days-weeks, disposable | Quarters-years, maintained |

## Failure modes & traps

- **Demo scaled directly**: prototype lacks auth/evals/error handling; launch incident destroys trust.
- **Gold-plated prototype**: months building platform before validating value with users.
- **Shortcut debt unlogged**: stubbed auth and single-tenancy forgotten until security review.
- **Hardening without eval gates**: reliable system confidently producing wrong answers.
- **No throw-away decisions**: prototype architecture patched indefinitely; rewrite cost only grows.
- **Expectation mismatch**: stakeholders assume demo date equals launch date; quote hardening upfront.

## Interview follow-ups

**Q1. How do you go from prototype to production?** Timeboxed prototype on real data/users, logged shortcuts, risk-ordered hardening checklist, launch gate with eval thresholds, explicit rewrite decisions.

**Q2. What is on your hardening checklist?** Auth/ACLs, eval gates, observability, reliability patterns, data protection, load/cost testing, supportability — ordered by risk for the deployment.

**Q3. When do you throw prototype code away?** When fixing shortcuts approaches rewrite cost, or the architecture cannot meet auth/scale/eval requirements; keep learnings, prompts, and eval sets.

**Q4. How do you prevent demo-to-launch expectation gaps?** Name phases and dates upfront: prototype decision date, hardening duration, launch gate criteria.

**Q5. What do you measure in the prototype phase?** User behaviour on real cases, task time/quality delta, eval signal, and willingness to change workflow — not applause.

## Deep dive — derivations, edge cases and decision rules

Hardening is best priced as retiring prototype debt before traffic multiplies its interest. A shortcut that saves $s$ days now but adds failure probability $p$ per request at volume $V$ requests per day, with handling cost $c$ minutes per failure, costs $pVc$ minutes daily once live; the shortcut is rational only while that daily cost stays below the value of the days saved. This is why the same hard-coded prompt that is sensible for eight pilot users becomes indefensible at eight thousand: $V$ changed, not the code. Eval gates obey a parallel derivation. For observed accuracy $\hat{p}$ on $n$ labelled cases, the standard error is $\sqrt{\hat{p}(1-\hat{p})/n}$, so a gate is a claim about a lower confidence bound, not about the point estimate.

$$\mathrm{SE}=\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}, \qquad \text{ship if } \hat{p}-1.96\,\mathrm{SE} \geq \text{gate}$$

At $\hat{p}=0.95$ and $n=350$, $\mathrm{SE}\approx1.2\%$, giving a lower bound near $92.7\%$; a 95% gate is therefore not actually proven by that sample, however reassuring the headline number feels in a review meeting.

**Second hypothetical.** Imagine, hypothetically, a logistics firm prototyping an invoice-exception assistant in four days for six accounts-payable clerks, then hardening it for 600 invoices a day across three depots. The prototype auto-approves matches above a confidence threshold; at pilot volume, a 2% false-approval rate means a handful of manual corrections weekly. At production volume the same 2% is twelve wrongly approved invoices daily, each needing reversal and audit explanation at roughly twenty minutes, or four staff-hours a day. Sensitivity check: if volume were only 60 invoices a day, the daily cost falls to twenty-four minutes and a lighter control (sampling audit rather than pre-approval queue) is proportionate; if the false-approval rate halves to 1% through better extraction, the queue can shrink but not disappear. The hardening decision flips on volume and error rate jointly, which is precisely what the formula forces you to state.

Edge cases cluster where prototypes lie. Demo data is usually clean, recent and English; production brings scanned, skewed, multi-language documents and the long tail of suppliers who format invoices as photographs. Prototype identity is often one shared login, so the first real access-control test happens after launch unless group ACLs are built during hardening. Prompt injection arrives through the documents themselves, not through users, so untrusted-content handling belongs in the hardening list even when the pilot saw none. Cost behaves nonlinearly too: retry storms against a rate-limited model endpoint can turn a month-end peak into a fivefold token bill.

Apply threshold rules rather than vibes. If weekly users exceed roughly twenty-five, or the system writes to a system of record, then SSO, ACLs, audit logging and a kill switch are launch blockers, not backlog items. If the eval lower confidence bound sits below the gate, then expand the labelled set or lower the claim; do not argue from the point estimate. If a prototype component cannot be made multi-tenant, observable or testable within about a third of its rewrite cost, then rewrite it during hardening while traffic is still small. If load testing has not reached at least twice the expected peak, then cap rollout cohorts until it has. If there is no rehearsed rollback, then the launch date moves, because an unrehearsed rollback is a second incident waiting inside the first.

Sequencing matters as much as the checklist. Harden in the order users encounter risk: identity and data boundaries first, because a leak cannot be unshipped; then evaluation gates and observability, because without them every later change is blind; then scale, cost controls and polish. Teams that reverse this order, polishing latency while ACLs remain prototype-grade, optimise the metric that is easiest to demo while leaving the failure that ends the deployment untouched.

### Sources

- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [OpenAI — Forward Deployed Engineer role](<https://openai.com/careers/forward-deployed-engineer-(fde)-seattle-seattle/>)

## Cheat sheet

- Prototype learns value/feasibility; production earns reliance at scale.
- Log every shortcut as hardening debt with an owner.
- Harden by risk: auth/ACLs, eval gates, observability, reliability, data, load/cost, support.
- Timebox both phases; launch gate decides, not demo applause.
- Rewrite when fixing costs approach rewrite cost; keep evals and learnings.
- Quote hardening timeline before the prototype sets expectations.
