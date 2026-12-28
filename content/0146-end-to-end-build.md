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

## Deep dive — derivations, edge cases and decision rules

An end-to-end RAG system succeeds only if every stage preserves enough signal. If parsing retains the needed fact with probability $p_1$, chunking keeps it intact $p_2$, retrieval surfaces it $p_3$, context assembly includes it $p_4$, and generation uses it faithfully $p_5$, an independence approximation gives:

$$P(\text{correct})\approx\prod_{i=1}^{5}p_i$$

Five stages at 95% each yield $0.95^5\approx77\%$, explaining why polished generation cannot rescue mediocre ingestion or retrieval. The stages are not truly independent—bad parsing hurts retrieval and citation together—so the product is a diagnostic heuristic, not a guarantee. Token budgeting is a knapsack: select chunks maximising expected evidence value subject to context limit, diversity and permission constraints. More chunks raise recall but dilute attention and increase cost; reranking improves value density before selection. Permissions must be applied during retrieval, because post-filtering can leak through counts, citations or model exposure and can leave too few permitted chunks. Atomic index swaps separate build correctness from serving availability: build version $v+1$, validate counts and sample queries, then switch an alias.

**Second worked example (hypothetical).** A policy assistant evaluates 400 questions. Recall@6 is 88%, so at most 352 questions have evidence in context. Faithful generation given evidence is 92%, predicting about $352\times0.92=324$ correct answers, or 81%, before abstentions. Improving the model to 96% faithfulness raises this to 338, a gain of 14. Improving recall to 94% at the original faithfulness gives $376\times0.92=346$, a gain of 22. Sensitivity: if half the newly retrieved evidence is stale, effective recall gain halves and the model upgrade wins. If abstention triggers on 5% of answerable questions, correct answers fall by about 16, so abstention thresholds must be tuned against the cost of wrong answers versus no answer. Cost sensitivity: increasing context from 6 to 12 chunks of 400 tokens adds 2,400 input tokens/query; at a hypothetical \$3 per million, that is \$0.0072/query or \$720 per 100,000 queries, justified only by measured correctness gains.

Edge cases include tables split from headers, scanned PDFs with OCR errors, duplicate near-identical policies with different effective dates, and documents whose permissions differ by section. Evaluation questions written from the same chunks used for tuning inflate scores. Citation verification can pass formally while the cited chunk supports only part of a compound claim. Feedback buttons over-represent angry or expert users. A corpus may contain the answer in an image, spreadsheet formula or linked attachment that text extraction drops. Multi-turn questions need conversational context for retrieval, but rewriting can inject assumptions the user never made.

Decision rules: build a labelled set with answerable, unanswerable and permission-restricted questions before tuning. Require recall@k, faithfulness, citation support, abstention and cost per query on every release; block promotion if any guardrail regresses beyond a preset margin. Prefer hybrid retrieval plus reranking for heterogeneous corpora, and choose $k$ by correctness per token, not recall alone. Pre-filter by ACL and effective date in the index. Ship vertical slices source by source, with index versioning, rollback and query traces from day one. Investigate failures by stage counts; fund the stage with the largest attributable loss, not the most fashionable component.

Data contracts between stages prevent silent corruption: parsers emit provenance and document version, chunkers emit stable IDs and offsets, retrievers return scores and ACL-filtered IDs, and generators return citations that resolve to those IDs. Each contract should be schema-validated and versioned, because a field renamed in ingestion can otherwise degrade answers weeks later. Security review should test prompt injection inside documents, since retrieved text is untrusted input that may instruct the model to ignore policy or reveal other chunks. Cost and latency budgets belong in architecture decisions from the start, including embedding updates, reranker calls and evaluation judge spend. Human feedback needs a triage path into labelled evaluation data, with duplicates and abusive submissions filtered. Operational runbooks should cover index corruption, embedding-provider outage, stale source sync and model-provider failure, each with a degraded mode that is honest to users. A launch checklist should verify backups, rollback, audit logging, data-retention behaviour and support ownership. The strongest signal of maturity is not component sophistication but how quickly the team can explain a bad answer: which document version, chunks, prompt, model and permissions produced it.

### Sources
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Dense Passage Retrieval for Open-Domain Question Answering](https://arxiv.org/abs/2004.04906)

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
