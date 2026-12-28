---
title: KV-cache tiering, offloading and connectors
group: Latest — Dec 2026 update
order: 388
---
# KV-cache tiering, offloading and connectors

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

KV-cache tiering stores cached key/value blocks beyond GPU HBM — in CPU RAM, local NVMe, or a shared distributed store — and moves them back when a matching prefix or resumed session needs them. Connectors (vLLM's KV connector abstraction, LMCache-style systems, NIXL/Mooncake-class transfer layers) define how blocks are saved, looked up, transferred and evicted across tiers and instances.

## Intuition

GPU memory is the fastest and scarcest tier; a long document's KV might be reused in five minutes by the next question, but holding it in HBM blocks active requests. Tiering is the same bargain as CPU cache hierarchies and OS swap: accept slower retrieval for a much larger effective cache, provided reuse probability justifies transfer cost.

## How it works / Formal theory

On block eviction or completion, blocks are written to the next tier keyed by their prefix hash. On a new request, lookup checks GPU, then CPU, then remote store; hits are transferred back (PCIe, NVLink, RDMA/TCP depending on tier) while suffix prefill proceeds or waits. Shared stores let one replica's prefill serve another's request, turning prefix caching into a fleet-wide asset — valuable when routing cannot guarantee session affinity.

The decision is arithmetic:

```text
KV_bytes        = tokens x 2 x layers x kv_heads x head_dim x dtype_bytes
transfer_time   = KV_bytes / effective_bandwidth + lookup/queue latency
recompute_time  = tokens / prefill_tokens_per_second
tier_hit_wins   = transfer_time + overhead < recompute_time
```

For a GQA model at 128 KB/token, 10k tokens is 1.28 GB. Over PCIe at an effective 25 GB/s that is ~51 ms; recomputing 10k tokens at 30k tokens/s is ~333 ms, so CPU offload wins clearly. Over a congested 5 GB/s network path it is ~256 ms plus queueing — marginal. MLA/compressed KV and FP8 cache shrink bytes and tilt the balance toward transfer.

Policies matter: what to admit to each tier (long, likely-reused prefixes), eviction (LRU/LFU with size awareness), write behaviour (synchronous stalls decode; asynchronous risks losing blocks), and consistency when blocks are shared or mutated via copy-on-write.

## Diagram

```text
+--------------------------------------------------------------------+
| KV-cache tiering, offloading and connectors                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Tiering trades transfer latency for effective cache capacity    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Win condition: KV_bytes/bandwidth + lookup <                    |
| tokens/prefill_rate                                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Long prefixes + compressed KV + fast interconnect favour        |
| offload                                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Admit on reuse evidence; async, droppable writes                |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a document-QA service, 8k-token documents, follow-up questions minutes apart, 200 active documents. GPU KV holds 40 documents' prefixes; CPU RAM (512 GB) can hold all 200 at ~1 GB each with room to spare. Without tiering, follow-ups on evicted documents repay ~270 ms prefill (8k at 30k tokens/s) and consume prefill capacity. With CPU offload, a hit costs ~40 ms transfer and frees GPU blocks for active decoding. If instead questions never repeat documents, offload writes waste PCIe bandwidth and CPU memory for zero hits — admission should require evidence of reuse, such as second access or session continuation.

## Comparisons & trade-offs

| Tier | Capacity | Hit latency | Shared across replicas | Best for |
|---|---|---|---|---|
| GPU HBM | GBs–tens of GB | Zero (already resident) | No | Active sequences, hot prefixes |
| CPU RAM | Hundreds of GB | Tens of ms for GB-scale KV | Per node | Session resume, document follow-ups |
| Local NVMe | TBs | Higher, wear/queueing | Per node | Very long contexts, cold prefixes |
| Distributed store (LMCache/Mooncake-class) | Fleet-scale | Network-dependent | Yes | No session affinity, shared corpora |
| Recompute | Unlimited | Full prefill cost | n/a | Unique prompts, fast prefill, slow network |

## Failure modes & traps

- Offloading everything: write traffic saturates PCIe/NIC and slows the decode it was meant to help.
- Counting nominal bandwidth; effective transfer under load, with small blocks and lookup overhead, is far lower.
- Stale or mismatched blocks after model/adapter/template change: keys must include model, LoRA, dtype and tokenizer/template version.
- Cross-tenant blocks in a shared store without salted keys and access control — tiering widens the leakage surface.
- Synchronous save on the critical path adding ITL spikes; saves should be async and droppable under pressure.
- Eviction thrash: working set slightly larger than tier capacity causes constant transfer with few hits; measure hit rate per tier.

## Interview follow-ups

**Q1. When does offloading beat recompute?** Model answer: when transfer time at effective bandwidth plus lookup is below prefill recompute time, which favours long prefixes, compressed KV, fast interconnect and high reuse.

**Q2. What belongs in CPU tier vs GPU?** Model answer: GPU for active and hot shared prefixes; CPU for session/document prefixes likely reused within minutes; admit on evidence, evict LRU with size awareness.

**Q3. Why a shared KV store?** Model answer: removes session-affinity requirement, lets any replica reuse fleet prefills, and survives replica restarts — at network cost and isolation complexity.

**Q4. How do connectors help?** Model answer: standard save/load/lookup interface decouples engine scheduler from storage/transfer implementation (CPU, disk, RDMA store), so tiers can evolve without engine forks.

**Q5. What metrics decide success?** Model answer: per-tier hit rate (token-weighted), transfer latency p95, prefill tokens avoided, ITL impact during saves/loads, and cost per avoided prefill token.

## Deep dive — derivations, edge cases and decision rules

KV tiering is a bet that moving bytes is cheaper than recomputing tokens. A prefix of $P$ tokens occupies $P\cdot2LHdb$ bytes, using the same per-token footprint as GPU-resident cache. Reload time from a tier with effective bandwidth $W$ is roughly bytes divided by $W$, plus lookup and synchronisation latency. Recompute time is $P$ divided by achieved prefill tokens per second, which itself depends on batching and prefix hits. The break-even bandwidth is therefore cache bytes divided by recompute time. Admission should also include write cost: offloading a block that is never reused consumes interconnect bandwidth, host memory and eviction attention for zero return, so expected value depends on reuse probability.

$$t_{\text{load}}\approx\frac{P\cdot2LHdb}{W}+t_{\text{lookup}},\qquad t_{\text{recompute}}\approx\frac{P}{R_{\text{prefill}}},\qquad W_{\text{break-even}}\approx\frac{P\cdot2LHdb}{t_{\text{recompute}}}$$

**Second hypothetical (distinct from the worked example).** Consider a 12,000-token document prefix for a model whose KV footprint is 64 KiB per token. The prefix occupies about 768 MiB. Recomputing at a hypothetical 25,000 prefill tokens/s takes 480 ms. Loading from CPU memory over an effective 20 GB/s path takes roughly 38 ms; from NVMe at 3 GB/s, about 256 ms; from a remote tier at an effective 10 GB/s, about 77 ms. All three beat recomputation on latency, but they differ in interference with other traffic. Sensitivity turns on footprint: if KV per token were 256 KiB instead, the prefix would be about 3 GiB, NVMe loading would take roughly one second, and recomputation would win. FP8 KV storage halves bytes and can move a tier from useless to attractive without changing the storage hardware.

Connectors add failure modes that a local cache does not have. Partial block transfer, version skew between writer and reader, stale blocks after a model update, and ambiguous ownership during replica failure can all produce incorrect reuse if metadata is trusted blindly. Pinned host memory used for staging reduces memory available to the operating system and other processes. Offload writes compete with decode for PCIe or network bandwidth, so an aggressive policy can slow active users to benefit hypothetical future ones. Security boundaries also move: KV blocks encode information about prompts, so a shared CPU or SSD tier needs the same tenant isolation, encryption and deletion discipline as the prompt store. Compression can help bandwidth but adds CPU work and may interact badly with already-quantised cache formats.

Admit blocks by expected reuse, not by availability. If measured reuse probability for a class of prefixes is under about 10% and write bandwidth is contended, then skip offloading that class. If load time from a tier exceeds roughly half of recompute time at p95, then reserve that tier for very long prefixes where fixed lookup cost is amortised. If CPU-tier hit rate is high but GPU evictions keep rising, then enlarge host tier or route sessions to replicas holding their prefixes. If model, adapter or tokenizer version changes, then invalidate offloaded blocks by version key rather than hoping hashes collide safely. If offload traffic pushes interconnect utilisation above about 70% during peak, then rate-limit writes first, because protecting current decode latency matters more than speculative cache warmth.

Observability must prove the tier earns its keep. Track offload writes, reload hits, bytes moved per hit, reload latency percentiles and the prefill tokens avoided. A tier with many writes and few hits is a bandwidth tax; a tier with high hits but slow reloads may still lose to recomputation once queueing is included. Attribute hits by prefix class — system prompt, document, conversation history — because each class has different reuse distance and privacy constraints. Conversation history often returns within minutes and suits CPU memory, while document prefixes may return after hours and justify SSD. One policy for all classes usually over-retains the wrong blocks.

### Sources

- [Mooncake: KVCache-centric disaggregated serving (arXiv:2407.00079)](https://arxiv.org/abs/2407.00079)
- [vLLM — KV offloading usage guide](https://docs.vllm.ai/en/stable/features/kv_offloading_usage/)

## Cheat sheet

- Tiering trades transfer latency for effective cache capacity.
- Win condition: `KV_bytes/bandwidth + lookup < tokens/prefill_rate`.
- Long prefixes + compressed KV + fast interconnect favour offload.
- Admit on reuse evidence; async, droppable writes; LRU/size-aware eviction.
- Key blocks by model, adapter, dtype, template and tenant salt.
- Measure token-weighted hit rate and ITL impact per tier.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
