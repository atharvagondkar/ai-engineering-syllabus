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

## Cheat sheet

- Prototype learns value/feasibility; production earns reliance at scale.
- Log every shortcut as hardening debt with an owner.
- Harden by risk: auth/ACLs, eval gates, observability, reliability, data, load/cost, support.
- Timebox both phases; launch gate decides, not demo applause.
- Rewrite when fixing costs approach rewrite cost; keep evals and learnings.
- Quote hardening timeline before the prototype sets expectations.
