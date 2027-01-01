---
title: 'The FDE SWE coding bar I: timed coding and DSA patterns under interview rules — complexity, edge cases, communication and AI-tool boundaries'
group: Latest — Dec 2026 update
order: 562
---

# The FDE SWE coding bar I: timed coding and DSA patterns under interview rules — complexity, edge cases, communication and AI-tool boundaries

> Forward deployed engineering · genuine-gap sweep 2026-12-31

## Definition

**Forward deployed engineers still pass a software-engineering screen. The gap in this corpus was never another agent topic; it was drilling the classic timed-coding bar — data structures, algorithms, complexity analysis and narrated problem solving — at the altitude FDE loops actually test, where the code must also survive customer constraints such as duplicates, partial failure and auditability.**

> Evidence note: Seed @appliedai.tech (Rupesh Yadav) https://www.instagram.com/p/DhAm4HEDFuT/ — 72 topics / 6 projects is the author claim as briefed; individual seed titles were not in the workspace, so nothing is copied or re-listed and section-level dedupe governs. FDE discovery/scoping/adoption/handover/agents/MCP/evals/RAG/cloud/system-design are saturated (Eng 0438-0455, PM 0420-0437, Interview 0065-0128, 10+10+3 cases) and are cross-linked, not re-taught. Salary, primary postings checked Dec 2026 only: Anthropic US FDE lists $280,000-$320,000 annual salary (NYC/SF/Seattle) and London £225,000-£255,000 — posted annual salary, NOT stated as base+equity or total comp on the primary page, not an offer or market rate, currencies not directly comparable; OpenAI Seattle FDE variant $185k-$300k + equity (variant-specific); Palantir FDSE estimate $135k-$200k/yr excluding sign-on/benefits/long-term incentives, hires incl. new grads vs Anthropic 4+ yrs / OpenAI 5+ yrs floors — do not rank bands across level/city/currency. Creator salary/growth claims (60-70 LPA, 65 LPA-1.8Cr, $500K-$1M, 800%/1000% listings) are unverified author claims, never repeated as fact. Interview round names decomposition/learning/re-engineering are candidate-reported, not official Palantir/OpenAI/Anthropic loops; OpenAI publishes a general loop (skills assessment, 4-6h finals, formats vary), Anthropic publishes candidate AI-usage guidance (no AI in live interviews/take-homes unless stated). Travel is real: Anthropic US ~25%, London 25-50%, OpenAI example up to 50%. 90-day/six-15-day-block and Brij 8-step templates are copy clusters — burned, not reused. No comment-keyword/DM promise.

## What the bar is, from primary sources

OpenAI's published interview guide describes a skills-based assessment whose format varies by team — pair coding, take-home or technical tests, possibly more than one — with AI-tool rules stated per interview in prep materials, and an engineering bar of well-designed solutions, high-quality code, optimal performance and good test coverage. Palantir publishes a coding-focused technical question in its phone stage and competencies including writing good code and analysing code efficiency. Anthropic publishes candidate AI guidance: draft yourself, refine with Claude, no AI in live interviews or take-homes unless stated. None of the three publishes an exact FDE round list, so any creator promising one is going beyond the official record; prepare for the competencies, confirm rules with your recruiter.

## Pattern map, not problem memorisation

Drill patterns and their recognition cues: hash maps for counting/dedupe/first-unique; two pointers and sliding windows for contiguous constraints; binary search on answer for monotonic feasibility; BFS/DFS for dependency and reachability (exactly the shape of integration graphs); heaps for top-k and scheduling; intervals for calendar/booking conflicts; union-find for connectivity; dynamic programming only where subproblems genuinely repeat. For each pattern own the invariant in one sentence, the complexity, and the failure mode when input is adversarial — duplicates, empty, huge, already sorted, negative, unicode.

## The narrated solve

Restate inputs, outputs and constraints; ask what scale and what correctness mean here; give the brute force and its cost; name the bottleneck; propose the pattern and invariant; code cleanly with meaningful names; test aloud on empty, single, duplicate and boundary cases; state time and space complexity; then discuss what changes at 100x scale or under streaming. Interviewers score visible reasoning and collaboration alongside code — silent optimal code and chatty broken code both fail.

## FDE twist on every drill

After the pure solve, add the customer constraint: events arrive twice, the API times out after committing, two tenants must never see each other's data, the job must be resumable, every action needs an audit record. This is where FDE coding diverges from generic DSA: idempotency keys, dedupe windows, ordering guarantees and tenant scoping are coding decisions, not architecture decoration.

## Diagram

```text
Customer constraint -> scoped build -> eval gate -> constrained deploy -> adoption/handover
        ^                  |               |                |                    |
        +---- discovery ---+--- idempotent, audited, tenant-safe ---+--- proof pack
Coding bar underneath: timed DSA + live debugging + concurrency + review/API judgement
```

## Worked example and maths

Worked example (labelled practice): dedupe a stream of customer webhook events where each event has an id and duplicates arrive within 24 hours. Hash set of seen ids gives O(1) average lookup; at 10M events/day the set is the memory problem, so bound it by the dedupe window, shard by tenant, and persist ids with TTL in the datastore — the interview answer is the trade-off narration, not the set itself.

$$T(n)=O(n\log n)\ \text{sort-bound}\quad vs\quad O(n)\ \text{hash-bound, } S(n)=O(n)\ \text{extra space}$$

## Decision table

| Situation | Do | Refuse |
|---|---|---|
| Topic already saturated in corpus | Cross-link the dedicated FDE block | Re-teach discovery/agents/RAG/cloud |
| Salary figure quoted | Primary posting, level/city/currency caveats | Creator hype bands |
| Interview format claimed | Label candidate-reported vs official | Promise exact round lists |
| Portfolio proof | Shipped, evaluated, constrained, inspectable | Demo-only or invented client |
| Customer code | Minimal fix, regression proof, handover | Rewrite by stealth |

## Traps

- Memorising solutions without invariants — a changed constraint collapses you
- Optimising before stating brute force and bottleneck
- Ignoring duplicates/retries: in customer systems they are the normal case
- Using AI tools where the loop forbids them; rules vary per company and round
- Claiming exact official round lists from creator posts — candidate-reported at best

## Practice

Timed set: 3 problems in 90 minutes, narrated, each finished with complexity, tests and one customer-constraint variant. Log pattern missed, not just problem failed.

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
