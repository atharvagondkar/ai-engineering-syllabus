---
title: Frameworks literacy (LangChain/LlamaIndex concepts, LangGraph for stateful workflows — understand primitives, avoid framework lock-in blindness)
group: TRACK C — AI Engineering (builder track)
order: 140
---
# Frameworks literacy (LangChain/LlamaIndex concepts, LangGraph for stateful workflows — understand primitives, avoid framework lock-in blindness)

> C4. LLM application engineering [P1/L3]

## Definition
Frameworks literacy means understanding the primitives that LLM frameworks provide — prompt templates, model wrappers, retrievers, chains, agents, tools, memory, and graph-based state machines — well enough to use LangChain, LlamaIndex, or LangGraph productively while recognising what each abstraction hides. The goal is informed adoption: frameworks for speed where they help, plain code where they obscure, and no architecture that only one vendor's abstractions can explain.

## Intuition
Every framework is a bet about how LLM applications should be structured. LangChain bets on composable chains and integrations; LlamaIndex bets on data ingestion and retrieval abstractions; LangGraph bets that agents are state machines with explicit nodes, edges, and checkpoints. The primitives underneath are always the same: format a prompt, call a model, parse output, retrieve context, execute tools, manage state. If you understand the primitives, frameworks become conveniences. If you do not, debugging means reading framework source code during an incident.

## How it works / Formal theory
Core primitives map across frameworks: model I/O wrappers normalise provider APIs; prompt templates render variables; output parsers validate structure; retrievers fetch documents from vector stores; tools wrap functions with schemas; memory components manage history. LangChain's runnable composition pipes steps with a uniform invoke/stream/batch interface. LlamaIndex centres on document loaders, node parsing, indexes, and query engines. LangGraph models workflows as directed graphs: nodes are functions, edges define transitions including conditional routing, a shared state object flows through, and checkpointers persist state for resumability and human-in-the-loop interrupts. Evaluation and tracing integrations observe each step. The lock-in question is where your business logic lives: in your code calling framework primitives, or encoded in framework-specific configuration that cannot move.

## Diagram

```text
+--------------------------------+
| Framework primitives           |
+--------------------------------+
                 |
                 v
+- [LangChain: chains/integrations]
+- [LlamaIndex: data/retrieval]
`- [LangGraph: stateful graph]
```

## Worked example
Hypothetical: a document Q&A prototype built with a framework's default chain takes two days and demos well. Productionising reveals the default retriever hides metadata filtering, the memory component resends full history, and error handling retries the whole chain, tripling cost on failures. The team keeps the framework's document loaders and vector-store integration, replaces the chain with explicit code — retrieve with filters, build prompt, call model, validate citations — and adopts LangGraph only for a later multi-step research workflow needing checkpoints and approval interrupts. Development speed was real; so was the need to see through the abstraction at the reliability boundary.

## Comparisons & trade-offs
| Option | Strength | Weakness | Fits |
|---|---|---|---|
| LangChain | Huge integration ecosystem, composable runnables | Abstraction layers, rapid API churn | Prototypes, integration-heavy apps |
| LlamaIndex | Ingestion/retrieval depth, query engines | Narrower beyond RAG patterns | Document-heavy retrieval systems |
| LangGraph | Explicit state, cycles, checkpoints, interrupts | More upfront design | Agents, long-running workflows |
| Provider SDKs directly | Transparency, full feature access | You build retries, tracing, abstractions | Production cores, simple features |
| Thin in-house layer | Fits your domain exactly | Maintenance burden | Mature products with stable patterns |

## Failure modes & traps
- **Framework-first architecture:** choosing abstractions before understanding the workflow, then fighting them for months.
- **Hidden prompts and retries:** default templates and retry policies you never inspected driving cost and behaviour.
- **Version churn:** framework upgrades breaking production; pin versions and isolate framework code behind your own interfaces.
- **Debugging through layers:** stack traces spanning five abstractions for one failed API call; tracing must show actual prompts and responses.
- **Lock-in blindness:** business logic encoded in framework-specific constructs with no exit path when needs change.
- **Agent loops without budgets:** framework agent executors running until cost or patience expires; enforce step and token limits.

## Interview follow-ups
**Q1: When do you skip a framework?** When the workflow is a few explicit steps, reliability and transparency dominate, and provider SDKs plus small utilities cover the needs.
**Q2: What does LangGraph add over a chain?** Explicit state, conditional branching, cycles, checkpointing, and human interrupts — the machinery stateful agents need.
**Q3: How do you evaluate a framework for adoption?** Build the hardest slice of your use case, inspect generated prompts and errors, check upgrade history, and estimate exit cost.
**Q4: Where should business logic live?** In your code, calling framework primitives at the edges, so the framework can be replaced without rewriting the product.
**Q5: LlamaIndex versus LangChain for RAG?** LlamaIndex for ingestion/retrieval depth; LangChain for broad integrations and composition; either way, verify filtering and evaluation support.

## Cheat sheet
- Primitives: templates, model calls, parsers, retrievers, tools, state.
- LangGraph = state machine with checkpoints and interrupts for agents.
- Inspect default prompts, retries, and memory behaviour before trusting them.
- Pin framework versions; isolate them behind your interfaces.
- Keep business logic in your code; frameworks at the edges.
- Prototype fast with frameworks, harden with explicit code where needed.

## Practical checklist
Before adopting a framework, implement one representative feature both with it and with direct SDK calls, comparing code size, debuggability, and control over prompts and errors. Read the source of the components you depend on most; if that is impractical, the abstraction is too deep for production reliance. Set tracing to capture full prompts and tool calls from day one. Revisit the choice at each major framework release rather than upgrading reflexively.
