---
title: Disaggregated prefill/decode (and encode)
group: Latest — Dec 2026 update
order: 389
---
# Disaggregated prefill/decode (and encode)

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Disaggregated prefill/decode serving runs prompt processing (prefill) and token generation (decode) on separate GPU pools, transferring the KV cache from prefill workers to decode workers over a fast interconnect. A variant also disaggregates multimodal encoding. The goal is latency isolation and independent scaling of two phases with opposite resource profiles.

## Intuition

Prefill is compute-bound bursts; decode is memory-bandwidth-bound steady steps. Sharing one GPU forces scheduling compromises — chunked prefill meters bursts so decodes keep their rhythm. Disaggregation gives each phase its own stage: prefill machines chew documents, decode machines stream tokens undisturbed. The price is moving gigabytes of KV per request and operating two fleets.

## How it works / Formal theory

A router sends the prompt to a prefill instance, which computes KV for all prompt tokens, then transfers blocks to a decode instance that owns generation. Transfer uses RDMA/NVLink-class paths (NIXL, Mooncake-style engines) and can overlap with prefill of later chunks. Each pool tunes independently: prefill favours high FLOPs, larger tensor parallelism for long prompts; decode favours memory bandwidth, KV capacity and batch size for ITL.

```text
KV_transfer_bytes = prompt_tokens x KV_bytes_per_token
transfer_time     = bytes / effective_bandwidth
added_TTFT        ~= queue_prefill + prefill_time + transfer_time + queue_decode
pool_ratio        = prefill_GPU_seconds_per_request : decode_GPU_seconds_per_request
```

Crucially, disaggregation primarily controls tail ITL and lets each pool scale to its bottleneck; it does not magically raise total throughput — transfer overhead and possible idle capacity in one pool can lower it. vLLM's disaggregated prefill support has been labelled experimental in docs, so production use demands careful version pinning and failure testing. Load balancing must consider both pools: a fast prefill feeding saturated decoders just moves the queue.

Failure handling is harder: if a decode worker dies after transfer, KV must be recomputed or re-transferred; if prefill dies mid-request, retry duplicates work. Backpressure signals must cross pools.

## Diagram

```text
+--------------------------------------------------------------------+
| Disaggregated prefill/decode (and encode)                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Separate pools for compute-bound prefill and bandwidth-bound    |
| decode                                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Win = ITL tail control + independent scaling                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Check aggregate transfer: req/s x prompt_tokens x KV/token vs   |
| link bandwidth                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Size pools by GPU-seconds per phase                             |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: prompts average 6k tokens, outputs 400 tokens, KV 128 KB/token. KV per request is ~768 MB; over an effective 50 GB/s RDMA path transfer is ~15 ms, acceptable inside a 500 ms TTFT budget. Over 10 GB/s Ethernet it is ~77 ms plus contention — still possibly fine, but at 100 requests/s aggregate transfer demand is 76.8 GB/s, saturating links. Pool sizing: if prefill takes 0.2 GPU-seconds/request and decode occupies a slot for 400 steps x 25 ms = 10 s at batch 64 (0.156 GPU-seconds/request amortised), pools are roughly comparable; with short prompts and long outputs, decode pool dominates. Size from measured GPU-seconds, not request counts.

## Comparisons & trade-offs

| Architecture | ITL tail | TTFT | Throughput efficiency | Complexity |
|---|---|---|---|---|
| Colocated + chunked prefill | Good, bounded spikes | Good | High, one pool | Low |
| Disaggregated prefill/decode | Best isolation | Transfer added | Can waste idle pool capacity | High: transfer, routing, failures |
| Disaggregated + encode | Vision/audio isolated too | Encoder queue added | Specialised hardware possible | Highest |
| Separate replicas by workload | Isolation by tenant/route | Predictable | Fragmented capacity | Medium |

## Failure modes & traps

- Adopting disaggregation for throughput; its win is tail-latency control and independent scaling, often at some efficiency cost.
- Underestimating aggregate KV bandwidth: per-request transfer looks small until multiplied by request rate and prompt length.
- Pool imbalance after traffic mix shifts (longer prompts or outputs) leaving one pool saturated and the other idle.
- No backpressure between pools, so prefill completions pile onto decoders and queueing replaces interference.
- Ignoring prefix-cache locality: routing prefills randomly discards APC hits that colocated session affinity would have kept.
- Treating experimental features as stable: pin versions, test worker-failure paths, keep a colocated fallback.

## Interview follow-ups

**Q1. When is disaggregation worth it?** Model answer: strict ITL SLOs at scale, long prompts mixed with streaming decode, fast interconnect available, and team capacity to operate two pools. Otherwise chunked prefill first.

**Q2. How do you size the pools?** Model answer: measure GPU-seconds per request for each phase under production length mix, apply target utilisation headroom, and re-balance as mix shifts; autoscale each pool on its own queue/SLO signal.

**Q3. What limits transfer?** Model answer: KV bytes (prompt length x per-token KV), effective bandwidth under aggregate load, and overlap with compute. Compressed KV (GQA/MLA/FP8) directly helps.

**Q4. Failure of a decode worker mid-generation?** Model answer: request restarts from prompt (recompute) or from transferred/checkpointed KV if retained; client-visible retry semantics and idempotency must be designed, not assumed.

**Q5. Does it help TTFT?** Model answer: not inherently — transfer and extra queueing add to TTFT; it protects ITL and lets prefill scale independently, which can stabilise TTFT under load.

## Cheat sheet

- Separate pools for compute-bound prefill and bandwidth-bound decode; KV moves between them.
- Win = ITL tail control + independent scaling. Not a throughput guarantee.
- Check aggregate transfer: `req/s x prompt_tokens x KV/token` vs link bandwidth.
- Size pools by GPU-seconds per phase; autoscale on separate signals.
- Chunked prefill is the simpler first step; disaggregate when SLOs still conflict.
- Pin versions, test failure/backpressure paths, keep fallback.

Before committing, run a controlled comparison on identical traffic replay: same prompts, arrival pattern, SLO thresholds and GPU count, reporting goodput, cost per successful request and p95/p99 latencies for each candidate configuration. Architectural elegance is not evidence; the replay either shows an SLO or cost advantage worth the operational complexity, or it does not.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
