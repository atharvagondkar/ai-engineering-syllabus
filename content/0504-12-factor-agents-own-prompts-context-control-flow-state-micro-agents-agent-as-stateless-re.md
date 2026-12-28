---
title: '12-Factor Agents: own prompts/context/control-flow/state, micro-agents, agent as stateless reducer'
group: Latest — Dec 2026 update
order: 504
---
# 12-Factor Agents: own prompts/context/control-flow/state, micro-agents, agent as stateless reducer

> L12. Harness engineering deep-dive (2026)

## Definition

12-Factor Agents is the discipline of handling own prompts, own context window, own control flow, explicit state as one designed system rather than as emergent behaviour of a model, a protocol or a vendor default. Production agents are mostly deterministic software with small LLM steps. The definition matters because each noun in the title is a place where production systems quietly fail: unnamed, it is unowned; unowned, it is unmeasured; unmeasured, it is discovered by users.

## Intuition

The moving parts are own prompts, own context window, own control flow, explicit state; the design question is how they compose under failure, cost pressure and adversarial input, not whether each works in isolation. Factors: NL->structured tool calls; own your prompts; own your context window (explicit construction, not message-format default); tools = JSON + deterministic code; unify execution/business state; launch/pause/resume via simple APIs; contact humans via tool calls; own control flow (prompt+switch+context builder+loop); compact errors into context; small focused agents (3-10 steps) inside workflows; trigger from anywhere; stateless reducer/transducer over explicit state. Distinct from harness anatomy (parts list) and context engineering (what goes in): this is the ownership boundary vs frameworks. The intuition to carry into interviews and design reviews is that the mechanism is the easy part. What separates a demo from a product is everything around it: who is allowed, what is verified, what it costs when it fails, and how you know. As an engineer your artefact is a tested mechanism: deterministic where possible, idempotent at every side effect, observable on every path, and proven against negative cases — denied, expired, duplicated and adversarial — not only the happy path.

## How it works / Formal framework

Decompose the design into components that can each be specified, tested and rolled back independently, then compose them behind explicit gates. Concretely, design and test each component on its own terms:

- **Own prompts.** Specify its inputs, outputs, owner and failure signal; if it cannot fail independently in a test, it is not yet designed.
- **Own context window.** Define the negative cases first — denied, expired, duplicated, stale — because the happy path is the least informative test you will run.
- **Own control flow.** Version it with the rest of the deployable unit so a production outcome maps to exactly one configuration, and rehearse its rollback.
- **Explicit state.** Instrument it before launch: volume, latency, cost and error taxonomy, sliced by segment, with an alert a named human owns.
- **Micro-agents.** Bound it explicitly — scope, budget, time and blast radius — and make the bound fail closed rather than degrade silently.

The quantitative spine of the decision is:

$$\text{agent}=\text{stateless reducer}(\text{explicit state},\text{event})\rightarrow(\text{next state},\text{structured action})$$

Reliable agents are mostly deterministic software: small LLM steps inside workflows that own sequencing, state and side effects, so every failure localises and replays. Report these by segment and by hard slice, never only as a global average, and pair every headline metric with a guardrail that can stop a rollout. Version the whole unit — prompt, model, tools, policies, schemas and data — so any production outcome maps to exactly one deployable configuration, and keep a rollback that has itself been rehearsed.

## Diagram

```text
12-Factor Agents
        |
        v
Own prompts
        |
        v
Own context window
        |
        v
Own control flow
        |
        v
Explicit state
        |
        +-- guardrail breach --> stop, escalate, roll back
        +-- verified ---------> ship / proceed, with audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team pilots 12-Factor Agents on 68 representative cases sampled from real traffic, stratified to include the hard slices named above rather than only routine ones. The baseline handles 44 cleanly; 24 cases (35%) expose the failure this lesson targets — the ones a demo set would have excluded. Applying the design end to end (not just the headline mechanism, but its gates, audit and fallback) resolves most of those 24 while adding measurable overhead per case, which the team prices explicitly against the cost of one failure reaching a user. The decision rule is pre-committed: ship only if the hard-slice success rate clears its bar with no guardrail breach, expand only if the unit economics hold at the next volume tier, and roll back on the named trigger rather than debating vibes after launch. Notice what the example is really testing: not whether the mechanism can work once, but whether its failure behaviour, evidence trail and cost stay acceptable when the awkward 35% arrives — because in production it always does.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Framework-managed agent | Fast prototype | Hidden state/context, undebuggable | Throwaway demos |
| 12-factor micro-agents | Own prompts/context/control flow/state | More explicit engineering | Production agents |
| Pure workflow, no LLM | Cheapest, most reliable | No judgement step | Fully mappable decisions |

The trade-off is never mechanism versus mechanism in the abstract; it is total cost of ownership — build, operate, evaluate, govern, and explain to a customer or regulator — against measured outcome in the segment you actually serve. The baseline row is not a straw man: if you cannot beat it on the hard slices with the guardrails intact, the honest answer is to ship the baseline and spend the complexity budget elsewhere.

## Failure modes & traps

Adding tools and prompt text to fix reliability instead of subtracting and owning. Framework-hidden state that cannot be paused, resumed or replayed. A further trap is sequencing: building the visible mechanism before the measurement that would tell you whether it works, so early wins are anecdotes and later regressions are undetectable. Finally, beware scope creep by analogy — a pattern that earned its complexity in one segment gets copied to segments where the baseline was already sufficient, and the organisation pays platform costs for prototype-sized problems.

## Interview follow-ups

**1. What is the single metric you would report weekly for 12-Factor Agents, and what guardrail triggers rollback?**
Anchor on outcome success per unit cost. Pre-commit the guardrail threshold before launch; a metric without a rollback trigger is reporting, not control.

**2. Where does this break first at ten times the volume, cost pressure or adversarial attention?**
Re-run the arithmetic in the formal framework with the binding constraint named — tokens, branching, concurrency, review capacity or credential scope — and fund the first mitigation before it binds.

**3. How do you evaluate quality before launch: what does the golden set look like?**
Stratified real cases including the hard and negative slices, human-labelled against a binary rubric, per-slice ship bars, and regression in CI whenever prompts, schemas, policies or models change.

**4. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to the wedge that proves the core hypothesis against the simplest baseline; name the falsifying evidence, the decision date and the owner in advance.

## Mastery check

- Explain 12-Factor Agents from first principles, including where the baseline wins.
- Rebuild one framework agent as explicit reducer + switch, add pause/resume + human-contact tool, compare failure modes
- Re-derive the worked-example arithmetic on your own numbers and state your ship / kill thresholds.
- Name the top three failure modes, their detection signals and their containment.
- Defend the design against the strongest alternative in the comparison table, by segment.

## Sources

- Dex Horthy, AI Engineer World's Fair 2025 https://www.youtube.com/watch?v=8kMaTybvDUw
- Creator posts above are starting points, not authority: re-verify fast-changing protocol, vendor and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
