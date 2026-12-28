---
title: Latency budgets and streaming as UX mitigation
group: TRACK C — AI Engineering (builder track)
order: 181
---
# Latency budgets and streaming as UX mitigation

## Definition
A latency budget allocates a total response-time target across pipeline stages — network, retrieval, prefill, decode, tool calls — so design decisions trade against a fixed sum. Streaming as UX mitigation delivers tokens incrementally, converting total generation time into early perceived responsiveness: users judge time-to-first-token and steady flow more than completion time. Together they turn latency from a complaint into an engineered quantity with owners per stage.

## Intuition
Diners forgive a twenty-minute meal if bread arrives in two minutes and courses flow; they revolt at fifteen silent minutes followed by everything at once. Streaming is the bread. Budgets are the kitchen's discipline: if retrieval takes half the allowance, the model gets a smaller share, and someone must decide that explicitly rather than discovering it in user complaints.

## How it works / Formal theory
Set budgets from user research and task type: interactive chat targets TTFT under ~1 s; voice under ~800 ms to first audio; background agents can take minutes with progress updates. Allocate and instrument:

```text
TTFT = client/network + auth/queue + retrieval + prompt assembly
     + prefill
total = TTFT + output_tokens / decode_rate + tool_call_roundtrips
perceived ≈ TTFT + reading-paced streaming (if decode > reading speed,
            users feel it as instant)
```

Reading speed is roughly 4–6 tokens/sec equivalent for prose; decode above ~20 tok/s feels fluid. Mitigations per stage: caching and smaller prompts for prefill, routing/speculative decoding for decode, parallel tool calls, optimistic UI (show structure/skeleton), progress narration for agents, and output-length discipline — the cheapest token is the one not generated. Measure p50/p95 per stage; budgets are percentile contracts, not averages.

## Diagram

```text
  user waits: |--TTFT--|--streaming tokens-------------->| done
  TTFT = network + auth/queue + retrieval + prompt assembly
         + prefill
  total = TTFT + output_tokens / decode_rate + tool round-trips
  UX mitigations: stream early, show progress states, cap output,
                  speculative UI, cancel button that actually cancels
```

## Worked example
Hypothetical: a support chat with p95 total latency 11 s and satisfaction falling. Budget analysis: retrieval 1.8 s (serial searches), queue 1.2 s, prefill 0.9 s, decode 6.5 s for ~650-token answers, no streaming — users stared at a spinner for 11 s. Changes: parallel retrieval (0.7 s), prefix caching (prefill 0.25 s), streaming on, answer length guidance to ~300 tokens. TTFT p95 fell to 1.1 s, total to 5.2 s, and satisfaction recovered — mostly from streaming and length discipline, before any model change.

## Comparisons & trade-offs
| Mitigation | Helps | Cost/risk |
|---|---|---|
| Streaming | Perceived latency, engagement | Client complexity, partial-answer handling |
| Shorter outputs | Total latency, cost | Completeness if overdone |
| Smaller/routed model | TTFT and decode | Quality on hard cases |
| Caching (prefix/semantic) | TTFT, cost | Staleness, wrong hits |
| Parallel tools/retrieval | Multi-step latency | Complexity, partial failures |
| Progress narration | Agent tasks, trust | Noise if uninformative |

## Failure modes & traps
Streaming that buffers at proxies or frameworks, delivering chunks in bursts. Budgets set on averages while p95 users churn. Optimising TTFT with a fast but wrong first sentence that then contradicts itself. Length discipline cutting necessary caveats in high-stakes answers. Skeleton screens and fake progress that erode trust when completion lags. Ignoring mobile networks and low-end devices in measurements. Tool-call latency excluded from budgets, so agent features blow targets. And no degradation plan: when stages exceed budget, the system should shorten, simplify, or communicate — not silently queue.

## Interview follow-ups
**Q: Which latency metric matters most for chat?** A: p95 time-to-first-token plus steady token flow; total time matters for task completion and cost.
**Q: How do you set a budget?** A: From user/task research, allocated per stage, instrumented with percentiles, owned by teams per stage.
**Q: Streaming pitfalls?** A: Proxy buffering, partial JSON/markdown rendering, moderation of streamed content, cancellation handling.
**Q: Fastest latency wins?** A: Output-length discipline, prefix caching, parallel retrieval/tools, routing easy requests to small models.
**Q: Agent task takes 2 minutes — UX?** A: Progress narration with real milestones, partial results, cancellation, and completion notification.

## Implementation notes
Instrument stage-level histograms in production and review budget consumption like error budgets; regressions usually enter through prompt growth or a new tool call. Test streaming end-to-end through your real proxy and CDN chain, on mobile networks, with rendering of partial markdown and code. Handle cancellation properly: user navigates away, generation stops, billing stops. Design content moderation for streams — you cannot un-show a token, so high-risk surfaces may buffer briefly or classify incrementally. Give users control where length trades against completeness, such as concise/detailed modes. For voice and chat, measure perceived latency via user behaviour — abandonment, rephrasing, interruption rates — alongside system metrics. Revisit budgets when models or features change; a reasoning model with long internal traces rewrites the arithmetic. Latency is a product feature with a price; budgets make the price visible.

Latency budgets should also cover the tail of the experience: cancellation responsiveness, error recovery time, and how quickly the interface acknowledges input even before generation starts. An immediate acknowledgement — echoing the user's message, showing a typing indicator tied to real pipeline state — buys patience honestly. Measure abandonment against TTFT in production to find your users' actual tolerance rather than importing targets from other products; a research tool and a chat companion have different patience curves. Revisit budgets after model changes, since a reasoning model that thinks for twenty seconds needs either a different UX contract or routing by task urgency.

## Deep dive — derivations, edge cases and decision rules

### Why stage percentiles do not add up

A budget written as "retrieval 300 ms, prefill 400 ms, decode 3 s" hides a statistical subtlety: the p95 of a sum is not the sum of the p95s. If stage times $X_1,\dots,X_k$ were independent, variances add while means add, so the tail of the total grows only with the square root of accumulated variance:

$$\mathrm{Var}\left(\sum_i X_i\right)=\sum_i \mathrm{Var}(X_i)+2\sum_{i<j}\mathrm{Cov}(X_i,X_j)$$

Positive covariance is the practical enemy. A traffic spike simultaneously lengthens queueing, slows retrieval (shared vector-store load) and reduces decode rate (larger batches), so the covariance terms are positive exactly when users are most numerous. Queueing makes this nonlinear: for a simple $M/M/1$ approximation with utilisation $\rho$, mean waiting time scales as $\frac{\rho}{1-\rho}$ times mean service time. Moving $\rho$ from $0.5$ to $0.8$ multiplies that factor from $1$ to $4$; at $\rho=0.95$ it is $19$. Headroom, not average speed, is the real latency asset. Prefill and decode also scale differently: prefill processes the whole prompt in parallel and is compute-bound, roughly linear in prompt length for the feed-forward layers with an attention term growing quadratically in context length, whereas decode emits one token per forward pass and is usually memory-bandwidth-bound, so its rate depends on model size and batch occupancy more than on prompt length.

### A coding assistant, costed in milliseconds

Consider a hypothetical code-review assistant. Measured p95 components: network $90$ ms, auth $40$ ms, repository retrieval $260$ ms, prompt assembly $30$ ms, and prefill of a $6{,}000$-token prompt at $12{,}000$ tokens/s, i.e. $500$ ms. Time to first token is therefore $920$ ms. The answer runs $420$ tokens at $38$ tokens/s, adding $11.1$ s, for a $12.0$ s total. Streaming changes what that total means: a developer reading at roughly $5$ tokens/s needs about $84$ s to read the full answer, so decode at $38$ tokens/s is never the reading bottleneck after the first screenful; perceived latency is dominated by the $920$ ms wait and by whether the first streamed lines are useful. Sensitivity check: if a repository grows and the prompt doubles to $12{,}000$ tokens with no prefix cache, prefill alone becomes $1{,}000$ ms and TTFT rises to $1{,}420$ ms, a $54\%$ increase from one input change. Conversely, if $80\%$ of that larger prompt is a cached prefix, effective prefill work falls to $2{,}400$ fresh tokens ($200$ ms) and TTFT drops to $620$ ms — better than the original despite the bigger context. A second sensitivity: under peak batching, decode slipping from $38$ to $19$ tokens/s stretches completion to $23.0$ s, yet the reading experience barely changes, which tells you where engineering effort belongs.

### Where the model of latency breaks

Streaming fails silently when an intermediary buffers: some proxies, serverless gateways and compression layers hold chunks until a buffer fills, converting a token stream into three large bursts while server-side metrics still look streamed. Reasoning models break the TTFT contract differently, emitting nothing user-visible during a long internal trace; the first token is fast, the first *useful* token is not. Token counts mislead across languages and content types — code, JSON and many non-English scripts tokenise less efficiently, so a fixed token cap is a shorter answer for some users. Cancellation is another edge: if the client disconnects but generation continues server-side, you pay full decode cost for an unread answer and occupy a batch slot that slows everyone else. Finally, optimistic first sentences ("Yes, that is refundable…") followed by a contradictory caveat trade trust for speed.

### Thresholds worth writing down

- If p95 TTFT exceeds $1$ s for interactive chat, then cut prompt size or add prefix caching before touching the model; prefill and retrieval are usually the movable parts.
- If decode rate is above roughly $25$ tokens/s, then stop optimising decode for perceived latency and spend on TTFT and first-paragraph quality instead.
- If utilisation $\rho$ at peak exceeds $0.8$ on any stage, then add capacity or shed load, because queueing delay will dominate every other term.
- If a stage's p95 grows more than $20\%$ week over week, then treat it as a regression with an owner, even if the total budget still holds.
- If total time matters for task completion (voice, autocomplete), then cap output length first; it is the only lever that is linear, immediate and free.

### Sources

- [MDN: Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)

## Cheat sheet
- Budget TTFT and total across stages; measure p50/p95 per stage.
- Streaming converts completion time into perceived responsiveness.
- Decode >~20 tok/s feels fluid; TTFT target ~<1 s for chat.
- Length discipline and caching are the cheapest wins.
- Degrade gracefully when budgets blow: shorten, simplify, communicate.
