---
title: Chunking strategies (fixed, semantic, structure-aware, parent–child)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 52
---
# Chunking strategies (fixed, semantic, structure-aware, parent–child)

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
Chunking splits documents into retrievable units for embedding and context assembly. Strategies include fixed-size windows with overlap, semantic chunking at topic boundaries, structure-aware splitting along headings, sections, tables, and code blocks, and parent–child schemes where small child chunks are matched for retrieval but larger parent context is returned to the model.

## Intuition
Chunking decides the size of the index cards in your library. Cards too large contain five topics, so every search matches everything and the model must find the needle inside the card. Cards too small contain half a sentence whose meaning depends on the previous card. Good chunking makes each card answer one question completely, with enough surrounding context to interpret it.

## How it works / Formal theory
Fixed-size chunking (for example 512 tokens, 10–20% overlap) is simple and predictable but cuts mid-argument and mid-table. Recursive/structure-aware splitting tries separators in order — headings, paragraphs, sentences — keeping semantic units intact under a size cap. Semantic chunking embeds sentences and cuts where similarity between adjacent sentences drops, adapting to topic shifts at extra compute cost. Parent–child indexing embeds small children (128–256 tokens) for precise matching, then returns the parent section (1,000+ tokens) for generation context, decoupling retrieval precision from context completeness. Contextual enrichment prepends document title, section path, or a generated situating sentence to each chunk before embedding.

```
chunk budget: retrieval unit 128-512 tokens; generation context per hit 500-1500 tokens
overlap 10-20% reduces boundary loss at proportional index growth
evaluate: recall@k and answer accuracy across chunk sizes 256/512/1024 on labelled queries
```

Optimal size depends on document type and question type: factoid lookup favours small chunks, procedure or reasoning questions favour larger ones. Tables and code need structure-preserving handling — a table split by rows without its header is unusable.

## Diagram

```text
+------------------------------+
| Document                     |
+------------------------------+
                |
                v
+- [Fixed-size chunks]
+- [Semantic boundaries]
+- [Structure-aware sections]
`- [Parent-child: small-to-large]
```

## Worked example
Hypothetical: policy PDFs chunked at fixed 1,000 tokens give recall@5 of 0.74; the gold clause is diluted by neighbouring topics. Structure-aware chunking by heading with a 600-token cap, plus section-path prefix ("Refunds > Eligibility > Exceptions"), lifts recall@5 to 0.86. Parent–child on top — match 200-token children, return the full section — raises answer accuracy a further 4 points because conditions and exceptions travel with the matched clause. Index size grows about 35%, an acceptable price measured against accuracy.

## Comparisons & trade-offs
| Strategy | Strength | Weakness |
|---|---|---|
| Fixed + overlap | Simple, uniform | Cuts meaning, table damage |
| Recursive/structure-aware | Respects document logic | Needs parsed structure |
| Semantic | Adapts to topic shifts | Compute cost, threshold tuning |
| Parent–child | Precise match, full context | More storage, assembly logic |
| Sentence-window | Fine matching, window return | Many small vectors |
| Whole-document | No boundary loss | Dilution, context cost |

## Failure modes & traps
- Chunk size chosen by habit (512) with no eval across sizes.
- Tables, lists, and code shredded by naive text splitting.
- Overlap so large the index bloats and duplicates dominate top-k.
- Chunks stripped of title/section context, so "the limit is 30 days" is uninterpretable.
- Headers/footers and boilerplate embedded as if content.
- Duplicate chunks from overlapping windows crowding out diverse evidence.
- Chunking tuned for retrieval recall but never checked for answer accuracy.

## Practical playbook
Start structure-aware: parse headings, sections, tables, and lists, then split oversized sections recursively with modest overlap. Attach metadata to every chunk — document ID, title, section path, version, effective date, permissions — because retrieval filters and citations depend on it. Add contextual prefixes where chunks are ambiguous alone. Evaluate chunking as an experiment: hold queries and embedding model fixed, vary strategy and size, and compare recall@k plus end answer quality; expect the optimum to differ by corpus, so re-run when document types change. Inspect failures manually: read the top chunks for missed queries and classify whether the gold text was split, diluted, or absent. Keep chunk IDs stable across re-indexing where possible so citations and feedback labels survive rebuilds.

For mixed corpora, apply per-type policies: contracts by clause, manuals by procedure step, tickets as whole units, code by function. A single global chunker is a compromise that serves every type poorly; a small registry of chunkers keyed by document type is manageable and measurably better.

One more consideration is citation granularity: chunks define the smallest citable unit, so oversized chunks produce citations that point at a page of text rather than the supporting sentence, weakening verifiability. If citations matter, favour chunks aligned to single claims or clauses and store character offsets into the source so the UI can highlight exact spans. This interacts with parent–child design: match and cite the child, show the parent for context. Deciding citation needs early prevents re-chunking the whole corpus later when audit requirements arrive.

## Interview follow-ups
**Q1: How do you pick chunk size?** Experiment on labelled queries across sizes, measuring recall@k and answer accuracy; document and question type decide.
**Q2: Parent–child — why?** Small children match precisely; parents supply complete context including conditions and exceptions.
**Q3: Overlap purpose and cost?** Prevents boundary loss; costs index size and duplicate hits, so keep 10–20% and dedupe at retrieval.
**Q4: Tables in PDFs?** Parse structure, keep header with rows, consider markdown/HTML representation; never fixed-split through a table blindly.
**Q5: Semantic chunking worth it?** When documents lack structure and topic shifts are sharp; otherwise structure-aware is cheaper and predictable.

## Deep dive — derivations, edge cases and decision rules

### The dilution–fragmentation trade-off, made quantitative

Chunking is an optimisation over two opposing error terms. Model a chunk of length $L$ tokens containing one relevant passage of length $r$ surrounded by unrelated material. Under mean-pooling intuition, the chunk embedding is roughly a weighted average, so the relevant signal's share scales like $r/L$ and cosine similarity to a matching query falls as $L$ grows — dilution. Cutting $L$ down reverses the problem: once $L < r$, no single chunk contains the complete answer, conditions detach from conclusions, and retrieval must luckily surface several fragments — fragmentation. If we write expected answer quality crudely as the product of retrieval probability and completeness probability, both functions of $L$, the optimum sits where the marginal dilution loss equals the marginal fragmentation gain:

$$Q(L) \approx P_{\text{retrieve}}(L)\times P_{\text{complete}}(L), \qquad \frac{d}{dL}\log Q = \frac{P'_{\text{retrieve}}}{P_{\text{retrieve}}} + \frac{P'_{\text{complete}}}{P_{\text{complete}}} = 0$$

Parent–child indexing is best understood as refusing this trade-off: children optimise $P_{\text{retrieve}}$ at small $L$, parents optimise $P_{\text{complete}}$ at large $L$, and the join between them is a stored pointer rather than a compromise length. Overlap plays a related role. With window $L$ and overlap fraction $f$, the index grows by a factor $1/(1-f)$, so 20% overlap costs 25% more chunks; in exchange, any answer span shorter than $fL$ is guaranteed to appear whole in at least one chunk regardless of where boundaries fall.

Semantic chunking replaces fixed geometry with a similarity threshold: embed consecutive sentences $s_i, s_{i+1}$, cut where $\cos(s_i,s_{i+1})$ falls below a percentile of the document's own distribution. Using a per-document percentile rather than an absolute threshold matters because embedding anisotropy shifts absolute cosines between genres; a legal contract and a chat transcript have different baselines, and a fixed 0.5 cut would shred one and never cut the other.

### Sensitivity analysis (hypothetical)

Hypothetically, take 300 labelled questions over operations manuals and sweep chunk length with structure-aware splitting. At 128 tokens, recall@5 is 0.88 but answer accuracy only 0.71, because steps are retrieved without their preconditions. At 256 tokens, recall@5 is 0.90 and accuracy 0.79. At 512, recall slips to 0.86 while accuracy peaks at 0.81. At 1,024, recall falls to 0.78 and accuracy to 0.76 as dilution dominates. Parent–child with 192-token children returning 900-token parents reaches recall@5 of 0.91 and accuracy 0.85, at roughly 1.6× the index size and about 2.2× the context tokens per query. The sensitivity point is that recall and accuracy peak at different lengths, so a team tuning on recall alone would ship 256-token chunks and leave four accuracy points unclaimed; the context-token cost of parents, meanwhile, is the real budget to negotiate, not index size.

### Edge cases and failure analysis

Tables break every text-first strategy: a row chunked away from its header ("Q3 | 4.2 | 3.9") is numerically meaningless, and column-wise reading order from PDF extraction can interleave cells from adjacent columns into fluent nonsense. Code has the opposite geometry — a function is a natural unit, but its meaning depends on imports and callers outside the chunk, so signature-plus-docstring prefixes matter more than size. Dialogue and tickets invert the usual assumption: the question and answer must stay together even though a topic boundary detector wants to split between speakers. Lists with a shared stem ("The following are excluded:") orphan their items when split. Very short documents should not be chunked at all, yet pipelines that always split will fragment a 200-token memo into pieces weaker than the whole. At the other extreme, boilerplate repeated on every page — headers, disclaimers, navigation — creates hundreds of near-identical chunks that dominate similarity search for generic queries unless stripped before splitting.

### Decision rules

- Start structure-aware with a cap near 512 tokens; only add semantic chunking where documents genuinely lack headings and an eval shows it winning.
- Size overlap from the longest must-not-split span, $f \geq r_{\max}/L$, and cap it near 20% to bound index growth and duplicate hits.
- Adopt parent–child when accuracy peaks at a larger length than recall, or when answers need conditions and exceptions attached.
- Give tables, code and tickets their own chunkers keyed by document type; a single global splitter is a known compromise, not a default to defend.
- Prefix every chunk with title and section path before embedding, and store character offsets so citations can highlight exact spans.
- Re-run the length sweep whenever the embedding model or document mix changes; yesterday's optimum is not transferable evidence.

### Sources

- Chen et al., "Dense X Retrieval: What Retrieval Granularity Should We Use?" — https://arxiv.org/abs/2312.06648
- Anthropic, "Introducing Contextual Retrieval" — https://www.anthropic.com/news/contextual-retrieval

## Cheat sheet
- Retrieval unit 128–512 tokens; return larger parent for context.
- Structure-aware first; fixed-size as fallback; overlap 10–20%.
- Prefix title/section path; attach version/date/permission metadata.
- Evaluate sizes on labelled queries: recall@k and answer quality.
- Per-document-type chunking policies beat one global rule.
