---
title: 'Instances and mappings: mapping CRM/ERP/documents onto the ontology — virtual vs materialised, unmapped-column detection, mapping drift and lineage'
group: Latest — Dec 2026 update
order: 526
---
# Instances and mappings: mapping CRM/ERP/documents onto the ontology — virtual vs materialised, unmapped-column detection, mapping drift and lineage

> L8. Software & data foundations for AI engineering

## Definition

Instances and mappings are pillar 4 of the seed: the governed ontology (classes, relationships, rules) only helps agents once real source data is mapped onto it. A mapping is a versioned artefact that states how a source — CRM tables, ERP extracts, documents, APIs — populates ontology instances: which source key becomes which entity identifier, which column becomes which property, which code list becomes which controlled term, and what transformation applies on the way. Entity resolution decides when records from different sources denote the same instance ("ACME Inc." in CRM, "Acme" in ERP, "ACME Ltd" in a contract) and merges them reversibly under one identifier. Lineage records, per mapped fact, where it came from: source system, record, mapping version, extraction activity and time — the provenance layer (PROV-O: entities, activities, agents) distinct from pipeline lineage (which job wrote which table). Unmapped key columns, duplicate entities and silent mapping drift are the named anti-patterns.

> Evidence note: built from the public seed post paraphrased 2026-12-29 and primary W3C sources (R2RML and PROV-O are W3C Recommendations; RML is a Community Group draft, labelled as such). Worked examples are hypothetical and labelled.

## Intuition

A beautiful ontology with unmapped sources is a map of a country nobody can enter. The engineering risk concentrates in the seams: a source renames a column, a code list gains a value, a CRM field quietly changes meaning from "billing account" to "account group", and every downstream agent answer degrades without a single error being raised. That is mapping drift, and it is why mappings are code — owned, reviewed, tested, versioned — not configuration someone typed once. Entity resolution is the other seam: merge too eagerly and two real customers become one, corrupting every aggregate; merge too timidly and the graph fills with duplicates that fragment answers. The discipline is thresholds with a human-review band, reversible merges, and lineage on every fact so any answer can be traced back to source records and the mapping version that produced it.

## How it works / Formal framework

- **Mapping languages and styles.** R2RML (W3C Recommendation, 2012) maps relational data to RDF, either virtualised (queries rewritten to SQL at read time) or materialised (triples generated into a store). RML generalises the idea to JSON, CSV and APIs but remains a Community Group draft — label it as such. Semantic-layer models and extraction schemas are the same idea in other ecosystems; the contract matters more than the syntax.
- **Every key column maps, or is explicitly excluded.** Mapping coverage is a measured quantity: mapped key columns over total key columns, per source. An unmapped column is a decision recorded with a reason, never an oversight discovered by an agent.
- **Entity resolution with bands.** Blocking generates candidate pairs, matchers score them, and policy bands decide: auto-merge above a high threshold, human review in the middle, new entity below. Thresholds are tuned per domain on labelled pairs; quoted numbers from posts are author claims, not constants. Merges are reversible, with survivorship rules stating which source wins per attribute.
- **Validation at the seam.** Mapped instances pass SHACL shapes before entering the graph; violations quarantine with the source record attached. Contract tests on the source schema fail the build when a column disappears or a type changes.
- **Drift detection.** Monitor source schema diffs, code-list value distributions, null rates and mapping coverage over time. A meaning change with no schema change — the dangerous kind — shows up as distribution shift plus competency-question test failures.
- **Lineage per fact.** Each mapped fact carries provenance: source record identifier, mapping version, activity and timestamp (PROV-O vocabulary). Fact provenance answers "why does the graph believe this?"; pipeline lineage answers "which job ran?" — agents and auditors need the first.

The quantitative spine is:

$$\text{coverage}=\frac{\text{mapped key columns}}{\text{total key columns}}\qquad \text{merge policy}=\begin{cases}\text{auto-merge} & s\ge t_{hi}\\ \text{human review} & t_{lo}\le s<t_{hi}\\ \text{new entity} & s<t_{lo}\end{cases}$$

Coverage below 1.0 must be explained column by column; thresholds $t_{hi}$ and $t_{lo}$ are tuned on labelled pairs and revisited as sources change.

## Diagram

```text
CRM tables   ERP extract   Documents / APIs
     |            |              |
     v            v              v
Versioned mappings (keys, columns, code lists)
     |            |              |
     +------------+--------------+
                  v
Entity resolution (merge / review / new, reversible)
                  v
SHACL validation gate -> quarantine violations
                  v
Ontology instances (ABox) + lineage per fact
                  v
              Agents query
```

## Worked example

Hypothetical worked example (illustrative only). A B2B supplier maps CRM accounts, ERP customers and contract documents onto one *Customer* class. Coverage audit finds, hypothetically, 46 of 52 key columns mapped; the six exclusions are documented (legacy flags, free-text notes pending extraction). Entity resolution over 80,000 records auto-merges pairs scoring at or above 0.95 on name, domain and tax identifier, sends 0.80–0.95 to a review queue (about 900 pairs, sampled for precision), and creates new entities below 0.80. "ACME Inc.", "Acme" and "ACME Ltd" merge under one identifier with all three source keys retained, so the merge can be split if a reviewer finds they are distinct subsidiaries. Two months later the ERP adds a status code and renames a column; contract tests fail the mapping build, the owner updates the mapping version, and lineage shows exactly which facts were produced by the old version. Thresholds and counts are illustrative; the bands, reversibility and coverage accounting are the transferable design.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Materialised mapping into a graph store | Fast traversal, validation once at ingest | Freshness lag; storage duplication | Agent querying over stable, integrated data |
| Virtual mapping (query rewriting) | Always current; no copy | Source load; harder validation and lineage | Freshness-critical, low query volume |
| ETL into warehouse + semantic views | Familiar tooling, strong SQL analytics | Relationships and identity weaker than a graph | Metric-heavy workloads, settled concepts |
| Agents read raw sources directly | Zero mapping work | Every agent re-guesses meaning; no lineage | Never for consequential answers |

This page builds on existing entity-resolution, provenance and semantic-layer lessons; its addition is the mapping layer itself — coverage, drift, contract tests and per-fact lineage as engineered artefacts.

## Failure modes & traps

- Treating mappings as one-off configuration with no owner, tests or version, so drift is silent.
- Auto-merging on label similarity alone, without identity conditions, evidence or a review band.
- Irreversible merges: once two customers are fused, no split path means permanent corruption.
- Lineage at table level only, so a wrong fact cannot be traced to its source record and mapping version.
- Unmapped columns discovered by agents in production instead of by coverage accounting in CI.
- Citing draft mapping standards as Recommendations, or copying threshold numbers from posts as constants.

## Interview follow-ups

**1. Virtual or materialised mapping — how do you choose?**
Freshness, query shape and validation needs. Virtual keeps data current but pushes load and complexity to read time; materialised pays ingest cost for fast traversal, shape validation and stable lineage.

**2. How do you detect mapping drift before agents do?**
Source contract tests, schema and code-list diffs, distribution monitoring, coverage accounting, and competency-question tests over mapped fixtures. Meaning-only changes surface as distribution shift plus CQ failures.

**3. What makes an entity merge safe?**
Identity conditions beyond name similarity, scored evidence, a human-review band, retained source keys, survivorship rules and a tested split path. Precision matters more than recall when merges corrupt aggregates.

**4. Fact provenance versus pipeline lineage?**
Provenance (PROV-O) ties each fact to its source record, mapping version and activity; pipeline lineage ties tables to jobs. Agent answers and audits need fact-level traceability.

**5. A key column cannot be mapped yet. What happens?**
It is recorded as an explicit exclusion with owner and reason, coverage reports it, and competency questions depending on it are marked unanswerable rather than answered by guessing.

## Mastery check

- Specify a mapping for one source: keys, columns, code lists, transformations, exclusions.
- Design entity-resolution bands with reversible merges and a review queue sized by precision sampling.
- Instrument coverage, contract tests and drift monitors for a mapping in production.
- Attach per-fact lineage and explain how an agent answer traces back to source records.

## Sources

- Anurag Karuparti, 2026-12-28, seed post: the 5 pillars that turn messy enterprise data into something AI agents can trust — https://lnkd.in/p/dJn2Z-2v (author framing; paraphrased, claims unverified)
- W3C, R2RML: RDB to RDF Mapping Language, W3C Recommendation 27 September 2012 — https://www.w3.org/TR/r2rml/
- W3C, PROV-O: The PROV Ontology, W3C Recommendation 30 April 2013 — https://www.w3.org/TR/prov-o/
- W3C, Shapes Constraint Language (SHACL), W3C Recommendation 20 July 2017 — https://www.w3.org/TR/shacl/
