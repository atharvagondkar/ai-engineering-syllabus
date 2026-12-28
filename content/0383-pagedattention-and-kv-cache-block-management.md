---
title: PagedAttention and KV-cache block management
group: Latest — Dec 2026 update
order: 383
---
# PagedAttention and KV-cache block management

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

PagedAttention is vLLM's KV-cache memory management scheme: each sequence's key/value cache is stored in fixed-size blocks (pages) allocated on demand and located through a block table, instead of one contiguous preallocated buffer per request. It borrows virtual-memory paging from operating systems so cache memory is shared, reused and freed at block granularity.

## Intuition

A request's final length is unknown at admission. Contiguous allocation must reserve for the maximum context or copy data when growing, wasting most of the scarcest resource on the GPU. Paging lets a 200-token answer use a few blocks while a 30k-token document analysis uses many, and both live in the same pool. Internal fragmentation is at most one partially filled block per sequence.

## How it works / Formal theory

The KV cache stores, per layer, keys and values for every past token so decode attends without recomputing them. Its size is:

```text
KV bytes/token = 2 (K and V) x layers x kv_heads x head_dim x bytes_per_element
blocks_needed  = ceil(sequence_tokens / block_size)      # block_size often 16 tokens
waste/sequence < block_size tokens (last block only)
```

Attention kernels read through the block table: logical block `i` of a sequence maps to a physical block in GPU memory, so blocks need not be contiguous. Reference counting enables sharing: sequences with a common prefix (system prompt, few-shot examples, beam branches, parallel samples) point at the same physical blocks. Copy-on-write applies when a shared block must be appended to — allocate a new block, copy, then write — exactly like OS page sharing after fork.

The block manager tracks free blocks, allocates during prefill and each decode step, and frees on completion or preemption. When free blocks run out, the scheduler preempts lower-priority sequences (recompute later or swap blocks to CPU) rather than crashing. Block size trades metadata/kernel efficiency against fragmentation: larger blocks improve memory-access regularity but waste more on short sequences and reduce prefix-sharing granularity.

## Diagram

```text
+--------------------------------------------------------------------+
| PagedAttention and KV-cache block management                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. KV/token = 2 x layers x kv_heads x head_dim x dtype_bytes       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Block table maps logical -> physical blocks                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Waste < 1 block per sequence                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Concurrency is usually KV-bound, not weight-bound, at long      |
| context                                                            |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical model: 32 layers, 8 KV heads (grouped-query attention), head_dim 128, FP16 cache. KV per token = `2 x 32 x 8 x 128 x 2 bytes = 131,072 bytes = 128 KB/token`. A 4,096-token sequence needs 512 MB. On an 80 GB GPU with 16 GB weights and overhead, roughly 60 GB for KV holds about 117 such sequences at full length — but real traffic mixes lengths, so paging admits many short requests into space a contiguous max-length reservation would strand. With 16-token blocks, worst-case waste is under 16 tokens (2 MB) per sequence, versus reserving 8,192 tokens for a request that stops at 300.

## Comparisons & trade-offs

| Scheme | Fragmentation | Sharing | Complexity | Notes |
|---|---|---|---|---|
| Contiguous max-length | Severe external + internal | None | Low | Simple kernels, poor concurrency |
| Contiguous with growth/copy | Moderate | None | Medium | Copy cost on resize |
| PagedAttention blocks | <1 block/sequence internal | Prefix, beam, sampling via refcount + CoW | Block table in kernel | vLLM default; enables APC |
| Radix-tree prefix cache (SGLang) | Block/node level | Tree-structured prefix reuse + eviction | Tree management | Strong for branching/shared prefixes |

## Failure modes & traps

- Sizing concurrency from weights alone and ignoring KV: long-context traffic collapses throughput when blocks exhaust and preemptions thrash.
- Assuming GQA/MLA savings without checking `kv_heads`: a full multi-head model can need 4–8x the KV of its GQA sibling.
- Block size too large for short-chat workloads: fragmentation and coarse prefix reuse; too small: block-table overhead and kernel inefficiency.
- Prefix sharing without tenant isolation: shared blocks must never leak content across tenants; use cache salts/namespaces where required.
- Preemption storms: admitting too many long sequences causes recompute loops; admission control by token budget beats raw request count.
- Forgetting activations, CUDA graphs, fragmentation outside the KV pool and multi-LoRA buffers when computing free memory (`gpu_memory_utilization` headroom exists for a reason).

## Interview follow-ups

**Q1. Why paging instead of a bigger contiguous buffer?** Model answer: unknown output lengths make contiguous reservation wasteful; paging bounds waste to one block per sequence and enables sharing and preemption at block granularity.

**Q2. Compute max concurrency.** Model answer: KV bytes/token from layers, KV heads, head dim, dtype; free GPU memory after weights/overhead divided by per-sequence KV at expected length distribution — not just max context.

**Q3. How do parallel samples share memory?** Model answer: sampled branches share prompt blocks by reference count; copy-on-write duplicates only the block being appended when branches diverge.

**Q4. What happens when blocks run out mid-decode?** Model answer: scheduler preempts some sequences — recompute their KV later or swap to CPU — protecting others' latency; frequent preemption signals over-admission.

**Q5. How does PagedAttention relate to prefix caching?** Model answer: paging is the mechanism; automatic prefix caching hashes full blocks so new requests reuse existing physical blocks for matching prefixes instead of recomputing prefill.

## Deep dive — derivations, edge cases and decision rules

PagedAttention separates a sequence's logical token positions from the physical blocks holding their keys and values. For $L$ layers, $H$ key-value heads, head dimension $d$ and $b$ bytes per element, each token stores one key and one value vector per layer, hence $2LHdb$ bytes. Grouped-query attention reduces $H$ below the query-head count, which is why two models with equal parameter counts can have very different cache footprints. With block size $B$ tokens, a sequence of length $n$ needs $\lceil n/B\rceil$ blocks. The waste is only in the final block: if $n \bmod B$ is roughly uniform, expected internal fragmentation is about $(B-1)/2$ tokens per sequence, replacing the external fragmentation and over-reservation of contiguous allocation.

$$\text{KV bytes/token}=2\cdot L\cdot H\cdot d\cdot b,\qquad \text{blocks}=\left\lceil\frac{n}{B}\right\rceil,\qquad \mathbb{E}[\text{waste}]\approx\frac{B-1}{2}\text{ tokens}$$

**Second hypothetical (distinct from the worked example).** Take $L=48$, $H=8$, $d=128$ and FP8 cache storage with $b=1$. Each token needs $2\cdot48\cdot8\cdot128=98{,}304$ bytes, or 96 KiB. A 16-token block therefore occupies 1.5 MiB. A 3,000-token sequence uses $\lceil3000/16\rceil=188$ blocks, allocating capacity for 3,008 tokens and wasting 8 tokens, about 768 KiB. If 40 GiB is available for KV, it holds roughly $40\cdot1024^3/98{,}304\approx436{,}900$ tokens before metadata and reserved blocks. Sensitivity is stark: multi-head attention with $H=32$ quadruples the per-token cost to 384 KiB and quarters token capacity, while BF16 cache doubles the FP8 figure. Raising $B$ to 64 cuts block-table and scheduling overhead but raises expected tail waste to about 31.5 tokens per sequence, which matters when thousands of short chats share the pool.

Sharing introduces reference counting and copy-on-write. A shared prefix block must not be mutated when one sequence appends into a partially filled block; the engine copies that block or ensures appends only occur in private blocks. Preemption is the pressure valve when blocks run out: recomputing a victim sequence wastes prefill work, while swapping its blocks to CPU consumes bandwidth and host memory. Sliding-window attention, hybrid recurrent layers and multi-head latent attention break the simple formula in different ways, because not every layer retains a full per-token key and value. Hash-based prefix reuse also needs model, adapter and tenant separation; a block that is numerically identical but produced under a different LoRA or cache salt is not interchangeable.

Choose block size from sequence-length distribution, not folklore. If most sequences are under a few hundred tokens and concurrency is high, then smaller blocks usually win despite more metadata. If prompts are many thousands of tokens and prefix sharing is common, then larger blocks can improve kernel and transfer efficiency while tail waste becomes proportionally trivial. If KV capacity, computed from $2LHdb$, cannot hold the target concurrency at p95 context length, then reduce cache precision, use grouped-query or latent-attention models, or add replicas before raising admission limits. If preemptions exceed roughly 1% of completed requests, then treat the system as over-admitted: lower maximum sequences or token budget rather than celebrating nominal batch size. If shared-prefix hit rate is high, then protect reference-counted blocks from eviction policy mistakes, because freeing one popular system-prompt block can trigger a recomputation storm.

Block management also shapes kernel efficiency. Attention kernels iterate over block tables, gathering keys and values from non-contiguous memory; larger blocks improve locality and reduce table size, while smaller blocks improve sharing granularity and reduce tail waste. The optimum is therefore workload-dependent and hardware-dependent, not a universal constant. Watch two counters together: allocated blocks and actually occupied token slots. Their ratio is the real fragmentation measure, and it should be reported by sequence-length cohort, because a fleet of short requests can look fragmented while long-context traffic uses blocks almost perfectly. When occupancy falls, the remedy may be admission of more short requests rather than a block-size change.

### Sources

- [PagedAttention / vLLM paper (arXiv:2309.06180)](https://arxiv.org/abs/2309.06180)
- [vLLM documentation](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)

## Cheat sheet

- KV/token = `2 x layers x kv_heads x head_dim x dtype_bytes`.
- Block table maps logical → physical blocks; block size commonly 16 tokens.
- Waste < 1 block per sequence; sharing via refcount + copy-on-write.
- Concurrency is usually KV-bound, not weight-bound, at long context.
- GQA/MQA/MLA cut KV by reducing effective KV heads/dimension.
- Exhaustion → preemption (recompute/swap); control admission by tokens.
- Paging enables prefix caching, beam search and parallel sampling efficiency.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
