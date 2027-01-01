---
title: 'FDE portfolio project 5: deploy inside customer constraints — VPC/air-gapped shape, IaC, security-review pack and runbook'
group: Latest — Dec 2026 update
order: 571
---

# FDE portfolio project 5: deploy inside customer constraints — VPC/air-gapped shape, IaC, security-review pack and runbook

> Forward deployed engineering · genuine-gap sweep 2026-12-31

## Definition

**Rung 5 proves deployment where you lack control: restricted egress, customer-owned cloud account, security review before anyone touches production. System-design substance for this already exists in the SD syllabus (customer VPC, restricted egress, security-review readiness, handover); this brief is the hands-on artefact.**

> Evidence note: Seed @appliedai.tech (Rupesh Yadav) https://www.instagram.com/p/DhAm4HEDFuT/ — 72 topics / 6 projects is the author claim as briefed; individual seed titles were not in the workspace, so nothing is copied or re-listed and section-level dedupe governs. FDE discovery/scoping/adoption/handover/agents/MCP/evals/RAG/cloud/system-design are saturated (Eng 0438-0455, PM 0420-0437, Interview 0065-0128, 10+10+3 cases) and are cross-linked, not re-taught. Salary, primary postings checked Dec 2026 only: Anthropic US FDE lists $280,000-$320,000 annual salary (NYC/SF/Seattle) and London £225,000-£255,000 — posted annual salary, NOT stated as base+equity or total comp on the primary page, not an offer or market rate, currencies not directly comparable; OpenAI Seattle FDE variant $185k-$300k + equity (variant-specific); Palantir FDSE estimate $135k-$200k/yr excluding sign-on/benefits/long-term incentives, hires incl. new grads vs Anthropic 4+ yrs / OpenAI 5+ yrs floors — do not rank bands across level/city/currency. Creator salary/growth claims (60-70 LPA, 65 LPA-1.8Cr, $500K-$1M, 800%/1000% listings) are unverified author claims, never repeated as fact. Interview round names decomposition/learning/re-engineering are candidate-reported, not official Palantir/OpenAI/Anthropic loops; OpenAI publishes a general loop (skills assessment, 4-6h finals, formats vary), Anthropic publishes candidate AI-usage guidance (no AI in live interviews/take-homes unless stated). Travel is real: Anthropic US ~25%, London 25-50%, OpenAI example up to 50%. 90-day/six-15-day-block and Brij 8-step templates are copy clusters — burned, not reused. No comment-keyword/DM promise.

## Customer constraint

No public internet egress from the workload, secrets in the customer's manager, identity via their IdP, logs staying in their account. Simulate honestly with network policies and a local stack if no cloud account is available, and label the simulation.

## Build

Containerised service from rungs 1-4; infrastructure as code; private networking shape with egress allowlist; SSO-shaped auth boundary; observability wired to customer-side sinks; backup and rollback rehearsed, not just documented.

## Acceptance criteria

Security-review pack: data-flow diagram, data classification, subprocessors/models used, retention and deletion story; runbook covering deploy, rollback, incident and key rotation; cost estimate with assumptions; a stranger can redeploy from the repo alone.

## Interview story

What restricted egress broke, how the security pack answered the questionnaire before it was asked, and what you would negotiate versus accept in a real customer account.

## Diagram

```text
Customer constraint -> scoped build -> eval gate -> constrained deploy -> adoption/handover
        ^                  |               |                |                    |
        +---- discovery ---+--- idempotent, audited, tenant-safe ---+--- proof pack
Coding bar underneath: timed DSA + live debugging + concurrency + review/API judgement
```

## Worked example and maths

Worked example (labelled practice): rung-3 RAG redeployed with egress denied except an allowlisted model endpoint; two dependencies break, both fixed by vendoring or re-routing, documented in the runbook with the security pack updated.

$$\text{deployable}=\text{IaC}+\text{identity}+\text{egress policy}+\text{observability}+\text{rollback rehearsed}$$

## Decision table

| Situation | Do | Refuse |
|---|---|---|
| Topic already saturated in corpus | Cross-link the dedicated FDE block | Re-teach discovery/agents/RAG/cloud |
| Salary figure quoted | Primary posting, level/city/currency caveats | Creator hype bands |
| Interview format claimed | Label candidate-reported vs official | Promise exact round lists |
| Portfolio proof | Shipped, evaluated, constrained, inspectable | Demo-only or invented client |
| Customer code | Minimal fix, regression proof, handover | Rewrite by stealth |

## Traps

- Deployment that only works with public egress and personal accounts
- Security pack written after the questionnaire arrives
- Rollback documented but never rehearsed
- Secrets in environment files committed to the repo
- Simulated constraints presented as a real customer deployment

## Practice

Ship rung 5 with a timed redeploy-from-clean test; record the minutes in the README.

Cross-links: [FDE role/operating model](0438-fde-role-and-operating-model-vs-swe-solutions-architect-customer-success-consult.html) · [discovery](0439-discovery-and-workflow-mapping-with-customers.html) · [decomposition/MVP pilot](0440-problem-decomposition-scoping-and-mvp-pilot-design.html) · [eval gates](0441-eval-gates-before-demo-and-launch-fde.html) · [enterprise integration](0442-enterprise-integration-crm-erp-itsm-hris-and-legacy-systems.html) · [handover](0450-handover-runbooks-and-reusable-assets.html) · [FDE interview prep](0453-fde-interview-prep-motivation-and-customer-case-decomposition.html)

## Sources

- [Anthropic FDE US (Greenhouse, primary)](https://job-boards.greenhouse.io/anthropic/jobs/5302966008)
- [Anthropic FDE London (Greenhouse, primary)](https://job-boards.greenhouse.io/anthropic/jobs/5423029008)
- [Anthropic candidate AI-usage guidance](https://www.anthropic.com/candidate-ai-guidance)
- [OpenAI FDE Seattle (primary, variant-specific)](https://openai.com/careers/forward-deployed-engineer-(fde)-seattle-seattle/)
- [OpenAI interview guide (general, not FDE-specific)](https://openai.com/interview-guide/.)
- [Palantir careers Echo/Delta/Dev (primary)](https://www.palantir.com/careers)
- [Palantir phone interview (primary)](https://www.palantir.com/careers/getting-hired/the-phone-interview/)
- [Palantir navigating open-ended questions (primary)](https://www.palantir.com/careers/getting-hired/navigating-open-ended-questions/)
- [MCP official intro](https://modelcontextprotocol.io/docs/2025-06-18/getting-started/intro)
- [Seed post (provenance only, author claim)](https://www.instagram.com/p/DhAm4HEDFuT/)
