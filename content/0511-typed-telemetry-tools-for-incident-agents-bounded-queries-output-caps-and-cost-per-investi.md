---
title: 'Typed telemetry tools for incident agents: bounded queries, output caps and cost per investigation'
group: Latest — Dec 2026 update
order: 511
---
# Typed telemetry tools for incident agents: bounded queries, output caps and cost per investigation

> Incident / RCA agents (2026)

## Definition

A typed telemetry tool is a narrow, schema-bound query interface — get_error_rate(service, window), list_recent_changes(service, window), get_pod_restarts(service, window) — that returns decision-ready, capped evidence instead of raw telemetry dumps. Khoj.AI V2 reportedly exposes about 25 such tools spanning metrics, logs, Kubernetes events, service catalogue, GitHub, incident history and Slack, with the same registry served over MCP, plus cost controls: prompt caching, tool-output caps and context compaction. The design problem is that production telemetry is unbounded — millions of log lines, thousands of metric series, trace waterfalls — while an agent's context is not. Every tool therefore carries bounds: a time window, cardinality limits, aggregation level, output token cap with truncation markers and pointers to full data, and typed errors that distinguish 'no data in window' from 'telemetry pipeline down' from 'query too broad, narrow it'. Tool count is marketing (posts in this sweep claim 25, 200+ and 400+); what matters is whether each call returns evidence a hypothesis can be tested against, at a known cost.

> Evidence note: built from the Meesho Khoj.AI engineering blog (primary source) plus public LinkedIn posts paraphrased 2026-12-29. Accuracy, MTTR and hours-saved figures are author/vendor-reported and are **not comparable** across systems — ground truth, alert mix, lab vs production, and diagnosis vs remediation all differ. Worked examples are hypothetical unless a source is named.

## Intuition

Give a human SRE raw log access and they grep with intent; give an LLM the same firehose and the context fills with noise, instructions get buried, and the bill arrives. Typed tools encode the senior engineer's queries as code: the aggregation, the window discipline, the top-k with counts, the comparison against baseline. The model chooses which question to ask; your code decides how the question is executed and how much answer comes back. That split is also the safety and cost story. Bounds are enforced in code, so a confused or injected model cannot launch a full-table scan during an outage — exactly when the telemetry backend is least able to serve one. And because each tool has a known output cap, cost per investigation becomes engineerable: you can budget turns, route cheap subtasks to small models, cache the stable prompt prefix, and compact context between hypothesis rounds instead of replaying every observation forever.

## How it works / Formal framework

- **One tool, one investigative question.** Name tools by the hypothesis they test (recent changes, error-rate delta, saturation, dependency health), not by backend (query_prometheus, search_logs). Backend-shaped tools push query-writing onto the model and return unshaped data.
- **Bound every dimension in code.** Time window relative to incident time, max series/rows, aggregation required above cardinality thresholds, output token cap with explicit truncation flag and a follow-up handle for detail. The model may request narrower, never unbounded.
- **Shape results for decisions.** Return deltas vs baseline, top-k contributors with shares, absolute counts alongside percentages, and the window actually covered. Averages that hide per-pod or per-instance detail are a known evidence-quality failure.
- **Type the errors.** Empty result, expired/retention-limited data, backend unavailable and over-broad query are four different observations with four different next steps. Collapsing them into 'error' makes the agent retry blindly or conclude falsely.
- **Budget cost per investigation.** Turn cap, token budget, prompt caching for the stable playbook prefix, context compaction between rounds, model-mix routing by subtask. Report cost per investigation and per correct diagnosis; decide which alert severities earn deep investigation.

The quantitative spine of the decision is:

$$\text{cost per investigation}=\sum_{\text{turns}}(\text{input}+\text{output tokens})\times\text{price}+\text{tool time}\qquad\text{output per tool}\le\text{cap}$$

Caps make the sum bounded and therefore budgetable. Without per-tool caps, one log search can exceed the whole investigation budget and evict the playbook from context; with caps, worst-case cost is turns times cap, known before the alert fires.

## Diagram

```text
Hypothesis to test
        |
        v
Typed tool call (window, bounds in code)
        |
        v
Backend query with cardinality limits
        |
        v
Shaped, capped evidence + truncation flags
        |
        v
Next hypothesis or verdict, budget decremented
```

## Worked example

Hypothetical worked example (illustrative numbers only). An incident agent's first version offers three backend-shaped tools: raw metric query, log search returning up to 5,000 lines, and trace fetch. Median investigation costs 480k tokens, p95 exceeds 2M, and post-hoc review shows most log output was never referenced in the final hypothesis — it only evicted earlier evidence. The redesign ships typed tools: error_rate_delta(service, window vs baseline), top_error_signatures(service, k=10, with counts and first-seen), recent_changes(service, window), saturation(service) covering CPU/memory/connection pools, and dependency_health(service) from the catalogue graph. Each caps output at roughly 800 tokens with truncation flags. Median investigation falls to 95k tokens, p95 to 210k, accuracy on the replay set rises because evidence stays in context, and a step cap plus budget check in code ends runaway loops with a partial-evidence handoff instead of a timeout. Prompt caching on the playbook prefix and compaction between hypothesis rounds cut the remainder. The team can now state cost per investigation by severity and reserve deep mode for Sev1/Sev2 — a product decision that was impossible when cost was unbounded.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Typed, bounded tools (Khoj-style) | Decision-ready evidence, bounded cost, safe under injection | Tool design per signal; coverage gaps need new tools | Production incident agents |
| Raw backend access (SQL/PromQL/log search) | Maximum flexibility, no tool backlog | Context floods, unbounded cost, dangerous during outages | Human SREs; sandboxed analysis agents |
| One mega-tool returning everything | Simple integration | Worst of both: huge outputs, no hypothesis structure | Demos only |
| MCP-exposed typed registry | Same tools reused by other agents/clients | Registry governance, auth per tool | Platform teams standardising investigation |

Typed tools can miss the novel query a weird incident needs; raw access never misses and routinely floods. Default to typed tools with a governed, capped, logged raw-query escape hatch; recurring escapes graduate into typed tools.

## Failure modes & traps

- Returning raw log lines or full trace waterfalls into context; one huge observation buries the playbook and the budget.
- Percentages without absolute counts, and averages without per-instance detail — evidence that looks precise and misleads.
- Untyped errors: 'no data', 'data expired' and 'backend down' collapsed into one failure the agent misreads as 'service healthy'.
- No step or token budget in code, relying on the model to declare itself done; loops and cost run away during the worst incidents.
- Tool sprawl as a feature claim. 400 tools with overlapping semantics degrade tool selection; 25 sharp tools beat 400 blunt ones.

## Interview follow-ups

**1. How do you design the tool set for an incident agent?**
Start from the playbook's hypotheses — changes, errors, saturation, dependencies, memory — and make one bounded tool per question, shaped as deltas and top-k with absolute counts. Log escape-hatch queries to discover missing tools.

**2. What caps do you enforce, and where?**
In code, not prompt: window, cardinality, rows, output tokens with truncation flags, turns and total budget per investigation. The model can narrow, never widen past the cap.

**3. How do you handle a telemetry backend that is down during the incident?**
Typed unavailable errors, cached/catalogue fallbacks, explicit evidence-gap reporting in the verdict, and abstention when the missing signal is decisive — never silent 'healthy'.

**4. Where does MCP fit?**
Expose the same typed registry over MCP so other agents and clients reuse governed tools; per-tool auth and caps travel with the registry, not with each caller.

**5. How do you cut cost per investigation without losing accuracy?**
Output caps, prompt caching, context compaction, model-mix routing, search-space narrowing via catalogue and memory, and severity-tiered investigation depth — measured as cost per correct diagnosis on replay.

## Mastery check

- Design a typed tool per playbook hypothesis with window/cardinality/output bounds in code.
- Shape evidence as deltas, top-k and absolute counts; type empty/expired/unavailable/over-broad errors distinctly.
- Budget turns and tokens per investigation and report cost per correct diagnosis.
- Govern a raw-query escape hatch and graduate recurring escapes into typed tools.

## Sources

- Meesho engineering blog (primary): Khoj.AI typed tools, MCP registry, prompt caching, output caps, compaction — https://www.meesho.io/blog/from-hypothesis-to-answer-how-we-took-khoj-ai-to-80-accuracy
- Khushal Kumar, seed explainer post on Khoj.AI — https://lnkd.in/p/dtut_Run
- Bharath B. (Relvy), harness effect and cost-per-investigation by model tier (author-reported) — https://www.linkedin.com/posts/bharathpbhat_root-cause-analysis-is-a-hard-problem-for-activity-7437569396291629056-faug
- Khushal Kumar, agent loop card: tool errors as observations, observation trimming, step caps — https://www.linkedin.com/posts/khushalkumar_aiagents-aiengineering-llm-activity-7525529471827791873-QbQa
- Creator posts above are starting points, not authority: re-verify fast-changing vendor, protocol and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
