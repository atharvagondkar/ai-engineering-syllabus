---
title: Cost/latency profiling of each stage
group: TRACK C — AI Engineering (builder track)
order: 152
---
# Cost/latency profiling of each stage

> C5. Production RAG engineering [P1/L3]

## Definition
Cost and latency profiling of each stage means measuring, for every component of an LLM or RAG pipeline — query rewriting, embedding, retrieval, reranking, context assembly, generation, tool calls, validation — its contribution to total response time and total spend, at percentiles and per request type. It replaces aggregate impressions (“the system is slow and expensive”) with a budget table that shows where optimisation pays.

## Intuition
Pipelines hide their costs in different currencies: retrieval is milliseconds, reranking is per-candidate fees, generation is tokens multiplied by price, and retries quietly multiply everything. Teams routinely optimise the visible stage — swapping the generation model — while an unmeasured reranker or an over-long context dominates the bill. Profiling each stage, in both milliseconds and money, directs effort to the largest term instead of the most fashionable one.

## How it works / Formal theory
Instrument spans with start/end timestamps and cost attributes: tokens by type and price for model calls, candidate counts for rerankers, rows scanned or index size for retrieval, and external API fees for tools. Aggregate as p50/p95 latency and mean cost per stage, sliced by feature, tenant, and query type. The accounting identities:
```
total_latency ≈ Σ stage latencies (serial) or max of parallel branches
total_cost    = Σ (tokens_stage × price_stage) + rerank_fees + tool_fees + infra share
```
Waterfall visualisations show serial bottlenecks; cost breakdowns show spend concentration. Optimisation follows the profile: parallelise independent stages, cache repeated work, trim context, route easy queries to cheaper models, reduce reranker candidates, or batch embedding calls. Guardrails include per-stage budgets with alerts, so a prompt change inflating context tokens or a retrieval change doubling candidates is caught as a budget breach, not a monthly invoice surprise. Offline ingestion costs — parsing, embedding, indexing — are profiled separately and amortised per query for full unit economics.

## Diagram

```text
+---------------------------+
| Pipeline stages           |
+---------------------------+
              |
              v
+---------------------------+
| Span latency p50/p95      |
+---------------------------+
              |
              v
+---------------------------+
| Cost per stage            |
+---------------------------+
              |
              v
+---------------------------+
| Attack largest term       |
+---------------------------+
              |
              v
+---------------------------+
| Re-profile with eval gate |
+---------------------------+
```

## Worked example
Hypothetical: a RAG assistant's p95 latency is 7.8 seconds and mean cost $0.041 per query. Profiling shows query rewriting 900 ms and $0.004, retrieval 250 ms, reranking 50 candidates 1.1 seconds and $0.008, generation with 7,500 context tokens 5.2 seconds and $0.027, validation 300 ms. Optimisations: skip rewriting for short queries, rerank 25 candidates instead of 50, trim context to the top 6 chunks after reranking, and stream generation. p95 falls to 4.6 seconds and cost to $0.024 per query, with evaluation correctness unchanged. The profile also reveals retries adding 12% of generation cost, prompting a retry-budget fix.

## Comparisons & trade-offs
| Stage | Typical latency driver | Typical cost driver | Optimisation lever |
|---|---|---|---|
| Query rewriting | Extra model call | Tokens per rewrite | Skip for simple queries, small model |
| Embedding query | API round trip | Per-token fee | Cache, local model |
| Vector/sparse retrieval | Index size, filters | Infrastructure | Index tuning, pre-filtering |
| Reranking | Candidate count | Per-candidate pricing | Fewer candidates, cheaper reranker |
| Generation | Output tokens, context prefill | Input + output tokens | Trim context, route models, stream |
| Tool calls | External API speed | Per-call fees | Parallelise, cache, timeouts |
| Validation/judging | Extra model calls | Tokens | Sample instead of always-on |

## Failure modes & traps
- **Profiling only generation,** missing reranker fees, rewriting calls, and retry multiplication.
- **Averages hiding tails:** p95 stage latencies reveal queueing and provider variance that means conceal.
- **Ignoring offline costs:** ingestion and re-embedding excluded from unit economics until the bill arrives.
- **Optimising cost into quality loss** without evaluation gates per change.
- **Serial stages that could parallelise,** such as independent tool calls or retrieval branches.
- **No per-stage budgets,** so regressions accumulate silently across releases.

## Interview follow-ups
**Q1: System is slow and expensive. First move?** Profile stages for p95 latency and mean cost, then attack the largest terms with evaluation guardrails.
**Q2: How do you attribute cost per stage?** Span-level token counts and fees with versioned prices, aggregated by feature and query type, reconciled with invoices.
**Q3: Reranking 100 candidates — worth it?** Only if recall gains justify latency and fees; profile quality versus candidate count and choose the knee of the curve.
**Q4: Parallelism opportunities in RAG?** Hybrid retrieval branches, independent tool calls, and validation overlapping generation where safe.
**Q5: Budgets and alerts design?** Per-stage latency and cost budgets per feature, alerting on percentile or mean breaches after releases.

## Deep dive — derivations, edge cases and decision rules

### Mechanism: critical path, queueing and retry multipliers

End-to-end latency is the length of the critical path through the stage graph, not the sum of every span: parallel retrieval branches contribute their maximum, serial stages their sum. Percentiles do not add either — the p95 of a sum is generally below the sum of stage p95s because stages rarely peak together, so stage p95s are for ranking suspects, while the request-level p95 must be measured directly. Queueing explains why a stage degrades suddenly: with utilisation $\rho=\lambda/\mu$ for arrival rate $\lambda$ and service rate $\mu$, mean waiting time in a simple $M/M/1$ model scales as $\rho/(1-\rho)$, so moving from $\rho=0.8$ to $\rho=0.95$ multiplies the queueing factor from 4 to 19. Retries multiply cost geometrically: with per-attempt failure probability $q$ and unlimited retries, expected attempts are $1/(1-q)$, and expected stage cost is

$$E[C]=\frac{c_{\text{attempt}}}{1-q},\qquad L_{\text{crit}}=\max_{\text{paths }p}\sum_{i\in p} L_i$$

### Second worked example (hypothetical)

Hypothetical prices: generation input \$3 per million tokens, output \$15 per million, reranking \$0.0002 per candidate. A query with 6,000 context tokens and 400 output tokens costs $6{,}000\times3/10^6+400\times15/10^6=\$0.018+\$0.006=\$0.024$; reranking 40 candidates adds \$0.008 and query rewriting \$0.003, totalling about \$0.035 before retrieval infrastructure. Trimming context to 3,600 tokens saves $2{,}400\times3/10^6=\$0.0072$ (about 21% of the total); halving rerank candidates saves \$0.004. Sensitivity: if output length doubles to 800 tokens, generation rises by \$0.006 and erases most of the context saving, so output caps matter as much as context trimming. A retry rate $q=0.1$ on generation inflates its expected cost by a factor $1/0.9\approx1.11$.

### Edge cases and failure modes

Cached stages report near-zero latency and distort comparisons unless cache hits are sliced separately. Provider-side queueing appears inside the generation span and is misattributed to your prompt. Streaming makes time-to-first-token look excellent while total completion, which drives cost, stays poor; track both. Batch embedding during ingestion can starve online query embedding if they share a quota. Per-stage cost using list prices drifts from invoices when discounts, cached-token pricing or regional prices apply. Optimising mean cost while p95 latency breaches an SLO trades a visible budget for invisible churn. Tokenisers differ across models, so token counts are not comparable across a model swap without re-baselining.

### Decision rules

Profile at p50 and p95 per stage, sliced by query type, and only optimise a stage contributing at least 15% of cost or critical-path latency. Set per-stage budgets (for example reranking at most 25 candidates, context at most 4,000 tokens) with alerts on breach after each release. Cap retries so expected attempts stay below 1.15, and require an evaluation gate showing no quality drop beyond a pre-set margin before accepting a cheaper configuration. Reconcile profiled spend against the provider invoice monthly; investigate divergence above 5%. Keep stage utilisation below roughly $\rho=0.8$ at peak to stay off the queueing cliff.

### Attribution pitfalls in shared infrastructure

Stage accounting gets murky where resources are shared. A vector index serving many tenants has a fixed hourly cost; allocating it per query by query count understates the cost of tenants running expensive filtered searches, while allocating by scanned vectors is fairer but harder to meter. Pick an allocation key, document it, and keep it stable, because changing allocation mid-quarter manufactures apparent savings. The same applies to offline costs: re-embedding a corpus after a model change is a capital expense amortised over the queries served before the next re-embedding, and excluding it makes frequent model swaps look free. Latency attribution has a parallel trap with connection pools and rate limiters: time spent waiting for a provider token bucket is neither retrieval nor generation, yet it lands inside whichever span requested the token. Emit explicit queue-wait spans for pooled resources so capacity problems are not mistaken for model slowness. When a stage's p95 rises while its p50 is flat, suspect queueing or a slow dependency tail rather than code that got uniformly slower.

### Sources

- [OpenTelemetry metrics concepts](https://opentelemetry.io/docs/concepts/signals/metrics/)
- [OpenAI API pricing](https://platform.openai.com/docs/pricing)

## Cheat sheet
- Profile every stage in milliseconds and money, at p50/p95.
- Generation usually dominates; reranking and rewriting hide in plain sight.
- Trim context, cut candidates, route models, cache, parallelise.
- Count retries and offline ingestion in unit economics.
- Per-stage budgets with alerts catch regressions early.
- Optimise with evaluation gates, never cost alone.

## Practical checklist
Add span timing and cost attributes to the shared pipeline code so new stages are profiled by default. Review a stage budget table after every significant prompt, model, or retrieval change, comparing against the previous release. Slice profiles by query type, because averages blend cheap lookups with expensive research questions. Reconcile profiled cost against provider invoices monthly to keep the accounting honest.

Profiling is a habit, not an incident response: stage budgets reviewed every release keep small regressions from compounding into slow, expensive systems.
Measure first, then optimise the stage the numbers indict.
