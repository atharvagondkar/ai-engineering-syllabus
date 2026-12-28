---
title: Beyond vibe coding: disciplined coding-agent workflows
group: TRACK C — AI Engineering (builder track)
order: 460
---
# Beyond vibe coding: disciplined coding-agent workflows

> C1. Software engineering foundations [P1/L3]

## Definition

Disciplined coding-agent workflow is the set of engineering practices that make AI-generated code trustworthy at production standard: spec-first prompting, small reviewable diffs, tests and evaluations as gates, deliberate context management, and human review that checks behaviour rather than style. It is the deliberate opposite of "vibe coding" — accepting generated code because it looks plausible and seems to run. The distinction is not enthusiasm for or against agents; it is whether the same quality bar applied to human code — specification, tests, review, observability — is applied to agent output, with extra controls where agents characteristically fail.

## Intuition

A coding agent is a very fast junior engineer with an enormous memory of patterns, no accountability, and a tendency to sound confident while inventing APIs, skipping edge cases, or quietly changing behaviour outside the requested scope. Unstructured prompting exploits the speed and inherits the failure modes. Discipline converts the agent into a force multiplier by constraining the blast radius: a written spec defines done, small diffs keep review feasible, tests act as an objective gate the agent cannot charm, and version control makes every step reversible. The engineer's job shifts from typing code to specifying, decomposing, verifying, and integrating — skills that were always the senior part of the job.

## How it works / Formal theory

Start with a spec: problem, constraints, interfaces, acceptance criteria, and non-goals. Ambiguity in the spec becomes plausible-but-wrong code, so spec quality bounds output quality. Decompose work into tasks small enough that a diff can be reviewed in minutes and tested in isolation; review defect detection falls sharply as diff size grows, so small diffs are a quality mechanism, not bureaucracy. Provide context deliberately: relevant files, conventions, examples of similar code, and the test command — not the whole repository dumped indiscriminately, which dilutes attention and inflates cost.

Verification is layered. Existing test suites must pass unchanged unless the spec says otherwise; new behaviour needs new tests, ideally written or at least specified before implementation so the agent cannot write tests that merely ratify its own code. Type checking, linting, static analysis, and security scanning run as automated gates. For behaviour that unit tests capture poorly — prompt changes, retrieval quality, agent trajectories — evaluations with labelled cases serve as the gate, with thresholds agreed in advance. A useful mental model is expected cost:

$$E[cost] = C_{generate} + C_{review} + P(defect) \times C_{escape}$$

Agents slash $C_{generate}$. Discipline exists to keep $P(defect)$ and $C_{escape}$ from rising enough to erase the gain. Every practice maps to a term: specs and small diffs reduce $P(defect)$; tests and evals catch defects before escape; review time is the price paid deliberately. If review is skipped, $C_{review}$ falls but $P(defect) \times C_{escape}$ rises — the classic vibe-coding trade, invisible until production.

Context management across a session matters: summarise decisions, pin constraints, restart fresh for unrelated tasks, and treat the agent's memory of the codebase as a cache that can be stale. Knowing when to write code yourself is part of the discipline: intricate algorithms, security-critical paths, subtle concurrency, or areas where you cannot specify acceptance criteria are often faster and safer by hand, with the agent assisting on boilerplate, tests, or exploration. Finally, record what the agent produced and how it was verified; provenance helps future debugging and honest incident analysis.

## Diagram

```text
Spec (problem, constraints, acceptance criteria, non-goals)
   |
   v
Decompose -> small task -> agent generates diff
   |                            |
   |                            v
   |                   Gates: tests, types, lint,
   |                          security scan, evals
   |                            |
   +---- fail: feedback --------+
                                v pass
                        Human review (behaviour,
                        scope, edge cases)
                                |
                                v
                        Merge, observe, iterate
```

## Worked example

Hypothetical figures from a plausible team experiment. A feature estimated at 10 engineer-hours by hand is attempted two ways. Unstructured prompting: generation takes 1 hour, but the diff is 900 lines, review takes 3 hours, two defects escape to staging, and rework takes 4 hours — total 8 hours plus incident risk. Disciplined workflow: spec writing 1 hour, decomposition into five tasks, generation 1.5 hours total, automated gates catch three defects immediately, review of five small diffs takes 1.5 hours, one minor rework takes 0.5 hours — total 4.5 hours with tests added. The generation time barely differs; the saving comes from defect economics. Cost the agent itself: at a hypothetical USD 0.40 per task in model spend, five tasks cost USD 2, negligible against engineer time, which is why optimising token spend while skipping review is exactly backwards. The transferable method is to measure defect rate, review time, and rework per approach on your own codebase rather than trusting anyone else's productivity claim.

## Comparisons & trade-offs

| Approach | Speed to first code | Defect risk | Review burden | Best for |
|---|---|---|---|---|
| Vibe coding | Fastest | High, hidden | Low until it breaks | Throwaway prototypes |
| Spec-first, small diffs | Fast | Managed | Moderate, predictable | Production features |
| Tests/evals as gates | Fast | Lower escape rate | Focused on behaviour | Refactors, agent changes |
| Hand-written, agent-assisted | Slower | Lowest for subtle logic | Normal | Security, concurrency, algorithms |
| Fully autonomous agent | Fast, unattended | Highest variance | Post-hoc archaeology | Sandboxed, verifiable tasks |

## Failure modes & traps

Accepting code because it runs once on the happy path. Letting the agent write both implementation and tests with no independent specification, so tests encode the bug. Giant diffs nobody truly reviews. Context rot: long sessions where early constraints are forgotten and the agent reintroduces fixed bugs. Invented APIs and dependencies — including packages that do not exist, a supply-chain hazard if names are later registered maliciously. Silent scope creep: refactors, renamed interfaces, or weakened validation bundled into a feature diff. Weakening or deleting failing tests to go green. Treating agent confidence as evidence. Each trap has a mechanical counter: spec, diff-size limits, independent tests, fresh sessions, dependency verification, scope checks in review, and gates that fail on test deletion.

## Interview follow-ups

**1. How do you keep agent-generated code production-ready?** Spec-first tasks, small diffs, automated gates (tests, types, lint, security, evals), human review of behaviour and scope, and observability after merge — the same bar as human code plus controls for agent-specific failures.

**2. The agent's tests all pass. Why might you still not trust it?** If the agent wrote tests from its own implementation, they may ratify bugs. Independent acceptance criteria, mutation-style checks, and review of test quality address this.

**3. When do you write code yourself instead?** When acceptance criteria are hard to specify, the logic is subtle or security-critical, or review would cost more than writing — the expected-cost equation decides, not pride.

**4. How do you measure whether agents help your team?** Defect escape rate, review time, rework, and cycle time per comparable task, with and without the workflow; generation speed alone is a vanity metric.

**5. How do you manage context for a large codebase?** Curate relevant files and conventions per task, summarise decisions, keep tasks small and sessions scoped, and verify the agent's claims against the actual code rather than its recollection.

## Mastery check

- Write a spec with acceptance criteria and non-goals for a feature, then decompose it into reviewable tasks.
- Define gates that would catch invented APIs, weakened tests, and scope creep automatically.
- Compute expected cost for vibe versus disciplined workflows using your own defect and review numbers.
- State three situations where you would not delegate to an agent, and why.

## Sources

- Addy Osmani via Divyesh Dixit, LinkedIn post: https://www.linkedin.com/posts/divyesh-dixit_your-ai-coding-feed-is-probably-full-of-hype-activity-7464290474762289152-LIAE
