---
title: Agent trust boundaries: MCP/A2A, sandbox escape, exfiltration
group: Latest — Dec 2026 update
order: 408
---
# Agent trust boundaries: MCP/A2A, sandbox escape, exfiltration

> L17. Models, post-training & AI security latest (2026)

## Why this matters

Agent trust boundaries: MCP/A2A, sandbox escape, exfiltration is a load-bearing topic: interviewers probe it because it separates memorised vocabulary from judgement about a real system you ship. A strong answer connects the concept to latency, quality, cost, reliability and safety — in that order — and states the trade-off explicitly instead of listing features.

## Core intuition

[P0] Where trust changes hands across host/server/agent boundaries; egress control, secret handling, audit logs. Exercise: data-flow diagram with trust boundaries and two exfiltration paths closed.

Think of it as a contract: inputs you control, outputs you promise, and the conditions under which the promise fails. If you cannot state all three, you do not yet own the topic.

## Deep dive

- **[P0] Where trust changes hands across host/server/agent boundaries** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Egress control** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Secret handling, audit logs. Exercise** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Data-flow diagram with trust boundaries and two exfiltration paths closed** — define it precisely, state when it applies, and name the failure mode when it is ignored.

## How to reason about it in an interview

1. **Clarify** — scope, users, scale, and the metric that defines success.
2. **Structure** — break Agent trust boundaries: MCP/A2A, sandbox escape, exfiltration into components or decision points before solving any of them.
3. **Quantify** — put rough numbers on latency, quality, cost, reliability and safety; labelled hypothetical numbers beat hand-waving.
4. **Decide** — pick an option, name what you are giving up, and state the evidence that would flip you.
5. **Guardrail** — failure modes, monitoring, rollback, and the human in the loop where one is needed.

## Worked example (hypothetical)

Suppose a team must apply Agent trust boundaries: MCP/A2A, sandbox escape, exfiltration under a fixed deadline with imperfect data. The winning move is rarely the most sophisticated option: it is the simplest version that (a) is measurable within one release cycle, (b) fails safely, and (c) leaves an upgrade path. State the baseline, the expected delta on the primary metric, the cost per unit of improvement, and the kill criterion before building. Numbers in an interview answer should be labelled as assumptions and sensitivity-checked: "if adoption is half my estimate, the decision still holds because...".

## Follow-up questions to expect

- How would you measure whether Agent trust boundaries: MCP/A2A, sandbox escape, exfiltration is working, and what is your guardrail metric?
- What breaks first at 10x scale, and what do you change then?
- What is the cheapest experiment that could prove your approach wrong?
- Where does a human need to stay in the loop, and what does that cost?
- How does this differ across AWS, Google Cloud and Azure if you had to deploy it tomorrow?

## Common traps

- Naming tools or frameworks instead of explaining the mechanism.
- Optimising one axis (latency) while silently wrecking another.
- No baseline: claiming improvement without stating "compared to what".
- Treating a demo result as production evidence; no eval, no monitoring, no rollback.

## Cheat sheet

| Question | One-line answer shape |
| --- | --- |
| What is it? | Problem, mechanism, boundary — in that order |
| Why now? | The metric or risk that changed |
| How measured? | Primary metric + guardrail + eval method |
| What breaks? | First failure at scale + mitigation |
| Trade-off? | What you gave up, and the flip condition |

## Mastery check

- Explain Agent trust boundaries: MCP/A2A, sandbox escape, exfiltration in 60 seconds without jargon, then again in 3 minutes with depth.
- Give one example where it is the wrong choice, and say what you would do instead.
- Sketch the measurement plan: metric, baseline, target, guardrail, review cadence.
