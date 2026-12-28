---
title: POC expiry and wiring agents to real systems and codebases
group: Latest — Dec 2026 update
order: 467
---
# POC expiry and wiring agents to real systems and codebases

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

A proof of concept (POC) expires when the conditions that made it look successful — demo data, a cooperative sponsor, an engineer babysitting it, missing integrations — no longer hold, and nobody owns closing the gap to production. POC expiry is the predictable decay of a demonstration that was never wired to real systems, real codebases, real authentication, observability and support. The countermeasure is to treat every POC as a time-boxed experiment with an explicit expiry date, an integration list, named owners and production exit criteria agreed before the demo, so sign-off means "ready to harden", not "impressive in the room".

## Intuition

A demo answers the question "can this work once, on curated inputs, with help?" Production asks "does this work every day, on messy inputs, unattended, under audit, when the sponsor has moved on?" The distance between those questions is where POCs die. Demo data hides the long tail of real documents and permissions. A missing integration is waved away as "just an API call", until that API needs OAuth scopes, rate-limit handling, data-residency approval and a change window. No owner means the first incident, model change or expired credential ends the project quietly. The software-factory pattern is the constructive intuition: build the agent the way the organisation builds software — in the real repository, through the real pipeline, with tests, reviews, deployment and rollback — so production is a promotion, not a rewrite.

## How it works / Formal theory

Treat the POC as an option with a carrying cost. Its value is information: does the approach meet an agreed metric on representative data? Its cost grows with time, because stakeholders anchor on demo behaviour, credentials and dependencies rot, and the gap between demo code and production standards widens. A simple discipline follows: define, before building, the hypothesis, the metric and threshold, the data (real or realistically sampled, with permission), the integrations in scope, the expiry date, and the decision that each outcome triggers — proceed to hardening, iterate once, or stop. An expired POC with no decision is not neutral; it consumes credibility and blocks alternatives.

Wiring to real systems means enumerating every boundary the agent crosses and hardening each one. Identity: the agent acts under a scoped service identity or delegated user identity, with least-privilege permissions, secret management and audit attribution — never a shared personal token. Data: real sources with their access controls, freshness and retention rules, plus evaluation sets drawn from real distributions. Codebase: the agent's prompts, tools and configuration live in version control, reviewed like code, with automated tests, evaluation gates in continuous integration, and reproducible deployment. Runtime: observability (traces of model and tool calls, cost and latency per task), guardrails and human approval for irreversible actions, error handling and fallbacks, and a support model — who is paged, what the runbook says, how users report bad outputs. Compliance: data-processing approvals, retention of logs, and model/provider terms checked against the actual data classes involved.

Production exit criteria convert these into a checklist with evidence, not assertions: evaluation scores on a held-out real-data set, load and cost figures at expected volume, security review of tool permissions, rollback tested, dashboards and alerts live, owner and on-call named, and a decommissioning path for the POC itself. If the criteria cannot be met by the expiry date, the honest outcomes are a scoped extension with a new date or a stop decision recorded with what was learned.

## Diagram

```text
POC as demo (expires)            POC as experiment (promotes)
 demo data, happy path            representative data, eval set
 personal token, no auth model    scoped identity, least privilege
 notebook / side repo             real codebase, CI + eval gates
 "just integrate later"           integration list with owners
 no owner, no support             owner, on-call, runbook
 open-ended                       expiry date + exit criteria
        |                                  |
   silent decay                     proceed / iterate / stop
```

## Worked example

Consider a hypothetical support-ticket agent POC that triages and drafts replies. On 200 curated tickets it agrees with human triage 90 per cent of the time, and the demo is declared a success. Wiring it to reality surfaces the expiry risks: the real ticket stream contains attachments, three languages and a long tail of account-specific cases; the helpdesk API requires OAuth with scopes the security team must approve; drafts must never auto-send for billing disputes; and nobody has budgeted for evaluation when the underlying model version changes. A disciplined version sets a six-week expiry, samples 1,000 real tickets (with personal data handled under existing policy) as a held-out evaluation set, and agrees exit criteria in advance: triage agreement at or above an agreed threshold on that set, zero auto-sends in restricted categories, p95 draft latency and cost per ticket within stated bounds — say, hypothetically, under USD 0.05 per ticket at expected volume — plus named product and engineering owners. If criteria are met, hardening is funded; if not, the team stops or rescopes with evidence, instead of letting the demo linger. The numbers here are illustrative, not measured results.

## Comparisons & trade-offs

| Approach | Speed to demo | Production readiness | Main risk |
|---|---|---|---|
| Demo-first POC | Fastest | Low; rewrite likely | Expiry, anchored expectations |
| Time-boxed experiment with exit criteria | Moderate | Medium; gaps enumerated early | Up-front negotiation effort |
| Build in real codebase from day one | Slowest initially | Highest; promotion not rewrite | Over-investing before validation |
| Vendor pilot on vendor data | Fast | Low for your data and controls | Lock-in; unrepresentative results |
| Shadow-mode trial on real traffic | Moderate | High; real distribution, no user risk | Needs logging, privacy review |

## Failure modes & traps

The canonical traps are demo data that flatters the model, a sponsor's enthusiasm mistaken for an owner and a budget, and integrations described as trivial because they were mocked. Security traps include personal access tokens, over-broad tool permissions granted "temporarily", and logs containing sensitive data with no retention policy. Evaluation traps include tuning prompts on the same examples used to claim success, no held-out set, and no plan for model-version drift after launch. Organisational traps include success criteria invented after the demo, expiry dates that slide without a decision, and a POC quietly becoming production because users depend on it, inheriting none of production's controls. The opposite trap also exists: gold-plating a POC with full production hardening before the core hypothesis is tested, spending the budget on plumbing for an idea that real data would have killed in a week. The discipline is sequencing: validate the hypothesis on representative data first, but enumerate and price the production gap from the start.

## Interview follow-ups

**1. Why do POCs expire even when the demo works?** Because demo conditions — curated data, missing integrations, human babysitting, no owner — decay, and the unpriced gap to production never gets funded or staffed.

**2. What goes in a POC-to-production checklist?** Expiry date, hypothesis and metric, representative evaluation data, integration list with owners, identity and permission model, observability, support and on-call, compliance approvals, cost at volume, rollback, and explicit proceed/stop criteria.

**3. What is the software-factory pattern here?** Building the agent inside the organisation's real software process — repository, reviews, tests, evaluation gates, deployment pipeline — so production is a promotion of the same artefact, not a rewrite.

**4. How do you handle a stakeholder who wants to extend a POC indefinitely?** Return to the pre-agreed criteria: show evidence against each, price the extension and the hardening gap, and force a recorded proceed, rescope or stop decision with a new expiry if extended.

**5. When is shadow mode the right step?** When the hypothesis needs real traffic distribution but user-facing risk is unacceptable; the agent runs on live inputs, outputs are logged and compared, and nothing reaches users until criteria are met.

## Mastery check

- Write a one-page POC charter: hypothesis, metric, data, integrations, expiry date, exit criteria, owners.
- List every system boundary an example agent crosses and the control each boundary needs.
- Price the production gap for a demo you describe, in engineering time and running cost.
- Explain how you would stop a failing POC while preserving what was learned.

## Sources

- Source: Navneet Singh — https://www.linkedin.com/posts/navneetsinghlall_cursor-enterpriseai-aiengineering-activity-7478666419715522561-3kxN
