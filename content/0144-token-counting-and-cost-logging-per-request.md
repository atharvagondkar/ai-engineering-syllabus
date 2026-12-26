---
title: Token counting and cost logging per request
group: TRACK C — AI Engineering (builder track)
order: 144
---
# Token counting and cost logging per request

> C4. LLM application engineering [P1/L3]

## Definition
Token counting measures how many tokens a request consumes — input, output, cached, and reasoning tokens where applicable — and cost logging records that usage with model, feature, user or tenant, and price version so spend can be attributed, budgeted, and optimised. It is the metering layer that turns an opaque monthly invoice into per-request, per-feature economics.

## Intuition
Tokens are the currency of LLM systems, and unmetered currency gets spent carelessly. A prompt change adding 2,000 tokens of examples, a retry loop, or a verbose system prompt multiplies silently across traffic. Per-request logging makes cost visible at the granularity decisions are made: which feature, which prompt version, which customer tier, which model route. Without it, cost optimisation is guesswork and budget incidents are surprises.

## How it works / Formal theory
Providers return usage in responses; trust but verify against local tokenisers where available, noting tokenisers differ per model family. Pre-flight counting estimates input tokens before sending, enabling context-budget checks and routing decisions; output tokens are known only after generation, bounded by max-token settings. Cost computation:
```
cost = input_tokens×p_in + cached_tokens×p_cached + output_tokens×p_out
```
with prices versioned by effective date, since providers change pricing and yesterday's logs must remain interpretable. Each log record carries timestamp, request ID, feature, model and prompt versions, token counts by type, latency, outcome, and tenant or user cohort — with prompt content itself logged separately under stricter retention, if at all. Aggregations feed dashboards, budget alerts, anomaly detection on spend rate, and unit economics such as cost per resolved ticket or per active user. Streaming responses need final usage capture, which some providers include only when requested.

## Diagram

```text
+----------------------------------+
| Request                          |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Count input/cached/output tokens |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Apply versioned prices           |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Log cost per request             |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Reconcile with invoice           |
+----------------------------------+
```

## Worked example
Hypothetical: a support assistant's monthly bill jumps from $4,000 to $9,500. Per-request logs attribute the increase: a prompt update added 1,800 tokens of examples to every request (about $2,700 at current volume), a retry bug tripled calls for one integration ($1,900), and genuine traffic growth accounts for the rest. Fixes follow directly: examples move into a cached prefix, the retry bug is patched, and a per-feature budget alert is set at 120% of expected daily spend. Without attribution, the team would have debated model downgrades while the actual causes sat elsewhere.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Notes |
|---|---|---|---|
| Provider usage fields | Authoritative for billing | Arrives after the fact; format varies | Primary source for cost logs |
| Local tokeniser counting | Pre-flight estimates, budget checks | Model-specific; estimates drift | Context management, routing |
| Gateway-level metering | Central, consistent across teams | Gateway must see all traffic | Preferred at organisation scale |
| Per-feature attribution | Decisions at the right granularity | Requires disciplined tagging | Tag every call site |
| Sampling logs | Cheaper storage | Loses per-request forensics | Aggregate counters still exact |
| Cost alerts on rate | Catches runaway loops early | Threshold tuning | Alert on spend velocity, not just totals |

## Failure modes & traps
- **Counting characters or words** as token proxies; ratios vary by language and content type, badly for code and non-English text.
- **Ignoring cached/reasoning token pricing** categories, producing logs that never reconcile with invoices.
- **Untagged call sites:** spend lands in “unknown” and cannot be owned or optimised.
- **Price changes applied retroactively** in dashboards, rewriting history; version prices by date.
- **Logging prompts with cost records** under the same retention, creating privacy exposure; separate content from metering.
- **No reconciliation:** logged totals never compared with provider invoices, so metering bugs persist undetected.

## Interview follow-ups
**Q1: Estimate tokens before sending — how?** Use the model's tokeniser locally where available, or calibrated heuristics with safety margins; verify against provider usage.
**Q2: What fields belong in a cost log record?** Request ID, timestamp, feature, tenant cohort, model/prompt versions, tokens by type, computed cost with price version, latency, outcome.
**Q3: How do you catch a runaway loop?** Spend-rate alerts per feature/key, budget caps at the gateway, and anomaly detection against expected daily patterns.
**Q4: Cost per successful task versus cost per request?** The former is the decision metric; cheap requests that fail and retry or escalate can cost more overall.
**Q5: Reconciling logs with the invoice?** Daily comparison of logged totals by model against provider billing; investigate divergence beyond a small tolerance.

## Cheat sheet
- Meter input, output, cached, and reasoning tokens separately.
- Tag every call with feature, model, prompt version, and tenant cohort.
- Version prices; never rewrite historical cost.
- Pre-flight token counting for context budgets and routing.
- Alert on spend velocity; cap budgets per key/feature.
- Reconcile logged totals against provider invoices regularly.

## Practical checklist
Add usage logging to the shared model client or gateway so new features inherit metering automatically rather than opting in. Review a weekly cost report sliced by feature and prompt version, and investigate the largest movers. Set budget alerts before launching features with unbounded user input, since prompt length is user-controlled spend. Include cost per successful task in model and prompt evaluation, alongside quality and latency.

Metering is what turns model choice from an opinion into an engineering trade-off with numbers attached.
Review those numbers with the same regularity as quality metrics.
