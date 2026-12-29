---
title: 'Ontology engineering in code: OWL vs SHACL vs SKOS division of labour, TBox/ABox, open- vs closed-world, cardinality shapes and CI validation gates'
group: Latest — Dec 2026 update
order: 525
---
# Ontology engineering in code: OWL vs SHACL vs SKOS division of labour, TBox/ABox, open- vs closed-world, cardinality shapes and CI validation gates

> L4. RAG & retrieval engineering (2026)

## Definition

Ontology engineering in code is the discipline of splitting shared meaning across three W3C standards, each answering a different question. SKOS answers *what do we call it*: concepts with one preferred label per language, synonyms as alternative labels, broader/narrower hierarchies and mappings between schemes. OWL 2 answers *what kinds exist, how may they relate, and what follows logically*: classes, object and data properties, domain and range, disjointness, inverse and transitive properties, and cardinality axioms, interpreted under open-world semantics with no unique-name assumption. SHACL answers *does this data graph conform, yes or no, with violations listed*: node and property shapes with `sh:minCount`, `sh:maxCount`, datatype and closed-shape constraints, interpreted as closed-world validation. The TBox is the terminological schema (classes and axioms, governed and slow-changing); the ABox is the assertional data (instances and facts, fast-changing and required to conform). Pillar 3 of the seed — validate with SHACL, infer with OWL, run checks in CI so bad data never reaches agents — is exactly this division of labour.

> Evidence note: built from the public seed post paraphrased 2026-12-29 and primary W3C sources. Standards status: SKOS Recommendation 2009, OWL 2 Recommendation 2012, SHACL Recommendation 2017; SHACL 1.2 is a Working Draft, not a Recommendation. Worked examples are hypothetical and labelled.

## Intuition

The classic interview trap is using OWL cardinality as validation. Declare "an order has at most one customer" in OWL, feed it an order with two customer identifiers, and a reasoner does not reject the data — under open-world semantics it concludes the two identifiers denote the same individual. Absence is not falsity, and different names are not different things, until you assert otherwise. SHACL makes the opposite commitment: the graph in front of you is the evidence, missing or extra values are violations, and the output is a report an engineer can act on. SKOS, meanwhile, is deliberately weaker than OWL: a thesaurus concept is not a class, and `skos:broader` is not subclassing. Using the weakest tool that answers the question keeps reasoning tractable, validation deterministic, and vocabulary governance cheap. Agents sit downstream of all three: SKOS resolves the words, OWL licenses the inferences, SHACL guarantees the data they read actually conforms.

## How it works / Formal framework

- **SKOS for vocabulary.** One `skos:prefLabel` per language, synonyms as `skos:altLabel`, hierarchies via `skos:broader`, cross-scheme links via `skos:exactMatch` / `closeMatch`. No logical entailment beyond the SKOS semantics; that weakness is the point.
- **OWL for definitions and inference.** Typed relationships replace vague `relatedTo`: `customer places order`, `order contains product`, with domain, range, inverses (`placedBy`), transitivity where true, and disjoint classes where confusion is costly. A reasoner checks TBox consistency and derives entailed facts.
- **SHACL for gates.** Shapes state the contract data must satisfy: every order has exactly one customer (`sh:minCount 1; sh:maxCount 1`), price is a positive decimal, status is one of an enumerated set, closed shapes forbid undeclared properties. Validation produces a violations report, not an inference.
- **TBox/ABox separation.** The TBox releases on a governed cadence with version IRIs; the ABox streams continuously and must conform to the pinned TBox plus shapes. Mixing them — editing schema to accommodate one bad instance — destroys both.
- **CI gates, in order.** On every change: parse and lint; reasoner consistency check on the TBox; SHACL validation of fixture ABox data including negative fixtures that must fail; competency-question tests with expected answers; pitfall scan for modelling smells. Zero violations is a merge gate, not a dashboard aspiration.
- **Extraction guardrails.** When an LLM extracts facts, derive the structured-output schema from the ontology, then SHACL-validate the output before it enters the graph. The ontology in a prompt is guidance; the shape check is enforcement.

The formal spine is:

$$\text{OWL: } \forall o\,(\text{Order}(o)\rightarrow \exists^{\le 1}c\ \text{placedBy}(o,c)) \qquad \text{SHACL: } 1\le |\text{placedBy}(o)|\le 1\ \text{in this graph}$$

The first can merge two customer IRIs; only the second rejects the record. Price rules are the same shape: `price > 0` as a SHACL constraint blocks bad data before an agent quotes it.

## Diagram

```text
SKOS vocabulary        OWL TBox              SHACL shapes
(labels, synonyms)     (classes, axioms)     (data contract)
       |                      |                      |
       v                      v                      v
  Term resolution      Reasoner consistency   Validation report
       \                      |                      /
        v                     v                     v
              CI gate: fixtures + CQ tests
                          |
                          v
              ABox instances agents may trust
```

## Worked example

Hypothetical worked example (illustrative only). An orders graph must satisfy: exactly one customer per order, price above zero, status in {placed, shipped, cancelled}. The team models `Order`, `Customer` and `placedBy` in OWL with an inverse `places`, publishes synonyms ("buyer", "account") in SKOS, and writes SHACL shapes for the three rules. A nightly ERP extract then delivers, hypothetically, 12,000 orders of which 37 have two customer links, 12 have zero or negative prices, and 5 carry a free-text status. OWL reasoning alone accepts all of them — merging duplicate customers silently. The SHACL gate quarantines the 54 violating orders with a per-record report, the pipeline owner fixes the extract mapping, and agents only ever query the conforming graph. A negative fixture in CI — an order with two customers — must keep failing validation forever; if a future shape edit accidentally allows it, the build breaks before production does. Numbers are illustrative; the open- versus closed-world behaviour is the standards-defined point.

## Comparisons & trade-offs

| Layer | Question it answers | Semantics | Failure if skipped |
|---|---|---|---|
| SKOS | What do we call it? Synonyms? | Vocabulary, weak entailment | Sales/turnover/income drift; wrong column chosen |
| OWL (TBox) | What kinds exist and what follows? | Open-world, inference | `relatedTo` soup; invalid joins look plausible |
| SHACL | Does this graph conform? | Closed-world, violations | Bad rows reach agents; missing values read as fine |
| App-code checks | Does this request make sense now? | Procedural, local | Rules scattered, untestable as a contract |

This page builds on existing knowledge-graph, extraction-provenance and semantic-layer lessons; its addition is the standards-level division of labour and the CI gate design that makes pillar 3 executable.

## Failure modes & traps

- Expecting OWL cardinality or domain/range to reject bad data; it infers instead.
- Modelling a thesaurus in OWL classes, paying reasoning costs for vocabulary work SKOS does natively.
- Writing SHACL shapes with no negative fixtures, so a broken shape passes everything.
- Validating only in production, where violations become agent answers instead of build failures.
- Letting the ABox edit the TBox: adding a class per malformed instance instead of quarantining data.
- Citing draft standards as settled; pin implementations to the Recommendation versions and label drafts as drafts.

## Interview follow-ups

**1. An order has two customers. What do OWL and SHACL each do?**
OWL with a max-cardinality axiom entails the two customer IRIs are the same individual. SHACL `sh:maxCount 1` reports a violation. Validation is SHACL's job; inference is OWL's.

**2. When is SKOS enough and OWL overkill?**
When you need labels, synonyms, hierarchy and mappings without logical entailment — glossaries, taxonomies, code lists. Reach for OWL when subclass, disjointness, inverses or transitivity must drive inference.

**3. What runs in CI on an ontology pull request?**
Lint/parse, reasoner consistency, SHACL validation over positive and negative fixtures, competency-question tests, and a breaking-change diff against the previous release.

**4. How does this help LLM extraction?**
Derive the output schema from the ontology so the model emits typed facts, then SHACL-validate before ingestion. Measure hallucinated-predicate and violation rates; the shape gate, not the prompt, is the guarantee.

**5. TBox or ABox: where does a new product category go?**
If it is a kind with its own rules and relationships, TBox, via governed release. If it is one more instance of an existing kind, ABox, validated on arrival. Confusing the two is how schemas rot.

## Mastery check

- Assign a requirement to SKOS, OWL, SHACL or app code and defend the semantics.
- Write shapes for exactly-one, positive-price and enumerated-status rules, with negative fixtures.
- Explain open-world absence and no-unique-name assumption with the two-customers example.
- Design the CI gate order for an ontology change, including competency-question tests.

## Sources

- Anurag Karuparti, 2026-12-28, seed post: the 5 pillars that turn messy enterprise data into something AI agents can trust — https://lnkd.in/p/dJn2Z-2v (author framing; paraphrased, claims unverified)
- W3C, OWL 2 Web Ontology Language Structural Specification, W3C Recommendation 11 December 2012 — https://www.w3.org/TR/owl-syntax/
- W3C, Shapes Constraint Language (SHACL), W3C Recommendation 20 July 2017 — https://www.w3.org/TR/shacl/
- W3C, SKOS Simple Knowledge Organization System Reference, W3C Recommendation 18 August 2009 — https://www.w3.org/TR/skos-reference/
