---
title: 'Token-aware, section-structured chunking in code: header inheritance, table/row units, and per-section token budgets'
group: Latest — Dec 2026 update
order: 536
---

# Token-aware, section-structured chunking in code: header inheritance, table/row units, and per-section token budgets

> Advanced RAG hybrid search · AI Engineering

## Definition

Token-aware, section-structured chunking is chunking specified as an implementable contract rather than a size range: documents are parsed into a section tree, chunk sizes are measured with the embedding model's tokenizer, every chunk inherits its full heading path into both its embedded text and its metadata, tables and code blocks are kept as intact units (row-with-header for large tables), overlap is measured in tokens, and a per-section token budget decides split, merge or parent-child treatment per document type. It is the offline half of the seed's enterprise-support stack — parse, preserve section boundaries, token-aware chunking, metadata — made precise enough to code, test and ablate. The alternative, a character-count recursive splitter, silently produces chunks that overflow the embedder's context, orphan table rows from the headers that give them meaning, and strip the section context that disambiguates identical sentences appearing in different policies.

> Evidence note: seed post by Sujan Kumar Reddy Vuyyuru, 2026-12-27 (chunk size chosen by evaluation, not universal rule); creator claims author-claimed/unverified. Hypothetical numbers labelled.

## Intuition

A chunk is the unit of retrieval, citation and permission. If the unit is wrong, every downstream stage inherits the damage: embeddings average over two topics, BM25 matches terms from the wrong section, citations point at text that does not contain the claim's context, and ACLs attach to fragments. Documents already declare their units — headings, sections, table rows, ticket resolutions — and the chunker's job is to respect that structure while fitting model budgets, not to impose a fixed window and hope. Token-awareness matters because models consume tokens, not characters: 2,000 characters of English prose, of code and of a numeric table are three very different token counts, and a splitter counting characters will overflow on exactly the dense content that matters most.

## How it works / Formal framework

- **Parse to a section tree first.** Manuals and policies parse to heading hierarchy with section paths; tickets parse to question/resolution units; specs parse to tables with headers. Chunking operates on tree nodes, never on raw text streams. Preserve document type, version, effective dates and ACLs as node metadata from the start.
- **Header inheritance.** Each chunk's embedded text is prefixed with its heading path (for example, "Refunds > EU policy > Exceptions") and the same path is stored in metadata for filtering and citation display. Identical sentences in different sections embed differently, retrieve correctly and cite precisely. Count inherited tokens inside the budget.
- **Table/row and code units.** Never split a table row from its header: small tables chunk whole; large tables chunk as row groups each carrying the header row and table title. Code blocks, formulas and lists stay intact or split at item boundaries. A row without headers is numbers without meaning, and no reranker recovers it.
- **Per-section token budgets.** Section under budget becomes one chunk; over budget splits at sub-headings then paragraph boundaries with token-measured overlap; tiny sections merge with siblings under the same parent, never across authority, version or ACL boundaries. Budgets differ by document type — policy sections, ticket resolutions and spec tables have different natural units — and parent-child retrieval (embed child, return parent) is the escape hatch when precision and context conflict.
- **Tokenizer-accurate sizing and identifier preservation.** Size with the embedder's tokenizer, verify no chunk exceeds model context after inheritance, and keep the BM25 analyzer preserving error codes, SKUs and policy numbers as single tokens at index and query time — chunking and analysis are one contract for hybrid search.
- **Ablate per document type and query slice.** There is no universal chunk size; choose budgets by evaluating Recall@k and citation support per document type and query class (identifier, paraphrase, table lookup). Remember re-chunking means re-embedding and re-indexing both BM25 and dense arms, so version the chunking spec and migrate deliberately.

$$ \text{chunk tokens} = \text{heading path} + \text{unit text} + \text{overlap} \;\le\; \text{budget}(\text{doc type}) \qquad \text{never split: row from header, code block, ACL boundary} $$

Write the spec as a table — document type, unit, budget, overlap, inheritance, metadata — and test it with fixtures: a manual section, a wide table, a ticket thread, a policy with nested exceptions. If the fixtures chunk wrong, production will too, at scale and silently.

## Diagram

```text
Document -> parse -> section tree (headings, tables, ticket units)
                          |
            +-------------+--------------+----------------+
            |             |              |                |
        manual/policy   ticket       spec table       code/list
        section node    Q+A unit     row+header unit  intact unit
            |             |              |                |
            +-------------+--------------+----------------+
                          v
        Inherit heading path into text + metadata
        Tokenizer-measured budget per doc type
        Split at sub-headings / merge tiny siblings
        (never across authority, version or ACL boundary)
                          v
        Chunks -> BM25 index (identifier-preserving analyzer)
               -> dense index (embedder tokenizer verified)
               -> metadata: tier, dates, applicability, ACLs
```

## Worked example

Hypothetical numbers, labelled as such: a 40-page manual chunked by 1,000-character windows yields chunks averaging a hypothetical 380 tokens but peaking at 1,400 in table-dense sections — silently truncated by a 512-token embedder, so the truncated tail is unsearchable — and table rows retrieve without headers, producing citations users cannot verify. Re-chunked to the spec (section units, heading inheritance, row-with-header, 384-token budget for manual sections, 256 for ticket resolutions), hypothetical table-lookup Recall@10 rises from 0.52 to 0.81 and identifier Recall@10 from 0.68 to 0.85, at the cost of re-embedding the corpus once. Numbers invented; structure-respecting units and tokenizer-accurate budgets are the lesson.

## Comparisons & trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Fixed character windows | Quick prototype, homogeneous text | Overflow, orphaned rows, lost section context |
| Recursive splitter | Better boundaries, still generic | No header inheritance, no table units, char-counted |
| Section-structured spec | Manuals/policies/tickets/tables, citations matter | Parser effort per source type |
| Parent-child retrieval | Precision and context both needed | More storage, packing complexity |

## Traps

- Counting characters while models consume tokens; dense tables and code overflow first.
- Splitting table rows from headers, then blaming the reranker for unverifiable citations.
- Merging tiny sections across authority, version or ACL boundaries to hit a size target.
- Forgetting inherited heading tokens in the budget, recreating overflow.
- Changing chunking without versioning and re-indexing both hybrid arms together.

## Follow-ups

**1. How large should chunks be?** By ablation per document type and query slice, not by universal rule; start from natural units and budgets, then measure.

**2. Does header inheritance pollute embeddings?** It disambiguates more than it pollutes when paths are short; ablate with and without on section-confusable queries.

**3. Large tables that exceed any budget?** Row-group units each carrying header and title, plus table-level summary chunk for routing; numeric questions may need structured query, not retrieval.

**4. Overlap: how much, measured how?** In tokens, at paragraph boundaries, enough to preserve cross-boundary claims; overlap duplicates content, so diversity selection downstream must handle it.

**5. When is parent-child worth it?** When child precision retrieves well but answers need parent context; pay storage and packing complexity only where eval shows the gap.

## Mastery check

Write the chunking spec table for a manual + ticket + policy + spec-table corpus — unit, token budget, overlap, header inheritance, metadata — with four fixtures proving no overflow, no orphaned rows and no cross-boundary merges, plus a 20-query slice eval to choose budgets.

## Sources

- Seed post, Sujan Kumar Reddy Vuyyuru, 2026-12-27 — https://lnkd.in/p/duFyEhSJ (author-claimed/unverified)
- Ritesh Singh (slug-derived name), section/metadata-aware chunking for manuals, tickets, policies — https://www.linkedin.com/posts/ritesh-singh-3604b5b7_rag-advancedrag-agenticai-activity-7502763021220564992-T14o (author-claimed/unverified)
- Vipul Patel, custom-tokenizing BM25 preserving alphanumeric/hyphenated codes — https://www.linkedin.com/posts/vipul-patel-8aa28358_ab-ab-activity-7514744611223805952-tJHJ (author-claimed/unverified)
- Cormack, Clarke & Büttcher, Reciprocal Rank Fusion, SIGIR 2009 — https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf
