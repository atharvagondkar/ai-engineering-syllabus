---
title: 'Chunking benchmark comparability: token-level IoU, equal context budgets, document-type matrix and a reproducibility manifest'
group: Latest — Dec 2026 update
order: 544
---
# Chunking benchmark comparability: token-level IoU, equal context budgets, document-type matrix and a reproducibility manifest

> RAG chunking experiments · AI Engineering

## Definition

A chunking benchmark is comparable only when every strategy is scored on the same questions, the same embedding model, the same retriever and reranker settings, and — the condition most often violated — the same total context-token budget delivered to the generator. Fixed top-k is not equal budget: top-2 of 512-token recursive chunks delivers roughly 1,024 tokens of evidence, while top-2 of 43-token semantic fragments delivers roughly 86 tokens, so the comparison measures evidence volume, not boundary quality. Comparability also requires token-level scoring of what was retrieved against the exact relevant span, because document-level relevance cannot see chunking at all: two chunkers that both retrieve "the right document" can deliver the rule with its exception, or the rule alone.

> Evidence note: seed post by Jisan Jamal, 2026-12-28, https://lnkd.in/p/d7hghCBd — an experiment in progress (7 strategies: fixed, recursive, token/word, markdown-header, parent-child, contextual enrichment, semantic; LangChain splitters in Node/TypeScript; Ollama + Llama 3 + nomic embeddings; HR policy corpus; top-2 cosine) with **no results yet**. Nothing in this lesson is a result from that experiment; it is the benchmark design the seed proposes as its next step, built from primary sources. Numbers from LinkedIn posts below are author claims from search-verified snippets, not independently replicated; sample sizes are kept attached. Primary sources: Chroma's chunking evaluation report, NVIDIA's chunking-strategy study, Anthropic's contextual retrieval post, LangChain chunking guidance, and the peer-reviewed Vectara/NAACL 2025 semantic-chunking study.

## Intuition

Chunking changes three things at once: the unit that gets embedded, the unit that gets ranked, and the unit of evidence the generator reads. A benchmark that holds only k fixed lets all three vary silently. Small chunks embed precisely and rank tightly, so recall-style metrics flatter them, but each retrieved unit carries less of the surrounding condition — the heading, the qualifier, the exception — so answer quality can fall while retrieval scores rise. Large chunks carry complete evidence but embed a diluted average of several topics, so they rank worse and waste budget on irrelevant tokens. The honest comparison fixes the resource the generator actually consumes (context tokens), scores the overlap between retrieved tokens and gold tokens, and reports the winner per document type, because a policy manual, a set of SEC filings, and academic PDFs do not share an optimal boundary strategy — NVIDIA's study found the best strategy changed across its five datasets, and even within financial documents.

## How it works / Formal framework

- **Gold spans, not gold documents.** For each evaluation question, record the exact character/token span(s) of the corpus that answer it. Chroma's report does this with LLM-generated, filtered queries tied to precise excerpts, then scores retrieved tokens against gold tokens. Without span-level labels, chunking is invisible to the metric: any chunk overlapping the right page counts as a hit whether it contains the answer or the page footer.
- **Token precision, recall, IoU.** Let $R$ be the set of retrieved tokens (union over returned chunks, deduplicated) and $G$ the gold span tokens. Token recall $|R \cap G|/|G|$ asks how much of the needed evidence arrived; token precision $|R \cap G|/|R|$ asks how much of the delivered context was needed; IoU penalises both missing evidence and wasted budget in one number. Report all three: a chunker can win recall by returning huge chunks and lose precision so badly the generator drowns.
- **Equal context budget.** Fix a budget $B$ (for example 2,000 tokens) and fill it per strategy by taking ranked chunks until the budget is exhausted, truncating or stopping by a stated rule. Report the implied k per strategy — if semantic needs ~46 chunks to fill the budget that recursive fills with ~5, that granularity fact is itself a result, and it predicts assembly cost, duplicate crowding, and lost ordering. Also report fixed-k as a secondary view, never the headline.
- **Two metric families, kept separate.** Retrieval metrics (token IoU/precision/recall, Recall@k, MRR, nDCG) diagnose the index; answer metrics (correctness against reference, faithfulness, abstention correctness) decide shipping. They rank methods differently in practice: in one author-claimed benchmark character chunking beat semantic on Recall@5 (0.980 vs 0.930) while semantic edged MRR (0.902 vs 0.900); in another, parent-document had the lowest context relevance but the highest answer similarity, because the metric penalised the extra parent context that helped the answer. A benchmark reporting only one family will crown the wrong winner for the other.
- **Document-type matrix.** Rows are document types (policy/manual, contract, FAQ, technical docs, filings, academic PDFs, code), columns are strategies, cells carry the metric plus n. The seed's plan to benchmark "by document type" is exactly right: structure-aware splitting wins on clean, consistently headed documents and collapses on mixed corpora — one author-claimed SEC-filings benchmark had section-aware chunking at NDCG 0.36 against recursive 0.80 on a mixed 10-K/10-Q corpus. A single pooled average hides the cell you actually ship.
- **Ablate the neighbours.** Embedding model, reranker, similarity threshold, and query transforms move results as much as chunking. Anthropic's ablation is the template: baseline retrieval failure 5.7% at top-20, 3.7% with contextual embeddings, 2.9% adding contextual BM25, 1.9% adding reranking — each step attributed separately. If you change chunker and reranker together, you have measured a bundle, not a chunker.
- **Reproducibility manifest.** Every run records: corpus snapshot hash and document-type counts; parser and version; splitter class and every parameter (size, overlap, separators, threshold type and value); embedding model and dimension; index type and distance metric; k and budget rule; reranker and threshold; generator, prompt, temperature; question set version and gold-span provenance; per-strategy chunk count and chunk-size distribution (mean, median, p10/p90); latency and index size; cost of indexing (including any per-chunk LLM calls). Chunk-size distribution is not decoration — a mean of 43 tokens is the diagnosis when semantic chunking loses.

$$ \text{token precision} = \frac{|R \cap G|}{|R|} \qquad \text{token recall} = \frac{|R \cap G|}{|G|} \qquad \text{IoU} = \frac{|R \cap G|}{|R \cup G|} $$

$$ \text{budget fill: } \sum_{i=1}^{k_s} |c_i| \le B \text{ for every strategy } s, \quad k_s \text{ reported, not fixed} $$

## Diagram

```text
Same questions + gold spans, same embeddings, same retriever/reranker
                              |
        +---------------------+---------------------+
        |                     |                     |
   fixed / recursive     semantic / structure   parent-child / contextual
   ~512 tok chunks       ~43 tok fragments      child rank, parent read
        |                     |                     |
   fill budget B=2000    fill budget B=2000     fill budget B=2000
   k ~ 4-5 chunks        k ~ 46 chunks          k reported per arm
        +---------------------+---------------------+
                              |
        token precision / recall / IoU  +  answer correctness/faithfulness
                              |
              reported per document type (matrix), n attached
              manifest: corpus hash, params, size distribution, cost
```

## Worked example

Hypothetical worked example (illustrative numbers only, mechanism real): an HR-policy question whose gold span is 180 tokens — the remote-work rule plus its "after 6 months" qualifier. Recursive 512-token chunking returns, under a 2,000-token budget, 4 chunks totalling 1,980 tokens containing all 180 gold tokens: token recall 1.00, precision 180/1980 ≈ 0.09, IoU ≈ 0.09. Semantic chunking averaging 45 tokens needs 44 chunks to fill the same budget; suppose it retrieves 150 of the 180 gold tokens (the qualifier fragment ranked below the cut) inside 1,970 delivered tokens: recall 0.83, precision ≈ 0.08, IoU ≈ 0.08 — and the answer is wrong on eligibility despite similar IoU, which is why answer correctness is scored alongside. Now score the same arms at fixed top-2: recursive delivers ~1,024 tokens including the full rule; semantic delivers ~90 tokens, missing the qualifier entirely. Top-2 declares recursive the winner by construction — it gave one arm eleven times the evidence. The equal-budget view is the fair fight, and it still exposes semantic's real costs: 44 fragments to assemble, order, and deduplicate, with duplicate crowding risk. Compare with author-claimed evidence: one 7-strategy benchmark on 50 academic papers at ~2,000 context tokens per question reported recursive (512) at 69% answer accuracy and semantic at 54%, with semantic chunks averaging ~43 tokens — but only 30 synthetic questions, so treat the gap as a hypothesis about fragmentation, not a law.

## Failure modes

- Fixed top-k across strategies with wildly different chunk sizes — measures evidence volume, not boundary quality; the seed's top-2 cosine design has this flaw until budgets are equalised.
- Document- or page-level gold labels, which cannot see chunking; page-level pooling can also inflate recall when labels are page-level but the index is chunk-level.
- Reporting retrieval metrics only, so tiny fragments win recall while answers lose their qualifiers; or answer metrics only, so you cannot diagnose whether retrieval or generation failed.
- Pooling document types into one average, hiding that structure-aware splitting collapses on inconsistently headed corpora while winning on clean ones.
- Changing chunker, embedding, threshold, and reranker in one step and attributing the delta to chunking.
- Quoting percentages without n, dataset, or metric — small-n benchmarks (20–30 questions) and anecdotes with no eval size circulate as established results; one widely shared claim attributes Chroma's 91.9% recall to semantic chunking when Chroma's report assigns it to an LLM-based chunker, with semantic lower.
- No manifest: threshold type/value, overlap, parser version, and chunk-size distribution unrecorded, so the run cannot be reproduced or compared next quarter.

## Comparisons

Versus fixed-k leaderboards: equal-budget scoring is slightly more work (budget-fill rule, implied k, deduplication) and is the only version whose ranking means anything across chunk sizes. Versus RAGAS-only evaluation: reference-free faithfulness/context-relevance scores are useful production monitors but cannot measure token-level evidence completeness against gold spans, and context-relevance-style metrics systematically penalise parent-child expansion. Versus vendor benchmarks (NVIDIA page-level best on average at 0.648 across five datasets; Chroma recursive strong when parametrised, defaults sometimes poor): use them for priors and design templates, then run the matrix on your own corpus — NVIDIA's own per-dataset optima differed, which is the argument against importing a winner. Versus contextual enrichment as an arm: Anthropic's −49%/−67% retrieval-failure reductions are the strongest documented upgrade in this space, but it is an indexing-time LLM cost (their estimate ~$1.02 per million document tokens with prompt caching) and vendor-measured; include it as an arm with cost in the manifest, not as an assumption.

## Sources

- Jisan Jamal, 2026-12-28, https://lnkd.in/p/d7hghCBd — seed: 7-strategy chunking experiment in progress on an HR policy, top-2 cosine, **no results yet**; benchmark-by-document-type is its stated next step.
- Primary: Chroma, Evaluating Chunking Strategies for Retrieval, https://trychroma.com/research/evaluating-chunking — token-level precision/recall/IoU against exact excerpts; recursive strong when parametrised; LLM chunker highest recall (~91.9%), semantic below average in their setup; vendor report, synthetic queries.
- Primary: NVIDIA, Finding the Best Chunking Strategy for Accurate AI Responses, https://developer.nvidia.com/blog/finding-the-best-chunking-strategy-for-accurate-ai-responses/ — fixed pipeline isolating chunking; page-level best average accuracy 0.648 across five datasets, per-dataset optima differed.
- Primary: Anthropic, Contextual Retrieval, https://www.anthropic.com/engineering/contextual-retrieval — ablation 5.7% → 3.7% → 2.9% → 1.9% top-20 retrieval failure; cost estimate; vendor-measured.
- Primary: LangChain, Chunk documents for retrieval, https://docs.langchain.com/oss/python/langchain/chunking — recursive default, header metadata plus secondary split, semantic chunking experimental.
- Primary (peer-reviewed): Qu, Tu & Bao, Is Semantic Chunking Worth the Computational Cost?, Findings of NAACL 2025, https://aclanthology.org/2025.findings-naacl.114/ — semantic gains inconsistent relative to cost; embedding quality often dominates.
- Creator evidence, author claims unverified: Giulio Cornelio Grossi, 7 strategies at equal ~2,000-token budget, semantic ~43-token fragments, n=30 synthetic, https://www.linkedin.com/posts/giulio-cornelio-grossi_rag-aiengineering-llm-activity-7526237516056715264-VtFT ; faridhassani95 (slug-derived handle), MRR vs Recall@5 ranking disagreement, https://www.linkedin.com/posts/faridhassani95_llm-rag-llmengineering-activity-7492489343832461312-b-FO ; Devansh Bhatt, section-aware collapse on mixed filings, https://www.linkedin.com/posts/devanshbhatt26_github-dbhatt90financebench-rag-lab-activity-7450135857694531584-3aj2
