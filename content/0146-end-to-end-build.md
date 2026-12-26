---
title: End-to-end build
group: TRACK C — AI Engineering (builder track)
order: 146
---
# End-to-end build

> C5. Production RAG engineering [P1/L3]

## Definition
An end-to-end RAG build is a complete retrieval-augmented generation system taken from raw documents to a usable, evaluated, monitored application: ingestion, parsing, chunking, embedding, indexing, retrieval, reranking, prompt assembly, generation with citations, a user interface or API, evaluation harness, and operational logging. The exercise matters because production failures live at the seams between components that each looked fine in isolation.

## Intuition
A notebook demo proves a model can answer from three documents. A production build must answer from 50,000 documents that change daily, for users with different permissions, within latency and cost budgets, citing sources, admitting ignorance, and degrading gracefully when parts fail. Building end to end forces the unglamorous decisions — update handling, access control, evaluation data, failure behaviour — that determine whether the system is trusted.

## How it works / Formal theory
The reference architecture: sources sync into a raw store; parsers extract structured text with provenance; chunking with metadata produces indexable units; an embedding pipeline writes vectors plus sparse index entries; queries pass through understanding (rewriting, filters), hybrid retrieval, reranking, and context assembly under a token budget; the model generates with citation requirements; post-checks verify citations resolve to retrieved chunks. Cross-cutting: authentication and per-user document permissions enforced at retrieval, logging of queries, retrieved IDs, prompt and model versions, tokens, latency, and feedback. Evaluation runs offline on a labelled question set and online via sampled human or model grading. Deployment separates ingestion workers from query serving so reindexing never blocks answers, and index versions swap atomically.

## Diagram

```text
+------------------------------+
| Sources                      |
+------------------------------+
                |
                v
+------------------------------+
| Ingest + parse + chunk       |
+------------------------------+
                |
                v
+------------------------------+
| Embed + index (ACL)          |
+------------------------------+
                |
                v
+------------------------------+
| Retrieve + rerank + generate |
+------------------------------+
                |
                v
+------------------------------+
| Cited answer, traced         |
+------------------------------+
```

## Worked example
Hypothetical: an internal policy assistant over 38,000 documents. Week one: ingestion and hybrid retrieval with citations, evaluated on 200 questions written with subject experts — answer correctness 68%, citation accuracy 81%. Error analysis attributes most failures to stale document versions and table parsing, not the model. Fixes: version-aware filtering, table-aware chunking, reranking, and an abstention threshold when retrieval scores are weak. Correctness reaches 84% with 6% abstentions. Launch includes per-department permissions, feedback buttons feeding the evaluation set, and dashboards for latency, cost per query, and abstention rate. The build's value was the feedback loop, not any single component.

## Comparisons & trade-offs
| Decision | Option A | Option B | Guidance |
|---|---|---|---|
| Index updates | Nightly rebuild | Incremental updates | Incremental with versioned snapshots |
| Retrieval | Dense only | Hybrid + reranker | Hybrid for real corpora |
| Context size | Many chunks | Few reranked chunks | Fewer, better chunks win |
| Citations | Optional | Required and verified | Required for trust |
| Abstention | Always answer | Threshold-based refusal | Refuse weak-retrieval queries |
| Evaluation | Spot checks | Labelled set + online sampling | Both, continuously |
| Permissions | Post-filter results | Pre-filter in index | Pre-filter, always |

## Failure modes & traps
- **Demo-driven development:** three clean documents hide parsing, permission, and freshness problems that dominate production.
- **No evaluation set:** every change is judged by anecdote; regressions ship unnoticed.
- **Permissions bolted on later:** retrieval leaking restricted documents is a launch-blocking defect class.
- **Reindexing downtime:** rebuilding the only index in place; build beside and swap.
- **Citation theatre:** citations that do not support the claims; verify claim-to-chunk alignment in evaluation.
- **No abstention path:** the model improvises when retrieval fails instead of saying the corpus lacks the answer.

## Interview follow-ups
**Q1: Walk me through your RAG architecture.** Sources, parsing with provenance, chunking/metadata, hybrid retrieval, reranking, budgeted context, cited generation, evaluation, and monitoring — with permissions at retrieval.
**Q2: How do you know it works?** Labelled question set for retrieval recall and answer correctness, citation checks, plus online feedback sampling and abstention monitoring.
**Q3: Documents update hourly. Design?** Incremental ingestion with stable IDs, delete propagation, versioned indexes, and freshness metrics per source.
**Q4: Where do RAG systems usually fail?** Parsing, chunking, stale versions, permissions, and weak-retrieval hallucination — rarely the generation model alone.
**Q5: Cost and latency controls?** Rerank-then-trim context, model routing, caching, token budgets, and per-query cost logging.

## Cheat sheet
- Build the seams: updates, permissions, evaluation, failure behaviour.
- Hybrid retrieval + reranker + budgeted context + verified citations.
- Abstain when retrieval is weak.
- Version indexes; swap atomically; never rebuild in place.
- Log queries, retrieved IDs, versions, tokens, latency, feedback.
- Error analysis directs effort better than component upgrades.

## Practical checklist
Write the evaluation question set with domain experts before building retrieval, and keep it versioned as the corpus evolves. Decide permission model, freshness targets, and abstention behaviour in the design document, not during launch week. Ship to a small pilot group with feedback capture and weekly error review. Track cost per query and correctness together; optimising either alone distorts the system.

A useful build sequence is vertical slices rather than horizontal layers: one document source, one user group, and the full path to cited answers in the first iteration, then widen sources and users. Each slice exercises ingestion, permissions, retrieval, generation, and evaluation together, surfacing integration problems while scope is small. Resist adding agent features, personalisation, or multi-modal inputs until the core question-answering loop meets its correctness and abstention targets, because every added capability multiplies the evaluation surface. Document known limitations for pilot users explicitly; trust grows faster when a system states what it cannot do.
