---
title: 'The FDE SWE coding bar II: live debugging and refactoring an unfamiliar legacy codebase — reproduce, bisect, fix minimally, prove no regression'
group: Latest — Dec 2026 update
order: 563
---

# The FDE SWE coding bar II: live debugging and refactoring an unfamiliar legacy codebase — reproduce, bisect, fix minimally, prove no regression

> Forward deployed engineering · genuine-gap sweep 2026-12-31

## Definition

**Customer code is never the code you wrote. The re-engineering skill — entering an unfamiliar codebase, reproducing a failure, localising cause and landing a minimal safe fix — is core FDE work and a candidate-reported interview format; this corpus taught building in customer environments but barely drilled debugging someone else's system under time pressure.**

> Evidence note: Seed @appliedai.tech (Rupesh Yadav) https://www.instagram.com/p/DhAm4HEDFuT/ — 72 topics / 6 projects is the author claim as briefed; individual seed titles were not in the workspace, so nothing is copied or re-listed and section-level dedupe governs. FDE discovery/scoping/adoption/handover/agents/MCP/evals/RAG/cloud/system-design are saturated (Eng 0438-0455, PM 0420-0437, Interview 0065-0128, 10+10+3 cases) and are cross-linked, not re-taught. Salary, primary postings checked Dec 2026 only: Anthropic US FDE lists $280,000-$320,000 annual salary (NYC/SF/Seattle) and London £225,000-£255,000 — posted annual salary, NOT stated as base+equity or total comp on the primary page, not an offer or market rate, currencies not directly comparable; OpenAI Seattle FDE variant $185k-$300k + equity (variant-specific); Palantir FDSE estimate $135k-$200k/yr excluding sign-on/benefits/long-term incentives, hires incl. new grads vs Anthropic 4+ yrs / OpenAI 5+ yrs floors — do not rank bands across level/city/currency. Creator salary/growth claims (60-70 LPA, 65 LPA-1.8Cr, $500K-$1M, 800%/1000% listings) are unverified author claims, never repeated as fact. Interview round names decomposition/learning/re-engineering are candidate-reported, not official Palantir/OpenAI/Anthropic loops; OpenAI publishes a general loop (skills assessment, 4-6h finals, formats vary), Anthropic publishes candidate AI-usage guidance (no AI in live interviews/take-homes unless stated). Travel is real: Anthropic US ~25%, London 25-50%, OpenAI example up to 50%. 90-day/six-15-day-block and Brij 8-step templates are copy clusters — burned, not reused. No comment-keyword/DM promise.

## Evidence status

Palantir publishes competencies including working inside existing systems and solving technical problems; candidate guides name a re-engineering round (debugging unfamiliar code). The round name and format are reported, not official — prepare the competency, label the format honestly. The same skill is daily FDE reality regardless of interviews: legacy CRM/ERP/ITSM integrations, inherited prototypes, customer-owned services.

## Method: reproduce before theorising

Get a failing case running first: exact input, environment, version. Shrink it to a minimal reproduction. Read the error, logs and recent changes before reading all the code. Form one hypothesis at a time and design the cheapest test that could kill it. Bisect by disabling halves, adding assertions, or git-bisecting history. Distinguish symptom, trigger and root cause — fixing the symptom in customer code creates the next incident.

## Reading unfamiliar code fast

Start from entry points and data flow, not file order: where does input enter, where is state mutated, where are external calls made, where are errors swallowed. Use tests as executable documentation; run them before changing anything to establish the baseline. Search for the domain noun, not the bug's wording. Note every place the same invariant is enforced — or assumed.

## Minimal fix, maximal proof

Prefer the smallest change that restores the invariant; refactoring a customer's system mid-incident is scope creep with blast radius. Add a regression test that fails before and passes after. Check neighbouring callers for the same defect class. Write the handover note: cause, fix, evidence, residual risk, follow-up — the customer owns this code after you leave.

## Diagram

```text
Customer constraint -> scoped build -> eval gate -> constrained deploy -> adoption/handover
        ^                  |               |                |                    |
        +---- discovery ---+--- idempotent, audited, tenant-safe ---+--- proof pack
Coding bar underneath: timed DSA + live debugging + concurrency + review/API judgement
```

## Worked example and maths

Worked example (labelled practice): duplicate charges after a webhook retry. Reproduce with a replayed event; localise to a handler that commits payment before recording the event id; root cause is ordering, not the retry itself. Fix: record idempotency key in the same transaction, return prior result on replay; regression test replays the event twice and asserts one charge.

$$\text{debug time} \approx \text{reproduce} + \text{localise} + \text{fix} + \text{prove},\quad \text{reproduce first or the rest is guessing}$$

## Decision table

| Situation | Do | Refuse |
|---|---|---|
| Topic already saturated in corpus | Cross-link the dedicated FDE block | Re-teach discovery/agents/RAG/cloud |
| Salary figure quoted | Primary posting, level/city/currency caveats | Creator hype bands |
| Interview format claimed | Label candidate-reported vs official | Promise exact round lists |
| Portfolio proof | Shipped, evaluated, constrained, inspectable | Demo-only or invented client |
| Customer code | Minimal fix, regression proof, handover | Rewrite by stealth |

## Traps

- Rewriting instead of repairing — blast radius in code you do not own
- Fixing without a reproduction; you cannot prove the fix fixed anything
- Swallowing errors to make tests green
- Presenting candidate-reported round names as official process
- Leaving no regression test or handover note in customer code

## Practice

Take an open-source repo you have never seen, pick a closed bug, reproduce from the issue text alone, fix, and write the handover note. Timebox 2 hours; log where localisation stalled.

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
