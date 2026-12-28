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

## Deep dive — derivations, edge cases and decision rules

A2A is best modelled not as remote procedure call with friendlier naming, but as delegation under partial observability. The client cannot inspect the remote agent's tools, prompts, or internal state; it observes an Agent Card, sends a message, and receives task-state transitions and artifacts. That opacity is deliberate: it lets a supplier change its internal workflow without breaking clients. It also means the contract surface is unusually thin. A skill description such as "book freight" does not specify units, cancellation semantics, price validity windows, or whether a quoted artifact is an offer or a commitment. Formally, let a delegated task succeed with probability $p$, produce value $V$ on success, impose loss $L$ on a harmful failure, and cost fee plus integration overhead $C$. Delegation beats doing nothing only when

$$pV-(1-p)L-C>0 \quad\Longleftrightarrow\quad p>\frac{L+C}{V+L}.$$

The threshold is the whole design problem in one line. For read-only search, $L$ is small (a wasted shortlist), so even a mediocre remote agent clears the bar. For payment, shipment release, or medical scheduling, $L$ can exceed $V$ by an order of magnitude, so the required $p$ approaches one and no marketing claim on an Agent Card should satisfy you; you need evidence: signed identity, scoped credentials, test tasks, audit logs, and contractual recourse.

**Second worked example (hypothetical).** A procurement assistant delegates supplier quotations to three external agents in parallel. Each returns a usable quote with probability $0.8$, independently. The probability of at least one usable quote is $1-0.2^3=0.992$, which looks excellent. But suppose all three secretly resell the same underlying catalogue, so failures are perfectly correlated: the probability collapses back to $0.8$. Sensitivity to correlation, not the headline per-agent rate, dominates. Now add price: each delegation costs \$0.40 in fees and the saving from a third quote is only \$0.25 in expectation because the first two usually bracket the market. The third agent destroys value despite raising reliability. The decision rule is marginal: add a counterparty only if $\Delta p \cdot V$ exceeds its fee plus the review burden its extra artifacts create.

Edge cases cluster around lifecycle semantics. A task stuck in `working` may be progressing, deadlocked awaiting input it never signalled, or finished with a lost push notification; clients need polling fallback, deadlines, and idempotency keys so a retried `message/send` does not create two bookings. `input-required` is a security boundary, not a chat turn: a remote agent asking for "the traveller's passport number to continue" may be legitimate or may be harvesting data the original task never authorised, so the client must check requests against the original delegation scope before answering. Cancellation is racy — a cancel can cross a completion in flight — so treat terminal artifacts as authoritative and reconcile side effects rather than assuming cancel won. Version skew is another trap: Agent Cards are cacheable, skills evolve, and a card fetched last week may advertise a binding the server has retired; honour cache headers and re-fetch on protocol errors before retrying blindly.

Decision rules follow. Use A2A when the counterparty genuinely owns live state or judgement you cannot replicate (airline inventory, a bank's compliance checks) and the task is naturally asynchronous. Prefer MCP tools or plain APIs when you need deterministic schemas, transactional guarantees, or full observability, because opacity is a cost you pay only for organisational independence. Cap delegated authority in the credential, not the prompt: read-only scopes for discovery, single-use payment tokens for commitment, per-task spend ceilings. Require every artifact that could trigger a downstream action to carry provenance — which agent, which task, what timestamp, what validity window — and verify signatures where the stakes justify it. Finally, log the full task transcript on your side; when a delegated agent errs, your log is the only evidence that survives the boundary.

### Sources
- [A2A Protocol specification](https://a2a-protocol.org/latest/specification/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

## Cheat sheet
- A2A: horizontal agent delegation; MCP: vertical tool access.
- Agent Cards for discovery; tasks with lifecycle states and artifacts.
- Scope authority, budget, expiry per delegation.
- Vet counterparties as vendors; log everything.
- Liability and data terms precede consequential use.
