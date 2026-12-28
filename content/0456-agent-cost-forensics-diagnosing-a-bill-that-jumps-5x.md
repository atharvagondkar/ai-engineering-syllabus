---
title: Agent cost forensics: diagnosing a bill that jumps 5x
group: TRACK C — AI Engineering (builder track)
order: 456
---
# Agent cost forensics: diagnosing a bill that jumps 5x

> C9. LLMOps / GenAIOps and observability [P1/L2–L3]

## Definition

Agent cost forensics is the incident-style discipline of explaining, with trace-level evidence, why the running cost of an agentic system changed sharply, and of attributing that change to specific drivers: model choice, prompt and context growth, retry loops, tool-call fan-out, cache-hit collapse, traffic mix, or provider pricing. It differs from routine FinOps reporting, which tracks spend against budget, because forensics starts from an anomaly — say a monthly bill rising from USD 8,000 to USD 40,000 — and must produce a causal account precise enough to support a fix, a rollback, or a deliberate decision to accept the new cost. The unit of analysis is not the invoice line but the trajectory: one task from trigger to completion, including every model call, tool call, retry, and cached or uncached token along the way.

## Intuition

A conventional web service bill scales roughly with requests, so a fivefold jump usually means fivefold traffic or a misconfiguration. An agent bill has more multipliers hidden inside a single request. One user task may invoke a model once or fifty times; each invocation may carry a short prompt or a context stuffed with retrieved documents, tool schemas, and conversation history; retries may silently repeat the most expensive step; and prompt caching may quietly stop applying after a seemingly harmless template change. The invoice therefore behaves like a product of several factors, any one of which can move. Forensics is factorisation: write total cost as a product of measurable terms, measure each term before and after the change, and find which factor moved. Guessing — "traffic grew" or "the new model is dearer" — is how teams fix the wrong thing and watch the bill stay high.

## How it works / Formal theory

Start by decomposing spend. For each model call $i$ in a period, cost is input tokens times input price plus output tokens times output price, with cached input tokens usually priced lower:

$$C = \sum_i \left( T^{in}_i p^{in} + T^{cache}_i p^{cache} + T^{out}_i p^{out} \right) + C_{tools} + C_{infra}$$

Group the sum by dimensions that correspond to decisions: model, agent or workflow version, task type, tenant, prompt template version, and tool. Then compare two windows — before and after the jump — using ratios rather than absolutes. A useful identity separates volume from intensity:

$$\frac{C_2}{C_1} = \frac{N_2}{N_1} \times \frac{\bar{c}_2}{\bar{c}_1}$$

where $N$ is task count and $\bar{c}$ is mean cost per task. If tasks rose 20 per cent but cost rose fivefold, mean cost per task rose roughly 4.2-fold, and the investigation belongs inside trajectories, not traffic. Decompose mean cost per task further: calls per task, input tokens per call, output tokens per call, cache-hit rate, and blended price per token. Each term maps to a failure story. Calls per task rising suggests loops or retries. Input tokens per call rising suggests context growth: longer histories, larger retrieval payloads, fatter tool schemas. Cache-hit rate falling suggests a prefix change — a timestamp, random identifier, or reordered system prompt placed before the cacheable prefix invalidates reuse. Blended price rising suggests a model swap, a routing change sending more work to a frontier model, or a provider price change.

The practical instrument is a cost-attribution query over traces. Every span should carry model name, token counts split by cached and uncached, latency, task identifier, template version, and outcome. Aggregate cost per task, then look at the distribution, not just the mean: agent costs are heavy-tailed, so the top one per cent of trajectories may dominate. A Pareto check — what share of spend comes from the most expensive decile of tasks, tenants, or task types — often localises the incident immediately. Finally, correlate the change point with deploys, prompt edits, model version pins, and traffic-mix shifts. A step change at a deploy time is a different incident from a gradual ramp, which suggests accumulating context or growing adoption by an expensive segment.

Guardrails close the loop: per-task and per-tenant budget caps, maximum steps and maximum tool calls per trajectory, loop breakers that halt repeated identical calls, alerts on cost per successful task rather than raw spend, and anomaly alerts on cache-hit rate and calls per task, which move before the invoice does.

## Diagram

```text
Invoice jump (5x)
      |
      v
Split: tasks N  x  mean cost per task
      |                    |
 traffic / mix      calls/task? tokens/call?
                    cache-hit rate? price/token?
      |                    |
      +-------> Pareto: top tasks / tenants / types
                          |
                          v
              Correlate with deploys & template changes
                          |
                          v
              Fix + guardrails (caps, loop breakers, alerts)
```

## Worked example

Hypothetical numbers, chosen for arithmetic clarity. Baseline month: 100,000 tasks, mean cost USD 0.08 per task, total USD 8,000. Incident month: 120,000 tasks, total USD 40,000, so mean cost per task is USD 0.333. Volume explains a factor of 1.2; intensity explains 0.333 / 0.08 ≈ 4.17. Trace aggregates show calls per task rose from 4.0 to 6.0 (factor 1.5, traced to a retry policy retrying a failing tool three times), input tokens per call rose from 3,000 to 5,000 (factor 1.67, after retrieval depth doubled), and cache-hit rate fell from 70 per cent to 20 per cent. If cached input costs one tenth of uncached, effective input price per token moves from $0.3 \times 1 + 0.7 \times 0.1 = 0.37$ units to $0.8 \times 1 + 0.2 \times 0.1 = 0.82$ units, a factor of about 2.2 on the input component. Multiplying the call and token factors alone gives 1.5 × 1.67 ≈ 2.5; combined with the cache effect on the input share, the observed 4.17 intensity rise is accounted for without invoking pricing changes. The fix list writes itself: cap retries with backoff and a circuit breaker, restore retrieval depth or compress retrieved text, and move the volatile timestamp out of the cached prefix. Each fix has a predicted saving that can be verified in the next window.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Best for |
|---|---|---|---|
| Invoice-only review | Zero instrumentation | Cannot separate volume, intensity, mix | Confirming total exposure |
| Per-call logging | Simple to add | Misses trajectory-level loops | Model and price attribution |
| Full trace attribution | Causal, per-task, Pareto analysis | Storage and tagging discipline | Incident forensics |
| Sampling traces | Cheaper at scale | May miss rare expensive tails | High-volume steady state |
| Hard budget caps | Stops runaway spend fast | Can break legitimate long tasks | Safety net, not diagnosis |

## Failure modes & traps

The commonest trap is averaging: mean cost per task can look stable while looping tasks burn most of the budget. Attributing to traffic what belongs to mix is another. Retries logged as separate tasks hide fan-out; absent cache metrics hide prefix changes. Comparing unequal months or including backfills corrupts the baseline. Optimising cost per call while success falls is false economy. Always normalise by successful tasks, and state window, exclusions, and price assumptions.

## Interview follow-ups

**1. The bill jumped fivefold overnight. First three queries?** Task count and mean cost per task across the change point; calls per task and tokens per call; cache-hit rate and model mix. These separate volume, loop, context, cache, and price causes within minutes.

**2. How do you attribute cost when one trajectory calls many tools and models?** Tag every span with task identifier and sum token-priced model cost plus tool and infrastructure charges per trajectory; report distribution percentiles and top-decile share, not only the mean.

**3. Cost per task is flat but total spend doubled. Explain.** Volume or mix: more tasks, or a shift towards task types and tenants with longer trajectories. Segment by task type and tenant before concluding anything about efficiency.

**4. Which guardrails prevent recurrence without harming quality?** Per-task step and spend caps, loop breakers on repeated identical calls, retry budgets, alerts on cost per successful task and cache-hit rate, and staged rollouts for prompt or model changes with cost deltas in the release check.

**5. When is a higher bill acceptable?** When cost per successful task is stable or falling and the growth buys measured outcomes — more completed tasks, higher success rate, or new segments — with the trade-off stated explicitly rather than discovered on the invoice.

## Mastery check

- Factorise a fivefold jump into volume, calls per task, tokens per call, cache effect, and price, using labelled hypothetical numbers.
- Write the trace fields and aggregation query you would need before an incident, not during one.
- Explain why cost per successful task beats cost per call as the headline metric.
- Name three guardrails and the failure each one bounds.

## Sources

- Akhila G, LinkedIn post: https://www.linkedin.com/posts/akhila-g_agentic-ai-activity-7530453846482034688-hH7u
