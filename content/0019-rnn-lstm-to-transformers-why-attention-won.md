---
title: RNN/LSTM to Transformers (why attention won)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 19
---
# RNN/LSTM to Transformers (why attention won)

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition
Recurrent neural networks (RNNs) process sequences step by step, maintaining a hidden state h_t = f(h_{t−1}, x_t). LSTMs/GRUs add gating to preserve information over longer spans. Transformers (2017, "Attention Is All You Need") drop recurrence entirely: self-attention lets every position directly attend to every other, with positional encodings supplying order.

## Intuition
An RNN reads like a person with a notebook, updating notes each word — sequential, forgetful over long distances, impossible to parallelise across time. Attention reads the whole page at once and, for each word, looks directly at the relevant other words. Path length between any two tokens drops from O(n) recurrent steps to O(1) attention hop, and training parallelises across positions on GPUs. That combination — shorter gradient paths plus hardware-friendly parallelism — is why attention won.

## How it works / Formal theory
```
RNN:  h_t = tanh(W_h h_{t−1} + W_x x_t + b)     # gradients through t steps → vanish/explode
LSTM: gates i,f,o control cell state c_t = f⊙c_{t−1} + i⊙g_t  # additive path preserves gradient
Attention: Attn(Q,K,V) = softmax(QKᵀ/√d_k) V    # all positions in parallel
```
Complexity: RNN O(n·d²) compute but n sequential steps; self-attention O(n²·d) compute, O(1) sequential depth per layer, memory O(n²) for attention matrix (mitigated by FlashAttention IO-aware tiling, sparse/linear variants). Training throughput on modern accelerators favours dense matmuls over sequential small ops, so transformers scaled to billions of parameters and trillions of tokens while RNNs plateaued. Scaling laws (loss vs parameters/data/compute power laws) were discovered and exploited in the transformer regime. Inference asymmetry: decoder transformers generate sequentially token by token (KV cache avoids recomputation), while training is parallel via teacher forcing with causal masks.

LSTM gating deserves respect: forget/input/output gates with additive cell state were the first practical fix for vanishing gradients, dominating translation/speech 2014–2017. Attention began as an add-on to RNN seq2seq (Bahdanau) before replacing recurrence entirely.

## Diagram

```text
+---------------------------------+
| Sequence modelling              |
+---------------------------------+
                 |
                 v
+- [RNN: step-by-step state]
+- [LSTM: gated cell state]
`- [Transformer: parallel attention]
```

## Worked example
Hypothetical: training on sequences length 1,024, batch 64. RNN: 1,024 sequential steps, each a small matmul — GPU utilisation poor, wall-clock dominated by step count; doubling length doubles time and worsens forgetting. Transformer: attention matrix 1,024² ≈ 1M entries per head per sequence — trivially parallel matmuls; doubling length quadruples attention compute but stays parallel. At length 128k, attention matrix is 16B entries — infeasible naively, hence FlashAttention (never materialises full matrix), sliding-window, and other long-context techniques. The engineering story is hardware–algorithm co-design: attention matched GPU strengths (dense linear algebra) while recurrence fought them.

The transition also changed what data scale means. RNN-era translation used millions of sentence pairs; transformer pretraining uses trillions of tokens with self-supervised objectives, and capabilities emerge with scale in ways small recurrent models never showed. Optimisation changed too: Adam, warmup schedules, layer norm, and residual streams are transformer-era training infrastructure as important as attention itself. For sequence tasks today, the practical question is rarely RNN vs transformer in the abstract; it is pretrained transformer adaptation vs specialised architecture, given data volume, latency, streaming constraints, and context length. Knowing the history explains current defaults and where they might break.

Bidirectional encoders (BERT-style) were another transformer dividend impossible for causal RNN generation: reading context from both sides transformed classification, extraction, and retrieval, and encoder models still power embedding systems today.

Inference economics differ as well: an LSTM carries a fixed-size state and processes streaming input in constant memory per step, while a decoder transformer carries a KV cache growing with context. For always-on streaming transcription or on-device sequence tasks, that memory profile can decide architecture even when transformer accuracy leads. Hybrid designs — convolutional or recurrent front-ends with attention layers — exploit both profiles.

## Comparisons & trade-offs
| Aspect | RNN/LSTM | Transformer |
|---|---|---|
| Sequential steps (train) | O(n) | O(1) per layer |
| Token-to-token path | O(n) | O(1) |
| Compute vs length | O(n·d²) | O(n²·d) attention |
| Parallelism | Across batch only | Across positions + batch |
| Long-range memory | Gating helps, still fades | Direct attention, context-limited |
| Streaming/inference state | Fixed-size hidden state | KV cache grows with context |
| Data efficiency (small) | Often better | Needs scale/pretraining |

## Failure modes & traps
Assuming transformers are universally superior: tiny datasets, strict streaming with fixed memory, or very long sequences with limited compute can still favour recurrent/state-space models (Mamba-style SSMs revive recurrence with parallel training). Quadratic attention cost surprises at long context. Positional encoding extrapolation failure beyond trained lengths. Also historical revisionism: LSTMs were not "bad" — they were compute-serial in a parallel-hardware era, and their gating ideas persist inside modern architectures.

## Interview follow-ups
**Q1. Why did attention win?** O(1) token path length, parallel training on GPUs, scaling behaviour with data/parameters.
**Q2. LSTM vs vanilla RNN?** Gated additive cell state preserves gradients/information over longer spans.
**Q3. Transformer weakness?** O(n²) attention compute/memory; KV cache growth; data hunger without pretraining.
**Q4. How is order represented without recurrence?** Positional encodings/embeddings (sinusoidal, learned, RoPE rotary, ALiBi biases).
**Q5. When choose recurrent/SSM today?** Streaming fixed-state inference, very long sequences, small-data regimes, edge latency/memory limits.

## Cheat sheet
- RNN h_t=f(h_{t−1},x_t): sequential, vanishing gradients. LSTM gates fix partially.
- Attention softmax(QKᵀ/√d)V: parallel, O(1) path, O(n²) cost.
- Hardware fit (dense matmuls) + scaling laws drove transformer dominance.
- FlashAttention avoids materialising n² matrix; KV cache trades memory for decode speed.
- SSMs/hybrids revisit recurrence for long-context efficiency.
