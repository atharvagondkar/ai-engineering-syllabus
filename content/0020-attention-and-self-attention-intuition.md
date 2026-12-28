---
title: Attention and self-attention intuition
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 20
---
# Attention and self-attention intuition

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition
Attention computes, for each query position, a weighted average of value vectors from source positions, weights determined by query–key compatibility. Self-attention applies this within one sequence: queries, keys, values are all projections of the same tokens. Multi-head attention runs several attention patterns in parallel subspaces and concatenates them.

## Intuition
Think of a soft dictionary lookup: query = what I'm looking for, key = what each position advertises, value = what it contributes if selected. Unlike hard lookup, weights are differentiable probabilities, so the whole mechanism trains by gradient descent. In "The animal didn't cross the street because it was tired", attention from "it" to "animal" should dominate; different heads can simultaneously track syntax, coreference, position, and semantics.

## How it works / Formal theory
```
Q = XW_Q,  K = XW_K,  V = XW_V          # X: n×d_model
Attn(Q,K,V) = softmax(QKᵀ/√d_k + mask) V
MultiHead: concat(head_1..head_h) W_O,  each head d_k = d_model/h
```
Scaling by √d_k keeps dot products O(1) so softmax gradients do not vanish as dimension grows. Masks: causal mask (−∞ above diagonal) prevents decoder positions seeing future tokens; padding mask ignores pad tokens; cross-attention uses decoder queries with encoder keys/values. Positional information injected via embeddings or RoPE rotation of Q/K. Complexity O(n²d) time, O(n²) naive memory; FlashAttention tiles computation to avoid materialising the n×n matrix, exact same result, far less HBM traffic. KV cache: during autoregressive decoding, cache K,V for past tokens so each new token computes attention against cache in O(n) instead of recomputing all positions. Grouped-query attention (GQA) shares K/V heads across query heads to shrink cache; multi-query attention (MQA) shares one.

Attention weights are not automatically explanations: high weight ≠ causal importance, values and downstream layers mediate effect. Interpret with caution, prefer ablation/intervention tests.

## Diagram

```text
+---------------------+
| Tokens X            |
+---------------------+
           |
           v
+---------------------+
| Q, K, V projections |
+---------------------+
           |
           v
+---------------------+
| Scaled QK^T + mask  |
+---------------------+
           |
           v
+---------------------+
| Softmax weights     |
+---------------------+
           |
           v
+---------------------+
| Weighted sum of V   |
+---------------------+
```

## Worked example
Hypothetical toy: d_k=2, query q=[1,0] for token "it". Keys: "animal" k=[0.9,0.1], "street" k=[0.2,0.8], "tired" k=[0.5,0.5]. Scores q·k/√2: 0.64, 0.14, 0.35. Softmax: exp values 1.90, 1.15, 1.42, sum 4.47 → weights 0.43, 0.26, 0.32. Output = 0.43·v_animal + 0.26·v_street + 0.32·v_tired. Training adjusts W_Q,W_K so semantically relevant keys align with queries. Scale check: n=4,096, d_model=4,096, 32 heads: attention scores per layer = 32×4096² ≈ 537M numbers — why FlashAttention and bf16 matter, and why context length drives serving cost quadratically in prefill.

Serving arithmetic follows directly: prefill processes the prompt in parallel, compute-bound, cost ~O(n²d); decode generates one token at a time, memory-bandwidth-bound, reading the full KV cache each step. Hence time-to-first-token scales with prompt length while per-token latency scales with cache size and model weights. Batching strategies (continuous batching) interleave requests to keep GPUs utilised. Any capacity plan for LLM serving that ignores the prefill/decode asymmetry will misprice both latency and throughput.

Head specialisation is real but messy: some heads track previous-token or positional patterns, others syntactic relations, many appear redundant and can be pruned with minor loss. Treat head-level stories as hypotheses to test by ablation, not as architecture documentation.

Cross-attention remains the mechanism for conditioning generation on a separate source: translation, summarisation with encoder–decoder models, and multimodal models where text queries attend to image patches. Retrieval-augmented generation is, loosely, attention outsourced to an index: instead of attending over a million tokens, retrieve the hundred relevant ones and attend over those — an engineering response to quadratic cost.

A useful mental test in interviews: if attention were removed and replaced by mean pooling, what breaks? Order sensitivity, selective retrieval of distant relevant tokens, and content-based routing — precisely the capabilities that make transformers general sequence processors rather than bag-of-words models.

## Comparisons & trade-offs
| Mechanism | Mixing pattern | Cost vs n | Notes |
|---|---|---|---|
| Self-attention | All-to-all, content-based | O(n²d) | Flexible, parallel |
| Convolution | Local window | O(n·k·d) | Translation-invariant, limited range |
| Recurrence | Sequential state | O(n·d²), serial | Fixed state, forgetting |
| Sliding-window attention | Local + some global | O(n·w·d) | Long-context compromise |
| Linear attention / SSM | Kernel/state compression | O(n·d²) | Approximate, growing adoption |

## Failure modes & traps
Reading attention maps as explanations; forgetting √d_k scaling in hand implementations (softmax saturates); mask bugs leaking future tokens in training (inflated metrics, broken generation); padding tokens contaminating attention; positional extrapolation beyond trained context producing incoherence; KV-cache memory blowup at long context × large batch (cache bytes = 2×layers×heads_kv×d_head×n×batch×bytes — compute it before promising context lengths). Also attention sink phenomena: initial tokens absorb disproportionate weight, relevant for cache-eviction schemes.

## Interview follow-ups
**Q1. Q, K, V roles?** Query seeks, key advertises, value contributes; separate projections let a token seek different things than it offers.
**Q2. Why scale by √d_k?** Dot-product variance grows with d_k; scaling keeps softmax in gradient-friendly range.
**Q3. Multi-head benefit?** Parallel relationship types in subspaces; single head averages them into mush.
**Q4. Causal mask purpose?** Prevents position t attending to >t, enabling parallel training of autoregressive models.
**Q5. GQA/MQA why?** Shrink KV cache memory/bandwidth at decode, small quality cost vs full multi-head.

## Deep dive — derivations, edge cases and decision rules

### Deriving scaled dot-product attention
Attention answers a retrieval question differentiably: given a query $q$, keys $k_i$ describing what each position offers, and values $v_i$ carrying content, return a weighted average $\sum_i \alpha_i v_i$ with weights from compatibility. The scaling factor is not cosmetic. If components of $q$ and $k$ are independent with unit variance, their dot product over $d_k$ dimensions has variance $d_k$, so unscaled scores grow like $\sqrt{d_k}$ and push softmax into saturated regions where gradients vanish. Dividing by $\sqrt{d_k}$ restores unit variance:

$$\text{Attention}(Q,K,V)=\text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}+M\right)V,$$

where $M$ is a mask adding $-\infty$ to forbidden positions, such as future tokens in causal decoding or padding. Multi-head attention runs $h$ such retrievals in learned subspaces of dimension $d_k=d_{\text{model}}/h$ and concatenates them, letting different heads specialise — positional, syntactic, semantic — at roughly constant total compute, since $\sum_{\text{heads}} n^2 d_k = n^2 d_{\text{model}}$. Cross-attention differs only in provenance: queries come from the decoder, keys and values from the encoder, which is how translation and retrieval-augmented designs let one sequence interrogate another. Positional information must be added separately, via sinusoidal encodings, learned embeddings, or rotary embeddings that rotate query and key vectors by position-dependent angles so their dot product depends on relative offset.

### Second worked example (hypothetical): temperature and sharpness sensitivity
Hypothetically, a head has $d_k=64$ and a query whose raw dot products with three keys are $16$, $8$, and $0$. Without scaling, softmax weights are proportional to $e^{16}, e^{8}, e^{0}$, giving essentially $0.9997$ to the first key — a hard selection with near-zero gradient to the others. With scaling by $\sqrt{64}=8$, scores become $2,1,0$ and weights are $0.67, 0.24, 0.09$: a soft mixture that still prefers the best match while keeping alternatives trainable. Sensitivity runs the other way too: if trained queries and keys grow large in norm, attention re-sharpens toward hard routing, which can be desirable for copying tasks but risks brittle behaviour where one token dominates and context is effectively discarded. Monitoring attention entropy per head during evaluation is a cheap diagnostic: near-zero entropy everywhere suggests over-sharpening, near-maximum entropy suggests heads that never learned to select.

### Edge cases and failure analysis
Attention weights are not explanations: a high weight shows where information could flow, not that it caused the output, since value vectors and downstream layers mediate the effect; ablation, not weight inspection, tests importance. Softmax forces weights to sum to one, so a query with no relevant key must still attend somewhere, smearing irrelevant content into the representation — attention-sink behaviour, where early tokens absorb surplus weight, is one learned workaround. Quadratic cost in sequence length remains the hard constraint, and approximations such as sliding-window or sparse attention trade exactness for reach. Padding and masking bugs are a perennial silent failure, letting models attend to pad tokens or future labels and inflating offline scores. Finally, attention is content-based addressing, so duplicated or near-identical keys split weight arbitrarily, which can destabilise counting and exact-retrieval behaviour.

### Decision rules
Use attention when relationships between positions are content-dependent and long-range; prefer convolution or recurrence when locality or streaming dominates. Always scale by $\sqrt{d_k}$, verify masks with a unit test that future-token changes cannot alter earlier outputs, and check attention entropy when debugging quality. For serving, budget KV-cache memory per request as $2\times\text{layers}\times n\times d_{\text{model}}$ values before promising context length or batch size. Treat interpretability claims from attention maps as hypotheses requiring ablation evidence.

### Sources
- Vaswani et al., "Attention Is All You Need": https://arxiv.org/abs/1706.03762
- Bahdanau, Cho & Bengio, "Neural Machine Translation by Jointly Learning to Align and Translate": https://arxiv.org/abs/1409.0473

## Cheat sheet
- Attn = softmax(QKᵀ/√d_k + mask)V; Q=XW_Q etc. Multi-head = parallel subspaces.
- Causal mask for decoders; cross-attention Q from decoder, K/V from encoder.
- O(n²d) prefill; KV cache makes decode O(n) per token but memory grows linearly.
- FlashAttention: exact, IO-aware, no n² materialisation.
- Attention weights ≠ explanations; verify by intervention.
