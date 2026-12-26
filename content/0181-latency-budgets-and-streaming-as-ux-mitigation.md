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

## Cheat sheet
- Budget TTFT and total across stages; measure p50/p95 per stage.
- Streaming converts completion time into perceived responsiveness.
- Decode >~20 tok/s feels fluid; TTFT target ~<1 s for chat.
- Length discipline and caching are the cheapest wins.
- Degrade gracefully when budgets blow: shorten, simplify, communicate.
