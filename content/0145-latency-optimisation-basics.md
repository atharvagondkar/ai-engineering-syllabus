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

## Cheat sheet
- Measure TTFT and total time at p50/p95, decomposed by stage.
- Decode is sequential: output length is the dominant lever.
- Stream by default; cap tokens; prefer concise formats.
- Trim context with reranking; cache stable prompt prefixes.
- Parallelise independent retrieval and tool calls.
- Route easy tasks to faster models; evaluate quality per route.

## Practical checklist
Instrument stage timings — retrieval, prefill approximation via TTFT, decode rate, tool time — before optimising anything. Set explicit latency budgets and alert on percentile regressions after prompt or model changes. Test with realistic prompt and output lengths, since synthetic short tests hide decode costs. Revisit budgets when features add tool calls or longer context; latency creep arrives one reasonable addition at a time.
