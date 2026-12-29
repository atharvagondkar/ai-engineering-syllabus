---
title: 'Google ADK hands-on: LlmAgent and sub-agent trees, sessions and state scopes (app/user/session/temp), tools and callbacks, built-in eval, deploying to Agent Runtime'
group: Latest — Dec 2026 update
order: 529
---

# Google ADK hands-on: LlmAgent and sub-agent trees, sessions and state scopes (app/user/session/temp), tools and callbacks, built-in eval, deploying to Agent Runtime

> L1. Agent runtime & harness engineering (2026) · Agent Engineer course

## Definition

Google ADK (Agent Development Kit) hands-on means building with its actual primitives rather than naming it in a platform comparison: an LlmAgent with a model, instruction and function tools; a sub-agent tree where a coordinator delegates to specialists; sessions with state in four scopes — app:, user:, session and temp:; callbacks before/after model and tool calls as the guardrail and telemetry seam; built-in eval sets scoring final answer and trajectory; and deployment to Agent Runtime (managed sessions, Memory Bank, tracing) versus self-hosted containers. The lesson is the build: ship one deployed agent with an eval report, then break it on purpose.

> Evidence note: Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled.

## Intuition

ADK's design centre is the delegation tree plus explicit state scopes. Most agent bugs in production are state bugs — scratch data persisted, one user's preferences leaking into another's session, shared config mutated per request — and ADK makes scope a naming decision you must get right on every write. Callbacks are the second centre: guardrails, PII scrubbing, approval gates and audit belong in code that runs around the model, not in prompt text the model may ignore. If you internalise scopes and callbacks, the rest — tools, eval, deployment — is ordinary engineering. If you treat ADK as 'prompt plus tools', you will ship the demo and debug the leak.

## How it works / Formal framework

- **LlmAgent and tools.** One agent: model, instruction, typed function tools with schemas the model can fill and structured errors it can recover from. Writes get idempotency keys; every tool runs under least-privilege credentials, never the developer's ambient access.

- **Sub-agent trees.** Coordinator owns routing/escalation policy; specialists own narrow tool sets. Delegation descriptions are contracts — vague descriptions cause misrouting and delegation loops. Cap depth and fan-out; give every node step, token and wall-clock budgets.

- **Sessions and state scopes.** app: shared config, user: profile/preferences, session task state, temp: within-turn scratch that must never persist. Anything customer-specific in app: is a cross-tenant leak waiting to happen; secrets and raw PII belong in none of them without a retention policy.

- **Callbacks as control plane.** before-model: PII scrub, policy injection. before-tool: approval gate and scope check bound to the exact action payload. after-tool: audit and redaction. after-model: output validation. This is where guardrails live; the prompt is advisory.

- **Built-in eval.** Eval sets scoring final answer and trajectory — right sub-agent, right tools, no forbidden calls — gated in CI on every prompt, tool or model change. Sample production traces back into the set so it tracks real failure modes.

- **Deploying to Agent Runtime.** Managed sessions, Memory Bank and tracing versus own containers on Cloud Run/GKE when VPC, residency or cost control demands it. Version agent, prompts and tools together; canary by tenant cohort; keep prompts/tools/evals portable as the exit seam.

$$ \text{state write} \rightarrow \text{scope} \in \{\text{app}, \text{user}, \text{session}, \text{temp}\} \qquad \text{temp} \Rightarrow \text{never persisted} $$

## Diagram

```text
Coordinator LlmAgent (routing, budgets)
  |- billing specialist (narrow tools, idempotent writes)
  |- technical specialist
  |- escalation specialist (HITL approval callback)
  state: app: config | user: prefs | session: task | temp: scratch
  callbacks wrap every model/tool call -> eval in CI -> Agent Runtime
```

## Worked example

Hypothetical worked example (illustrative only). Build a support agent: coordinator delegating to billing, technical and escalation specialists, CRM/ticketing tools, human approval before refunds enforced in a before-tool callback bound to the refund payload. State drill: a per-customer discount flag initially written to app: scope leaks across tenants in testing — caught by a two-tenant eval case, fixed by moving it to session scope. A sub-agent loop (billing delegating back to coordinator) is reproduced as a trajectory eval case and fixed with clearer delegation descriptions plus a depth budget. Deployed to Agent Runtime with tracing; eval report shows final-answer and trajectory pass rates per specialist. The scenario is invented; scope discipline, callback guardrails and trajectory evals are the skills being drilled.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|

| ADK sub-agent tree | Delegation-shaped agents; state scopes; Google runtime path | Google-stack gravity | Gemini/Vertex estate, routing-heavy agents |

| Single agent + many tools | Simplest; no routing errors | Context bloat; broad tool surface | Overlapping intents, small toolset |

| Workflow graph | Deterministic steps, model at judgement points | Ceremony for open-ended tasks | Regulated, known processes |

| From-scratch loop | Full control of state/stop conditions | You own evals, tracing, durability | Extreme control/audit needs |

## Failure modes & traps

- Guardrails in the system prompt instead of callbacks/code.

- Persisting temp:/scratch or PII into user: state; customer data in app: scope.

- Unbounded sub-agent fan-out with no budgets — cost and tail latency multiply per node.

- Eval on final answers only, ignoring trajectory and forbidden tool calls.

- Calling ADK or the course Anthropic's — ADK is Google's; the course is Osmani's personal repo.

## Interview follow-ups

**1. Where does conversation memory live, and what do you refuse to store?**

Session state plus curated long-term memory (Memory Bank) for facts; refuse raw PII/secrets; retention and deletion per tenant policy.

**2. A sub-agent loops delegating back to the coordinator. Detection and fix?**

Step/depth budgets and delegation-graph checks in callbacks; reproduce as a trajectory eval case; sharpen routing descriptions.

**3. Refund approval arrives 20 minutes later. State design?**

Suspend/resume with checkpointed state; approval token bound to the exact action payload, expiry, re-validation on resume.

**4. Agent Runtime vs own GKE deployment?**

Managed speed/tracing vs VPC/residency/cost/portability; either way keep prompts, tools and evals framework-neutral.

**5. How do you prove a prompt change did not regress billing?**

Eval set with trajectory scoring in CI, canary cohort, online acceptance/override metrics, rollback trigger.

## Mastery check

- Ship a deployed ADK agent: coordinator + specialists, narrow tools, eval report.

- Write state-scope rules and a two-tenant leak test.

- Implement approval, PII and audit callbacks; remove guardrails from the prompt.

- Reproduce a delegation loop as a trajectory eval case and fix it.

## Sources

- Seed post, Hossein Hashemi, 2026-12-28 — https://lnkd.in/p/dBBcBPmF (exact wording unverified in public search; FDE/business-value framing is the poster's, not the course's)

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md
