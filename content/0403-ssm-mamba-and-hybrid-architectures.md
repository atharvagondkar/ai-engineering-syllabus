---
title: SSM/Mamba and hybrid architectures
group: Latest — Dec 2026 update
order: 403
---
# SSM/Mamba and hybrid architectures

> L17. Models, post-training & AI security latest (2026)

## Definition

State-space models (SSMs) such as Mamba process sequences with a recurrent state updated per token, giving linear-time sequence modelling and constant-size state instead of a growing KV cache. Hybrid architectures interleave SSM/mixer layers with attention layers to combine efficient long-context processing with attention's exact recall.

## Intuition

Attention remembers everything verbatim and pays quadratically. An SSM is a running summary — a fixed-size state that compresses history as it streams, like a Kalman filter or RNN with learned, input-dependent dynamics (selective scan in Mamba). Compression is the point and the risk: summarised history cannot always answer "what was the exact 50,000th token?"

## How it works / Formal theory

Classical SSM: continuous state `h'(t) = A h(t) + B x(t)`, output `y = C h + D x`, discretised for sequences. Mamba makes B, C and step size input-dependent (selective), letting the model choose what to remember or forget per token, and implements a hardware-aware parallel scan for training. Inference is recurrent: per token, update state of size `layers x d_state x d_inner` — independent of sequence length.

```text
attention KV memory: O(context_len)     decode cost/token: O(context_len)
SSM state memory:    O(layers x state_dim x hidden)   decode cost/token: O(1) in context
training: parallel scan O(seq_len) work with hardware-aware tiling
```

Hybrids (Jamba, Zamba, and later designs) mix mostly SSM layers with occasional attention layers, sometimes MoE experts too. Attention layers restore exact retrieval/copying; SSM layers carry long-range compressed context cheaply. Serving implications: state management replaces KV blocks — state is per-sequence fixed size, prefix caching works differently (state snapshots at positions, not reusable token blocks), continuous batching must handle state tensors, and speculative/parallel decoding assumptions change.

## Diagram

```text
+--------------------------------------------------------------------+
| SSM/Mamba and hybrid architectures                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. SSM: recurrent fixed state, O(1) decode in context, linear      |
| training                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Attention: exact memory, KV and decode cost grow with context   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Hybrids interleave both; ratio trades recall vs efficiency      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Serving: state management replaces KV paging for SSM layers     |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: 128k-context document chat. Pure attention GQA model KV at 120 KB/token needs ~15 GB per session; 10 sessions saturate a GPU's cache. A hybrid with attention every 8th layer cuts KV roughly 8x for attention layers plus fixed SSM state (say 50 MB/session), allowing far higher concurrency — if quality holds. The evaluation that decides: needle-in-haystack exact retrieval, multi-hop document QA, code completion with distant definitions, and perplexity. Hybrids typically pass most, pure SSMs historically struggle with exact copying/retrieval tasks. Serving stack changes: scheduler tracks state slots, prefix reuse via state checkpointing at document boundaries, and no PagedAttention for SSM layers.

## Comparisons & trade-offs

| Aspect | Transformer attention | Pure SSM/Mamba | Hybrid |
|---|---|---|---|
| Decode cost vs context | Linear growth | Constant | Mostly constant, attention layers grow |
| Memory per session | KV grows with context | Fixed state | Small KV + fixed state |
| Exact recall/copying | Excellent | Weak–moderate | Good via attention layers |
| Training parallelism | Matmul-friendly | Parallel scan | Mixed kernels |
| Serving ecosystem | Mature (vLLM etc.) | Growing | Engine support varies |
| Long-context economics | Expensive | Excellent | Strong compromise |

## Failure modes & traps

- Assuming constant state means free quality: compression loses exact detail; test retrieval/copying explicitly.
- Serving engines lacking optimised SSM kernels/state management, erasing theoretical gains.
- Prefix caching assumptions broken: SSM state cannot be block-shared like KV; design state snapshots.
- Fine-tuning/adapter ecosystem thinner than transformers; LoRA targets and tooling differ.
- Hybrid ratio chosen by benchmark perplexity while production needs exact recall.
- State precision/quantisation effects accumulating over very long streams.

## Interview follow-ups

**Q1. Why SSMs for long context?** Model answer: linear training, constant state and per-token decode cost independent of context, versus attention KV/compute growth.

**Q2. Why hybrids instead of pure SSM?** Model answer: attention layers restore exact retrieval and copying that compressed state loses; hybrids keep most efficiency.

**Q3. Serving changes if hybrids win?** Model answer: state-slot scheduling instead of KV blocks for SSM layers, state snapshot caching, new kernels, revised capacity maths (fixed per-session state).

**Q4. How evaluate?** Model answer: needle retrieval, long-document QA, copying/code tasks, perplexity, plus throughput/concurrency at target context on real engine support.

**Q5. Selective scan in one line?** Model answer: input-dependent SSM parameters let the model selectively remember/forget per token, implemented with hardware-aware parallel scan.

## Cheat sheet

- SSM: recurrent fixed state, O(1) decode in context, linear training.
- Attention: exact memory, KV and decode cost grow with context.
- Hybrids interleave both; ratio trades recall vs efficiency.
- Serving: state management replaces KV paging for SSM layers.
- Validate exact-retrieval tasks, not just perplexity.
- Engine/kernel maturity decides realised gains.

For platform planning, treat architecture shifts as option value: keep model-serving interfaces engine-agnostic, avoid hard-coding KV-block assumptions into routing/caching layers, and periodically benchmark hybrid models on your own long-context workload. If hybrids cross your quality bar, the capacity economics at long context are compelling enough that being able to adopt them quickly is a genuine competitive advantage.


Research velocity is a planning factor: SSM and hybrid designs are evolving faster than transformer serving, with new state sizes, gating schemes and kernel implementations appearing regularly. Adopting a hybrid model therefore includes tracking its specific engine support and re-benchmarking on upgrades, rather than assuming the maturity curve of the transformer ecosystem. Teams with long-context cost pain should pilot hybrids on a bounded workload now, building operational familiarity while transformer serving remains the safe default for general traffic.
