---
title: Project 6 — Capstone: deployed fintech AI product
group: TRACK C — AI Engineering (builder track)
order: 226
---
# Project 6 — Capstone: deployed fintech AI product

> Builder project ladder (portfolio evidence, in order)

## Definition

Project 6, the capstone, is designing, building, deploying and operating a complete AI product in a fintech setting — for example an AI support/copilot for banking, a document-verification onboarding flow, a fraud-alert triage assistant, or a personal-finance insights product — with real users or realistic simulation, production infrastructure, security/compliance controls, evaluation, cost management and a written case study. It integrates every prior project skill into one deployed system.

## Intuition

Fintech is where AI engineering meets consequences: money movement, regulated data, fraud adversaries, audit requirements. A capstone here proves the full stack of judgement — product scoping, architecture, guardrails, evaluation, deployment, monitoring, incident thinking — under constraints that punish hand-waving. The artefact is not just the product; it is the evidence trail: decisions, metrics, failures and fixes.

## How it works / Formal theory

Capstone requirements:

1. **Product definition:** target user, problem, success metrics (task success, resolution rate, cost per task, satisfaction), explicit non-goals and risk appetite. Fintech scope discipline: no autonomous money movement without approval; advice boundaries clear.
2. **Architecture:** services and data flow diagram; model choices with routing; RAG/extraction/agent components reusing prior projects; APIs, queues, caching; deployment on a cloud (AWS/GCP/Azure) with IaC or documented setup, CI/CD, environments.
3. **Security/compliance:** authentication/authorisation (delegated, scoped), PII handling and retention, encryption, audit logs, guardrails, injection/exfiltration defences, red-team results, data-residency and regulatory considerations (KYC/AML context, advice disclaimers) appropriate to scope.
4. **Evaluation:** offline suites (quality, safety, adversarial), online metrics and feedback loops, human-review operations, quality gates for releases.
5. **Operations:** observability (traces, dashboards, alerts), FinOps (per-feature cost attribution, budgets), incident runbook, rollback plan, model/prompt versioning.
6. **Case study write-up:** problem, architecture, key decisions and trade-offs, metrics before/after, failure analysis, what you would do next. Demo video and public repo where possible.

```
success = user outcome improved AND risk bounded AND unit cost viable
evidence = metrics + evals + traces + decisions, not screenshots alone
```

Scope guidance: narrow and deep beats broad and shallow. One workflow done production-grade (e.g. dispute-status assistant with account tools, approvals and audit) outranks five half-built features.

## Diagram

```text
  Project 6: capstone deployed fintech AI product
  user --> [app/API] --> [agent/RAG core] --> [core banking tools]
              | guardrails, approval gates, audit, FinOps
              v
  evals in CI, canary deploys, incident playbook, cost/task tracked
  success = user outcome improved AND risk bounded AND unit cost
  viable -- all three, demonstrated with numbers
```

## Worked example

Hypothetical capstone: "Dispute copilot" for a neobank — customers chat about card disputes; the agent authenticates, fetches transactions via scoped tools, explains dispute status from policy RAG with citations, drafts dispute submissions, and routes chargeback filing to human approval. Deployed on cloud with containerised services, Postgres, vector index with ACL filtering, tracing and cost dashboards. Results over a 4-week pilot with simulated-plus-beta traffic: 68% of dispute queries resolved without human agent, median resolution time from 2 days to 9 minutes for status queries, zero policy violations in red-team suite (40 injection/exfiltration attempts), cost $0.09 per resolved query vs $4.20 human-handled. Failure analysis: address-change requests (out of scope) initially mishandled — fixed with intent routing and explicit scope refusal. Case study documents architecture, guardrails, evals and the incident where a prompt change regressed citation accuracy and was rolled back via versioned prompts.

Delivery planning is part of the capstone evidence. A credible roadmap sequences risk reduction first: authentication and audit before agent autonomy, evaluation harness before prompt iteration, human-review operations before traffic growth. Stakeholder mapping matters in fintech — compliance, risk, operations and support each hold veto-shaped concerns, and the case study should show how their requirements shaped scope. Budget the pilot honestly: model spend, infrastructure, review labour and incident time, compared against the cost of the manual process replaced. A short pre-mortem — imagining the pilot failed and listing why — usually surfaces the injection, leakage and advice-boundary risks early enough to design against them. Presenting that planning trail demonstrates senior judgement beyond the code.

## Comparisons & trade-offs

| Scope choice | Benefit | Risk |
|---|---|---|
| Narrow workflow, production depth | Credible metrics, manageable risk | Less feature breadth to show |
| Broad multi-feature product | Impressive surface | Shallow quality, unbounded risk |
| Human approval on money actions | Safety, compliance | Slower automation metrics |
| Fully autonomous actions | Higher automation rate | Unacceptable fintech risk |
| Managed AI APIs | Speed, quality | Cost, data-egress review |
| Self-hosted models | Control, privacy | Ops burden, quality ceiling |

## Failure modes & traps

- **Advice/regulatory overreach:** product giving regulated financial advice or implying guarantees without disclaimers and boundaries.
- **Autonomous money movement** without approval, limits and audit — a capstone-ending design flaw.
- **Security as afterthought:** auth, PII, injection and exfiltration controls bolted on after the demo works.
- **No operational story:** no monitoring, cost attribution, rollback or incident plan; deployment is a screenshot.
- **Vanity metrics:** chat volume and demo applause instead of resolution rate, violations, cost per task.
- **Scope sprawl:** five features at demo quality instead of one at production quality.

## Interview follow-ups

1. **Walk me through your capstone architecture.** Components, data flow, model routing, tools, guardrails, deployment — and why each choice.
2. **How did you handle fintech risk?** Approval gates, scoped credentials, audit logs, PII controls, red-teaming, advice boundaries.
3. **What metrics proved it worked?** Resolution rate, time saved, policy violations, cost per task, user satisfaction — with baselines.
4. **Tell me about a failure in production/pilot.** Detection via monitoring/evals, root cause, fix, regression test, rollback if needed.
5. **What would you build next?** Prioritised by user value and risk, with the evaluation that would justify it.

## Cheat sheet

- Narrow, deep, deployed: one fintech workflow at production quality.
- Guardrails first: approvals on money actions, scoped auth, audit, red-team.
- Evidence trail: metrics, evals, traces, cost attribution, decisions.
- Operate it: dashboards, alerts, versioning, rollback, runbook.
- Case study write-up is half the deliverable.
