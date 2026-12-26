---
title: Multi-LoRA serving
group: Latest — Dec 2026 update
order: 395
---
# Multi-LoRA serving

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Multi-LoRA serving runs many low-rank adapters on one shared base model in a single engine, routing each request to its adapter (or none) and applying adapter weights during the forward pass. It enables per-tenant, per-task or per-language customisation without a full model replica per variant.

## Intuition

A LoRA adapter is a small delta — often tens of MB versus tens of GB for the base. Keeping one base model resident and swapping tiny deltas per request is like one printing press with interchangeable plates. The engineering challenge is batching requests that need different plates without serialising them.

## How it works / Formal theory

LoRA modifies a weight matrix as `W + (alpha/r) x B A`, where A/B are rank-r matrices. In serving, adapters for attention/MLP projections are stored in GPU memory pools; kernels (punica-style segmented operations) apply per-sequence adapter matmuls within a mixed batch, grouping sequences by adapter. Adapter loading is dynamic: register adapter, load weights to CPU/GPU cache, evict LRU under memory pressure.

```text
adapter_bytes ~= sum over adapted layers of r x (in_dim + out_dim) x dtype_bytes
7B model, r=16, all linear layers: roughly 50-150 MB per adapter (order of magnitude)
max_resident_adapters = adapter_pool_bytes / avg_adapter_bytes
```

Throughput cost grows with distinct adapters per batch (segmented kernels less efficient than one big matmul) and rank. Latency risks come from adapter cache misses: loading from disk/object storage into GPU can add hundreds of ms to TTFT. Isolation: adapter identity must bind to authenticated tenant; a request must never run another tenant's adapter, and adapter files themselves are supply-chain artefacts needing provenance checks.

## Diagram

```text
+--------------------------------------------------------------------+
| Multi-LoRA serving                                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. One base, many rank-r deltas                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Adapter size scales with rank and adapted layers                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Cache misses hit TTFT; pre-warm hot adapters, route with        |
| affinity                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Enforce tenant-adapter authorisation and artefact provenance    |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: 50 enterprise tenants, each with a rank-16 adapter of 80 MB, base 8B FP8 model on one GPU. All adapters total 4 GB — resident simultaneously, no swapping. Traffic mixes tenants uniformly, so a batch of 64 contains ~35 distinct adapters; segmented LoRA kernels add a hypothetical 8% step time versus base-only. Alternative of 50 replicas is absurd; alternative of merging each adapter into a full model and swapping models is worse. If instead adapters were rank-64 at 320 MB and numbered 500, pool capacity and cache-miss TTFT dominate design: pre-warm hot tenants, cap rank by policy, and route by adapter affinity across replicas.

## Comparisons & trade-offs

| Approach | Memory | Switching cost | Isolation | Best for |
|---|---|---|---|---|
| Multi-LoRA one base | Base + small adapters | Near zero if resident | Logical, must enforce | Many tenants/tasks, one base |
| Merged model per variant | Full model each | Replica per variant | Strong | Few variants, strict isolation |
| Prompt-only customisation | None | None | Weak | Light tone/format differences |
| Full fine-tune per tenant | Full model each | Deployment pipeline | Strong | Deep behaviour change, few tenants |
| Adapter routing across replicas | Base per replica + subsets | Routing affinity | Logical | Large adapter catalogues |

## Failure modes & traps

- Adapter cache thrash: working set exceeds GPU pool, every request pays load latency; monitor hit rate per tenant.
- Rank creep: tenants submit rank-128 adapters that blow memory and step time; enforce rank/size policy at registration.
- Base-model upgrade invalidating all adapters; version adapters against base weights and tokenizer, retrain/revalidate on upgrade.
- Cross-tenant adapter access via guessed adapter IDs; authorise adapter use like data access.
- Quality interference assumptions: adapters do not interfere in mixed batches mathematically, but kernel bugs/version mismatches can; test mixed-batch equivalence.
- Unverified adapter files (pickle-based weights) as code-execution risk; require safetensors and provenance signing.

## Interview follow-ups

**Q1. When multi-LoRA vs merged replicas?** Model answer: many variants, shared base, moderate isolation → multi-LoRA. Few variants, strict isolation or divergent bases → merged replicas.

**Q2. What limits adapters per GPU?** Model answer: adapter pool memory, distinct adapters per batch kernel efficiency, and cache-miss latency; rank and target modules set adapter size.

**Q3. How handle cold adapter TTFT?** Model answer: keep hot set resident, pre-warm on tenant activity signals, route with adapter affinity, and expose load time in metrics/SLOs.

**Q4. Security model?** Model answer: authenticated tenant→adapter binding, signed safetensors artefacts, size/rank limits, audit of adapter registration and use.

**Q5. Base model upgrade plan?** Model answer: adapters are versioned to base; canary new base with retrained/validated adapters, dual-serve during migration, never silently swap base under existing adapters.

## Cheat sheet

- One base, many rank-r deltas; segmented kernels batch mixed adapters.
- Adapter size scales with rank and adapted layers; pool memory caps residency.
- Cache misses hit TTFT; pre-warm hot adapters, route with affinity.
- Enforce tenant-adapter authorisation and artefact provenance.
- Version adapters to base model; upgrades require revalidation.
- Cap rank/size by policy before tenants discover rank 256.

Capacity planning should model adapter popularity, not just count. A Zipf-like distribution — a few tenants generating most traffic — keeps the resident set small and hit rates high, while uniform traffic across hundreds of adapters stresses pool memory and segmented-kernel efficiency. Simulate both patterns before launch. Also decide the failure behaviour when an adapter is missing or corrupt: fail the request loudly, or fall back to base model silently? For tenant-customised behaviour, silent fallback can produce confidently wrong answers in the tenant's name; an explicit error with alerting is usually the safer contract, with fallback reserved for purely stylistic adapters where base behaviour is acceptable.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
