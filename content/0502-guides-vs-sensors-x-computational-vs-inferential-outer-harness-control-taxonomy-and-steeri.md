---
title: 'Guides vs sensors x computational vs inferential: outer-harness control taxonomy and steering loop'
group: Latest — Dec 2026 update
order: 502
---
# Guides vs sensors x computational vs inferential: outer-harness control taxonomy and steering loop

> L12. Harness engineering deep-dive (2026)

## Definition

Guides vs sensors x computational vs inferential is the discipline of handling feedforward guides, feedback sensors, computational controls, inferential controls as one designed system rather than as emergent behaviour of a model, a protocol or a vendor default. Böckeler taxonomy — feedforward guides (conventions, skills, scaffolds) vs feedback sensors (tests, linters, structural checks, AI review), each computational (deterministic/fast/cheap) or inferential (semantic/costly); builder harness vs outer/user harness; LLM-consumable sensor messages; human steering loop converting recurring failures into harness changes; agents cannot edit their own sensors. The definition matters because each noun in the title is a place where production systems quietly fail: unnamed, it is unowned; unowned, it is unmeasured; unmeasured, it is discovered by users.

## Intuition

The moving parts are feedforward guides, feedback sensors, computational controls, inferential controls; the design question is how they compose under failure, cost pressure and adversarial input, not whether each works in isolation. Distinct from hooks/skills/guardrails topics (t0330/t0331), which lack the 2x2 and steering loop. The intuition to carry into interviews and design reviews is that the mechanism is the easy part. What separates a demo from a product is everything around it: who is allowed, what is verified, what it costs when it fails, and how you know. As an engineer your artefact is a tested mechanism: deterministic where possible, idempotent at every side effect, observable on every path, and proven against negative cases — denied, expired, duplicated and adversarial — not only the happy path.

## How it works / Formal framework

Decompose the design into components that can each be specified, tested and rolled back independently, then compose them behind explicit gates. Concretely, design and test each component on its own terms:

- **Feedforward guides.** Specify its inputs, outputs, owner and failure signal; if it cannot fail independently in a test, it is not yet designed.
- **Feedback sensors.** Define the negative cases first — denied, expired, duplicated, stale — because the happy path is the least informative test you will run.
- **Computational controls.** Version it with the rest of the deployable unit so a production outcome maps to exactly one configuration, and rehearse its rollback.
- **Inferential controls.** Instrument it before launch: volume, latency, cost and error taxonomy, sliced by segment, with an alert a named human owns.
- **Steering loop.** Bound it explicitly — scope, budget, time and blast radius — and make the bound fail closed rather than degrade silently.

The quantitative spine of the decision is:

$$\text{checkpoint cost}=\text{latency}_{p95}\times\text{checks per task}\qquad\text{net value}=\text{attacks blocked}\times\text{loss avoided}-\text{false positives}\times\text{work blocked}$$

Serial checkpoints compound latency and false positives; place cheap deterministic classifiers in parallel where possible and threshold each surface by its false-positive cost. Report these by segment and by hard slice, never only as a global average, and pair every headline metric with a guardrail that can stop a rollout. Version the whole unit — prompt, model, tools, policies, schemas and data — so any production outcome maps to exactly one deployable configuration, and keep a rollback that has itself been rehearsed.

## Diagram

```text
Guides vs sensors x computational vs inferential
        |
        v
Feedforward guides
        |
        v
Feedback sensors
        |
        v
Computational controls
        |
        v
Inferential controls
        |
        +-- guardrail breach --> stop, escalate, roll back
        +-- verified ---------> ship / proceed, with audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team pilots Guides vs sensors x computational vs inferential on 54 representative cases sampled from real traffic, stratified to include the hard slices named above rather than only routine ones. The baseline handles 36 cleanly; 18 cases (33%) expose the failure this lesson targets — the ones a demo set would have excluded. Applying the design end to end (not just the headline mechanism, but its gates, audit and fallback) resolves most of those 18 while adding measurable overhead per case, which the team prices explicitly against the cost of one failure reaching a user. The decision rule is pre-committed: ship only if the hard-slice success rate clears its bar with no guardrail breach, expand only if the unit economics hold at the next volume tier, and roll back on the named trigger rather than debating vibes after launch. Notice what the example is really testing: not whether the mechanism can work once, but whether its failure behaviour, evidence trail and cost stay acceptable when the awkward 33% arrives — because in production it always does.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| LLM judge everywhere | Semantic nuance | Slow, costly, itself injectable | Low volume, ambiguous |
| Encoder sidecar cascade | Fast, deterministic, cheap per check | Distribution shift, retraining cadence | High volume, narrow classification |
| Rules/regex only | Zero ML cost | Brittle to paraphrase | Known-pattern layer only |

The trade-off is never mechanism versus mechanism in the abstract; it is total cost of ownership — build, operate, evaluate, govern, and explain to a customer or regulator — against measured outcome in the segment you actually serve. The baseline row is not a straw man: if you cannot beat it on the hard slices with the guardrails intact, the honest answer is to ship the baseline and spend the complexity budget elsewhere.

## Failure modes & traps

Treating a classifier verdict as authorisation for irreversible actions. Guarding only user input while retrieved docs, tool descriptions and memory writes go unscreened. A further trap is sequencing: building the visible mechanism before the measurement that would tell you whether it works, so early wins are anecdotes and later regressions are undetectable. Finally, beware scope creep by analogy — a pattern that earned its complexity in one segment gets copied to segments where the baseline was already sufficient, and the organisation pays platform costs for prototype-sized problems.

## Interview follow-ups

**1. What is the single metric you would report weekly for guides vs sensors x computational vs inferential, and what guardrail triggers rollback?**
Anchor on outcome success per unit cost. Pre-commit the guardrail threshold before launch; a metric without a rollback trigger is reporting, not control.

**2. Where does this break first at ten times the volume, cost pressure or adversarial attention?**
Re-run the arithmetic in the formal framework with the binding constraint named — tokens, branching, concurrency, review capacity or credential scope — and fund the first mitigation before it binds.

**3. How do you evaluate quality before launch: what does the golden set look like?**
Stratified real cases including the hard and negative slices, human-labelled against a binary rubric, per-slice ship bars, and regression in CI whenever prompts, schemas, policies or models change.

**4. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to the wedge that proves the core hypothesis against the simplest baseline; name the falsifying evidence, the decision date and the owner in advance.

## Mastery check

- Explain guides vs sensors x computational vs inferential from first principles, including where the baseline wins.
- Add one computational sensor with corrective message + one guide to a coding-agent repo, measure first-attempt pass and interventions/task
- Re-derive the worked-example arithmetic on your own numbers and state your ship / kill thresholds.
- Name the top three failure modes, their detection signals and their containment.
- Defend the design against the strongest alternative in the comparison table, by segment.

## Sources

- Gareth Hill https://www.linkedin.com/posts/gareth-hill-9443139_harness-engineering-for-coding-agent-users-activity-7454982777617281024-e4zQ summarising Böckeler, Thoughtworks/martinfowler.com (verify primary article before teaching)
- Tung Minh Vo https://www.linkedin.com/posts/tungvodataai_phase-1-built-a-knowledgerag-engine-phase-activity-7452207097598869505-a52E
- Creator posts above are starting points, not authority: re-verify fast-changing protocol, vendor and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
