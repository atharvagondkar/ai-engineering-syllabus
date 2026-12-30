---
title: 'LangChain 1.x layering in code: LangGraph runtime, create_agent plus middleware framework, Deep Agents harness, LangSmith platform — and what happened to chains and LCEL'
group: Latest — Dec 2026 update
order: 543
---
# LangChain 1.x layering in code: LangGraph runtime, create_agent plus middleware framework, Deep Agents harness, LangSmith platform — and what happened to chains and LCEL

> LangChain vs LangGraph, post-1.0 · AI Engineering

## Definition

Since LangChain and LangGraph both reached 1.0 on 22 October 2025, the correct mental model is a stack, not a choice between two peers. **LangGraph is the low-level orchestration runtime**: a state graph of nodes and edges (including conditional edges and cycles) with durable execution, checkpointing, streaming, interrupts for human-in-the-loop (HITL), time travel and fault tolerance. **LangChain 1.x is the agent framework built on top of that runtime**: its standard entry point, `create_agent`, plus a middleware system for customising the agent loop, plus model/tool/message abstractions and integrations. **Deep Agents is a third, higher layer — an opinionated agent harness**: the core LangChain agent plus built-in planning/to-dos, a virtual filesystem for context, subagent spawning, skills, long-term memory and summarisation. **LangSmith is not a fourth framework at all**; it is the separate agent-engineering platform — tracing/observability, offline and online evals, annotation/human review, prompt/context hub, and Agent Server deployment — and it is framework-agnostic. Choosing LangChain is therefore choosing a higher abstraction level on the same runtime, not combining two competitors; the still-common claim that "LangGraph is built on top of LangChain" inverts the runtime relationship and is wrong.

> Evidence note: this lesson was triggered by a public explainer post, "LangChain vs LangGraph: Choosing the Right AI Framework" (published 2026-12-26, https://lnkd.in/p/dHFECXZN; author unverified in public fetch, so no attribution is made here). Its conclusion — not competitors, choose by architecture rather than by "most advanced" — is sound, but its framing (LangChain = sequential chains/RAG, LangGraph = the complex/stateful/HITL option) is the pre-1.0 model and is corrected below from primary sources. Creator references: Tarun Jangra's post (author claims unverified) states the current layering correctly; Muhammad Huzaifa Khan (name slug-derived, labelled; author claims unverified) supplies the plain-Python counterpoint. Unverified snippet claims circulating with this topic (rewrite statistics, token-cost multipliers, checkpoint-security claims) are deliberately not cited. Hypothetical numbers below are labelled.

## Intuition

The pre-1.0 picture — a chain runs start-to-finish once, a graph branches and loops, so pick LangChain for simple RAG and LangGraph when you need state, loops or approvals — fails in both directions after 1.0. It fails upward: a `create_agent` agent already loops (model → tools → model), already persists state through a checkpointer, already streams, and already supports HITL approval middleware, because the agent you get is a LangGraph graph underneath. A team that says "we use LangChain, not LangGraph, so we have no HITL or checkpointing yet" has the capabilities in the building and does not know it. It also fails downward: a purely linear, deterministic pipeline can still be worth expressing as a LangGraph graph of sequential nodes, precisely to buy checkpointing, resume-after-crash and interrupt points — linearity is not an argument against the runtime. The real axes are abstraction versus control and determinism versus agency. LangGraph-direct maximises determinism and explicit topology; LangChain's `create_agent` sits in the middle (a standard loop you customise through middleware); Deep Agents maximises agency (planning, subagents, filesystem context) at the cost of more tokens, latency and opacity. The official rule of thumb has moved up a layer accordingly: start high — Deep Agents for a capable general agent, `create_agent` for a bespoke harness — and drop down to LangGraph only when the control flow cannot be expressed at the higher layer. And keep the zeroth option in view: neither — a plain provider SDK call or a hand-rolled loop — which wins for a single LLM call, ultra-low-latency paths, and some proprietary-at-scale systems where framework overhead and lock-in are the dominant costs.

## How it works / Formal framework

- **LangGraph runtime.** You define state (a typed schema with reducers deciding how concurrent updates merge), nodes (functions that read state and return updates), and edges (fixed, conditional, or fan-out via `Send`). Execution proceeds in super-steps; a checkpointer saves state at each super-step, organised into threads identified by `thread_id`. Checkpointers are the load-bearing piece: they are required for HITL (inspect, interrupt, approve, resume), conversational memory, time travel/forking from an earlier checkpoint, fault tolerance and pending-writes recovery after a crash mid-super-step. Streaming modes include `updates` (per-step state changes), `messages` (tokens), `custom` (your own events) and `values` (full state); the v2 streaming format requires LangGraph 1.1 or later. There is also a Functional API for expressing the same runtime semantics in ordinary-looking code.
- **LangChain framework: `create_agent` + middleware.** `create_agent` builds the standard agent loop — model call, tool dispatch, repeat until no tool calls or a stop condition — as a LangGraph graph, so persistence, streaming, HITL and time travel come with it; you do not need to learn LangGraph to use those features, but they are LangGraph features. Middleware is the defining customisation surface of v1: hooks `before_agent`, `before_model`, `wrap_model_call`, `wrap_tool_call`, `after_model` and `after_agent` let you inject context, redact, summarise, retry, gate or rewrite around model and tool calls without forking the loop. Prebuilt middleware includes `PIIMiddleware`, `SummarizationMiddleware` and `HumanInTheLoopMiddleware` (approve / edit / reject / respond per tool call, with state persisted via checkpointer + `thread_id` while a human decides). `create_agent` replaces the deprecated `langgraph.prebuilt.create_react_agent`; tutorials using that, or `AgentExecutor`, are pre-1.0 and should be labelled as such.
- **Deep Agents harness.** `create_deep_agent` is, in the vendor's own description, the core LangChain agent plus a bunch of middleware: planning/to-do tooling, a virtual filesystem so large context lives in files the agent reads selectively instead of in the prompt, subagent spawning for context isolation, skills, long-term memory and automatic summarisation. It is the right starting point when the task is open-ended and long-horizon and you want those behaviours without assembling them; it is the wrong starting point when every step must be deterministic, auditable or cheap, because agency is bought with tokens and variance. All three layers compose: a `create_agent` or `create_deep_agent` agent can be a node inside a hand-written LangGraph workflow, and a LangGraph workflow can be exposed as a tool to a higher-layer agent.
- **LangSmith platform.** Tracing, evals (offline datasets, online/LLM-as-judge, Align Evals from human annotation), monitoring, and deployment via Agent Server (persistence, task queues, HITL pauses, scaling, MCP/A2A surfaces) live in LangSmith, not in either framework. The older "LangSmith = CCTV/debugger" framing understates evals and deployment. Because it is framework-agnostic, adopting LangSmith does not commit you to LangChain/LangGraph, and leaving LangChain does not force you to leave LangSmith — keep the platform decision separate from the framework decision.
- **What happened to chains and LCEL.** LangChain 1.0 streamlined the `langchain` package to agent building blocks. Legacy chains (`LLMChain`, `ConversationChain` and friends), old retrievers, the indexing API, hub, some embeddings/parsers and `langchain-community` re-exports moved to the `langchain-classic` package; already-deprecated APIs slated for removal were deleted. LCEL — the pipe-composition model, `prompt | model | parser`, built on Runnables in `langchain-core` — is a different story: it still appears in current integration documentation and LangGraph streaming docs still discuss migrating large LCEL apps, so no official deprecation or removal of LCEL was found as of December 2026. The accurate statement is that LCEL is no longer the headline LangChain programming model — agents and middleware are — not that LCEL is deprecated, and certainly not that "LangChain = LCEL chains". Legacy 0.3/0.4 lines were in maintenance until December 2026, i.e. effectively end-of-maintenance now; 1.0 is designated LTS, with deprecated features in 1.x kept working through the 1.x series and removal only at 2.0.
- **Interrupt/resume semantics that bite.** An interrupt pauses execution durably: state is checkpointed, the process can die, and days later `Command(resume=...)` continues the thread. The catch is granularity — checkpointing is at node boundaries, so a resumed node re-runs from its start. Any side effect performed before the interrupt call inside that node (a payment, an email, a non-idempotent POST) will execute again on resume unless you make it idempotent or move it after the interrupt / into its own node. Design rule: nodes that interrupt must be safe to re-enter; give side effects idempotency keys derived from thread and step identity, and test the pause-kill-resume path, not just the happy path.
- **Neither / plain SDK.** A single structured LLM call needs no framework: call the provider SDK, validate the output, done. A small agent loop — think, act, check, with a max-steps brake and a human gate before irreversible actions — is a few dozen lines of plain Python, and writing it once is the fastest way to understand what `create_agent` is hiding. Frameworks earn their keep when you need durable state across processes, approvals that pause for hours, many models/tools, streaming UX, evals and tracing, or a team maintaining the system. Price the overhead honestly: abstraction debugging cost, version churn, token/latency overhead of harnesses, and exit cost if the abstraction becomes the ceiling.

$$ \text{abstraction altitude} \uparrow \;\Rightarrow\; \text{time-to-ship} \downarrow,\; \text{control} \downarrow,\; \text{token/variance cost} \uparrow \qquad \text{drop a layer only when control flow cannot be expressed above} $$

## Comparison table

| Layer | Entry point | You own | Runtime gives you | Reach for it when | Avoid / drop down when |
|---|---|---|---|---|---|
| Deep Agents (harness) | `create_deep_agent` | Task, tools, skills, guardrails | Planning, filesystem context, subagents, memory, summarisation on LangGraph | Open-ended, long-horizon agent; want batteries included | Deterministic/audited steps; tight token or latency budget |
| LangChain 1.x (framework) | `create_agent` + middleware | Loop customisation via hooks; tools; context policy | Checkpointing, streaming, HITL, time travel (via LangGraph) | Standard agent loop with bespoke policy (PII, approval, summarisation) | Custom topology: fixed code steps interleaved with agentic steps |
| LangGraph 1.x (runtime) | `StateGraph` / Functional API | State schema, nodes, edges, reducers | Durable execution, interrupts, forking, fault tolerance | Explicit control flow, mixed deterministic + agentic workflow, resume semantics matter | You would only rebuild the standard loop by hand |
| LangSmith (platform) | SaaS / self-hosted; env-var tracing | Datasets, evaluators, review queues | Tracing, offline/online evals, Agent Server deployment | Any layer above (or another stack) needs observability/evals/deploy | Treating it as a framework choice; it is orthogonal |
| Neither (plain SDK / loop) | Provider SDK | Everything | Nothing | Single call, ultra-low latency, learning, proprietary ceiling | Durable pause/resume, approvals, team-scale maintenance |
| Legacy (`langchain-classic`, LCEL) | `LLMChain`, `prompt \| model \| parser` | Migration path | Maintenance-mode compatibility | Existing pre-1.0 code you have not migrated yet | New builds; teaching it as current LangChain |

## Worked example / code sketch

Scenario (hypothetical): a refund agent that may issue refunds up to a limit automatically, but a human must approve larger ones, and the approval may take two days. The pre-1.0 reflex is "approval means LangGraph, so rewrite as a graph". The post-1.0 answer is `create_agent` with HITL middleware and a checkpointer — the graph is already underneath:

```python
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver  # prod: durable saver (Postgres/Redis)

agent = create_agent(
    model="your-model",
    tools=[lookup_order, issue_refund],          # issue_refund: idempotency-keyed by order_id
    middleware=[HumanInTheLoopMiddleware(
        interrupt_on={"issue_refund": {"allowed_decisions": ["approve", "edit", "reject"]}},
    )],
    checkpointer=InMemorySaver(),
)
cfg = {"configurable": {"thread_id": "refund-case-4815"}}
result = agent.invoke({"messages": [{"role": "user", "content": "Refund order 4815, item arrived broken."}]}, cfg)
# result contains an interrupt: state is checkpointed under thread_id; process may exit.
# Two days later, after a human approves in your UI:
from langgraph.types import Command
result = agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), cfg)
```

Three details decide whether this is production-grade. First, the checkpointer must be durable in production — an in-memory saver loses the paused approval on restart, which silently converts HITL into a demo. Second, `issue_refund` must be idempotent (keyed by order/case identity), because resume re-enters at a node boundary and retries happen; "the human approved once" must not become "the refund executed twice". Third, know the drop-down trigger in advance: if policy becomes "deterministic eligibility check, then agent gathers evidence, then fixed fraud-screen call, then approval, then fixed ledger write" — a topology with mandated non-agentic steps in mandated positions — that is when you hand-write the `StateGraph`, keeping the `create_agent` agent as one node inside it. You drop down for topology, not for "complexity" in the abstract.

## Diagram

```text
Determinism <------------------------------------------> Agency
LangGraph runtime        LangChain framework       Deep Agents harness
StateGraph, checkpoints  create_agent + middleware create_deep_agent
interrupts, streaming    (runs ON LangGraph)       (core agent + middleware)
        ^                        ^                          ^
        |  drop down for         |  start here for a        |  start here for a
        |  custom topology       |  bespoke agent loop      |  capable general agent
        +------------------------+--------------------------+
        LangSmith platform (orthogonal): tracing, evals, review, Agent Server
        Neither: plain SDK call / hand-rolled loop (single call, low latency, learning)
        Legacy: langchain-classic chains; LCEL/Runnables in langchain-core (not headline)
```

## Failure modes and traps

- **Teaching or deciding from the pre-1.0 dichotomy.** "LangChain for simple RAG, LangGraph for stateful/HITL" leads teams to rewrite working `create_agent` systems to "get" checkpointing they already have, and to miss middleware as the policy surface. Date-stamp framework advice; anything mentioning `LLMChain`/`AgentExecutor`/`create_react_agent` as current is legacy.
- **Inverted layering.** "LangGraph is built on top of LangChain" appears in many posts and is wrong about the runtime relationship; it produces nonsense migration plans ("upgrade to LangGraph later") for systems already running on it.
- **HITL without durable checkpointing.** Approval middleware with an in-memory checkpointer, or no `thread_id` discipline, loses paused work on deploy/restart. HITL correctness = durable saver + stable thread identity + resume path tested under process death.
- **Non-idempotent side effects around interrupts.** Resume re-runs the interrupted node from its start; payments/emails/writes placed before the interrupt, or without idempotency keys, duplicate. This is the single most expensive misunderstanding in this stack.
- **Harness by default for deterministic work.** Deep Agents on a fixed, auditable pipeline buys planning/subagent token spend and variance you then have to eval away. Agency is a cost centre; spend it where the task is genuinely open-ended.
- **Hand-rolling the standard loop in LangGraph.** Writing StateGraph boilerplate that exactly reproduces model→tools→model, with no custom topology, is control theatre: more code, same behaviour, slower iteration than `create_agent` + middleware.
- **Framework for a single call.** Wrapping one structured extraction call in an agent framework adds latency, debugging surface and version risk for zero capability. The neither option is a real option; name it in design reviews.
- **Confusing platform with framework.** Rejecting LangSmith because "we left LangChain", or adopting LangChain because "we use LangSmith", couples two independent decisions. Evaluate tracing/evals/deployment separately.

## Interview questions and follow-ups

1. **"We use LangChain, not LangGraph, because we don't need HITL yet." What is wrong with that sentence in 2026?** Answer: since 1.0, LangChain's `create_agent` runs on the LangGraph runtime, so checkpointing, streaming, HITL and time travel are already available via middleware + checkpointer; the real decision is abstraction altitude (harness vs framework vs runtime vs plain SDK), not feature access. Follow-up: what would actually force a drop to hand-written `StateGraph`? (Custom topology — mandated deterministic steps interleaved with agentic steps — not complexity in the abstract.)
2. **An approval pauses an agent for two days. Walk through state, checkpointing and what re-executes on resume.** Answer: state checkpointed per super-step under `thread_id` in a durable saver; resume via `Command(resume=...)`; the interrupted node re-runs from its start, so side effects need idempotency keys or placement after the interrupt. Follow-up: how do you test this? (Pause, kill the process, resume, assert exactly-once side effects.)
3. **Where does middleware sit, and what would you implement as middleware rather than as a tool or a prompt instruction?** Answer: hooks around agent/model/tool calls (`before/wrap/after`); PII redaction, summarisation/context policy, approval gating and retry policy belong in middleware because they must hold regardless of what the model decides; tools are model-chosen capabilities, prompts are advisory. Follow-up: Deep Agents is "core agent plus middleware" — what does that tell you about building your own harness?
4. **What happened to chains and LCEL in LangChain 1.0?** Answer: legacy chains/retrievers/hub moved to `langchain-classic`; `create_react_agent` deprecated in favour of `create_agent`; LCEL/Runnables remain in `langchain-core` with no official deprecation found, but agents/middleware are the headline model. Follow-up: a tutorial uses `from langchain.chains import LLMChain` — how do you label and migrate it?
5. **When would you use neither LangChain nor LangGraph?** Answer: single LLM call, ultra-low-latency path, learning the loop, or proprietary-at-scale where overhead/lock-in dominates; plain SDK or a hand-rolled think-act-check loop with max-steps brake and human gate. Follow-up: what evidence would make you adopt the framework later? (Durable pause/resume, approvals, streaming UX, evals/tracing, team maintenance load.)

## Sources (primary, with dates)

- Runtimes, frameworks, and harnesses — https://docs.langchain.com/oss/python/concepts/products — updated 2026-12-11
- What's new in LangChain v1 (`create_agent`, middleware, built on LangGraph, `langchain-classic`) — https://docs.langchain.com/oss/python/releases/langchain-v1 — updated 2026-11-12
- LangChain v1 migration guide — https://docs.langchain.com/oss/python/migrate/langchain-v1 — crawled Dec 2026
- Checkpointers — https://docs.langchain.com/oss/python/langgraph/checkpointers — crawled Dec 2026
- Human-in-the-loop (LangChain middleware) — https://docs.langchain.com/oss/python/langchain/human-in-the-loop — crawled Dec 2026
- Streaming (LangChain) — https://docs.langchain.com/oss/python/langchain/streaming — crawled Dec 2026
- Thinking in the Graph API — https://docs.langchain.com/oss/python/langgraph/thinking-in-graph-api — crawled Dec 2026
- Deep Agents overview — https://docs.langchain.com/oss/python/deepagents/overview — updated Dec 2026
- Deep Agents vs LangChain vs LangGraph (blog) — https://www.langchain.com/blog/deep-agents-vs-langchain-vs-langgraph — published 2026-08-06
- LangChain and LangGraph 1.0 launch (forum) — https://forum.langchain.com/t/we-launched-1-0-versions-of-langchain-and-langgraph/1904 — 2025-10-22
- Release policy / versioning — https://docs.langchain.com/oss/python/release-policy (updated 2026-12-02); https://docs.langchain.com/oss/python/versioning (updated 2026-11-24)
- Seed explainer (trigger only; author unverified in public fetch) — https://lnkd.in/p/dHFECXZN — published 2026-12-26
- Creator reference, current layering (author claims unverified) — Tarun Jangra, https://www.linkedin.com/posts/tarunjangra01_langchain-langgraph-aiagents-activity-7532130380133605376-n4w-
- Creator counterpoint, plain-Python agent (name slug-derived, labelled; author claims unverified) — Muhammad Huzaifa Khan, https://www.linkedin.com/posts/themuhammadhuzaifakhan1211_aiagents-agenticai-python-activity-7532812819914928128-H8aX
