---
title: Vectorless / tree retrieval and grep-style agentic search
group: Latest — Dec 2026 update
order: 352
---
# Vectorless / tree retrieval and grep-style agentic search

## Definition

Vectorless retrieval answers questions over documents without embeddings or a vector index. Two main forms: **tree retrieval** (PageIndex-style), where a document is parsed into a hierarchical tree of sections/subsections with titles and summaries, and an LLM navigates the tree — reasoning about which branches likely contain the answer, descending level by level; and **grep-style agentic search**, where an agent uses literal text search (grep/ripgrep), file listing and targeted reading over a corpus on disk, iterating like a developer searching a codebase. Both replace similarity search with structure- and reasoning-guided navigation.

## Intuition

Embeddings compress text into geometry and lose exactness: part numbers, error codes, defined terms and section references are precisely the things similarity search fumbles and literal search nails. Structured documents — manuals, contracts, codebases, regulations — already carry a human-designed index: tables of contents, headings, filenames. Vectorless approaches exploit that structure and the LLM's reasoning instead of building a parallel approximate index. When the corpus is one 400-page manual rather than ten million chunks, an index may be infrastructure in search of a problem.

## How it works / Formal theory

**Tree retrieval:** parse headings into a tree; each node stores title, page range, and optionally an LLM summary. Query: present top-level nodes, model selects promising branches, expand children, repeat until leaf sections are chosen; read those sections in full and answer with page citations. Cost is a few LLM calls per query over compact node descriptions; no embedding pipeline, no index freshness problem beyond re-parsing changed documents.

**Grep-style search:** agent tools — `list_files`, `grep(pattern)`, `read_range(file, lines)` — with the model formulating literal patterns, inspecting match contexts, and refining. This is how coding agents navigate repositories, and it transfers to document corpora stored as text/markdown. Effectiveness depends on the model generating good search terms (synonyms, identifiers, stemming variants) and on match-count management: a pattern matching 10,000 lines must be narrowed before reading.

```
Tree search cost ≈ depth × branching shown per level (tokens) + leaf reading
Grep search cost ≈ rounds × (match contexts returned) ; unbounded without caps
Vector RAG cost  ≈ embedding + ANN search (ms) + top-k chunk reading
```

Determinism differs too: grep results are exact and reproducible; tree navigation is model-dependent but inspectable — you can log which branches were chosen and why.

## Diagram

```text
+--------------------------------------------------------------------+
| Vectorless / tree retrieval and grep-style agentic search          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Tree retrieval: LLM navigates heading hierarchy to leaf         |
| sections                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Grep-style: agent iterates literal search + targeted reads,     |
| like codebase navigation                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Strengths: exactness, structure, freshness, zero index          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Cap rounds/matches; widen beam against pruning errors           |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: maintenance manual, 600 pages, well-structured headings. Question: "What torque for the M8 flange bolts on the Series-4 pump, and what threadlocker?" Vector RAG retrieves chunks mentioning torque values from several pump models — near-duplicates differing only in model name, a classic confusion. Tree retrieval: top-level chapters → "Series-4 Pump" → "Assembly" → "Fastener Specifications" table read in full; answer cites the exact table row. Grep variant: `grep -n "M8" manual.md` returns 23 matches; agent narrows with `grep -n "flange"` intersection, reads 40 lines around the hit. Both avoid the wrong-model chunk entirely because navigation is constrained by structure or exact strings rather than semantic proximity.

## Comparisons & trade-offs

| Dimension | Vector RAG | Tree retrieval | Grep-style agent |
|---|---|---|---|
| Setup cost | Embedding + index pipeline | Heading parse (+summaries) | None beyond file access |
| Exact identifiers/codes | Weak | Moderate | Strong |
| Fuzzy/thematic questions | Moderate | Strong (reasoned navigation) | Weak |
| Scale | Millions of chunks | Per-document / small sets | Bounded by rounds & match volume |
| Latency | Low, constant | Several LLM calls | Variable, rounds-dependent |
| Freshness | Re-embed changed chunks | Re-parse changed docs | Always current files |
| Citations | Chunk IDs | Section/page | File + line |

## Failure modes & traps

- **Structure dependence:** scanned PDFs with broken heading extraction produce garbage trees; navigation then fails confidently. Validate parse quality per document type.
- **Branch pruning errors:** the model skips the branch containing the answer because its title is uninformative ("General provisions"). Mitigate with node summaries, wider beam (explore top-3 branches), and fallback to full-text search.
- **Grep term mismatch:** searching "termination" when the document says "cessation" returns nothing; agents must try synonym sets, and empty results should trigger reformulation, not surrender.
- **Match flooding:** common terms return thousands of hits; cap returned contexts, rank by file/section, and require pattern refinement.
- **Scale creep:** what works for 50 documents becomes slow and expensive at 50,000; recognise the crossover to indexed retrieval, possibly hybrid (grep for identifiers, vectors for concepts).

## Interview follow-ups

**Q: When do you skip the vector index?** A: Small or highly structured corpora, exact-identifier-heavy questions, rapidly changing files where index freshness is a liability, or prototypes where index infrastructure delays learning. Revisit when corpus or query volume grows.

**Q: How do you evaluate tree navigation?** A: Log chosen paths versus gold sections; measure section-level recall and answer accuracy separately, so navigation errors and reading errors are distinguishable.

**Q: Hybrid design?** A: Route by query type: identifiers/codes to grep, structured-manual questions to tree, fuzzy cross-corpus questions to vector search; merge evidence with source labels. Routing accuracy becomes a measured component.

**Q: Security considerations?** A: File-access tools need path allowlists and per-user permissions enforced in the tool layer; an agent with unrestricted grep over a shared drive is a data-exfiltration surface.

## Cheat sheet

- Tree retrieval: LLM navigates heading hierarchy to leaf sections; PageIndex-style.
- Grep-style: agent iterates literal search + targeted reads, like codebase navigation.
- Strengths: exactness, structure, freshness, zero index; weaknesses: scale, fuzzy questions, parse quality.
- Cap rounds/matches; widen beam against pruning errors; synonym reformulation on empty grep.
- Hybrid routing by query type is often the production answer.
