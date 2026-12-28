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

## Deep dive — derivations, edge cases and decision rules

Treat a fintech capstone as a constrained optimisation, not a demo with compliance sprinkled on afterwards. Let $r$ be the fraction of incoming cases fully resolved without staff, $h$ the fully loaded human cost per case, $c$ the model-plus-infrastructure cost per attempted case, $e$ the escalation-handling cost for unresolved cases, and $L$ the expected loss per attempted case from errors, complaints, remediation and regulatory exposure. Expected net value per case relative to an all-human baseline is then

$$\Delta = r h - c - (1-r)e - L, \qquad L = \sum_i p_i \ell_i$$

where $p_i$ is the probability of failure type $i$ and $\ell_i$ its average loss. The derivation matters because $r$ is the number teams advertise, whereas $\Delta$ is the number that decides whether deployment survives contact with finance and risk committees. Raising automation by loosening an approval gate increases $r$ and $p_i$ simultaneously; differentiating informally, the gate should move only while the marginal human saving $h\,dr$ exceeds the marginal expected loss $dL$ plus extra escalation cost. That single inequality explains why read-only status explanations can automate aggressively while refunds, limit changes and account closures cannot: their $\ell_i$ values differ by orders of magnitude even when model accuracy looks similar. Architecture follows from classifying every tool by reversibility and loss ceiling before choosing prompts, models or vendors.

Consider a hypothetical KYC document-checking assistant, distinct from any dispute workflow. It receives 12,000 applications monthly; manual review costs $\$6.50$ each, inference and storage cost $\$0.35$ per attempt, unresolved cases cost an extra $\$1.10$ in rework, and the assistant clears 55% outright. Expected loss is set at $\$0.18$ per attempt from false accepts requiring later remediation. Then $\Delta = 0.55(6.50)-0.35-0.45(1.10)-0.18 = \$2.55$ per application, roughly $\$30,600$ monthly before fixed platform costs. Sensitivity check: if clearance falls to 40% because document quality deteriorates, $\Delta$ becomes $2.60-0.35-0.66-0.18=\$1.41$, still positive but 45% lower. If instead false-accept loss rises tenfold to $\$1.80$ per attempt while clearance stays at 55%, $\Delta$ shrinks to $\$0.93$. The lesson is asymmetric: modest resolution gains rarely compensate for a tail-risk term nobody measured during the pilot.

Several edge cases routinely invalidate otherwise tidy capstone arithmetic. Simulated traffic under-represents fraudsters who adapt once a control is visible, so $p_i$ estimated pre-launch is a lower bound rather than a forecast. Consent and retention rules may forbid keeping the very transcripts needed to debug a complaint, forcing redacted traces and short-lived raw logs. A third-party model update can shift refusal behaviour overnight, breaking calibrated thresholds. Currency, language and document-format minorities often carry the worst error rates while contributing little to headline averages, which creates fairness and regulatory exposure hidden inside a healthy $r$. Finally, human reviewers rubber-stamp when queues surge, so an approval gate that looks independent in design may be correlated with model error in practice.

Use explicit gates before widening scope. If a tool can move money, change credentials or alter a credit decision, then require deterministic authorisation, per-transaction limits and human approval regardless of offline accuracy. If expected loss $L$ cannot be bounded with incident data or a capped pilot, then restrict the system to advice, drafting or read-only retrieval. If $\Delta$ turns negative when $r$ is reduced by 15 percentage points in a stress case, then renegotiate scope or unit cost before building more features. If any protected or vulnerable segment shows an error rate above twice the overall rate, then pause expansion for that segment even when aggregate metrics pass. If rollback cannot restore the previous model, prompt and policy bundle within one release cycle, then the capstone is not yet production-grade, however polished its interface appears.

### Sources
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- OWASP, Top 10 for Large Language Model Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/

## Cheat sheet

- Narrow, deep, deployed: one fintech workflow at production quality.
- Guardrails first: approvals on money actions, scoped auth, audit, red-team.
- Evidence trail: metrics, evals, traces, cost attribution, decisions.
- Operate it: dashboards, alerts, versioning, rollback, runbook.
- Case study write-up is half the deliverable.
