---
title: 'The FDE shipped-portfolio ladder: six build-and-ship projects as hiring proof — sequence, acceptance criteria and evidence pack'
group: Latest — Dec 2026 update
order: 566
---

# The FDE shipped-portfolio ladder: six build-and-ship projects as hiring proof — sequence, acceptance criteria and evidence pack

> Forward deployed engineering · genuine-gap sweep 2026-12-31

## Definition

**Scenario cases test judgement; shipped projects prove delivery. This index sequences six project briefs into one ladder where each rung adds a customer constraint the previous rung lacked — discovery, integration, messy data, agent workflow, constrained deployment, adoption and handover — and defines the evidence pack that makes each rung inspectable by a stranger.**

> Evidence note: Seed @appliedai.tech (Rupesh Yadav) https://www.instagram.com/p/DhAm4HEDFuT/ — 72 topics / 6 projects is the author claim as briefed; individual seed titles were not in the workspace, so nothing is copied or re-listed and section-level dedupe governs. FDE discovery/scoping/adoption/handover/agents/MCP/evals/RAG/cloud/system-design are saturated (Eng 0438-0455, PM 0420-0437, Interview 0065-0128, 10+10+3 cases) and are cross-linked, not re-taught. Salary, primary postings checked Dec 2026 only: Anthropic US FDE lists $280,000-$320,000 annual salary (NYC/SF/Seattle) and London £225,000-£255,000 — posted annual salary, NOT stated as base+equity or total comp on the primary page, not an offer or market rate, currencies not directly comparable; OpenAI Seattle FDE variant $185k-$300k + equity (variant-specific); Palantir FDSE estimate $135k-$200k/yr excluding sign-on/benefits/long-term incentives, hires incl. new grads vs Anthropic 4+ yrs / OpenAI 5+ yrs floors — do not rank bands across level/city/currency. Creator salary/growth claims (60-70 LPA, 65 LPA-1.8Cr, $500K-$1M, 800%/1000% listings) are unverified author claims, never repeated as fact. Interview round names decomposition/learning/re-engineering are candidate-reported, not official Palantir/OpenAI/Anthropic loops; OpenAI publishes a general loop (skills assessment, 4-6h finals, formats vary), Anthropic publishes candidate AI-usage guidance (no AI in live interviews/take-homes unless stated). Travel is real: Anthropic US ~25%, London 25-50%, OpenAI example up to 50%. 90-day/six-15-day-block and Brij 8-step templates are copy clusters — burned, not reused. No comment-keyword/DM promise.

## Why a ladder, not six demos

Hiring managers for FDE roles read portfolios for progression under constraint: can you find the real problem, integrate with systems you do not control, handle data as it actually is, bound an agent's autonomy, deploy where egress is restricted, and leave a customer able to operate without you. Six disconnected demos prove tool familiarity; a ladder with rising constraints proves the job. Existing scenario cases in this corpus remain the judgement layer; these briefs are the build layer and deliberately do not duplicate them.

## Evidence pack per rung

Repository with README stating customer problem, constraints, architecture and trade-offs; runnable demo; evaluation set with results, including failures; cost/latency numbers with method; security and data-handling note; write-up of what broke and what you changed; a 3-minute walkthrough script. If a stranger cannot verify it in 15 minutes, it is not proof yet.

## Honesty rules

Label synthetic data as synthetic, simulated customers as simulated, and measured numbers with their method and sample size. Never invent a client, a deployment or a metric. Primary postings ask for production LLM experience, strong Python plus ideally a second language, and shipped production applications (Anthropic) or full-stack production-grade code (OpenAI) — a ladder that honestly shows shipped, evaluated, constrained systems speaks to exactly that bar.

## Salary context, with caveats

Anthropic's US FDE posting lists $280,000-$320,000 annual salary and London £225,000-£255,000 (checked Dec 2026) — posted annual salary, not stated base+equity or total comp, not an offer or market rate. OpenAI's Seattle variant lists $185k-$300k plus equity; Palantir FDSE estimates $135k-$200k excluding sign-on/benefits/long-term incentives and hires including new grads, against Anthropic 4+ and OpenAI 5+ year floors. Do not rank these bands across level, city or currency, and ignore creator salary hype entirely.

## Diagram

```text
Customer constraint -> scoped build -> eval gate -> constrained deploy -> adoption/handover
        ^                  |               |                |                    |
        +---- discovery ---+--- idempotent, audited, tenant-safe ---+--- proof pack
Coding bar underneath: timed DSA + live debugging + concurrency + review/API judgement
```

## Worked example and maths

Worked example: rung 3 (production RAG) evidence pack — repo, 50-question golden set with recall and groundedness results, ACL test proving tenant isolation, per-query cost at stated token prices, failure log with three real misses and fixes. That pack answers more interview questions than any certificate list.

$$\text{proof} = \text{shipped artefact} \times \text{evaluated} \times \text{constrained} \times \text{inspectable}$$

## Decision table

| Situation | Do | Refuse |
|---|---|---|
| Topic already saturated in corpus | Cross-link the dedicated FDE block | Re-teach discovery/agents/RAG/cloud |
| Salary figure quoted | Primary posting, level/city/currency caveats | Creator hype bands |
| Interview format claimed | Label candidate-reported vs official | Promise exact round lists |
| Portfolio proof | Shipped, evaluated, constrained, inspectable | Demo-only or invented client |
| Customer code | Minimal fix, regression proof, handover | Rewrite by stealth |

## Traps

- Six tutorial clones with no customer constraint and no evaluation
- Invented clients, deployments or metrics — fatal if probed
- Demo-only proof: no repo, no eval set, no failure log
- Copying a creator's 90-day block sequence or project list verbatim
- Salary hype as motivation framing; primary bands carry level/city caveats

## Practice

Audit your current portfolio against the six rungs; mark each proof present, partial or absent, and start at the lowest absent rung, not the most fashionable.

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
