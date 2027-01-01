---
title: 'The FDE SWE coding bar III: concurrency, races and idempotency as a coding drill — locks, queues, exactly-once illusions and tenant-safe parallelism'
group: Latest — Dec 2026 update
order: 564
---

# The FDE SWE coding bar III: concurrency, races and idempotency as a coding drill — locks, queues, exactly-once illusions and tenant-safe parallelism

> Forward deployed engineering · genuine-gap sweep 2026-12-31

## Definition

**Concurrency was a single incidental mention in the engineering corpus, yet customer systems fail precisely at races: double submissions, parallel agent tool calls, retry storms and shared state across tenants. This drill treats concurrency as code you write and defend, not theory you recite.**

> Evidence note: Seed @appliedai.tech (Rupesh Yadav) https://www.instagram.com/p/DhAm4HEDFuT/ — 72 topics / 6 projects is the author claim as briefed; individual seed titles were not in the workspace, so nothing is copied or re-listed and section-level dedupe governs. FDE discovery/scoping/adoption/handover/agents/MCP/evals/RAG/cloud/system-design are saturated (Eng 0438-0455, PM 0420-0437, Interview 0065-0128, 10+10+3 cases) and are cross-linked, not re-taught. Salary, primary postings checked Dec 2026 only: Anthropic US FDE lists $280,000-$320,000 annual salary (NYC/SF/Seattle) and London £225,000-£255,000 — posted annual salary, NOT stated as base+equity or total comp on the primary page, not an offer or market rate, currencies not directly comparable; OpenAI Seattle FDE variant $185k-$300k + equity (variant-specific); Palantir FDSE estimate $135k-$200k/yr excluding sign-on/benefits/long-term incentives, hires incl. new grads vs Anthropic 4+ yrs / OpenAI 5+ yrs floors — do not rank bands across level/city/currency. Creator salary/growth claims (60-70 LPA, 65 LPA-1.8Cr, $500K-$1M, 800%/1000% listings) are unverified author claims, never repeated as fact. Interview round names decomposition/learning/re-engineering are candidate-reported, not official Palantir/OpenAI/Anthropic loops; OpenAI publishes a general loop (skills assessment, 4-6h finals, formats vary), Anthropic publishes candidate AI-usage guidance (no AI in live interviews/take-homes unless stated). Travel is real: Anthropic US ~25%, London 25-50%, OpenAI example up to 50%. 90-day/six-15-day-block and Brij 8-step templates are copy clusters — burned, not reused. No comment-keyword/DM promise.

## The core hazards

Race condition: outcome depends on interleaving. Lost update: two writers read-modify-write the same record. Check-then-act: the check passes for both racers. Deadlock: circular lock waiting. Starvation and thundering herd on retry. In FDE settings add: webhook redelivery, agent tools invoked in parallel, batch jobs overlapping manual runs, and multi-tenant shared workers.

## Tools and when each earns its place

Mutex/lock for short in-process critical sections; atomic compare-and-swap and database unique constraints for cross-process truth; optimistic concurrency with version columns where conflicts are rare; queues with single-writer-per-key partitioning where ordering per customer matters; idempotency keys with stored results where retries are certain. The database constraint is usually the honest arbiter — application-level checks race.

## Exactly-once is a composition, not a feature

At-least-once delivery plus idempotent processing plus dedupe storage gives effectively-once outcomes; exactly-once delivery across systems you do not control is not on offer. State the dedupe window, what happens after it expires, and how partial failure mid-transaction is reconciled. Interviewers reward naming the illusion and composing the practical version.

## Testing concurrent code

Deterministic tests with controlled interleavings beat sleep-and-hope. Stress tests find what unit tests miss; property tests assert invariants (never double-charge, never cross-tenant) under random schedules. Log correlation ids so a race in production is reconstructable.

## Diagram

```text
Customer constraint -> scoped build -> eval gate -> constrained deploy -> adoption/handover
        ^                  |               |                |                    |
        +---- discovery ---+--- idempotent, audited, tenant-safe ---+--- proof pack
Coding bar underneath: timed DSA + live debugging + concurrency + review/API judgement
```

## Worked example and maths

Worked example (labelled practice): two identical refund requests arrive 50ms apart. Check-then-act in application code lets both pass; a unique constraint on (tenant_id, idempotency_key) lets one commit and forces the other to read and return the stored result. Same code, different arbiter — that sentence is the interview.

$$P(\text{collision})\uparrow\ \text{with parallelism};\quad \text{effectively-once} = \text{at-least-once} + \text{idempotent handler} + \text{dedupe store}$$

## Decision table

| Situation | Do | Refuse |
|---|---|---|
| Topic already saturated in corpus | Cross-link the dedicated FDE block | Re-teach discovery/agents/RAG/cloud |
| Salary figure quoted | Primary posting, level/city/currency caveats | Creator hype bands |
| Interview format claimed | Label candidate-reported vs official | Promise exact round lists |
| Portfolio proof | Shipped, evaluated, constrained, inspectable | Demo-only or invented client |
| Customer code | Minimal fix, regression proof, handover | Rewrite by stealth |

## Traps

- Claiming exactly-once delivery across external systems
- Application-level check-then-act without a database constraint
- Global locks that serialise every tenant to fix one tenant's race
- Sleep-based concurrency tests that pass by luck
- Parallel agent tool calls with shared mutable state and no ordering rule

## Practice

Implement a job processor twice: naive, then with idempotency keys, per-key ordering and a race test that fails the naive version deterministically.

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
