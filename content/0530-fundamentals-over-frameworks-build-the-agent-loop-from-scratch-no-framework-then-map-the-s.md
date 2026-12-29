---
title: 'Fundamentals over frameworks: build the agent loop from scratch (no framework), then map the same primitives onto ADK, LangGraph, OpenAI Agents SDK and Microsoft Agent Framework'
group: Latest — Dec 2026 update
order: 530
---

# Fundamentals over frameworks: build the agent loop from scratch (no framework), then map the same primitives onto ADK, LangGraph, OpenAI Agents SDK and Microsoft Agent Framework

> L1. Agent runtime & harness engineering (2026) · Agent Engineer course

## Definition

Fundamentals over frameworks, as an exercise, means implementing the agent loop yourself — perceive, plan, act, observe — in plain code with no framework: message loop, tool dispatch with schema validation, stop conditions, budgets, retries, state checkpointing and tracing. Then rebuild the identical agent in ADK, LangGraph, the OpenAI Agents SDK and Microsoft Agent Framework, and diff what each owns versus hides: state model, human-in-the-loop, evals, deployment. The outcome is framework literacy grounded in primitives — you can debug below the abstraction, refuse a framework when it does not earn its keep, and migrate without rewriting prompts, tools and evals.

> Evidence note: Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled.

## Intuition

Frameworks hide exactly the things that break: when the loop stops, what state survives a crash, which tool call was retried, where the budget went. Engineers who have only used a framework debug by folklore; engineers who have written the loop recognise the framework's choices as choices. The course philosophy — understand the why before the how — becomes concrete here: the from-scratch build is small (a few hundred lines), and its value is not the code but the diff afterwards. Every framework feature maps to a primitive you wrote, or to a gap you deliberately left; either way you can now price it.

## How it works / Formal framework

- **The loop, explicitly.** Messages in, model call, tool calls out, results back, repeat until a stop condition: final answer, step/token/time budget, or a guardrail trip. Write stop conditions first; most runaway agents are missing budgets, not missing intelligence.

- **Tool dispatch and validation.** Schema-validate arguments before execution, return structured errors the model can recover from, make writes idempotent, and log every dispatch with its result. Tool contracts are product surface; keep them framework-neutral.

- **State and checkpointing.** Decide what state exists, where it lives, and what survives a crash mid-task. Checkpoint after irreversible steps; resume must re-validate approvals bound to action payloads, not replay them blindly.

- **Budgets, retries, failure semantics.** Per-task and per-node budgets (steps, tokens, wall-clock, cost); retries only where idempotent; partial failure degrades to a safe partial answer or human handoff with state intact — never a silent retry that double-charges.

- **Tracing and eval hooks.** Emit a trace per step (prompt, tool, result, cost, latency) from day one, and score trajectories, not just final answers. This is the seam frameworks sell hardest; building it once teaches you what to demand.

- **The four-framework diff.** Rebuild identically in ADK, LangGraph, OpenAI Agents SDK and Microsoft Agent Framework. Tabulate state model, HITL, eval, deployment and what each hides. Refuse the framework when your loop plus libraries is smaller than the framework's opinions.

$$ \text{agent} = \text{loop} + \text{tools} + \text{state} + \text{stop conditions} + \text{budgets} + \text{traces} $$

## Diagram

```text
From scratch: loop -> dispatch (validate) -> tools -> observe
  budgets/stop/checkpoint/trace written by you
  then same agent in ADK | LangGraph | OpenAI SDK | Microsoft
  diff: state model, HITL, evals, deployment, what is hidden
```

## Worked example

Hypothetical worked example (illustrative only). A ticket-triage agent built from scratch: 300 lines, explicit budget of eight steps, checkpoint after any write. The first production-style drill kills the process mid-refund; resume re-validates the approval instead of re-issuing it, because the checkpoint recorded the irreversible step. Rebuilt in four frameworks, the diff shows one hiding retries inside its tool node (double-write risk the team had to disable), one making trajectory eval native, one requiring its managed runtime for sessions. The team keeps the from-scratch loop for this narrow agent and adopts a framework for the next, delegation-heavy one — a decision they can now defend primitive by primitive. Invented scenario; the diff discipline is the lesson.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|

| From-scratch loop | Full control; debuggable; portable | You own durability, evals, tracing | Narrow agents, extreme audit/control |

| ADK | Sub-agent trees, state scopes, callbacks | Google gravity | Delegation-shaped, Vertex estate |

| LangGraph | Explicit graph state, checkpointing, HITL | Ceremony for open-ended agents | Durable, regulated workflows |

| OpenAI / Microsoft SDKs | Provider/enterprise-native speed | Provider/Azure gravity | Matching estate, fast iteration |

## Failure modes & traps

- Adopting a framework before you can name the primitives it owns for you.

- No stop conditions or budgets — the loop runs until the bill or the user stops it.

- Retries on non-idempotent writes hidden inside framework defaults.

- Prompts/tools/evals trapped in framework objects, so migration means rewrite.

- Treating the from-scratch build as production code to defend, rather than a diff instrument.

## Interview follow-ups

**1. What does a framework actually give you?**

State/checkpointing, HITL interrupts, tracing/eval plumbing, deployment path — priced against its state model and lock-in surface.

**2. When do you refuse the framework?**

Simple loop, extreme control/audit, or a state model that fights your tenancy — build thin, keep seams.

**3. How do you stop runaway agents?**

Step/token/time/cost budgets per node, delegation depth caps, guardrail trips in code, traces that show budget burn.

**4. What survives a crash mid-task?**

Checkpointed state after irreversible steps; resume re-validates approvals; idempotency keys prevent double effects.

**5. How do you migrate frameworks later?**

Portable prompts, tool contracts, eval sets and trace format; dual-run shadow; exit cost estimated at adoption.

## Mastery check

- Implement the loop from scratch: dispatch, validation, budgets, checkpoint, trace.

- Rebuild the same agent in two frameworks and diff primitives in a table.

- Kill the process mid-write and prove resume does not double-apply.

- Write the refuse-the-framework criteria for your next agent.

## Sources

- Seed post, Hossein Hashemi, 2026-12-28 — https://lnkd.in/p/dBBcBPmF (exact wording unverified in public search; FDE/business-value framing is the poster's, not the course's)

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md
