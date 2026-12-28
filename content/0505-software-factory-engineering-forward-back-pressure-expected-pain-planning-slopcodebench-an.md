---
title: 'Software factory engineering: forward/back pressure, expected-pain planning, SlopCodeBench and anti-slop gates'
group: Latest — Dec 2026 update
order: 505
---
# Software factory engineering: forward/back pressure, expected-pain planning, SlopCodeBench and anti-slop gates

> L12. Harness engineering deep-dive (2026)

## Definition

Software factory engineering is the discipline of handling forward pressure, back pressure, review capacity, expected-pain planning as one designed system rather than as emergent behaviour of a model, a protocol or a vendor default. Factory = tracker->build->tests->PR->CI->canary->monitor with agent in build step. The definition matters because each noun in the title is a place where production systems quietly fail: unnamed, it is unowned; unowned, it is unmeasured; unmeasured, it is discovered by users.

## Intuition

The moving parts are forward pressure, back pressure, review capacity, expected-pain planning; the design question is how they compose under failure, cost pressure and adversarial input, not whether each works in isolation. Forward pressure auto-starts work (requests/incidents -> candidate PR); back pressure lets agents hill-climb without humans (agentic review/testing, strong CI, linters, formal verification) — necessary because review latency, not generation, is the bottleneck. SlopCodeBench measures evolving a codebase across checkpoints (not greenfield spec): speaker-reported GPT-5.5 ~15%, top ~16.3%, bad patterns amplifying across model generations. Planning depth by expected pain; visual alignment (mockups/tables) over walls of text; humans still review a risk-based subset. The intuition to carry into interviews and design reviews is that the mechanism is the easy part. What separates a demo from a product is everything around it: who is allowed, what is verified, what it costs when it fails, and how you know. As an engineer your artefact is a tested mechanism: deterministic where possible, idempotent at every side effect, observable on every path, and proven against negative cases — denied, expired, duplicated and adversarial — not only the happy path.

## How it works / Formal framework

Distinct from coding-agent efficiency topics (per-task speed): this is fleet/factory quality over time. Concretely, design and test each component on its own terms:

- **Forward pressure.** Specify its inputs, outputs, owner and failure signal; if it cannot fail independently in a test, it is not yet designed.
- **Back pressure.** Define the negative cases first — denied, expired, duplicated, stale — because the happy path is the least informative test you will run.
- **Review capacity.** Version it with the rest of the deployable unit so a production outcome maps to exactly one configuration, and rehearse its rollback.
- **Expected-pain planning.** Instrument it before launch: volume, latency, cost and error taxonomy, sliced by segment, with an alert a named human owns.
- **Quality gates.** Bound it explicitly — scope, budget, time and blast radius — and make the bound fail closed rather than degrade silently.

The quantitative spine of the decision is:

$$\text{expected pain}=P(\text{later change})\times\text{cost of change}\qquad\text{slop}=\frac{\text{consumer understanding effort}}{\text{producer effort}}\gg1$$

Generation cost collapsed while review cost did not: plan depth by expected pain and match forward pressure with back pressure, or the factory manufactures unreviewable inventory. Report these by segment and by hard slice, never only as a global average, and pair every headline metric with a guardrail that can stop a rollout. Version the whole unit — prompt, model, tools, policies, schemas and data — so any production outcome maps to exactly one deployable configuration, and keep a rollback that has itself been rehearsed.

## Diagram

```text
Software factory engineering
        |
        v
Forward pressure
        |
        v
Back pressure
        |
        v
Review capacity
        |
        v
Expected-pain planning
        |
        +-- guardrail breach --> stop, escalate, roll back
        +-- verified ---------> ship / proceed, with audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team pilots Software factory engineering on 75 representative cases sampled from real traffic, stratified to include the hard slices named above rather than only routine ones. The baseline handles 65 cleanly; 10 cases (13%) expose the failure this lesson targets — the ones a demo set would have excluded. Applying the design end to end (not just the headline mechanism, but its gates, audit and fallback) resolves most of those 10 while adding measurable overhead per case, which the team prices explicitly against the cost of one failure reaching a user. The decision rule is pre-committed: ship only if the hard-slice success rate clears its bar with no guardrail breach, expand only if the unit economics hold at the next volume tier, and roll back on the named trigger rather than debating vibes after launch. Notice what the example is really testing: not whether the mechanism can work once, but whether its failure behaviour, evidence trail and cost stay acceptable when the awkward 13% arrives — because in production it always does.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Human reviews everything | Accountability clear | Review bottleneck, shadow shortcuts | Low volume, high risk |
| Tiered factory gates | Speed where blast radius is low | Gate engineering and metrics to run | Mixed change classes |
| Lights-out factory | Maximum throughput | Slop and escaped defects | Only proven low-risk classes |

The trade-off is never mechanism versus mechanism in the abstract; it is total cost of ownership — build, operate, evaluate, govern, and explain to a customer or regulator — against measured outcome in the segment you actually serve. The baseline row is not a straw man: if you cannot beat it on the hard slices with the guardrails intact, the honest answer is to ship the baseline and spend the complexity budget elsewhere.

## Failure modes & traps

Measuring factory success by PRs or tokens instead of accepted, surviving changes. Removing human review before back-pressure gates exist. A further trap is sequencing: building the visible mechanism before the measurement that would tell you whether it works, so early wins are anecdotes and later regressions are undetectable. Finally, beware scope creep by analogy — a pattern that earned its complexity in one segment gets copied to segments where the baseline was already sufficient, and the organisation pays platform costs for prototype-sized problems.

## Interview follow-ups

**1. What is the single metric you would report weekly for software factory engineering, and what guardrail triggers rollback?**
Anchor on outcome success per unit cost. Pre-commit the guardrail threshold before launch; a metric without a rollback trigger is reporting, not control.

**2. Where does this break first at ten times the volume, cost pressure or adversarial attention?**
Re-run the arithmetic in the formal framework with the binding constraint named — tokens, branching, concurrency, review capacity or credential scope — and fund the first mitigation before it binds.

**3. How do you evaluate quality before launch: what does the golden set look like?**
Stratified real cases including the hard and negative slices, human-labelled against a binary rubric, per-slice ship bars, and regression in CI whenever prompts, schemas, policies or models change.

**4. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to the wedge that proves the core hypothesis against the simplest baseline; name the falsifying evidence, the decision date and the owner in advance.

## Mastery check

- Explain software factory engineering from first principles, including where the baseline wins.
- Add one back-pressure gate + slop metric (rework/escaped defects) to an agent PR pipeline
- Re-derive the worked-example arithmetic on your own numbers and state your ship / kill thresholds.
- Name the top three failure modes, their detection signals and their containment.
- Defend the design against the strongest alternative in the comparison table, by segment.

## Sources

- Dex Horthy, AI Engineer Code 2026 https://www.youtube.com/watch?v=-NFMsM2y0Vk
- Creator posts above are starting points, not authority: re-verify fast-changing protocol, vendor and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
