---
title: 'Entity resolution and deduplication engineering: blocking, matchers, reversible merges'
group: Latest — Dec 2026 update
order: 488
---
# Entity resolution and deduplication engineering: blocking, matchers, reversible merges

> L13. RAG taxonomy deep-dive: every type, when each wins (2026)

## Definition

Entity resolution and deduplication engineering is the discipline of handling blocking, matchers, reversible merges, false merges usually worse than duplicates as one designed system rather than as emergent behaviour of a model, a protocol or a vendor default. Normalise, block to avoid N-squared pairs, match with rules/embeddings/Ditto-style matchers, LLM-verify only hard cases, naming vs identity, auto-merge vs human-review threshold policy (false merges usually worse than duplicates), reversible merges/splits with provenance, survivorship rules. The definition matters because each noun in the title is a place where production systems quietly fail: unnamed, it is unowned; unowned, it is unmeasured; unmeasured, it is discovered by users.

> Evidence note: parts of the source material for this topic are author-reported, practice-style or commercially interested claims. Treat numbers as claims to re-derive on your own data, and verify protocol or vendor details against primary documentation before relying on them.

## Intuition

The moving parts are blocking, matchers, reversible merges, false merges usually worse than duplicates; the design question is how they compose under failure, cost pressure and adversarial input, not whether each works in isolation. Applies to KG entity linking and to GTM company/contact dedupe (domain normalisation, one record per company). The intuition to carry into interviews and design reviews is that the mechanism is the easy part. What separates a demo from a product is everything around it: who is allowed, what is verified, what it costs when it fails, and how you know. As an engineer your artefact is a tested mechanism: deterministic where possible, idempotent at every side effect, observable on every path, and proven against negative cases — denied, expired, duplicated and adversarial — not only the happy path.

## How it works / Formal framework

Decompose the design into components that can each be specified, tested and rolled back independently, then compose them behind explicit gates. Concretely, design and test each component on its own terms:

- **Blocking.** Specify its inputs, outputs, owner and failure signal; if it cannot fail independently in a test, it is not yet designed.
- **Matchers.** Define the negative cases first — denied, expired, duplicated, stale — because the happy path is the least informative test you will run.
- **Reversible merges.** Version it with the rest of the deployable unit so a production outcome maps to exactly one configuration, and rehearse its rollback.
- **False merges usually worse than duplicates.** Instrument it before launch: volume, latency, cost and error taxonomy, sliced by segment, with an alert a named human owns.
- **Domain normalisation.** Bound it explicitly — scope, budget, time and blast radius — and make the bound fail closed rather than degrade silently.

The quantitative spine of the decision is:

$$\text{traversal cost}\approx\sum_{h=1}^{H}\prod_{i=1}^{h}\text{branching}_i\qquad\text{vs}\qquad\text{join cost}\approx H\times\text{scan/index probes}$$

Graph traversal wins when relationship hops dominate and branching is bounded; it loses when the question is aggregation over many rows, where columnar SQL is built for exactly that scan. Report these by segment and by hard slice, never only as a global average, and pair every headline metric with a guardrail that can stop a rollout. Version the whole unit — prompt, model, tools, policies, schemas and data — so any production outcome maps to exactly one deployable configuration, and keep a rollback that has itself been rehearsed.

## Diagram

```text
Entity resolution and deduplication engineering
        |
        v
Blocking
        |
        v
Matchers
        |
        v
Reversible merges
        |
        v
False merges usually worse than duplicates
        |
        +-- guardrail breach --> stop, escalate, roll back
        +-- verified ---------> ship / proceed, with audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team pilots Entity resolution and deduplication engineering on 56 representative cases sampled from real traffic, stratified to include the hard slices named above rather than only routine ones. The baseline handles 46 cleanly; 10 cases (18%) expose the failure this lesson targets — the ones a demo set would have excluded. Applying the design end to end (not just the headline mechanism, but its gates, audit and fallback) resolves most of those 10 while adding measurable overhead per case, which the team prices explicitly against the cost of one failure reaching a user. The decision rule is pre-committed: ship only if the hard-slice success rate clears its bar with no guardrail breach, expand only if the unit economics hold at the next volume tier, and roll back on the named trigger rather than debating vibes after launch. Notice what the example is really testing: not whether the mechanism can work once, but whether its failure behaviour, evidence trail and cost stay acceptable when the awkward 18% arrives — because in production it always does.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| SQL / semantic layer | Aggregations, governed metrics | Multi-hop paths become join chains | Counts, sums, filters |
| Vector retrieval | Similarity, fuzzy language | No explicit relationships or provenance | Single-fact and semantic lookup |
| Graph / GraphRAG | Multi-hop, global synthesis | Extraction, ontology and maintenance cost | Relationship and why questions |

The trade-off is never mechanism versus mechanism in the abstract; it is total cost of ownership — build, operate, evaluate, govern, and explain to a customer or regulator — against measured outcome in the segment you actually serve. The baseline row is not a straw man: if you cannot beat it on the hard slices with the guardrails intact, the honest answer is to ship the baseline and spend the complexity budget elsewhere.

## Failure modes & traps

Selling correlational extracted edges as causal mechanism — a cited path is not proof of why. Building the graph before auditing real questions by shape, then discovering most were aggregations. A further trap is sequencing: building the visible mechanism before the measurement that would tell you whether it works, so early wins are anecdotes and later regressions are undetectable. Finally, beware scope creep by analogy — a pattern that earned its complexity in one segment gets copied to segments where the baseline was already sufficient, and the organisation pays platform costs for prototype-sized problems.

## Interview follow-ups

**1. What is the single metric you would report weekly for entity resolution and deduplication engineering, and what guardrail triggers rollback?**
Anchor on outcome success per unit cost. Pre-commit the guardrail threshold before launch; a metric without a rollback trigger is reporting, not control.

**2. Where does this break first at ten times the volume, cost pressure or adversarial attention?**
Re-run the arithmetic in the formal framework with the binding constraint named — tokens, branching, concurrency, review capacity or credential scope — and fund the first mitigation before it binds.

**3. How do you evaluate quality before launch: what does the golden set look like?**
Stratified real cases including the hard and negative slices, human-labelled against a binary rubric, per-slice ship bars, and regression in CI whenever prompts, schemas, policies or models change.

**4. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to the wedge that proves the core hypothesis against the simplest baseline; name the falsifying evidence, the decision date and the owner in advance.

## Mastery check

- Explain entity resolution and deduplication engineering from first principles, including where the baseline wins.
- Dedupe a messy company/contact set with blocking + matcher + LLM verification, report precision/recall at two thresholds, and undo a merge cleanly
- Re-derive the worked-example arithmetic on your own numbers and state your ship / kill thresholds.
- Name the top three failure modes, their detection signals and their containment.
- Defend the design against the strongest alternative in the comparison table, by segment.

## Sources

- Joseph Adebisi https://www.linkedin.com/posts/adejoe_entityresolution-knowledgegraphs-graphrag-activity-7496332957675249664-Oqw1 (benchmark figures in post unverified)
- Creator posts above are starting points, not authority: re-verify fast-changing protocol, vendor and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
