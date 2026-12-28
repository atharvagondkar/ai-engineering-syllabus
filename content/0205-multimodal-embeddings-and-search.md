---
title: Multimodal embeddings and search
group: TRACK C — AI Engineering (builder track)
order: 205
---
# Multimodal embeddings and search

> C11. Multimodal and voice engineering [P1/L2, build-lite L3]

## Definition

Multimodal embeddings map different modalities — text, images, audio, video frames, documents — into a shared vector space where semantic similarity is measured by distance, typically cosine similarity. Multimodal search uses that space for cross-modal retrieval: text query to images, image query to products, screenshot to documentation, audio clip to transcripts. CLIP-style contrastive models are the canonical example; newer models embed interleaved image-text and longer documents.

## Intuition

A text embedding answers "what does this mean?"; a multimodal embedding answers "what does this mean, whatever form it arrived in?" A photo of a red running shoe and the phrase "red running shoes" land near each other, so one index serves both. The catch: the shared space captures broad semantics well but fine detail — exact text in an image, counts, small differences between similar products — poorly, which is why production systems rerank and combine signals.

## How it works / Formal theory

Contrastive training (CLIP and successors) pulls matched image-text pairs together and pushes unmatched pairs apart in a joint space, usually with normalised vectors so cosine similarity is a dot product:

```
sim(a, b) = (a · b) / (||a|| ||b||)
retrieve: top-k by sim(query_vector, index_vectors)  # ANN index: HNSW/IVF
```

System design around the embedding: chunk documents into pages/regions, embed images at sensible resolution, store metadata for filtering (tenant, date, type), and use approximate nearest neighbour indexes for scale. Hybrid retrieval combines vector similarity with keyword/BM25 over OCR text and metadata, then a reranker (cross-encoder or VLM) re-scores the top candidates with full attention to the query. For document search, page-image embeddings (ColPali-style late interaction) can outperform OCR-then-embed because layout and visuals survive.

Evaluation uses retrieval metrics — recall@k, MRR, nDCG — on labelled query sets per modality pair (text→image, image→image, text→document page), plus downstream task success. Watch embedding-model versioning: changing models requires re-embedding the corpus; mixing vectors from two models in one index is meaningless.

## Diagram

```text
  text ----+--> [multimodal embedding model] --> one vector space
  image ---+            |                         |        |
  audio ---+            v                         v        v
                   text query              image results  audio
  cross-modal search: query in one modality, retrieve in another
  check: alignment quality per modality pair, not just text-text
```

## Worked example

Hypothetical: a marketplace lets shoppers search by photo. A user uploads a picture of a chair; the image is embedded and matched against 2 million product images. Raw top-10 recall of "same or near-identical product" is 71% in offline tests; failures are lookalike chairs in different colours/materials. Adding metadata filters (category predicted by a classifier), colour extraction, and a VLM reranker over the top 50 lifts precision@10 from 58% to 84% at +180ms latency. Text search shares the same index: "mid-century walnut chair" retrieves product images directly, and hybrid BM25 over titles catches brand/model strings embeddings blur. The team tracks recall@50 (candidate generation) separately from precision@10 (reranking) so regressions are attributable.

Index engineering choices follow from scale and update patterns. HNSW indexes give fast approximate search with good recall but are memory-heavy and awkward to update continuously; IVF-style partitioning suits very large static corpora; product quantisation compresses vectors at some recall cost. Multimodal corpora add a wrinkle: images, pages and audio segments have different embedding distributions, so per-modality normalisation and separate indexes with score calibration sometimes beat one mixed index. Deduplication matters commercially too — near-duplicate product images or document pages crowding the top-k waste reranker budget and user attention, so clustering or maximal-marginal-relevance diversification improves perceived quality. Finally, embedding drift monitoring — tracking similarity distributions and retrieval overlap week over week — catches silent corpus or model changes before users report that search 'feels worse'.

## Comparisons & trade-offs

| Approach | Strength | Weakness |
|---|---|---|
| Joint multimodal embedding | One index, cross-modal queries | Fine detail, exact text, counting weak |
| OCR/caption then text embedding | Strong on text-heavy docs; cheap | Loses visual layout; caption errors |
| Late-interaction page embeddings | Layout-aware document retrieval | Larger index, higher compute |
| Hybrid vector + BM25 | Semantics plus exact terms | Two systems to tune and fuse |
| VLM reranking top-k | Best precision on shortlist | Latency/cost per query |
| Metadata/classifier filters | Hard constraints honoured | Classifier errors exclude results |

## Failure modes & traps

- **Fine-grained blindness:** near-duplicate products differing in one detail embed almost identically; rerank or use attribute extraction.
- **Text-in-image ignored:** screenshots and documents whose meaning is textual retrieve poorly without OCR hybrid.
- **Modality gap:** image and text vectors occupy slightly different regions, biasing cross-modal scores; calibrate thresholds per query type.
- **Stale/mixed embeddings:** corpus embedded with model v1, queries with v2 — silent quality collapse. Version and re-embed.
- **No ACL filtering:** multimodal index leaks other tenants' images/documents just like text RAG; filter in-query.
- **Evaluating only text→text:** the cross-modal pairs users actually use go unmeasured.

## Interview follow-ups

1. **How does CLIP-style training create a shared space?** Contrastive loss on matched image-text pairs: maximise similarity for true pairs, minimise for in-batch negatives, yielding comparable vectors across modalities.
2. **Why hybrid with BM25/OCR?** Embeddings blur exact strings — SKUs, names, numbers; keyword search nails them. Fuse scores, then rerank.
3. **How do you handle document pages?** Page-image or late-interaction embeddings to preserve layout, or OCR+layout-aware chunking; evaluate on page-level recall.
4. **What breaks when you upgrade the embedding model?** All stored vectors become incomparable; plan full re-embedding, dual-index migration and eval gates.
5. **How do you measure quality?** Recall@k for candidate generation, precision/nDCG after reranking, per modality pair, plus downstream conversion/task success.

## Deep dive — derivations, edge cases and decision rules

Contrastive training optimises a classification problem in disguise: given a batch of $N$ matched image–text pairs, the model must pick each image's true caption from $N$ candidates, minimising cross-entropy over similarity scores scaled by a learned temperature $\tau$. Larger batches supply harder negatives and sharper alignment, which is why these models are trained with enormous batch sizes. The geometry that emerges has a known quirk, the modality gap: image and text embeddings occupy offset cones in the shared space, so raw cosine values are not comparable across query types — a text-to-image score of $0.28$ may be excellent while an image-to-image $0.28$ is weak. Thresholds must therefore be calibrated per modality pair, ideally as percentiles of a validation score distribution. Retrieval quality then decomposes into candidate generation and ranking: recall@$k$ bounds everything downstream, because a reranker cannot promote a document the first stage never fetched, while precision at the top determines what users see. Index choice trades memory against recall — graph indexes keep vectors in RAM for speed, quantised indexes compress each vector to a few bytes at some recall cost.

$$
\mathcal{L} = -\frac{1}{N}\sum_{i=1}^{N} \log \frac{\exp(\text{sim}(x_i, y_i)/\tau)}{\sum_{j=1}^{N} \exp(\text{sim}(x_i, y_j)/\tau)}
$$

Suppose a hypothetical home-improvement retailer indexes 4.5 million product images plus manuals as page images, each embedded at 768 dimensions in float16. Raw vectors occupy $4.5\text{M} \times 768 \times 2 \approx 6.9$ GB before index overhead — feasible in memory, but a graph index with links can double or triple that. Offline evaluation shows text-to-image recall@50 of $88\%$ and precision@10 of $64\%$; adding a cross-encoder reranker over the top 50 lifts precision@10 to $81\%$ at 140ms extra latency, while recall stays capped at $88\%$. Sensitivity check: if catalogue growth to 18 million items forces product quantisation at 64 bytes per vector, memory falls to about 1.15 GB but recall@50 typically drops several points, say to $83\%$; the reranker then polishes a weaker candidate set and precision@10 gains shrink accordingly. The decision is thus coupled — compression savings must be weighed against the recall ceiling they impose on every downstream improvement.

Fine detail is where shared embeddings systematically mislead. Counting ("three chairs"), negation ("dress without sleeves"), spatial relations and small text on packaging are weakly encoded, so queries depending on them retrieve semantically adjacent but wrong items. Near-duplicates — the same shoe in six colourways — cluster tightly, and without diversification the top ten becomes one product repeated. Screenshots and scanned pages whose meaning is textual need OCR or page-level late-interaction embeddings, not a single global image vector. Embedding model upgrades invalidate the index wholesale; mixing versions silently corrupts similarity. Access control must filter inside the search, since post-filtering a top-$k$ can return empty or leak existence through result counts.

Adopt measurable rules. If recall@50 for a modality pair falls below the product's target, then fix candidate generation — better embeddings, hybrid keyword fusion, larger $k$ — before tuning the reranker. If top results are near-duplicates, then apply diversification or per-product caps so the shortlist spans distinct options. If queries contain SKUs, model numbers or exact names, then route them through keyword search fused with vector scores, never vectors alone. If the embedding model version changes, then re-embed the full corpus and dual-run indexes until the new one wins on labelled queries. If a similarity threshold gates auto-actions such as duplicate detection, then calibrate it per modality pair on validation data and re-check quarterly for drift.

Freshness belongs in the ranking conversation as well: newly added items with no interaction history need an exploration allowance, or the index quietly freezes around whatever was popular when it was built.

### Sources

- [Radford et al., Learning Transferable Visual Models From Natural Language Supervision (CLIP)](https://arxiv.org/abs/2103.00020)
- [Faysse et al., ColPali: Efficient Document Retrieval with Vision Language Models](https://arxiv.org/abs/2407.01449)

## Cheat sheet

- Shared vector space; cosine similarity; ANN index (HNSW/IVF) for scale.
- Embeddings capture semantics, blur fine detail and exact text — hybrid + rerank.
- Filter by metadata/ACL in-query; version embeddings, re-embed on model change.
- Evaluate recall@k and precision separately, per modality pair.
- Document pages: layout-aware/page embeddings or OCR hybrid.
