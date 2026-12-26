---
title: A2A and agent-to-agent protocols awareness
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 71
---
# A2A and agent-to-agent protocols awareness

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
Agent-to-agent protocols standardise how autonomous agents discover, describe, and delegate work to each other across systems and organisations. A2A (Agent2Agent), introduced by Google in 2025 (verify current revision and bindings in the A2A Protocol specification, https://a2a-protocol.org/latest/specification/), is the prominent example: agents publish capability descriptions (Agent Cards), exchange tasks with lifecycle states, and stream updates, complementing MCP's agent-to-tool focus with agent-to-agent collaboration.

## Intuition
MCP gives an agent hands — tools it can operate. A2A gives agents colleagues: a travel agent delegating to an airline's agent, a procurement agent negotiating with a supplier's agent. The moment agents cross organisational boundaries, they need introductions, credentials, and a shared language for tasks, progress, and results.

## How it works / Formal theory
In A2A, an agent publishes an Agent Card — typically at a well-known URL — describing identity, skills, endpoint, and authentication requirements. A client agent sends tasks as messages with parts (text, files, structured data); the remote agent processes asynchronously, emitting status updates and artifacts, with states such as submitted, working, input-required, completed, and failed. The protocol defines protocol bindings (for example JSON-RPC over HTTP, with streaming); exact bindings, Agent Card location, and task-state names are revision-dependent — verify current A2A specification docs before implementing.

```
MCP: agent <-> tools/data (vertical integration)
A2A: agent <-> agent (horizontal delegation)
task lifecycle: submitted -> working -> [input-required] -> completed/failed/canceled
trust: authenticated identity, scoped delegation, auditable task records
```

Key design questions are trust and accountability: how a delegating agent verifies the remote agent's identity and claims, what authority it delegates, how costs are attributed, and who is liable when a delegated agent errs. These are organisational and legal problems wearing protocol clothes.

## Diagram

```text
+----------------------------+
| Client agent               |
+----------------------------+
               |
               v
+----------------------------+
| Fetch Agent Card           |
+----------------------------+
               |
               v
+----------------------------+
| Send task message          |
+----------------------------+
               |
               v
+----------------------------+
| Remote agent works async   |
+----------------------------+
               |
               v
+----------------------------+
| Artifacts + status updates |
+----------------------------+
```

## Worked example
Hypothetical: a corporate travel assistant needs flights, hotels, and policy approval. Instead of integrating every supplier API, it delegates flight search to an airline-consortium agent and hotel search to a hospitality agent via A2A, receiving structured offers as artifacts, while policy checking stays internal. Each supplier maintains its own agent against its live systems. The assistant orchestrates and presents options; booking actions require user confirmation and execute with scoped credentials. Integration effort shifts from many APIs to protocol compliance plus trust vetting per counterparty.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| A2A delegation | Cross-org specialisation, live systems | Trust, liability, protocol maturity |
| MCP tools | Direct control of tools/data | You integrate every system |
| Plain APIs | Mature, explicit contracts | No agent-level negotiation/tasks |
| Multi-agent framework (internal) | Shared state, fast | Single organisation boundary |
| Human intermediaries | Judgement, accountability | Slow, costly |

## Failure modes & traps
- Delegating authority without scoped credentials or spending limits.
- Trusting Agent Card claims without identity verification.
- No audit trail across delegation chains when errors occur.
- Task state mismatches: polling, timeouts, and partial artifacts mishandled.
- Cost attribution gaps when remote agents consume resources.
- Assuming protocol adoption equals interoperability; semantics still diverge.

## Practical playbook
Treat external agents as vendors: vet identity, capabilities, data handling, and reliability before delegating anything sensitive; start with read-only, low-stakes tasks. Scope delegation tightly — specific task, budget, expiry, permitted actions — and require confirmation before commitments. Log full task exchanges for audit and dispute resolution, including artifacts and status transitions. Design for asynchrony: timeouts, cancellation, partial results, and fallback to direct APIs or humans. Evaluate counterparty agents on task suites before production reliance, and monitor success rates and latency continuously, since their behaviour can change without your release process. Keep internal multi-agent orchestration and external delegation conceptually separate; the trust boundary is the architecture.

Regulatory and contractual groundwork — liability, data protection, record retention — should precede technical integration for consequential use cases. Protocols make delegation possible; agreements make it safe.

Interoperability testing is where protocol promises meet reality: task semantics, artifact formats, error codes, and authentication flows vary in interpretation between implementations. Build conformance tests against each counterparty, covering happy paths, input-required pauses, cancellation, and failure reporting, and re-run them when either side upgrades. Semantic agreement — what a completed task guarantees about the real world — needs contractual clarity beyond message formats. Treat early A2A integrations as partnerships with joint testing, not plug-and-play connections.

Discovery also needs curation: a directory of vetted agents with capability, cost, and reliability metadata is more useful than open-ended search over untrusted Agent Cards.

Version negotiation between agents should be explicit, with graceful degradation when counterparties support different protocol revisions or optional features.

Rate limits and backpressure between agents prevent a delegating system from overwhelming a counterparty during peak load.

## Interview follow-ups
**Q1: A2A versus MCP?** A2A is agent-to-agent delegation across systems; MCP is agent-to-tool/data integration.
**Q2: What is an Agent Card?** Published description of an agent's identity, skills, endpoint, and auth requirements for discovery.
**Q3: Task lifecycle states?** Submitted, working, input-required, completed, failed, canceled, with streamed updates and artifacts.
**Q4: Biggest risks?** Trust verification, scoped authority, liability, audit across delegation chains.
**Q5: When not to delegate?** When direct tools/APIs give control and the counterparty adds no specialisation or live access.

## Cheat sheet
- A2A: horizontal agent delegation; MCP: vertical tool access.
- Agent Cards for discovery; tasks with lifecycle states and artifacts.
- Scope authority, budget, expiry per delegation.
- Vet counterparties as vendors; log everything.
- Liability and data terms precede consequential use.
