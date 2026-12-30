---
title: 'Simplest-system ladder in code: rules → ML → LLM → RAG → tools → workflow → agent, and the evidence that earns each rung'
group: Latest — Dec 2026 update
order: 539
---

# Simplest-system ladder in code: rules → ML → LLM → RAG → tools → workflow → agent, and the evidence that earns each rung

> AI feature marble run · AI Engineering

## Definition

The simplest-system ladder is an approach-selection discipline: solve each sub-problem with the least powerful mechanism that meets its accuracy, auditability, latency and cost requirements, and climb only on measured evidence. The rungs, in order, are deterministic **rules** for exact/auditable limits, classical **ML** for labelled prediction from historical data, a bare **LLM** for summarising, extracting or transforming provided text, **RAG** when facts are private or changing, **tools** when the system must act or fetch current state, a **workflow** when the process steps are known, and an **agent** only when the next step must be chosen dynamically. Each rung adds a failure surface and an eval burden; the ladder prices that before you buy it.

> Evidence note: seed post by Bhavishya Bharadwaj, 2026-12-28; ladder framing also in Lakin Mohapatra (slug-derived name) and rules-vs-ML posts below. Creator claims are author-claimed/unverified. Hypothetical numbers are labelled.


## Diagram

```text
Rules -> ML -> LLM -> RAG -> Tools -> Workflow -> Agent
  |        each rung adds failure surface + eval burden
  v
climb only on measured evidence; demote when traces show unused complexity
```

## Why the order matters

Complexity compounds. Rules fail loudly and deterministically; ML fails by drift; an LLM fails fluently; RAG adds retrieval misses that look like reasoning failures; tools add side effects; workflows add state; agents add loop cost and step-choice entropy. Starting at the top for a problem a lower rung solves means paying every failure surface at once and being unable to attribute errors. Starting low gives you a baseline, labelled data, and traces — exactly the evidence that justifies climbing.

## The ladder with escalation criteria

```text
Rules     exact limits, eligibility, validation, billing maths
  ^ climb when: rule coverage plateaus, exceptions dominate,
  |             labelled outcomes exist and pattern >> logic
ML        prediction from labelled history (churn, abuse, routing)
  ^ climb when: input is messy language, not features
LLM       summarise / extract / transform provided text, structured out
  ^ climb when: facts are private or change faster than prompts
RAG       grounded answers over a changing corpus, cited-or-abstain
  ^ climb when: system must act or read current state
Tools     typed calls, approval above caps, idempotency, audit
  ^ climb when: steps are known but branching/state is real
Workflow  deterministic orchestration, retries from structured state
  ^ climb when: traces show step choice is genuinely dynamic
Agent     model-directed loop, step/tool/spend limits, HITL gates
```

Per rung, specify four things in code, not in a slide: the **eval** (unit tests for rules; precision/recall at an operating threshold for ML; field-level accuracy and abstention rate for extraction; recall@k plus groundedness for RAG; side-effect success and duplicate-action rate for tools; completion and rollback rate for workflows; verified task completion per unit cost for agents), the **cost shape** (per call, per completed task including retries), the **latency budget**, and the **failure mode** you will monitor in production.

A useful climb test is whether the lower rung's error is *structural* or *tunable*. If rules miss because the pattern is genuinely statistical, ML earns its rung. If extraction misses because the answer is not in the provided text, RAG earns its rung. If a workflow's branches explode because the next step depends on open-ended findings, an agent may earn its rung. If the error is tunable — a threshold, a prompt, a schema — climbing just relocates it somewhere harder to debug.

## Refund-code example, end to end

One roadmap, every rung in its place. Refund cap and eligibility: **rules** in code, hard caps enforced in permissions and the payment system, which rejects over-cap actions regardless of what any model says. Churn/abuse risk: **ML** on labelled history, precision/recall chosen by which error costs more, drift-monitored, intervention-logged so retraining does not learn its own offers. Messy support notes into structured fields: bare **LLM**, structured output with schema validation, low-confidence fields routed to humans, original note linked for audit. Policy text that changes monthly: **RAG** with effective-date precedence and cited-or-abstain. Issuing the refund: a **tool** behind human approval above a small cap, idempotent, fully logged. The dispute process with known steps: a **workflow** with retries from structured state, not transcript replay. Open-ended fraud investigation across systems: possibly an **agent**, with step, tool and spend limits and human gates before anything irreversible — and only after traces prove step choice is dynamic.

Notice the composition: rules guard the LLM, ML scores route work to LLM or human, tools execute what workflows decide. The ladder is per sub-problem, not per product; mature systems use several rungs at once, each where it is strongest.

## De-escalation is part of the ladder

Traces often show complexity is unused: an agent that always takes the same three steps is a workflow with extra cost; RAG that always retrieves the same two documents is a prompt; an LLM scoring risk worse than a logistic regression is a liability. Demoting a rung when evidence says so is engineering progress, and the regression eval per rung is what makes demotion safe: climbing or descending must never silently drop the lower rung's guarantees, especially deterministic caps.

## Worked example (hypothetical)

Hypothetical: a team proposes an agent for carrier selection. The ladder asks for the baseline first: rules on weight, zone and service level cover 88% of shipments deterministically in two weeks. Instrumenting the remaining 12% produces labelled outcomes; ML on those labels lifts coverage to 96% with calibrated confidence, and only the residual ambiguous cases route to a human. The agent was never built, and the two rungs that shipped are testable, auditable and cheap per completed task. All numbers hypothetical; the sequence — rules, instrument, ML, human residual — is the reusable part. Author anecdotes in the sources make the same claim with their own figures, which are author-claimed/unverified.

## Ladder vs platform-first vs model-first

| Starting point | First artefact | Typical failure |
|---|---|---|
| Platform-first | Vendor/agent framework integration | Deterministic pieces inherit probabilistic failure; exit cost before value |
| Model-first | Prompt or fine-tune demo | No baseline, no labels, caps in the prompt, eval invented afterwards |
| Ladder | Rules baseline plus instrumentation | Slower demo; occasionally a rung is skipped that evidence would have justified |

The ladder is not anti-AI; it is pro-evidence. It front-loads the artefacts every later rung needs anyway — deterministic guardrails, labelled outcomes, traces, a frozen eval, cost per completed task — and it makes each climb a measured decision with a rollback. In interview terms, naming the rung you would *not* build, and the trigger that would change your mind, signals more seniority than proposing the most powerful mechanism in the room. The same applies in design reviews: ask for the baseline, the labelled data, and the trace evidence before approving a climb, and ask what gets demoted if the traces show the complexity is unused.

## Traps

- Prompt-enforced caps: a limit the model can talk itself out of is not a limit.
- LLM-as-scorer where labelled data exists: uncalibrated, expensive, impossible to threshold honestly.
- RAG for transforming provided text, or an agent for a known process: buying failure surfaces you do not need.
- Climbing to fix a tunable error (threshold, schema, prompt) and relocating it somewhere un-debuggable.
- No regression eval per rung, so a climb silently drops deterministic guarantees.

## Follow-ups

1. **When does ML beat rules?** When labelled outcomes exist, variance is high, and rule coverage has plateaued — measured, not vibes.
2. **Bare LLM or RAG?** If the facts are in the provided text, bare LLM; if private/changing, RAG with citations and abstention.
3. **Workflow or agent?** Known steps: workflow. Dynamic step choice proven in traces: agent, with limits.
4. **Where do caps live?** Code, permissions and downstream systems — never only the prompt.
5. **How do you prove a climb helped?** Same frozen eval, per-slice, plus cost per completed task before and after.

## Mastery check

Take one roadmap feature, assign each sub-problem a rung, write the trigger metric that would justify climbing each one, and name one rung you would demote in a system you know, with the trace evidence you would collect first.

## Sources

- Bhavishya Bharadwaj, 2026-12-28 — https://lnkd.in/p/dFNWYjDy (author-claimed/unverified)
- Lakin Mohapatra (slug-derived name), simplest-system ladder — https://www.linkedin.com/posts/lakin-mohapatra_one-of-the-most-expensive-mistakes-in-ai-activity-7508503675657412609-p0Xp (author-claimed/unverified)
- Amrita S Rao (slug-derived name), rules over ML — https://www.linkedin.com/posts/amritasrao_agenticai-aiproductmanagement-activity-7438310887452680193-4H96 (author-claimed/unverified)
- Anthropic, Define success criteria and build evaluations — https://platform.claude.com/docs/en/test-and-evaluate/develop-tests
