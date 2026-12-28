---
title: Latency optimisation basics
group: TRACK C — AI Engineering (builder track)
order: 145
---
# Latency optimisation basics

> C4. LLM application engineering [P1/L3]

## Definition
Latency optimisation for LLM applications is reducing the time users wait, measured as time to first token and total response time at percentiles such as p50 and p95. Techniques include streaming, smaller or faster models, prompt and context trimming, caching, parallelising independent calls, reducing output length, and choosing providers or regions with better performance. The discipline starts with measurement: optimising the wrong stage wastes effort while users keep waiting.

## Intuition
Users experience latency as responsiveness, not throughput. A streamed answer that starts in 400 ms feels faster than a complete answer arriving at 3 seconds, even if total time is identical. LLM latency has unusual structure: input processing (prefill) scales with prompt length, output generation (decode) scales with tokens produced, and each token is a sequential step. That structure dictates the levers — shorten inputs, shorten outputs, start displaying early, and avoid serial calls that could run in parallel.

## How it works / Formal theory
A request's latency decomposes:
```
total = network + queueing + prefill(input_tokens) + decode(output_tokens) + tool/retrieval time
```
Prefill is parallel and fast per token; decode is sequential, so output length usually dominates. Optimisations by term: streaming masks decode time behind reading; max-token limits and concise-output instructions cut decode; prompt caching discounts repeated prefixes; context trimming and reranking reduce prefill; smaller models decode faster per token; speculative decoding uses a draft model to propose tokens the main model verifies; parallel tool calls and retrieval overlap waiting; regional deployment cuts network round trips; connection reuse avoids TLS setup per request. Percentiles matter because tail latency — the slowest 5% — drives complaints and timeouts, and tails come from queueing, retries, and provider variance. Budgets should be set per stage so regressions localise immediately.

## Diagram

```text
+-----------------------------+
| Request                     |
+-----------------------------+
               |
               v
+-----------------------------+
| Queue + prefill             |
+-----------------------------+
               |
               v
+-----------------------------+
| Decode tokens streamed      |
+-----------------------------+
               |
               v
+-----------------------------+
| Tool/retrieval time         |
+-----------------------------+
               |
               v
+-----------------------------+
| First token + total latency |
+-----------------------------+
```

## Worked example
Hypothetical: a chat assistant has p95 total latency of 11 seconds. Profiling shows retrieval 600 ms, prefill of a 9,000-token prompt 1.4 seconds, and decode of 700 output tokens at 55 tokens/second taking 12.7 seconds at the tail. Changes: stream tokens to the UI, cap typical answers near 350 tokens with concise formatting, trim retrieved context from 12 chunks to 6 after reranking, and cache the 2,000-token system prompt prefix. Time to first token falls to 700 ms and p95 total to 5.2 seconds. Quality evaluation shows no drop; answers got shorter and clearer. The largest win came from output length, not infrastructure.

## Comparisons & trade-offs
| Technique | Strength | Weakness | Notes |
|---|---|---|---|
| Streaming | Perceived latency collapses | Partial-output UX, error handling | Default for chat |
| Shorter outputs | Directly cuts decode time | May omit needed detail | Format instructions, max tokens |
| Smaller/faster model | Big latency and cost win | Quality ceiling | Route by task difficulty |
| Prompt caching | Cheaper, faster prefill on repeats | Provider-specific, prefix design | Stable system prompts first |
| Context trimming | Less prefill, less distraction | Risk removing needed evidence | Rerank then trim |
| Parallel calls | Overlaps independent waits | Partial failure complexity | Tools and retrieval |
| Speculative decoding | Faster decode, same outputs | Serving complexity | Self-hosted inference |
| Regional deployment | Lower network latency | Data residency, capacity | Match user geography |

## Failure modes & traps
- **Optimising averages** while p95 users time out; measure percentiles per stage.
- **Serialising independent work:** retrieval, then tools, then model, when they could overlap.
- **Bloated prompts:** thousands of tokens of examples and context resent every turn without caching.
- **Unbounded output:** no max tokens, so occasional rambling responses dominate tail latency and cost.
- **Retries without deadlines** converting slow responses into slower ones.
- **Quality-blind speedups:** smaller model everywhere, with no evaluation of where quality actually dropped.

## Interview follow-ups
**Q1: Time to first token versus total time — which matters?** Both: TTFT drives perceived responsiveness in chat; total time drives task completion and cost in batch or tool flows.
**Q2: Why does output length dominate latency?** Decode is sequential per token, while prefill processes input in parallel; 700 output tokens cost far more time than 700 input tokens.
**Q3: First three optimisations for a slow chatbot?** Stream, trim context via reranking, and constrain output length/format; then consider model routing.
**Q4: How does prompt caching help latency?** Repeated prefixes skip recomputation, cutting prefill time and cost; design prompts with stable content first.
**Q5: Latency budget example?** Retrieval 300 ms, TTFT 800 ms, total 6 s at p95, with per-stage alerts when budgets break.

## Deep dive — derivations, edge cases and decision rules

LLM latency decomposes into queueing, prefill and decode. Prefill processes $n_{in}$ prompt tokens largely in parallel, so time to first token grows with prompt length and batch contention. Decode generates $n_{out}$ tokens sequentially; each step reads model weights and attends over the growing key-value cache. A useful approximation is:

$$T_{total}\approx T_{queue}+T_{network}+a n_{in}+b n_{out}+c n_{out}(n_{in}+\tfrac{n_{out}}2)$$

Here $a n_{in}$ captures prefill, $b n_{out}$ per-token decode overhead, and the final term attention over context, though optimised kernels and caching change constants. Time to first token excludes most decode, which is why streaming improves perceived latency without reducing total work. Tail latency compounds across serial stages: if five independent stages each meet their p95 budget, the chance all five do so is only $0.95^5\approx77\%$, so end-to-end p95 needs stage budgets stricter than the overall target. Parallel calls replace a sum with a maximum, but the maximum of many variable calls has its own tail; fan-out to ten tools makes the slowest tool routine.

**Second worked example (hypothetical).** A chat request has 300 ms retrieval, 500 ms prefill and 600 output tokens at 50 tokens/second. Decode takes $600/50=12$ seconds, dwarfing other stages; total is about 12.8 seconds. Capping output at 300 tokens cuts decode to 6 seconds and total to 6.8 seconds. Sensitivity: if a faster model decodes at 90 tokens/second but quality requires one retry in 15% of cases, expected decode for 300 tokens is $300/90\times1.15\approx3.83$ seconds, still better than 6, though p95 may include the retry. If prompt trimming saves 4,000 input tokens and prefill runs at 8,000 tokens/second, it saves only 0.5 seconds, worthwhile for cost and TTFT but not the main total-latency lever. If retrieval and three tools run serially at 300 ms each, parallelising saves up to 600 ms; if one tool has a 2-second p95, parallel p95 remains near 2 seconds.

Edge cases include cold starts, provider queueing during peak load, long-context attention slowing decode, and tool calls inserted between generation segments. Streaming can hurt when users need a complete structured object, when safety filters must inspect full output, or when partial answers trigger downstream actions. Speculative decoding helps only when draft acceptance is high; low acceptance wastes verification compute. Prompt caching requires exact prefix stability, so timestamps or user names early in the prompt destroy hits. Regional routing may reduce network time but increase queueing if the nearest region lacks capacity.

Decision rules: instrument queue, retrieval, TTFT, decode rate and tool time separately, and optimise the largest p95 contributor first. For chat, stream by default and set TTFT budgets around hundreds of milliseconds where feasible; for batch, optimise throughput and cost instead. Cap output tokens and specify concise formats, but validate that completeness does not fall. Trim context after reranking, keep stable prompt prefixes cacheable, and parallelise only independent calls with per-call timeouts. Route easy requests to faster models with quality gates per slice. Treat any change adding a serial model or tool call as a latency-budget withdrawal requiring measured justification.

Measurement must use realistic concurrency, because a model endpoint that is fast for one request may queue badly under production load, and client-side connection pools can become the hidden bottleneck. Synthetic probes with fixed prompts detect provider drift, while real-user monitoring captures prompt-length and geography effects; both are needed. Caching changes latency distributions bimodally, so report cache-hit and cache-miss percentiles separately rather than blending them into a misleading average. For agent workflows, count model calls per task and tool latency per step; reducing one call often beats micro-optimising each call. Prefill-heavy workloads benefit from prefix caching and context trimming, decode-heavy workloads from shorter outputs and faster models, and retrieval-heavy workloads from index or network improvements—profiling tells which regime applies. Latency budgets should include rendering and client device time for user-facing products, especially on mobile networks. Finally, protect against latency regressions in release gates: a prompt change adding examples, a reranker upgrade or a new tool call should report p50 and p95 deltas on representative traffic before rollout, with rollback criteria agreed in advance.

### Sources
- [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192)
- [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)

## Cheat sheet
- Measure TTFT and total time at p50/p95, decomposed by stage.
- Decode is sequential: output length is the dominant lever.
- Stream by default; cap tokens; prefer concise formats.
- Trim context with reranking; cache stable prompt prefixes.
- Parallelise independent retrieval and tool calls.
- Route easy tasks to faster models; evaluate quality per route.

## Practical checklist
Instrument stage timings — retrieval, prefill approximation via TTFT, decode rate, tool time — before optimising anything. Set explicit latency budgets and alert on percentile regressions after prompt or model changes. Test with realistic prompt and output lengths, since synthetic short tests hide decode costs. Revisit budgets when features add tool calls or longer context; latency creep arrives one reasonable addition at a time.
