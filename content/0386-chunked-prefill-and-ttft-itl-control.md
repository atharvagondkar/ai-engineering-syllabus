---
title: Chunked prefill and TTFT/ITL control
group: Latest — Dec 2026 update
order: 386
---
# Chunked prefill and TTFT/ITL control

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Chunked prefill splits a long prompt's prefill computation into bounded chunks scheduled across multiple engine steps, interleaved with decode steps for running sequences. It controls the interference between compute-heavy prefill and latency-sensitive decode, trading some time-to-first-token (TTFT) for protected inter-token latency (ITL).

## Intuition

Prefill of a 32k-token document is one huge matrix computation; decode is many small steps each expecting a token every few tens of milliseconds. Running the whole prefill at once is a truck blocking a junction: total traffic throughput is fine, but every waiting car misses its deadline. Chunking meters the truck through in slices so decode traffic keeps moving.

## How it works / Formal theory

In vLLM-style token-budget scheduling, each step has `max_num_batched_tokens`. Decode sequences consume one token each; remaining budget is filled with prefill chunks from waiting requests, possibly a partial chunk of one long prompt. The chunk size is effectively the budget left after decodes, often configured via the same knob.

```text
prefill_steps   = ceil(prompt_tokens / chunk_tokens)
TTFT_added      ~= prefill_steps x step_time(chunk + decodes) - single_prefill_time
ITL_worst       ~= step_time(max chunk + decodes)   # bounded by chunk size
```

Attention cost in prefill grows quadratically with prompt length in FLOPs, though FlashAttention-class kernels keep memory linear. Chunking does not reduce total prefill FLOPs; it redistributes them, and can slightly increase overhead because each chunk re-reads weights and attends over growing KV. Smaller chunks smooth ITL but delay TTFT and reduce prefill efficiency; larger chunks do the reverse. Prefix-cache hits shrink the tokens needing compute, reducing both TTFT and interference before chunking even applies.

Disaggregated prefill/decode is the architectural alternative: separate pools so interference vanishes, at the cost of KV transfer and fleet complexity. Chunked prefill is the single-pool compromise most deployments should tune first.

## Diagram

```text
+--------------------------------------------------------------------+
| Chunked prefill and TTFT/ITL control                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Prefill = compute-bound burst                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Chunk budget bounds worst-case ITL                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Sweep chunk size; optimise TTFT p95 + ITL p99 jointly under     |
| realistic mix                                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Limit concurrent long prefills                                  |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: 100 sequences decoding at 20 ms/step, a 16,000-token prompt arrives, prefill throughput 40k tokens/s on the GPU. Unchunked prefill takes ~400 ms, so every decoding user sees a ~400 ms token gap — an ITL p99 breach if the SLO is 100 ms. With a 2,048-token chunk budget, each mixed step takes roughly `2048/40000 = 51 ms` plus decode time, the prompt needs 8 steps, TTFT becomes ~450–500 ms including queueing, and worst ITL is ~70 ms. The prompt's owner pays ~100 ms extra TTFT so 100 other users keep their latency SLO. Sweeping chunk sizes 512/1k/2k/4k/8k and plotting TTFT p95 against ITL p99 finds the knee for your mix.

## Comparisons & trade-offs

| Setting | TTFT (long prompts) | ITL tail | Throughput | Risk |
|---|---|---|---|---|
| No chunking | Best | Worst spikes | Highest prefill efficiency | Decode SLO breaches |
| Large chunks (8k+) | Good | Moderate spikes | High | Spikes under many long prompts |
| Small chunks (512–1k) | Delayed | Smoothest | Lower, more overhead | Prefill queue grows, TTFT SLO breach |
| Disaggregated pools | Good, isolated | Best isolation | Fleet-dependent | KV transfer, complexity, idle capacity |

## Failure modes & traps

- Tuning chunk size on short-prompt benchmarks where prefill never interferes; the problem only appears with long documents/RAG contexts.
- Many simultaneous long prefills: even chunked, aggregate prefill demand starves decode budget; need admission limits on concurrent prefills.
- Forgetting that TTFT includes queue wait: tiny chunks can push p95 TTFT past SLO while ITL looks beautiful.
- Multimodal encoder work (vision/audio) bypassing the token budget and stalling steps unexpectedly.
- Measuring mean ITL; chunking exists to fix p95/p99 spikes, so evaluate percentiles under load.
- Chunking without prefix caching: repeatedly pre-filling shared system prompts wastes the budget chunking is trying to protect.

## Interview follow-ups

**Q1. What exactly does chunked prefill trade?** Model answer: a bounded increase in long-prompt TTFT and slight prefill efficiency loss, in exchange for bounded ITL spikes for decoding users.

**Q2. How do you pick chunk size?** Model answer: sweep under production-like length mix and concurrency; plot TTFT p95 vs ITL p99; choose smallest chunk meeting TTFT SLO with margin, recheck after model/hardware changes.

**Q3. Chunked prefill or disaggregation?** Model answer: chunking first — one pool, no KV transfer. Disaggregate when SLOs still conflict at scale and you can operate separate pools with fast interconnect.

**Q4. Why not prioritise decode absolutely?** Model answer: prefills would starve, TTFT and queue time explode, and new requests never start; token budgets guarantee both classes progress.

**Q5. How does prefix caching change tuning?** Model answer: cached prefix tokens skip compute, so effective prefill length shrinks; high hit rates allow larger chunks or smaller budgets at equal ITL.

## Deep dive — derivations, edge cases and decision rules

Chunked prefill turns one long prompt-processing stall into several bounded scheduling steps. Let prompt length be $P$, running decodes be $D$, and the per-step token budget be $T$. The prefill chunk that fits beside decodes is at most $C=T-D$, so the prompt needs about $\lceil P/C\rceil$ steps. Time-to-first-token is queueing delay plus those steps multiplied by step time, whereas worst inter-token latency for existing users is roughly the duration of one mixed step. The trade is therefore explicit: smaller chunks protect streaming users but add scheduling rounds and repeatedly attend over earlier prompt KV; larger chunks finish the new prompt sooner and use matrix multiplication more efficiently, at the cost of longer gaps for everyone decoding.

$$C\le T-D,\qquad \text{chunks}=\left\lceil\frac{P}{C}\right\rceil,\qquad \text{TTFT}\approx t_{\text{queue}}+\left\lceil\frac{P}{T-D}\right\rceil t_{\text{step}},\qquad \text{ITL}_{\max}\approx t_{\text{step}}$$

**Second hypothetical (distinct from the worked example).** A 24,000-token prompt arrives while 64 sequences decode. With $T=2{,}048$, each step can include $1{,}984$ prefill tokens, requiring 13 chunks. At a hypothetical 55 ms mixed-step time, engine time to first token is about 715 ms and streaming users see gaps near 55 ms. Halving the budget to $T=1{,}024$ leaves 960 prefill tokens per step, needs 25 chunks, and at 32 ms per step gives roughly 800 ms to first token with gentler 32 ms gaps. Sensitivity to decode load is immediate: if $D$ rises to 512 under the 2,048 budget, chunk capacity falls to 1,536 tokens and the same prompt needs 16 steps. Prefix-cache hits change the calculation again, because only uncached suffix tokens consume prefill budget.

Too-small chunks are not free. Each chunk's queries attend to keys from all previous chunks, so total attention work still grows quadratically with prompt length, and small matrix shapes may underuse tensor cores. Repeated kernel launches, block-table updates and sampling overhead add fixed cost per round. A scheduler that always prioritises decodes can also starve prefills when decode count approaches the token budget, producing excellent inter-token latency for incumbents and unbounded waiting for newcomers. Multimodal encoder work may not chunk in the same way as text prefill, so an image-heavy request can still stall the step. Priority inversion appears when a low-priority long prompt's chunks repeatedly consume budget ahead of a short urgent request that arrived later.

Derive the budget from the streaming SLO first. If p99 inter-token latency must stay under 80 ms, then choose the largest $T$ whose measured mixed-step p99 remains below about 64 ms, leaving headroom for context growth and jitter. If time-to-first-token for long prompts breaches while inter-token latency uses under half its budget, then raise $T$ or route long prompts to a prefill-heavy pool. If chunk size falls below roughly 512 tokens and prefill throughput drops sharply, then prefer fewer, larger chunks or admission control over microscopic scheduling. If decode count regularly exceeds about 75% of $T$, then add replicas or cap concurrency, because new requests are being starved by arithmetic. If most prompts share a cached prefix, then measure uncached tokens rather than raw prompt length before retuning.

Measure chunked prefill with paired percentiles, never one metric alone. A sweep over token budgets should plot p95 time-to-first-token for long prompts against p99 inter-token latency for concurrent decoders, with queueing delay separated from engine time. The knee of that curve is the operating point; beyond it, large inter-token gains cost little first-token delay, and before it the reverse holds. Repeat the sweep for short-prompt traffic, because chunking a 600-token prompt adds rounds without protecting anyone. Many engines effectively need different budgets by traffic class, which is an argument for routing long-document work separately from interactive chat.

Finally, include admission delay in the user-facing number: a perfectly chunked prefill that waited two seconds in queue still missed its first-token SLO, and blaming chunk size for queueing sends tuning in the wrong direction entirely.

### Sources

- [Sarathi-Serve: chunked prefills (arXiv:2403.02310)](https://arxiv.org/abs/2403.02310)
- [vLLM V1 user guide](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)

## Cheat sheet

- Prefill = compute-bound burst; decode = latency-sensitive trickle. Chunking meters the burst.
- Chunk budget bounds worst-case ITL; total prefill FLOPs unchanged.
- Sweep chunk size; optimise TTFT p95 + ITL p99 jointly under realistic mix.
- Limit concurrent long prefills; aggregate demand still starves decode.
- Prefix caching first, chunking second, disaggregation when SLOs demand it.
- Percentiles under load, never means on idle benchmarks.

Also separate the two SLO owners when reporting: the long-prompt user experiences TTFT, while everyone already streaming experiences ITL. A single blended latency average hides the transfer of delay from one group to the other, which is precisely the policy decision chunking makes. Dashboards should show both percentiles side by side, split by prompt-length band.

## Primary sources & fact-check

Fact-check (2026-12-26): in vLLM V1 chunked prefill is on by default whenever possible; the control knob is the per-step token budget (`max_num_batched_tokens`), with running decodes scheduled before waiting prefills fill the remainder.

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
