---
title: vLLM V1 engine and scheduler
group: Latest — Dec 2026 update
order: 384
---
# vLLM V1 engine and scheduler

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

The vLLM V1 engine is a re-architecture of vLLM's serving core that separates the API/tokenisation front end from a lean EngineCore process running the scheduler and model executor, with iteration-level, token-budget scheduling that can mix prefill and decode work in one step. It is the default engine in recent vLLM releases and the base for features like chunked prefill and prefix caching.

## Intuition

V0 grew organically: scheduling, sampling and detokenisation shared paths that added CPU overhead per token. V1 treats the GPU step as the scarce unit and everything else as pipeline stages feeding it. If the GPU waits for Python bookkeeping, throughput and inter-token latency both suffer, especially for small models and short outputs where CPU time rivals GPU time.

## How it works / Formal theory

Requests arrive through an OpenAI-compatible server or offline LLM class. The front end tokenises, applies chat templates and manages streaming/detokenisation. EngineCore owns the KV block manager, scheduler and worker execution (single- or multi-process, with tensor/pipeline parallel workers). Communication between front end and core uses efficient IPC (ZeroMQ-style messaging in the design) so tokenisation of new prompts overlaps GPU decode of running sequences.

Each engine step, the scheduler builds a batch under a token budget (`max_num_batched_tokens`) and sequence cap (`max_num_seqs`): running decode sequences contribute one token each; waiting prefills contribute chunks up to the remaining budget. This unifies prefill and decode scheduling — there is no strict phase separation — so a long prompt need not stall all decodes, and short prefills fill budget left by decodes.

```text
step_tokens = decode_seqs x 1 + sum(prefill_chunks) <= max_num_batched_tokens
step_time  ~= f(step_tokens, batch_seqs, KV length)   # attention grows with context
goodput    = requests meeting TTFT/ITL SLO per second, not raw tokens/s
```

Prefix-cache hits reduce prefill tokens actually computed; the scheduler accounts cached tokens separately from compute tokens. Preemption occurs when KV blocks are insufficient: lowest-priority/latest sequences are paused for recompute. Structured-output grammar state, LoRA adapter selection and multimodal encoder outputs are carried as per-request state the scheduler must respect when forming batches.

## Diagram

```text
+--------------------------------------------------------------------+
| vLLM V1 engine and scheduler                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. V1 = decoupled API/tokenisation + EngineCore + token-budget     |
| scheduler                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. One step mixes decode tokens and prefill chunks under           |
| max_num_batched_tokens                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Bigger budget: better prefill throughput, worse ITL tail        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. max_num_seqs must respect KV block capacity or preemption       |
| thrashes                                                           |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: `max_num_batched_tokens=8192`, 120 sequences decoding, and a new 6,000-token prompt arriving. A phase-separated engine might run the whole prefill as one step, delaying 120 decodes by the full prefill time. V1-style budgeting can schedule, say, 2,048 prefill tokens plus 120 decode tokens per step across three steps, bounding the added inter-token latency per step while still admitting the prompt. Raising the budget to 32,768 improves prefill throughput/TTFT for long prompts but makes each step longer, worsening decode ITL tails; lowering it to 2,048 smooths ITL but queues prefills. The tuning knob is therefore an SLO dial, not a free throughput win.

## Comparisons & trade-offs

| Aspect | vLLM V0 style | vLLM V1 |
|---|---|---|
| Process model | More coupled engine/server paths | Front end decoupled from EngineCore |
| Scheduling | Prefill/decode phases more distinct | Token-budget, mixed prefill+decode steps |
| CPU overhead | Higher per-token bookkeeping | Leaner core loop, async tokenisation/detokenisation |
| Feature base | Legacy features | Chunked prefill, APC, structured outputs integrated |
| Tuning focus | Batch size, block management | `max_num_batched_tokens`, `max_num_seqs`, KV capacity |

## Failure modes & traps

- Setting `max_num_batched_tokens` huge for benchmark throughput, then missing ITL SLOs in production mixed traffic.
- `max_num_seqs` beyond KV capacity: scheduler admits, preempts, recomputes — throughput collapses while GPU looks busy.
- Ignoring front-end CPU: tokenising many long prompts or detokenising streams can bottleneck before the GPU does; scale API workers separately.
- Assuming V1 defaults suit every model: multimodal, encoder-decoder or pooling workloads have different step costs and limits.
- Upgrading across versions without re-benchmarking; scheduler and default flags change behaviour and latency profiles.
- Measuring only tokens/s on uniform prompts; mixed length distributions expose scheduling pathologies uniform tests hide.

## Interview follow-ups

**Q1. What problem did V1 solve?** Model answer: CPU overhead and rigid phase scheduling. Decoupled front end/core plus token-budget mixed scheduling keeps the GPU fed and bounds decode stalls from prefills.

**Q2. How do you tune `max_num_batched_tokens`?** Model answer: sweep under realistic length mix, plotting TTFT and ITL p95/p99 against throughput; pick the knee where ITL SLO holds with margin, not the throughput peak.

**Q3. Why can throughput rise while user latency worsens?** Model answer: larger steps amortise overhead but each decode waits longer between tokens; goodput under SLO is the metric that captures both.

**Q4. Where does tokenisation run and why?** Model answer: front-end processes, overlapped with GPU work, so prompt processing does not block the engine core loop.

**Q5. How does the scheduler handle KV exhaustion?** Model answer: admission by block availability, preemption of lower-priority sequences for recompute, and backpressure via waiting queue — visible as queue time in metrics.

## Cheat sheet

- V1 = decoupled API/tokenisation + EngineCore + token-budget scheduler.
- One step mixes decode tokens and prefill chunks under `max_num_batched_tokens`.
- Bigger budget: better prefill throughput, worse ITL tail. Smaller: smoother ITL, slower admission.
- `max_num_seqs` must respect KV block capacity or preemption thrashes.
- Watch queue time, TTFT, ITL percentiles and preemptions, not just tokens/s.
- Re-benchmark defaults after every vLLM upgrade.

Operationally, expose scheduler metrics — running/waiting sequences, KV block utilisation, preemption count, step token distribution — on the same dashboard as TTFT and ITL. When latency regresses after a config or version change, those series show whether the cause is admission pressure, KV exhaustion, front-end CPU saturation or a genuine kernel slowdown, instead of leaving the team guessing from end-to-end timings alone.

## Primary sources & fact-check

Fact-check (2026-12-26): vLLM V1's scheduler is a unified token budget (`{request_id: num_tokens}`), not separate prefill/decode phases; chunked prefill is enabled by default whenever possible in V1.

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
