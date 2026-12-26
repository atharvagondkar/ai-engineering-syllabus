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

## Cheat sheet

- Capture provider usage: fresh/cached input, output, reasoning tokens; served model.
- TTFT = queue+prefill; TPOT = decode pace; percentiles by slice, never bare averages.
- Cost per successful task is the headline economic metric.
- Cache hit rate is a first-class optimisation variable; design prefixes for it.
- Version pricing tables; store raw counts for recomputation.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
