---
title: Frameworks literacy
group: Latest — Dec 2026 update
order: 287
---
# Frameworks literacy

> L8. Software & data foundations for AI engineering

## Definition
Frameworks literacy is knowing what LangChain/LangGraph, LlamaIndex and vendor agent SDKs provide — model wrappers, retrieval components, stateful workflow graphs, tool abstractions, tracing hooks — and, more importantly, the primitives underneath them, so you can adopt frameworks where they accelerate and write your own harness where control, debuggability or longevity demand it. It is judgement about abstraction cost, not memorising APIs that change quarterly.

## Intuition
Frameworks are power tools: they cut fast until the job needs a shape the tool was not built for, and then you fight the tool. Early prototypes benefit from batteries-included retrieval and agent loops. Production systems with strict latency, audit or approval requirements often end up as explicit code around a few primitives: a model client, a retriever, a state machine, a tool registry, a tracer. Literacy means recognising which stage you are in and keeping exit ramps open.

## How it works
Know the primitive map. Model layer: chat completions, structured output, tool calling — provider SDKs already expose these cleanly. Retrieval: loaders, chunkers, embedders, vector stores, rerankers — LlamaIndex-style components speed experimentation. Orchestration: chains for linear flows, graphs (LangGraph-style) for stateful loops with checkpointing, human-in-the-loop interrupts and branching; vendor agent SDKs for managed loops, handoffs and guardrails. Cross-cutting: tracing/observability integrations, eval harnesses, prompt management. Evaluate a framework on: abstraction leakage (can you see and override the actual prompt, retries, state?), debuggability (stack traces, step inspection), version stability and upgrade churn, performance overhead, lock-in (data formats, state stores), and team familiarity. Prototype with the framework, but isolate it behind your own interfaces — your `Retriever`, `Tool`, `AgentState` types — so swapping is a refactor, not a rewrite. Write your own harness when requirements are precise: deterministic approval gates, exact audit logs, custom retry/budget policy, unusual latency constraints, or when framework abstractions obscure the behaviour you must certify. Many teams land hybrid: framework for ingestion/retrieval experimentation, hand-rolled agent loop in production.

```
adopt if: time_saved > learning_curve + abstraction_fighting + upgrade_churn
always own: prompts, state schema, tool contracts, evals, traces
```

Reading framework source for the exact loop you depend on is part of literacy; if you cannot explain what the agent executor does on tool error, you do not control your system.

## Diagram

```text
  frameworks literacy:
  orchestration: LangGraph-style graphs, agent SDKs, workflow engines
  retrieval: vector DBs, rerankers, ingestion frameworks
  eval/observability: tracing, graders, dataset tools
  serving: vLLM/SGLang, gateways
  know what each abstracts, what it leaks, and the exit cost;
  primitives outlive frameworks -- learn both layers
```

## Worked example (hypothetical)
Hypothetical: a team prototypes a research assistant in two days with a framework's agent executor and retrieval chain. Production requirements arrive: every tool call logged with arguments, approval before external email, per-run token budget, resume after restart. The executor's opaque loop makes approval and budget enforcement awkward; debugging a looping run means reading framework internals. The team keeps the framework's document loaders and vector-store integration, replaces the executor with a 300-line explicit loop over their own state schema, and gains checkpointing, budgets and audit logs in a week. Eval scores stay equal; incident debugging time drops sharply. A second team building a standard RAG chatbot keeps the framework end-to-end and ships faster — both decisions correct for their constraints, which is the literacy being tested.

Team skill strategy follows from literacy: hire and train for primitives — APIs, data, evals, distributed systems — and treat framework knowledge as perishable. Internal platform teams can provide paved-road components (model client, retriever, tracer, eval runner) that encode company policy, giving product teams framework-like speed without external lock-in. Revisit framework choices annually against the same criteria used to adopt them.

## Comparisons & trade-offs
| Option | Strength | Weakness | Wins when |
|---|---|---|---|
| LangChain-style components | Broad integrations, fast prototypes | Abstraction layers, API churn | Exploration, standard patterns |
| LangGraph-style graphs | Explicit state, checkpointing, HITL | Learning curve | Stateful agents needing control |
| LlamaIndex-style retrieval | Ingestion/index/query depth | Agent features secondary | RAG-centric products |
| Vendor agent SDKs | Managed loop, native tool support | Provider lock-in | Single-provider products |
| Hand-rolled harness | Full control, auditability | You build/maintain everything | Regulated, precise, long-lived systems |

## Failure modes & traps
Framework-first architecture: choosing tools before understanding the problem, then contorting requirements to fit. Opaque prompts assembled by chains that nobody has read. Upgrading frameworks casually and changing agent behaviour without evals. State locked in framework-specific stores with no export path. Debugging through layers of abstraction during an incident. Assuming framework guardrails or memory features meet your compliance needs without verification.

## Interview follow-ups
**Q: When do you write your own agent harness?** A: When approval, audit, budget, latency or resumability requirements need exact control, or framework opacity blocks debugging/certification.
**Q: How do you avoid lock-in?** A: Own interfaces for model, retriever, tools and state; keep prompts/evals/traces in your formats; isolate framework code behind adapters.
**Q: What do graphs give over chains?** A: Explicit state, cycles, branching, checkpointing and human interrupts — the control flow real agents need.
**Q: How do you evaluate a framework?** A: Prototype the hardest requirement, inspect prompts/state/traces, check upgrade history and exit cost, measure overhead.
**Q: What primitives must you understand regardless?** A: Model calls, structured output, tool contracts, retrieval pipeline, state management, tracing and evals.

## Deep dive — derivations, edge cases and decision rules

Framework adoption is a break-even calculation disguised as a taste argument. Let $S$ be the engineering hours a framework saves before first launch, $c_f$ its monthly carrying cost (upgrade churn, fighting abstractions, debugging through layers), $c_o$ the monthly carrying cost of your own harness, and $H$ the extra hours needed to build that harness. Cumulative cost of the framework path relative to hand-rolled crosses zero at:

$$
t^{*}=\frac{H-S}{c_f-c_o}\ \text{months}, \qquad \text{adopt the framework only if expected lifetime} < t^{*}
$$

The derivation is trivial; estimating the inputs honestly is the skill. $S$ is routinely overestimated because demos exercise the happy path, while production needs approval gates, budgets, resumability and audit logs that may sit outside the framework's grain. $c_f$ is underestimated because it arrives as small taxes: a renamed parameter here, a changed default retry policy there, each forcing re-evaluation of agent behaviour. Teams should measure $c_f$ from their own history — hours spent on framework upgrades and abstraction-related debugging per quarter — rather than assuming the marketing claim of zero.

Take a hypothetical claims-triage product. A framework prototype reaches a demo in 40 hours; an explicit loop over the team's own state schema would take 150 hours, so $H-S=110$ hours saved initially. Suppose carrying costs are $c_f=9$ hours/month (quarterly breaking upgrades, opaque retry behaviour to work around) against $c_o=3$ hours/month for owned code. Then $t^{*}=110/6\approx18$ months: a product expected to live three years should hand-roll, while a six-month pilot should not. Sensitivity check: if the framework stabilises and $c_f$ falls to $4$ hours/month, $t^{*}$ stretches to $110$ months and the framework wins almost unconditionally; if instead a compliance audit forces custom audit logging that the framework cannot emit, $c_f$ jumps to $20$ and $t^{*}$ collapses to about $6.5$ months. The decision therefore hinges less on features than on two measurable rates, which is why a two-week spike on the hardest requirement (not the easiest demo) is the correct evaluation method.

Failure modes follow the same ledger. Abstraction leakage appears when the framework assembles prompts you cannot inspect, so a quality regression cannot be attributed. State lock-in appears when checkpoints live in a framework-specific store with no export, converting a library choice into a data migration. Version drift is quieter: pinning avoids churn but accumulates security debt, while floating versions change agent behaviour without any diff in your repository. A hybrid architecture has its own trap — two sources of truth for state, one in the graph framework and one in your database, diverging after a crash mid-step. Even tracing integrations can mislead if spans omit the actual rendered prompt, giving observability theatre rather than evidence.

Practical thresholds: if you cannot print the exact prompt, tool list and retry policy for a failing run within five minutes, then the abstraction is too opaque for production regardless of velocity claims. If expected lifetime exceeds $t^{*}$ computed with pessimistic $c_f$, then build the thin harness and use frameworks only behind adapters for ingestion or retrieval. If a framework upgrade changes any default affecting behaviour, then gate it behind the same eval suite as a model swap. If more than roughly a third of your code is workarounds subclassing framework internals, then you already own a harness — finish the job and delete the dependency. If the team cannot name the exit cost in engineer-weeks, then it has not evaluated the framework, only tried it.

One more measurement disciplines the whole debate: log every hour spent upgrading, patching around or debugging through the framework for a quarter, and compare it with the hours the same features would have cost in owned code. Teams routinely discover their assumed $c_f$ was optimistic by a factor of two, which flips borderline decisions. Literacy, in the end, is knowing your own numbers rather than reciting community sentiment about whichever library is fashionable this year.

### Sources
- [LangGraph documentation](https://langchain-ai.github.io/langgraph/)
- [LlamaIndex documentation](https://docs.llamaindex.ai/en/stable/)

## Cheat sheet
- Own prompts, state schema, tool contracts, evals and traces — always.
- Frameworks for speed in prototypes/standard patterns; explicit loops for control.
- Isolate framework behind your interfaces; keep exit ramps.
- Read the source of any loop you ship; explain its error behaviour.
- Eval-gate framework upgrades like model changes.
