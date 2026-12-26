---
title: Automatic prefix caching (APC)
group: Latest — Dec 2026 update
order: 387
---
# Automatic prefix caching (APC)

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Automatic prefix caching (APC) reuses KV-cache blocks for token prefixes already computed — system prompts, tool schemas, few-shot examples, shared document preambles — so a new request skips prefill for the matching prefix and only computes its unique suffix. In vLLM it is block-hash based: full blocks are hashed (chained with parent hash) and looked up before scheduling prefill.

## Intuition

Agent prompts repeat a lot: the same system instructions, tool definitions and policy text precede every request, and multi-turn chat resends the whole history each turn. Recomputing attention for those identical tokens is paying full price for a photocopy. APC turns the KV cache into a shared memo table keyed by token sequence.

## How it works / Formal theory

Tokens are divided into blocks (commonly 16). Each full block's hash combines its token IDs with the previous block's hash, so a block matches only in identical prefix context — the same words after different history do not collide. On arrival, the engine hashes the prompt's blocks, finds the longest cached prefix, references those physical blocks (reference-counted, copy-on-write on append), and schedules prefill only for remaining tokens. Partial final blocks are not cached until filled.

Eviction is LRU over unreferenced blocks when the pool needs space. Cache salts or namespaces can be mixed into hashes to isolate tenants, preventing both content leakage via timing and cross-tenant reuse where policy forbids it. Hit economics:

```text
prefill_tokens_saved = cached_prefix_tokens
TTFT_saved ~= cached_tokens / prefill_tokens_per_second
effective_prefill_cost = (prompt_tokens - cached_tokens) x cost_per_prefill_token
hit_rate = cached_tokens / total_prompt_tokens   (token-weighted, not request-weighted)
```

APC helps TTFT and prefill throughput; it does not speed decode except by freeing capacity. It also interacts with chunked prefill: fewer compute tokens means less decode interference.

## Diagram

```text
+--------------------------------------------------------------------+
| Automatic prefix caching (APC)                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Hash-chained full blocks; longest matching prefix reused,       |
| suffix computed                                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Stable prompt content first, volatile last - layout determines  |
| hit rate                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Token-weighted hit rate is the metric                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Salt/namespace per tenant where isolation or timing leakage     |
| matters                                                            |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an agent prompt is 3,200 tokens — 1,800 system+tools, 900 conversation history, 500 new user/tool content. With APC, system blocks hit almost always and history hits within a session, so computed prefill is ~500–700 tokens instead of 3,200: about 80% prefill saved. At a hypothetical prefill rate of 30k tokens/s per replica, TTFT compute falls from ~107 ms to ~20 ms, and the replica admits roughly 4–5x more requests before prefill saturates. If prompts instead put a timestamp or user name in the first 50 tokens, the chained hash diverges immediately and hit rate collapses to near zero — prompt layout is a caching decision: stable content first, volatile content last.

## Comparisons & trade-offs

| Technique | Reuses | Granularity | Main risk |
|---|---|---|---|
| APC (block hash) | Exact token prefixes | Full blocks, hash-chained | Low hit rate if volatile tokens come early |
| RadixAttention (SGLang) | Prefix tree branches | Tree nodes, LRU eviction | Tree management complexity |
| Prompt/response cache | Whole identical requests | Exact request | Stale answers, no partial reuse |
| KV offload to CPU/disk | Evicted prefixes, larger pool | Blocks/pages | Transfer latency on hit |
| Provider prompt caching (API) | Vendor-side prefixes | Vendor-defined | Pricing/retention terms, less control |

## Failure modes & traps

- Volatile tokens early (timestamps, request IDs, user names) destroying prefix matches for everything after them.
- Measuring request hit rate instead of token-weighted hit rate; many small hits can hide poor savings.
- Cross-tenant leakage: shared blocks plus timing side channels can reveal whether a prefix exists; use salts/isolation for sensitive tenants.
- Cache pollution by one tenant's huge documents evicting everyone's system prompt; consider quotas or reserved blocks.
- Assuming cached KV is free: blocks held for reuse reduce space for active sequences; eviction policy balances hit rate against concurrency.
- Template changes silently invalidating caches — a one-word system-prompt edit resets hit rate until rewarmed; deploy prompts like code with canary metrics.

## Interview follow-ups

**Q1. Why hash-chain blocks?** Model answer: KV for a token depends on all previous tokens, so a block is reusable only with identical history; chaining the parent hash encodes that dependency.

**Q2. How do you raise hit rate?** Model answer: order prompts stable-first (system, tools, few-shot, history, volatile last), standardise templates, keep sessions on warm replicas via routing, and monitor token-weighted hit rate per route.

**Q3. Privacy concerns?** Model answer: exact-prefix reuse across tenants can leak existence via timing and may violate isolation policy; salt hashes per tenant or disable sharing for regulated workloads.

**Q4. APC vs response caching?** Model answer: APC reuses computation for shared prefixes and still generates fresh output; response caching returns a stored answer for identical requests, with staleness and correctness risks.

**Q5. When does APC hurt?** Model answer: unique long prompts with no reuse — hashing overhead and cache blocks displacing active KV; also churn-heavy workloads where evictions precede reuse.

## Cheat sheet

- Hash-chained full blocks; longest matching prefix reused, suffix computed.
- Stable prompt content first, volatile last — layout determines hit rate.
- Token-weighted hit rate is the metric; TTFT and prefill capacity are the payoff.
- Salt/namespace per tenant where isolation or timing leakage matters.
- LRU eviction trades reuse against active-sequence KV space.
- Prompt-template changes reset caches; canary and watch hit rate.

Routing interacts with caching: load-balancing requests randomly across replicas fragments prefixes, while prefix-aware routing sends similar prompts to replicas already holding their blocks. The gain must be weighed against hot-spotting one replica with a popular system prompt; token-weighted hit rate and per-replica queue time together show whether affinity is helping or merely concentrating load.

## Primary sources & fact-check

Fact-check (2026-12-26): vLLM caches only full KV blocks; block hashes chain parent hash + block tokens + extras (e.g. LoRA ID, multimodal hashes, cache salt), and the default hash algorithm is SHA-256 since v0.11.

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
