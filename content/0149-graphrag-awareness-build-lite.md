---
title: GraphRAG awareness/build-lite
group: TRACK C — AI Engineering (builder track)
order: 149
---
# GraphRAG awareness/build-lite

> C5. Production RAG engineering [P1/L3]

## Definition
GraphRAG augments retrieval with a knowledge graph: entities and relationships extracted from documents are stored as nodes and edges, communities of related entities are summarised, and queries retrieve through graph traversal as well as text similarity. It targets questions that plain chunk retrieval handles poorly — multi-hop reasoning across documents and global questions about themes across a whole corpus.

## Intuition
Vector retrieval finds passages similar to the question. It struggles when the answer requires connecting facts scattered across documents — “which suppliers are exposed to the factory that closed?” — or synthesising the corpus as a whole — “what are the main complaint themes this year?” A graph makes relationships explicit and traversable, and community summaries precompute the global view. The cost is an extraction pipeline whose errors become structural.

## How it works / Formal theory
Build-lite pipeline: chunk documents; use an LLM to extract entities and relationships with types and descriptions; resolve duplicates so “Acme Corp” and “Acme Corporation” merge; build the graph; detect communities with algorithms such as Leiden clustering; generate summaries per community. Query modes: local search starts from entities mentioned in the question, traverses neighbours, and combines graph facts with source chunks; global search maps the question over community summaries and reduces partial answers into a synthesis. Hybrid systems keep vector retrieval for precise passages and graph retrieval for relational context, merging both. Evaluation must cover multi-hop and global questions specifically, since standard factoid sets will not reveal graph value.

## Diagram

```text
+--------------------------+
| Documents                |
+--------------------------+
              |
              v
+--------------------------+
| Extract graph + chunks   |
+--------------------------+
              |
              v
+--------------------------+
| Local/global graph query |
+--------------------------+
              |
              v
+--------------------------+
| Community summaries      |
+--------------------------+
              |
              v
+--------------------------+
| Answer with evidence     |
+--------------------------+
```

## Worked example
Hypothetical: an investigations team indexes 20,000 company filings and news articles. Plain RAG answers single-company questions well but fails “which executives moved between companies in the same supply chain?” Entity extraction produces 140,000 entities and 390,000 relationships after deduplication; community summaries cover industry clusters. Local graph search answers multi-hop questions at 71% correctness versus 44% for vector-only, while factoid accuracy is unchanged because vector retrieval still serves those. Indexing cost is the catch: extraction over the full corpus costs several times more than embedding, and updates require graph maintenance, so the team applies GraphRAG only to the high-value investigations corpus.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| Vector RAG | Simple, cheap, strong factoids | Weak multi-hop and global synthesis | Default question answering |
| GraphRAG local search | Traverses relationships explicitly | Extraction errors, build cost | Entity-centric, multi-hop questions |
| GraphRAG global search | Corpus-wide themes and summaries | Expensive indexing, summary staleness | Analyst-style synthesis |
| Hybrid vector + graph | Best of both | Most moving parts | High-value corpora justifying cost |
| SQL/structured analytics | Exact aggregation | Needs structured data | Counts, sums, filters over tables |
| Manual knowledge graph | Curated accuracy | Slow, expensive to maintain | Small, stable domains |

## Failure modes & traps
- **Extraction errors becoming facts:** hallucinated relationships traversed confidently; keep provenance to source chunks.
- **Entity resolution failures:** duplicates fragment the graph; over-merging conflates distinct entities.
- **Stale community summaries** after corpus updates, answering from last quarter's themes.
- **Applying GraphRAG everywhere:** indexing cost multiplied for corpora whose questions are simple factoids.
- **No multi-hop evaluation set:** value claimed without questions that actually require traversal.
- **Graph without text grounding:** answers citing graph facts with no source passage to verify.

## Interview follow-ups
**Q1: When does GraphRAG beat vector RAG?** Multi-hop relational questions and global corpus synthesis, where similarity search cannot assemble the answer.
**Q2: What does building the graph involve?** Entity/relationship extraction, entity resolution, community detection, community summarisation, and update maintenance.
**Q3: Local versus global search?** Local traverses from question entities; global map-reduces over community summaries for thematic questions.
**Q4: Main risks?** Extraction hallucination, entity resolution errors, indexing cost, and stale summaries; mitigate with provenance and hybrid retrieval.
**Q5: Build-lite scope for a prototype?** One corpus slice, LLM extraction with a fixed schema, simple deduplication, local search only, evaluated on multi-hop questions against vector baseline.

## Cheat sheet
- Graph adds relationships and global summaries to retrieval.
- Local search for multi-hop, global search for themes.
- Extraction quality and entity resolution decide graph quality.
- Keep provenance from graph facts to source chunks.
- Indexing costs multiples of embedding; apply selectively.
- Evaluate on multi-hop/global questions or value is unproven.

## Practical checklist
Collect real multi-hop and global questions from users first; if they are rare, plain RAG is the right investment. Prototype extraction on a corpus slice and manually audit entities and relationships for precision before scaling. Design update handling early, because graphs and summaries stale faster than chunk indexes. Compare total cost per answered question, including indexing amortisation, against the vector baseline.

A pragmatic adoption path is incremental: add entity extraction and a simple graph store beside the existing vector index, route only questions classified as relational or global to graph search, and measure whether those answers improve enough to justify expansion. Keep the graph schema small — a handful of entity and relationship types that match real questions — rather than extracting everything extractable. Schema discipline improves extraction precision, simplifies entity resolution, and keeps community summaries coherent. Revisit the schema when user questions, not model capabilities, demand new relationship types.
GraphRAG rewards corpora where relationships are the content, not merely decoration around documents.
