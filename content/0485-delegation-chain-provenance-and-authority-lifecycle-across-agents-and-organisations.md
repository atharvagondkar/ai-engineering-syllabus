---
title: 'Delegation-chain provenance and authority lifecycle across agents and organisations'
group: Latest — Dec 2026 update
order: 485
---
# Delegation-chain provenance and authority lifecycle across agents and organisations

> L10. A2A deep-dive & MCP↔A2A composition (2026)

## Definition

Delegation-chain provenance and authority lifecycle across agents and organisations is the discipline of handling not last-caller only, cancelling a task does not reverse side effects as one designed system rather than as emergent behaviour of a model, a protocol or a vendor default. Human to agent to agent to tool attribution preserved end-to-end (not last-caller only), scoped/expiring delegated credentials carrying scope, limits, validity and revocation, authority expiry when the authorising employee changes role or leaves, portable verifiable authority a counterparty can check without a pre-existing relationship, and compensation/idempotency when a delegated write must be undone (cancelling a task does not reverse side effects). The definition matters because each noun in the title is a place where production systems quietly fail: unnamed, it is unowned; unowned, it is unmeasured; unmeasured, it is discovered by users.

> Evidence note: parts of the source material for this topic are author-reported, practice-style or commercially interested claims. Treat numbers as claims to re-derive on your own data, and verify protocol or vendor details against primary documentation before relying on them.

## Intuition

The moving parts are not last-caller only, cancelling a task does not reverse side effects; the design question is how they compose under failure, cost pressure and adversarial input, not whether each works in isolation.  The intuition to carry into interviews and design reviews is that the mechanism is the easy part. What separates a demo from a product is everything around it: who is allowed, what is verified, what it costs when it fails, and how you know. As an engineer your artefact is a tested mechanism: deterministic where possible, idempotent at every side effect, observable on every path, and proven against negative cases — denied, expired, duplicated and adversarial — not only the happy path.

## How it works / Formal framework

Decompose the design into components that can each be specified, tested and rolled back independently, then compose them behind explicit gates. Concretely, design and test each component on its own terms:

- **Not last-caller only.** Specify its inputs, outputs, owner and failure signal; if it cannot fail independently in a test, it is not yet designed.
- **Cancelling a task does not reverse side effects.** Define the negative cases first — denied, expired, duplicated, stale — because the happy path is the least informative test you will run.

The quantitative spine of the decision is:

$$\text{effective authority}=\text{grant}\cap\text{scope}\cap\text{validity window}\cap\text{not-revoked}$$

Authority is an intersection, re-evaluated at use time: a grant that has expired, exceeded scope, or been revoked authorises nothing, however convincing the original approval looked. Report these by segment and by hard slice, never only as a global average, and pair every headline metric with a guardrail that can stop a rollout. Version the whole unit — prompt, model, tools, policies, schemas and data — so any production outcome maps to exactly one deployable configuration, and keep a rollback that has itself been rehearsed.

## Diagram

```text
Delegation-chain provenance and authority lifecycle across agent
        |
        v
Not last-caller only
        |
        v
Cancelling a task does not reverse side effects
        |
        +-- guardrail breach --> stop, escalate, roll back
        +-- verified ---------> ship / proceed, with audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team pilots Delegation-chain provenance and authority lifecycle across agents and organisations on 85 representative cases sampled from real traffic, stratified to include the hard slices named above rather than only routine ones. The baseline handles 67 cleanly; 18 cases (21%) expose the failure this lesson targets — the ones a demo set would have excluded. Applying the design end to end (not just the headline mechanism, but its gates, audit and fallback) resolves most of those 18 while adding measurable overhead per case, which the team prices explicitly against the cost of one failure reaching a user. The decision rule is pre-committed: ship only if the hard-slice success rate clears its bar with no guardrail breach, expand only if the unit economics hold at the next volume tier, and roll back on the named trigger rather than debating vibes after launch. Notice what the example is really testing: not whether the mechanism can work once, but whether its failure behaviour, evidence trail and cost stay acceptable when the awkward 21% arrives — because in production it always does.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Trust the caller / discovery layer | Fast to ship | Discovery mistaken for permission | Never for writes or regulated data |
| Gate execution only | Stops bad calls | Agent still sees and tries forbidden tools; schema-token waste | Small, trusted tool sets |
| Filter discovery + gate execution + audit | Defence in depth, least privilege | Policy and registry operations to run | Enterprise and multi-tenant agents |

The trade-off is never mechanism versus mechanism in the abstract; it is total cost of ownership — build, operate, evaluate, govern, and explain to a customer or regulator — against measured outcome in the segment you actually serve. The baseline row is not a straw man: if you cannot beat it on the hard slices with the guardrails intact, the honest answer is to ship the baseline and spend the complexity budget elsewhere.

## Failure modes & traps

Long-lived shared credentials in agent context, which turn one prompt injection into standing access. Logging full sensitive payloads into the audit trail and recreating the leak you were preventing. A further trap is sequencing: building the visible mechanism before the measurement that would tell you whether it works, so early wins are anecdotes and later regressions are undetectable. Finally, beware scope creep by analogy — a pattern that earned its complexity in one segment gets copied to segments where the baseline was already sufficient, and the organisation pays platform costs for prototype-sized problems.

## Interview follow-ups

**1. What is the single metric you would report weekly for delegation-chain provenance and authority lifecycle across agents and organisations, and what guardrail triggers rollback?**
Anchor on outcome success per unit cost. Pre-commit the guardrail threshold before launch; a metric without a rollback trigger is reporting, not control.

**2. Where does this break first at ten times the volume, cost pressure or adversarial attention?**
Re-run the arithmetic in the formal framework with the binding constraint named — tokens, branching, concurrency, review capacity or credential scope — and fund the first mitigation before it binds.

**3. How do you evaluate quality before launch: what does the golden set look like?**
Stratified real cases including the hard and negative slices, human-labelled against a binary rubric, per-slice ship bars, and regression in CI whenever prompts, schemas, policies or models change.

**4. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to the wedge that proves the core hypothesis against the simplest baseline; name the falsifying evidence, the decision date and the owner in advance.

## Mastery check

- Explain delegation-chain provenance and authority lifecycle across agents and organisations from first principles, including where the baseline wins.
- Chain three agents across two trust domains with provenance tokens, revoke the root authority mid-flight, and prove downstream calls fail closed with a complete audit trail
- Re-derive the worked-example arithmetic on your own numbers and state your ship / kill thresholds.
- Name the top three failure modes, their detection signals and their containment.
- Defend the design against the strongest alternative in the comparison table, by segment.

## Sources

- Nick Lambert https://www.linkedin.com/posts/nick-lambert-gb_i-think-were-underestimating-how-difficult-activity-7534240090278100992-mftL (vendor post, commercial interest flagged)
- Creator posts above are starting points, not authority: re-verify fast-changing protocol, vendor and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
