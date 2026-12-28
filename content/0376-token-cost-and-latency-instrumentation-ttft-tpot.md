---
title: Token, cost and latency instrumentation (TTFT/TPOT)
group: Latest — Dec 2026 update
order: 376
---
# Token, cost and latency instrumentation (TTFT/TPOT)

## Definition

Token, cost and latency instrumentation is the measurement layer that makes AI systems economically and experientially manageable: per-call accounting of input, output, cache-read/write and reasoning tokens; cost attribution by feature, tenant, user cohort and task using provider pricing; and latency decomposition into time-to-first-token (TTFT), time-per-output-token (TPOT, also ITL — inter-token latency), total duration, and queue/tool time within agent runs. These signals attach to traces as attributes and aggregate into metrics, enabling cost-per-successful-task, budget alerts, model-routing decisions and latency SLOs grounded in data rather than invoices discovered monthly.

## Intuition

In conventional software, marginal cost per request is near zero and latency is mostly your code. In LLM systems, every request burns metered tokens on someone else's pricing table, reasoning models spend invisibly before answering, cache hits change unit economics by an order of magnitude, and user-perceived speed depends on streaming dynamics, not total time. Teams without this instrumentation cannot answer basic questions: What does a successful task cost? Which feature drives spend? Did the model switch help latency or just move it? Instrumentation turns those from finance-department surprises into engineering variables.

## How it works / Formal theory

Per-call capture: provider-reported usage where available (input/output tokens, cached tokens, reasoning tokens), requested vs served model, streaming timestamps (request start, first token, each chunk or sampled chunk times, completion). Derived measures:

```
TTFT  = t_first_token - t_request_start        (queue + prefill + network)
TPOT  = (t_last - t_first) / (output_tokens - 1)   (decode speed per token)
Cost  = input_fresh*P_in + input_cached*P_cache + output*P_out
        (+ reasoning tokens billed as output on most providers)
Cost per successful task = total cost incl. failures/retries / successful tasks
```

Attribution dimensions: feature, tenant/cohort, task type, prompt version, model — stamped as span attributes and low-cardinality metric dimensions. Percentiles, not averages: TTFT/TPOT p50/p95/p99 by model and slice, with volume minimums. Agent runs aggregate child spans: total tokens/cost per run, split model vs tool vs retrieval time, so optimisation targets the actual bottleneck. Pricing tables versioned and joined at analysis time; store raw token counts immutably so historical cost can be recomputed when prices change. Budget controls: burn-rate alerts, per-tenant quotas, and routing policies (cheap model first, escalate on low confidence) evaluated against measured cost/quality trade-offs.

## Diagram

```text
+--------------------------------------------------------------------+
| Token, cost and latency instrumentation (TTFT/TPOT)                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Capture provider usage: fresh/cached input, output, reasoning   |
| tokens                                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. TTFT = queue+prefill; TPOT = decode pace                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Cost per successful task is the headline economic metric        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Cache hit rate is a first-class optimisation variable           |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: support assistant, 200k calls/day. Instrumentation reveals: input tokens dominate cost (long retrieved contexts), cache hit rate only 18% because prompt prefixes vary per request (timestamps embedded early), reasoning tokens tripled after a model switch, TTFT p95 2.8s driven by prefill of 12k-token contexts, TPOT healthy at 28ms. Actions: move volatile fields after the stable prefix and enable prompt caching (hit rate 18% → 74%, input cost down ~55%), trim retrieved context from 12 chunks to 6 with reranking (TTFT p95 → 1.4s, quality flat on eval suite), cap reasoning effort for simple intents. Cost per successful resolution falls 48% with acceptance unchanged. None of these levers was visible from the monthly invoice total.

## Comparisons & trade-offs

| Measure | Reveals | Hides | Primary consumer |
|---|---|---|---|
| Total duration | End-to-end wait | Streaming experience, phase split | SLOs |
| TTFT | Perceived responsiveness, prefill load | Completion time | UX, capacity |
| TPOT/ITL | Decode throughput | Queue/prefill delays | Serving optimisation |
| Token counts by type | Cost drivers, cache effectiveness | Quality | FinOps, routing |
| Cost per successful task | Economic viability | Failure harm beyond cost | Product decisions |

## Failure modes & traps

- **Estimated tokens:** client-side tokeniser estimates diverge from provider billing, especially with tools/images/reasoning. Prefer provider-reported usage; reconcile against invoices.
- **Cache blindness:** lumping cached and fresh input tokens hides the biggest optimisation lever and misprices features.
- **Average latency:** means conceal tail experiences and slice differences. Percentiles by model/intent/tenant.
- **Cost without quality:** cheapest routing that tanks success raises cost per successful task. Always pair cost with quality/success metrics.
- **Attribution gaps:** background jobs, retries and subagents unlabelled → spend that belongs to no feature. Stamp dimensions at run creation, propagate to children.

## Interview follow-ups

**Q: TTFT is high, TPOT fine — diagnosis?** A: Prefill-bound: long contexts, cache misses, queueing, or cold starts. Check input token distribution, cache hit rate and provider queue signals before touching decode settings.

**Q: How do you attribute cost to features in a shared agent?** A: Feature/tenant dimensions stamped on the root span and inherited; child model/tool spans aggregate upward; pricing joined at query time with versioned tables.

**Q: Cost per task vs cost per successful task?** A: The latter includes failures, retries and verification — the true unit economics. Optimising the former can reward cheap failure.

**Q: How do budgets enforce themselves?** A: Burn-rate alerts, per-tenant quotas with graceful degradation (smaller model, shorter context), and routing policies tested against quality gates.

**Q: What do you store raw vs aggregated?** A: Raw token counts and timestamps on spans (sampled retention), aggregated histograms long-term; recompute cost from raw counts when prices change.

## Deep dive — derivations, edge cases and decision rules

Streaming latency decomposes into time to first token, dominated by queueing and prefill over the input context, and time per output token during decoding. For an output of $L$ tokens, total generation time is approximately $\mathrm{TTFT}+(L-1)\times\mathrm{TPOT}$, so the two terms dominate in different regimes: short answers feel TTFT, long answers feel TPOT. Prefill compute grows with input length and attention cost grows superlinearly without optimisations, which is why trimming retrieved context often cuts TTFT more than switching decoders. Throughput per request is the reciprocal of TPOT only for a single stream; under continuous batching, aggregate tokens per second rises with batch size while per-request TPOT worsens, so provider throughput claims and user-perceived speed can move in opposite directions. Cost per successful task, total spend divided by successes, is the economically meaningful denominator, because a cheaper model that fails and retries can cost more per resolved task than an expensive model that succeeds once.

$$T_{\text{total}}\approx \mathrm{TTFT}+(L-1)\,\mathrm{TPOT},\qquad \text{cost per success}=\frac{\sum \text{call costs}}{\#\text{successful tasks}}$$

Consider a second hypothetical, distinct from the support assistant: a contract-drafting tool generates 1,800-token clauses with TTFT of 0.9 seconds and TPOT of 22 milliseconds. Total time is about $0.9+1799\times0.022\approx40.5$ seconds, so halving TTFT saves under half a second while reducing TPOT to 15 milliseconds saves roughly 12.6 seconds. Sensitivity flips for a classification endpoint returning 12 tokens: total time near $0.9+11\times0.022\approx1.14$ seconds is dominated by TTFT, and context trimming beats decoder tuning. Cost sensitivity shows the same regime dependence. If a premium model costs three times more per call but raises first-attempt success from seventy to ninety-five percent, cost per success improves despite the price, because retries, human review and abandonment are priced into the denominator rather than hidden.

Edge cases include reasoning tokens that are billed and timed but never shown, making TPOT computed on visible tokens misleading. Cache hits reduce both cost and prefill latency, but only when stable prefixes are actually reused; timestamps or user names early in the prompt destroy reuse. Streaming clients that buffer tokens render a fast TTFT invisible. Tool and retrieval time inside agent runs can dwarf model latency while model dashboards look healthy. Tokeniser differences mean the same text has different token counts across providers, so per-token prices are not directly comparable without normalising by task.

Decision rules follow the decomposition. If output length is typically under fifty tokens, then optimise TTFT through context size, caching and queueing first. If outputs exceed five hundred tokens, then TPOT and total duration SLOs matter more than first-token bragging. If cache hit rate is below thirty percent on repetitive prompts, then restructure prompt prefixes before renegotiating prices. If a model change raises call cost but lowers cost per successful task by ten percent or more, then adopt it for that workload. If reasoning tokens exceed visible output tokens, then report and cap reasoning effort separately by intent.

Instrumentation accuracy deserves periodic audit against provider invoices and client-side timings. Token counts recorded on spans should reconcile with billed usage within a small tolerance, and discrepancies usually reveal double instrumentation, missing retries or cache accounting differences. Client-measured TTFT includes network and rendering delays that server metrics miss, so both views are needed before blaming the model. Per-tenant and per-feature cost attribution requires identity attributes on spans joined carefully to pricing tables that change over time, with historical prices preserved for trend analysis. Without that reconciliation loop, cost dashboards drift into plausible fiction while finance reports the truth a month later.

### Sources

- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Langfuse documentation](https://langfuse.com/docs)

## Cheat sheet

- Capture provider usage: fresh/cached input, output, reasoning tokens; served model.
- TTFT = queue+prefill; TPOT = decode pace; percentiles by slice, never bare averages.
- Cost per successful task is the headline economic metric.
- Cache hit rate is a first-class optimisation variable; design prefixes for it.
- Version pricing tables; store raw counts for recomputation.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
