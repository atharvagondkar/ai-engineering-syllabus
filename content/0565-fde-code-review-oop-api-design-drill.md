---
title: 'The FDE SWE coding bar IV: code review, OOP/design patterns and API design as a whiteboard drill — interfaces customers can live with'
group: Latest — Dec 2026 update
order: 565
---

# The FDE SWE coding bar IV: code review, OOP/design patterns and API design as a whiteboard drill — interfaces customers can live with

> Forward deployed engineering · genuine-gap sweep 2026-12-31

## Definition

**FDEs review customer code, extend customer APIs and leave interfaces behind. This drill covers the judgement layer of the coding bar: reading code critically, choosing patterns only where they pay, and designing APIs that survive versioning, auth and failure.**

> Evidence note: Seed @appliedai.tech (Rupesh Yadav) https://www.instagram.com/p/DhAm4HEDFuT/ — 72 topics / 6 projects is the author claim as briefed; individual seed titles were not in the workspace, so nothing is copied or re-listed and section-level dedupe governs. FDE discovery/scoping/adoption/handover/agents/MCP/evals/RAG/cloud/system-design are saturated (Eng 0438-0455, PM 0420-0437, Interview 0065-0128, 10+10+3 cases) and are cross-linked, not re-taught. Salary, primary postings checked Dec 2026 only: Anthropic US FDE lists $280,000-$320,000 annual salary (NYC/SF/Seattle) and London £225,000-£255,000 — posted annual salary, NOT stated as base+equity or total comp on the primary page, not an offer or market rate, currencies not directly comparable; OpenAI Seattle FDE variant $185k-$300k + equity (variant-specific); Palantir FDSE estimate $135k-$200k/yr excluding sign-on/benefits/long-term incentives, hires incl. new grads vs Anthropic 4+ yrs / OpenAI 5+ yrs floors — do not rank bands across level/city/currency. Creator salary/growth claims (60-70 LPA, 65 LPA-1.8Cr, $500K-$1M, 800%/1000% listings) are unverified author claims, never repeated as fact. Interview round names decomposition/learning/re-engineering are candidate-reported, not official Palantir/OpenAI/Anthropic loops; OpenAI publishes a general loop (skills assessment, 4-6h finals, formats vary), Anthropic publishes candidate AI-usage guidance (no AI in live interviews/take-homes unless stated). Travel is real: Anthropic US ~25%, London 25-50%, OpenAI example up to 50%. 90-day/six-15-day-block and Brij 8-step templates are copy clusters — burned, not reused. No comment-keyword/DM promise.

## Code review as an FDE skill

Review for correctness first (invariants, error paths, tenant isolation), then operability (logging, metrics, timeouts, retries), then readability. Separate blocking defects from style preferences and say which is which. In customer code, every comment is also diplomacy: explain the failure the change prevents, offer the smallest fix, never rewrite by review.

## Patterns with a price tag

Strategy for swappable providers, adapter for legacy system shapes, facade for a sane surface over a messy estate, observer/events for decoupling, repository for data access boundaries. Each pattern costs indirection; the drill is naming the variation point that justifies it. Pattern-stuffed code in a customer repo is a maintenance tax you leave behind.

## API design under customer constraints

Resource modelling, idempotent writes, pagination that survives concurrent inserts, versioning strategy, auth scopes per tenant, error taxonomy clients can act on, rate limits with honest retry-after, webhooks with signing and replay protection. Design the failure responses first; the happy path designs itself.

## OOP where it helps, functions where it does not

Encapsulate state with invariants; keep pure transformations pure. Inheritance for genuine is-a with substitutability, composition otherwise. The whiteboard question is always: what changes independently, and what must never change together.

## Diagram

```text
Customer constraint -> scoped build -> eval gate -> constrained deploy -> adoption/handover
        ^                  |               |                |                    |
        +---- discovery ---+--- idempotent, audited, tenant-safe ---+--- proof pack
Coding bar underneath: timed DSA + live debugging + concurrency + review/API judgement
```

## Worked example and maths

Worked example (labelled practice): wrap a legacy ERP with inconsistent error codes behind one adapter exposing typed errors (retryable, validation, auth, not-found), idempotency keys on writes and cursor pagination. The pattern earns its place because three customer systems share the shape; for one system, a function would do.

$$\text{interface cost} = \text{indirection} + \text{versioning burden};\quad \text{pay it only at a real variation point}$$

## Decision table

| Situation | Do | Refuse |
|---|---|---|
| Topic already saturated in corpus | Cross-link the dedicated FDE block | Re-teach discovery/agents/RAG/cloud |
| Salary figure quoted | Primary posting, level/city/currency caveats | Creator hype bands |
| Interview format claimed | Label candidate-reported vs official | Promise exact round lists |
| Portfolio proof | Shipped, evaluated, constrained, inspectable | Demo-only or invented client |
| Customer code | Minimal fix, regression proof, handover | Rewrite by stealth |

## Traps

- Patterns as decoration; indirection without a variation point
- Review comments that rewrite style while missing tenant-isolation defects
- APIs with no idempotency, pagination or error taxonomy story
- Inheritance where composition was the honest model
- Leaving interfaces the customer team cannot maintain after handover

## Practice

Review a real pull request or open-source module in writing: 3 blocking, 3 non-blocking, each with failure prevented and smallest fix. Then design its API v2 on one page.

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
