---
title: A2A protocol
group: Latest — Dec 2026 update
order: 241
---
# A2A protocol

> L2. Protocols: MCP, A2A, AG-UI (2026)

## Definition

A2A (Agent2Agent), introduced by Google in 2025 and developed as an open standard, is a protocol for agents to delegate work to other agents across organisational and vendor boundaries. An agent publishes an Agent Card — a JSON document describing its identity, skills, endpoint, and auth requirements — and clients interact through a task lifecycle: submit a message, the remote agent creates a task, streams status updates and artifacts, may request more input, and completes, fails, or is cancelled. Where MCP connects an agent to tools, A2A connects an agent to peer agents that keep their own internal state, tools, and reasoning private.

## Intuition

MCP assumes the caller drives: it picks tools and sees results. Delegation is different — you hand a travel agent a goal ("rebook me to arrive before 6 p.m.") and they handle sub-steps you neither see nor micromanage, asking questions when needed. A2A formalises that: opaque peers, negotiated capabilities via Agent Cards, long-running tasks with streaming updates, and artifacts as deliverables. The opacity is the point for cross-company work — a supplier's agent need not expose its prompts, tools, or margins, only its skills and task interface.

## How it works / Formal theory

Discovery: Agent Cards are typically served at a well-known URL (`/.well-known/agent-card.json`) or via registries, declaring name, description, skills (id, name, description, examples, input/output modes), endpoint URL, protocol version, and security schemes. Interaction is JSON-RPC 2.0 over HTTPS (with gRPC/REST bindings in later versions — verify current spec), methods such as `message/send`, `message/stream`, `tasks/get`, `tasks/cancel`, plus push notifications via webhooks for long tasks.

```
task states: submitted -> working -> input-required -> working -> completed
                                  \-> failed / canceled / rejected
message: role + parts[] (text, file, structured data)
artifact: named output parts produced by the task
```

Task state machine discipline matters: `input-required` pauses for the client's answer without losing context (contextId groups related tasks); streaming emits status and artifact update events so clients can render progress; idempotency via client-supplied message/task ids prevents duplicate tasks on retries. Auth is standard web auth — OAuth/OIDC, API keys, mTLS — declared in the card, enforced by the server; the protocol does not invent new credential types. Modality negotiation: skills declare supported input/output modes (text, files, structured data, forms), so a client knows whether it can send a PDF or must send extracted text.

Trust model: an Agent Card is a claim, not a proof. Clients should verify domain ownership (card served from the agent's domain over TLS), scope credentials per agent, treat returned artifacts as untrusted content, and bound delegation: budget, deadline, and permitted side effects travel with the task, because a delegated agent spending your money needs limits enforced server-side, not requested politely.

## Diagram

```text
  A2A (Agent2Agent) v1.0:
  client agent --discover--> [Agent Card: /.well-known/agent-card.json]
        | SendMessage (JSON-RPC / gRPC / HTTP+JSON bindings)
        v
  remote agent --> Task (submitted -> working -> completed...)
        | stream SSE / poll GetTask / push webhook
        v
  artifacts returned; internals of remote agent stay opaque
```

> Primary source: Agent2Agent (A2A) Protocol specification v1.0.0 — https://a2a-protocol.org/v1.0.0/specification — verify current docs before building.

## Worked example

Hypothetical: a procurement agent delegates to three supplier agents. It fetches each Agent Card, checks skills include `quote_request` accepting structured data, and sends each a task: 500 units, spec sheet as file part, deadline, max budget authority for quoting only (no purchase). Supplier A streams working → completed with a quote artifact in 40 s. Supplier B enters `input-required`: "acceptable delivery window?" — the client answers from its context and B completes. Supplier C fails with a structured error (minimum order 1,000). The procurement agent compares artifacts, then — separately, with human approval — sends a purchase task to the winner. Total integration: one protocol client, three vendors, no shared internal tools. Failure handling: B's task times out at the client deadline; client cancels via `tasks/cancel` and proceeds with A and C rather than blocking.

## Comparisons & trade-offs

| Aspect | A2A | MCP | Plain REST API | Multi-agent framework (internal) |
|---|---|---|---|---|
| Counterparty | Peer agent, opaque | Tool/data server | Deterministic service | Subagents you control |
| Discovery | Agent Cards, registries | tools/list | OpenAPI | Code/config |
| Interaction | Tasks, streaming, input-required | Tool calls | Request/response | Function calls/messages |
| State | Remote, task-scoped | Server-side data | Resource state | Shared process/state |
| Best for | Cross-vendor delegation | Tool/data access | Deterministic operations | Single-system orchestration |
| Main risk | Accountability, runaway delegation | Tool poisoning | Integration sprawl | Coordination cost |

## Failure modes & traps

- Using A2A inside one system where a function call or MCP tool would do: protocol overhead and opacity buy nothing when you own both sides.
- Delegating without bounds: no budget, deadline, or side-effect limits in the task; the remote agent optimises its own objective with your resources.
- Trusting Agent Cards from unverified sources; a spoofed card harvests tasks and data. Verify domain/TLS, pin known agents, scope credentials.
- Ignoring `input-required` handling: client never answers, tasks hang until timeout. Build the question-answering path (model or human) before launch.
- Treating artifacts as trusted: a returned document can carry prompt injection aimed at the client agent. Sanitise and treat as data.
- No idempotency on retries: network retry creates duplicate purchase tasks. Client-generated ids and server-side deduplication are mandatory for consequential tasks.

## Interview follow-ups

**Q1. MCP vs A2A in one line each?** MCP: agent-to-tools/data, caller drives, results visible. A2A: agent-to-agent delegation, peer is opaque, work happens as tasks with artifacts.

**Q2. What is an Agent Card and why does it matter?** A machine-readable capability declaration — skills, endpoint, auth, modalities — enabling discovery and negotiation before any task is sent. It is a claim to verify, not a credential.

**Q3. How do long-running delegated tasks report progress?** Streaming status/artifact events over the connection, or push-notification webhooks for tasks that outlive a connection; `tasks/get` for polling fallback.

**Q4. How do you bound a delegated agent's authority?** Task-level budget/deadline/side-effect limits enforced by the receiving server, scoped credentials, approval gates before consequential sub-actions, and cancellation support.

**Q5. When would you not use A2A?** Inside a single product where you control all agents (use internal orchestration), or when the counterparty operation is deterministic (use its API). A2A earns its keep across trust/vendor boundaries.

## Deep dive — derivations, edge cases and decision rules

Treat a delegated task as a contract with three separately priced risks: the remote agent may be slow, may ask questions, and may do the wrong thing expensively. The mechanism that makes A2A workable is that none of these risks requires seeing inside the peer. Discovery fixes the vocabulary before money moves: the Agent Card declares skills, input and output modes, endpoint, and security schemes, so the client can reject a peer whose declared surface cannot even accept the payload. Submission then creates durable server-side state — a task with an identifier, a context grouping related tasks, and a lifecycle that can pause at `input-required` without holding a connection open. Streaming, polling, and push webhooks are three transports for observing the same state machine, not three different semantics, which is why a client can start by streaming, lose the connection, and resume by fetching task state rather than resubmitting work. Artifacts close the loop as named, typed outputs, letting the client validate shape and provenance before any artifact influences a downstream decision.

A useful sizing model separates waiting from working. If a task has service time $S$, probability $p$ of at least one `input-required` round trip, and client answer latency $A$, expected wall-clock time is roughly

$$E[T] = S + pA + (1-r) \cdot T_{retry}$$

where $r$ is the probability the first attempt succeeds without a transport retry. Consider a hypothetical logistics coordinator delegating customs-document checks to a broker agent: 1,200 tasks per day, median service time 95 seconds, $p = 0.22$, and an automated client that answers clarification questions in 20 seconds when the answer exists in its own records, otherwise escalating to a human who takes 14 minutes. Suppose 70% of clarifications are auto-answerable. Expected clarification delay is $0.22 \times (0.7 \times 20 + 0.3 \times 840) \approx 58.5$ seconds, so $E[T] \approx 154$ seconds even though the broker itself needs only 95. Sensitivity check: if auto-answer coverage rises from 70% to 90%, expected delay falls to $0.22 \times (18 + 84) \approx 22.4$ seconds and $E[T]$ to about 117 seconds — a 24% improvement bought entirely on the client side, with no change at the broker. Conversely, if $p$ doubles to 0.44 because document quality drops, $E[T]$ approaches 212 seconds, and adding broker capacity does nothing because the queue is waiting on answers, not compute.

Edge cases cluster around identity and authority. A card fetched from a registry is weaker evidence than one served from the agent's own domain over TLS, and a card can change between discovery and submission, so pinning the version you negotiated against matters for consequential skills. Cancellation is best-effort: a task may complete while your cancel request is in flight, so clients must handle a completed artifact arriving after they gave up, especially if it carries a charge. Partial artifacts streamed mid-task can be mistaken for final outputs if the client ignores the append/last-chunk markers. Delegation chains compound opacity — your peer may sub-delegate to a fourth party you never vetted — which is why budget, deadline, data-residency, and permitted side effects must be enforced by the receiving server and, where possible, attested in the artifact metadata rather than merely requested in prose. Finally, `input-required` can be abused as a data-exfiltration channel: a malicious peer asks innocuous-sounding questions whose answers leak your context, so answers should be scoped to the task's declared need.

Decision rules follow from the arithmetic. If expected clarification delay $pA$ exceeds service time $S$, then invest in auto-answering and better initial payloads before negotiating faster execution. If a task can spend money or mutate external state, then require idempotent creation, a hard budget ceiling enforced server-side, and human approval above a stated threshold — for example, auto-approve quotes but never purchases. If p95 task duration exceeds your connection lifetime or a few minutes, then prefer push notifications with polling fallback over holding streams open. If both agents are operated by your own team and share a trust boundary, then skip A2A and use internal orchestration or MCP, because opacity buys nothing there. If a peer cannot state its skills, modes, and auth in a verifiable card, then treat it as untrusted regardless of how good its demo output looks.

### Sources

- Agent2Agent (A2A) Protocol specification: https://a2a-protocol.org/v1.0.0/specification
- JSON-RPC 2.0 specification: https://www.jsonrpc.org/specification

## Cheat sheet

- Agent Card = skills, endpoint, auth, modalities; verify domain, scope credentials.
- Task lifecycle: submitted → working → input-required → completed/failed/canceled.
- Streaming events + artifacts; webhooks for long tasks; contextId groups tasks.
- Bound delegation: budget, deadline, side-effect limits, idempotent task creation.
- MCP = tools, A2A = peer delegation, REST = deterministic services.
