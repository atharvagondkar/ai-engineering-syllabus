---
title: "KAG: schema-constrained KG + logical-form reasoning"
group: Latest — Dec 2026 update
order: 345
---
# KAG: schema-constrained KG + logical-form reasoning

## Definition

KAG (Knowledge Augmented Generation; Liang et al., arXiv:2409.13731, 2024, from Ant Group's OpenSPG project) is a framework for professional-domain QA that combines a schema-constrained knowledge graph with chunk retrieval and explicit logical-form reasoning. Unlike GraphRAG's free-form entity extraction, KAG builds the graph against a defined schema (entity types, relation types, constraints), represents graph knowledge in an LLM-friendly textual form, mutually indexes graph elements and source chunks, and answers questions by decomposing them into logical forms — sequences of retrieval, KG-query and numeric/comparison operators — executed step by step with evidence carried along.

## Intuition

In regulated or professional domains (finance, healthcare, legal), "the model found some related passages" is not enough: answers must respect types (a *company* has a *revenue*, a *person* does not), follow auditable reasoning steps, and do arithmetic correctly. KAG's intuition is that the graph should be built like a database schema rather than a bag of extracted triples, and the question should be compiled into a small program — retrieve, traverse, filter, compute — instead of one fuzzy similarity search. The LLM proposes the logical form; deterministic operators execute it.

## How it works / Formal theory

Four components from the paper:

1. **LLM-friendly KG representation.** Schema constraints guide extraction, but entities also carry rich textual descriptions so the LLM can read graph content naturally; this mitigates the information loss of pure triple stores.
2. **Mutual indexing.** Graph elements index their source chunks and chunks index their graph elements, so retrieval can move fluidly between structured and unstructured evidence.
3. **Logical-form-guided hybrid reasoning.** A question is decomposed into sub-questions with operators such as retrieval, KG reasoning (path queries), and mathematical computation. Each step's output feeds the next; the solver can also use the graph to disambiguate entities.
4. **Knowledge alignment.** Extracted entities/relations are aligned against the schema and existing graph to reduce duplication and type violations.

A logical form sketch:

```
Q: "Which subsidiaries of Acme grew revenue >10% in 2024?"
plan:
  1. KG:   subsidiaries = traverse(Acme, has_subsidiary)
  2. RET:  for each s, retrieve revenue_2023, revenue_2024 evidence
  3. MATH: growth = (rev24 - rev23) / rev23
  4. FILTER: growth > 0.10  -> answer with evidence paths
```

The paper reports KAG outperforming strong RAG baselines on professional-domain benchmarks (e.g. +~10 F1 points over naive RAG on some datasets in their evaluation) — again, vendor-reported; the transferable lesson is the architecture, not the exact delta.

## Diagram

```text
+--------------------------------------------------------------------+
| KAG: schema-constrained KG + logical-form reasoning                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. KAG = schema-constrained KG + mutual graphchunk indexing +      |
| logical-form hybrid reasoning + knowledge alignment...             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Operators: retrieve, traverse, filter, compute - LLM plans,     |
| code executes                                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Wins in professional/regulated domains needing typed facts,     |
| arithmetic and audit trails                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Costs: schema design, alignment quality, plan validation        |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: a compliance assistant over 5,000 policy documents and a schema with types {Policy, Regulation, Obligation, Team} and relations {governed_by, owned_by, effective_from}. Question: "Which obligations under Regulation R took effect after Jan 2025 and are owned by teams without a named approver?" Vector RAG retrieves chunks mentioning R and dates, then the LLM must filter and join in its head — error-prone. KAG compiles: traverse R→obligations, filter effective_from > 2025-01-01 (a typed date comparison, not text matching), traverse owned_by→team, check approver attribute is null, then retrieve the source chunk for each surviving obligation as citation. If the schema lacks an `approver` attribute, the plan fails loudly at compile time instead of hallucinating — a feature in audited settings.

## Comparisons & trade-offs

| Approach | Schema discipline | Reasoning transparency | Numeric/multi-hop | Build cost |
|---|---|---|---|---|
| Vector RAG | None | Low | Weak | Low |
| GraphRAG | Free-form extraction | Medium (summaries) | Moderate | High |
| KAG | Schema-constrained | High (logical forms, evidence paths) | Strong | High (schema design + alignment) |
| Text-to-SQL over warehouse | Full (relational) | High | Strong for structured data | Moderate if data already structured |

## Failure modes & traps

- **Schema design becomes the bottleneck.** Every new question type may need new types/relations; under-modelled schemas force awkward workarounds, over-modelled ones slow extraction.
- **Alignment errors.** Mapping "Acme Corp" to the wrong canonical entity poisons every downstream traversal; alignment needs confidence thresholds and human review queues for low-confidence matches.
- **Logical-form generation errors.** The LLM can compile a fluent but wrong plan (wrong relation direction, missing filter). Validate plans against the schema and dry-run counts before answering.
- **Extraction still bounds recall.** Schema constraints improve precision but facts phrased unusually in source text may never enter the graph; mutual indexing to chunks is the safety net, so keep chunk retrieval in the loop.
- **Overkill for open-domain chat.** If questions are fuzzy and the domain has no stable schema, KAG's upfront modelling cost buys little.

## Interview follow-ups

**Q: KAG vs GraphRAG in one sentence each?** A: GraphRAG summarises a free-form graph for thematic questions; KAG constrains the graph with a schema and compiles questions into executable logical forms for precise, auditable multi-step answers.

**Q: Where does the LLM still exercise judgement?** A: Extraction, entity alignment, plan generation and final verbalisation. Traversal, filtering and arithmetic are deterministic operators — that separation is the point.

**Q: How do you evaluate it?** A: End-answer accuracy plus plan correctness (did operators match gold reasoning), evidence-path validity, and schema-violation rate during extraction. A right answer via a wrong plan is a latent failure.

**Q: What if the schema is incomplete for a question?** A: Fall back to chunk retrieval via mutual indexing, flag the schema gap, and feed it into schema evolution — never silently force-fit entities into wrong types.

## Deep dive — derivations, edge cases and decision rules

A logical form composes operators whose errors multiply. If plan generation is correct with probability $p_{plan}$, each of $h$ traversals picks the right relation with probability $p_{trav}$, and extraction populated each needed fact with probability $p_{ext}$, success is bounded near $p_{plan}(p_{trav}p_{ext})^h$ unless verification or fallback intervenes. At $p_{plan}=0.92$, $p_{trav}=0.97$, $p_{ext}=0.9$ and $h=3$, that is about 0.61, showing schema discipline cannot rescue sparse extraction. Schema constraints raise precision by rejecting type-invalid triples, but recall falls when true facts do not fit the schema; mutual indexing bounds damage because chunk retrieval can still surface unmodelled evidence. Fanout is hidden cost: traversing from a hub with 50,000 children then filtering is a scan, whereas an indexed attribute filter first can cut work by orders of magnitude, so operator ordering is query optimisation:

$$P(\text{correct chain})\lesssim p_{plan}(p_{trav}p_{ext})^h,\qquad \text{cost}\approx\sum_i \text{fanout}_i\cdot c_i$$

Selectivity estimation matters as in databases: if a filter keeps fraction $s$ of a hub's children, expected intermediate rows are $s$ times fanout, and plans should push selective filters before expensive joins or retrievals.

**Second hypothetical (labelled, distinct):** a pharmacovigilance assistant finds drugs interacting with a compound where trial evidence postdates 2022. The schema has 40 entity types; gold-plan accuracy is 88% on 200 questions and interaction-edge extraction recall is 81%, with two traversals needed, giving optimistic chain success near $0.88\times0.81^2\approx0.58$ before generation. A verifier rejecting implausible intermediate counts, plus chunk fallback for missing edges, lifts measured answer accuracy to 0.74 in this scenario. Sensitivity: expanding schema coverage may raise extraction recall, but each added type creates new plan-confusion options, so plan accuracy must be re-measured. If $h$ grows from two to four at the same rates, chain success roughly halves again, favouring decomposition with per-step checks over one long plan.

Edge cases include units and currencies stored as text, timezone-ambiguous dates, negation extracted as positive assertion, and many-to-many relations flattened into attributes. Alignment can merge same-named companies across jurisdictions. A schema-valid plan can still be semantically inverted, returning suppliers instead of customers with plausible counts. Numeric operators fail quietly when source values mix millions and billions.

Decision rules: if questions need arithmetic, typed filters or audit trails, then logical forms justify schema investment. If gold-plan accuracy is under 85%, then add plan validation, schema-constrained decoding or human review for high-stakes queries. If critical-relation extraction recall is under 0.85, then keep chunk retrieval in every answer path. If intermediate fanout exceeds about 10,000 rows, then reorder operators or require an indexed filter. If the domain schema changes weekly, then prefer freer graph or vector retrieval until concepts stabilise.

Schema evolution is a versioning problem. Adding a relation type changes extraction prompts, alignment rules and valid plans, so graph contents built under schema v1 are not directly comparable with v2; stamp every triple with schema and extractor version, and backfill selectively where questions actually need the new relation. Confidence should propagate through operators: a traversal over edges extracted at 0.7 confidence should not produce an answer stated with certainty, and filtering on a low-confidence numeric attribute should trigger chunk verification. Representing uncertainty as intervals or probabilities in intermediate results lets the final answer hedge precisely where evidence is weak. Human review queues should sample by impact, prioritising low-confidence alignments for high-degree entities, because one wrong hub merge corrupts many future traversals while a leaf error corrupts one. These governance mechanics, unglamorous beside logical forms, determine whether professional-domain accuracy survives contact with changing documents.

### Sources
- [KAG: Boosting LLMs in Professional Domains via Knowledge Augmented Generation](https://arxiv.org/abs/2409.13731)
- [From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130)

## Cheat sheet

- KAG = schema-constrained KG + mutual graph↔chunk indexing + logical-form hybrid reasoning + knowledge alignment (arXiv:2409.13731).
- Operators: retrieve, traverse, filter, compute — LLM plans, code executes.
- Wins in professional/regulated domains needing typed facts, arithmetic and audit trails.
- Costs: schema design, alignment quality, plan validation.
- Keep chunk fallback; graph recall is never complete.
