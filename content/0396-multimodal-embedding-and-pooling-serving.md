---
title: Multimodal, embedding and pooling serving
group: Latest — Dec 2026 update
order: 396
---
# Multimodal, embedding and pooling serving

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Multimodal and pooling serving extends an inference engine beyond text generation: vision/audio encoders feed embeddings into a language model, while pooling endpoints produce embeddings, classifications or reranker scores without autoregressive decode. One engine may serve chat, embedding and reranking traffic with different scheduling and SLOs per type.

## Intuition

Generation is iterative and latency-sensitive per token; embedding is one forward pass, throughput-sensitive per document; multimodal chat adds an encoder burst before prefill. Treating them as one workload with one batching policy mis-serves all three. Shared infrastructure is attractive, but scheduling, caching and capacity must be modelled per modality.

## How it works / Formal theory

Vision-language models encode images into patch embeddings (often hundreds to thousands of tokens per image), projected into the LLM's embedding space and interleaved with text tokens. Encoder outputs can be cached by image hash — the multimodal analogue of prefix caching — since the same image may be queried repeatedly. Audio similarly becomes encoder frames/tokens; video multiplies frame count and token budget.

Pooling models (embedding/reranker/classifier) run encoder or decoder backbones with a pooling head: mean/CLS/last-token pooling, then normalisation for cosine similarity. No KV-cache decode loop; batching is by total tokens, padding efficiency dominates. Rerankers score query-document pairs with cross-attention, cost scaling with pairs x sequence length.

```text
image_tokens ~= (height/patch) x (width/patch) x tokens_per_patch_after_merging
embedding_throughput = docs/s at token budget; cost/doc = GPU_seconds / docs
rerank_cost = pairs x seq_len^2 attention term (cross-encoder)
effective_batch_efficiency = real_tokens / padded_tokens
```

Sort/group by length to cut padding waste. Separate pools or priority classes prevent bulk embedding jobs (backfilling a corpus) from destroying chat TTFT.

## Diagram

```text
+--------------------------------------------------------------------+
| Multimodal, embedding and pooling serving                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Count image/audio tokens in prefill and KV budgets              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Pooling = single forward pass                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Separate bulk embedding from interactive chat capacity          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Cache encoder outputs by content hash + preprocessing version   |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: support product with chat (multimodal, screenshots), retrieval embeddings (10M docs backfill, then 50k/day updates) and reranking top-50 per query. A screenshot at high resolution yields ~1,500 image tokens, so a "short" chat prompt is really 2k tokens of prefill — TTFT budgeting must count image tokens. Embedding backfill at a hypothetical 3,000 docs/s/GPU finishes 10M docs in ~1 GPU-hour... realistically longer with chunking overhead; running it on chat replicas would saturate prefill and breach TTFT, so backfill goes to a separate batch pool or off-peak quota. Reranking 50 pairs x 512 tokens per query costs roughly one short prefill; at 200 queries/s that is a dedicated capacity line, not a rounding error.

## Comparisons & trade-offs

| Workload | Bottleneck | Batching unit | Cache | SLO shape |
|---|---|---|---|---|
| Text generation | Decode bandwidth, KV | Sequences + token budget | Prefix KV | TTFT + ITL |
| Multimodal chat | Encoder + prefill tokens | Requests, image tokens | Encoder output, prefix KV | TTFT dominated |
| Embeddings | Forward-pass compute, padding | Total tokens | Document hash dedup | Throughput, cost/doc |
| Reranking | Cross-encoder pairs | Pairs x length | Query/doc features limited | Added retrieval latency |
| Classification/pooling | Forward pass | Sequences | Input hash | Latency p95 |

## Failure modes & traps

- Counting only text tokens in TTFT/capacity models while images add thousands of tokens.
- Bulk embedding backfill sharing replicas with interactive chat, breaching TTFT for hours.
- Padding waste from unsorted document lengths halving embedding throughput.
- Encoder cache keyed without preprocessing version (resize/crop changes embeddings silently).
- Reranker latency unbudgeted in retrieval SLO; top-k growth quietly multiplies cost.
- Mixing embedding model versions in one index; vectors from different models are incomparable — version the index and re-embed.

## Interview follow-ups

**Q1. Same engine for chat and embeddings?** Model answer: same platform, separate pools/priorities. Scheduling, batching and SLOs differ; bulk pooling work must not starve interactive decode.

**Q2. How do image tokens affect capacity?** Model answer: they consume prefill compute and KV like text tokens; model prompt length as text+image tokens, cache encoder outputs by image hash.

**Q3. Embedding throughput optimisation?** Model answer: length-grouped batching, token-budget batches, FP8/quantisation where quality allows, dedup by content hash, async backfill quotas.

**Q4. Reranker placement?** Model answer: after first-stage retrieval, top-k sized by latency budget; batch pairs, cap document length, measure quality gain per added ms.

**Q5. Model upgrade for embeddings?** Model answer: new index version, dual-write/re-embed, evaluate retrieval quality, cut over atomically; never mix vector spaces.

## Deep dive — derivations, edge cases and decision rules

Pooling workloads invert the usual LLM serving shape: there is no autoregressive decode, so cost is one prefill-like forward pass whose output is a fixed-size vector, and throughput is governed by total input tokens rather than by steps. For a transformer encoder or decoder used as an embedder, attention cost grows quadratically with sequence length while projection cost grows linearly, so padding waste and length bucketing dominate efficiency at short lengths. Multimodal inputs add a token-multiplier: an image becomes a grid of patch tokens, often hundreds to thousands, so a request that looks short in characters can be long in compute. The serving unit to budget is therefore tokens per second at a stated length distribution, not requests per second.

$$T_{\mathrm{forward}}\approx L\left(c_1 S d^2 + c_2 S^2 d\right),\qquad \mathrm{padding\ waste}=1-\frac{\sum_i S_i}{B\,S_{\max}}$$

Mean pooling, last-token pooling and CLS pooling also impose different correctness constraints: causal models need the final token to have seen the whole input, bidirectional encoders can average, and mixing the two conventions between indexing and query time silently destroys retrieval quality. Embedding dimensionality trades index memory against recall; storing $N$ vectors of dimension $d$ in FP16 costs $2Nd$ bytes before index overhead, and quantising to int8 or binary codes cuts memory while shifting the recall curve. Rerankers are cross-encoders, so their cost multiplies by candidate count and cannot reuse document embeddings.

**Second hypothetical (distinct from the worked example).** Suppose a catalogue search service embeds 40 queries per second, each query carrying one product image at 784 image tokens plus 30 text tokens, and reranks 30 candidates of 220 tokens each. Query embedding alone consumes $40\times814\approx32{,}600$ tokens/s of forward compute, while reranking consumes $40\times30\times220=264{,}000$ tokens/s, eight times more, despite reranking being described as a small post-processing step. Sensitivity: halving image resolution quarters patch tokens to about 196, cutting embedding load by roughly 70% but possibly losing fine print legibility; cutting candidates from 30 to 10 reduces rerank cost by two-thirds with usually modest recall loss; batching queries by similar length removes padding waste that, with $S_{\max}$ three times the mean, would otherwise waste about two-thirds of every batch.

Edge cases are dominated by silent quality failures rather than crashes. Truncating long documents at the token limit discards the tail where specifications or prices may live, so chunking strategy is a relevance decision, not a preprocessing detail. Normalisation must match the index metric: cosine similarity on unnormalised vectors, or dot product after normalisation during training, produces plausible but wrong rankings. Model version skew between document embeddings and query embeddings is catastrophic yet invisible in latency dashboards, so index generations must be versioned and swapped atomically. Image preprocessing differences, colour space, aspect-ratio handling and tile overlap similarly shift embeddings without any error. Finally, pooling endpoints are easy to abuse for bulk scraping because one request can carry many inputs; per-request input caps and token-based rate limits are required.

Decision rules with thresholds:

- If padding waste exceeds about 25%, then sort or bucket by length and use token-based batching before adding GPUs.
- If reranking consumes more than half of retrieval compute, then reduce candidate count, distil the reranker, or cache candidate scores for repeated queries.
- If image tokens exceed roughly 70% of multimodal prefill, then evaluate resolution caps or patch merging against task accuracy, not latency alone.
- If embedding model or preprocessing changes, then re-embed the corpus into a new index generation; never mix generations in one index.
- If bulk backfill shares replicas with online queries, then enforce a token quota so backfill cannot breach online p95 latency.

### Sources

- [Learning Transferable Visual Models From Natural Language Supervision (CLIP)](https://arxiv.org/abs/2103.00020)
- [Sigmoid Loss for Language Image Pre-Training (SigLIP)](https://arxiv.org/abs/2303.15343)

## Cheat sheet

- Count image/audio tokens in prefill and KV budgets.
- Pooling = single forward pass; batch by tokens, group by length.
- Separate bulk embedding from interactive chat capacity.
- Cache encoder outputs by content hash + preprocessing version.
- Rerank cost scales with pairs; budget it in retrieval latency.
- Version embedding indexes; vectors are model-specific.

Preprocessing is part of the model contract: image resize/crop policy, audio sample rate and chunking, document chunk size and overlap for embeddings, and text normalisation all change outputs as surely as weights do. Version preprocessing alongside model weights, include it in cache keys and index metadata, and test the full pipeline — not just the model — when either changes. Many "model regressions" in multimodal and retrieval systems trace back to a silent preprocessing change: a different image resolution altering token counts and OCR quality, or a chunking change splitting tables that embeddings previously captured whole. Golden-set tests with fixed raw inputs, run through the exact production preprocessing path, catch these before users do. Capacity reviews should likewise use post-preprocessing token counts, since that is what the GPU actually processes.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
