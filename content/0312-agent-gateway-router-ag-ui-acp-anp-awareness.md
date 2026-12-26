---
title: Agent gateway/router, AG-UI, ACP/ANP awareness
group: Latest — Dec 2026 update
order: 312
---
# Agent gateway/router, AG-UI, ACP/ANP awareness

## Definition

An agent gateway is the control plane between callers and a fleet of agents: it routes requests to the right agent or protocol, enforces authentication, policy, budgets and rate limits, and records traces. AG-UI (Agent–User Interaction protocol) standardises the other edge — streaming agent state, messages and tool activity to a frontend so UIs can render progress, approvals and partial results consistently. ACP (Agent Communication Protocol) and ANP (Agent Network Protocol) are alternative agent-to-agent protocol efforts to track alongside A2A and MCP; awareness means knowing they exist, what layer they target, and not betting architecture on any single one prematurely.

## Intuition

Airports solved this: planes (agents) from many airlines, but one tower routes them, one set of gates boards passengers, and passengers see one departures board. Without the gateway, every client hard-codes every agent's address, credentials and quirks — an N×M integration mess. Without a UI protocol, every frontend reinvents how to show "agent is thinking, wants approval, produced a draft." The gateway and AG-UI are the tower and the departures board.

## How it works / Formal theory

Gateway responsibilities: discovery and routing (capability matching against agent cards, health and load awareness, version routing), policy enforcement (who may invoke which agent/skill, data-residency rules), budget and rate control per caller and per agent, protocol translation (MCP host → A2A agent and back), and observability (one trace ID, cost attribution). Routing can be deterministic (rules, capability tags) or model-assisted (a router model picks the agent), with deterministic guardrails around either.

AG-UI streams typed events — run started, text deltas, tool calls, state snapshots/deltas, human-input requests — over SSE or websockets, so the frontend renders agent state rather than scraping chat text. Shared state between agent and UI (the draft being edited, the form being filled) is synchronised as explicit state, not inferred from prose.

```text
route(request) = argmax over agents [capability_match x health x policy_ok]
                 subject to budget(caller) and residency(data) constraints
gateway enforces: auth -> policy -> budget -> route -> trace -> meter
AG-UI events: RUN_STARTED, TEXT_DELTA, TOOL_CALL, STATE_DELTA,
              INPUT_REQUESTED, RUN_FINISHED   (frontend renders, never parses prose)
```

Protocol landscape discipline: MCP (agent↔tools), A2A (agent↔agent), AG-UI (agent↔frontend) are complementary layers; ACP/ANP overlap the agent↔agent layer with different design centres (ACP from the BeeAI/Linux Foundation lineage, ANP emphasising decentralised identity and discovery). Track them, isolate them behind your gateway, and let the gateway absorb protocol churn.

## Diagram

```text
+--------------------------------------------------------------------+
| Agent gateway/router, AG-UI, ACP/ANP awareness                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Gateway = routing + policy + budgets + tracing for an agent     |
| fleet                                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. AG-UI = typed event/state streaming from agent to frontend      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. MCP tools, A2A delegation, AG-UI frontend: complementary layers |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. ACP/ANP: track, do not hard-couple                              |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a bank runs 14 internal agents (KYC, disputes, credit memo, collections…). Clients integrate once with the gateway. A disputes request routes to the disputes agent v2 (v1 draining), with a per-caller budget of ₹50/day for the pilot team; when the KYC agent's error rate crosses 5% over 10 minutes, the gateway shifts traffic to a fallback and pages the owner. The agent console, built on AG-UI events, shows live state — documents extracted, approval requested — for whichever agent is running, with no per-agent frontend code. Adding a fifteenth agent is a registry entry, not fourteen client changes.

## Comparisons & trade-offs

| Layer/protocol | Connects | Primary job | Maturity posture |
| --- | --- | --- | --- |
| MCP | Agent ↔ tools/data | Tool calls, resources, prompts | Adopt; broad support |
| A2A | Agent ↔ agent | Task delegation, lifecycle | Adopt for delegation |
| AG-UI | Agent ↔ frontend | Streaming state/events to UI | Adopt for agent UIs |
| ACP / ANP | Agent ↔ agent/network | Alternative comms/discovery models | Track; isolate behind gateway |
| Agent gateway | Callers ↔ fleet | Routing, policy, budget, tracing | Build/buy as fleet grows past ~3 agents |

## Failure modes & traps

- **Gateway as dumb proxy:** routing without policy, budgets or tracing adds a hop and no control.
- **Model router without guardrails:** a router LLM sending regulated data to an unapproved agent; constrain choices deterministically first.
- **UI parsing prose:** frontends regex-scraping chat text for state instead of consuming typed events — brittle and unsafe for approvals.
- **Protocol maximalism:** implementing every emerging protocol natively in every agent instead of translating at the gateway.
- **Registry rot:** stale cards routing to dead agents; health checks and deregistration are gateway duties.
- **Budget only at the edge:** per-caller caps but no per-agent caps, so one looping agent burns the fleet budget.

## Interview follow-ups

**Q1. When do you need an agent gateway?** Past a handful of agents or multiple caller teams: when routing, policy, budgets and tracing would otherwise be reimplemented per client. Below that, direct calls with shared libraries suffice.

**Q2. How does AG-UI differ from just streaming tokens?** It streams typed events and shared state — tool calls, state deltas, input requests — so the UI can render approvals and structured progress, not only text.

**Q3. A2A vs ACP vs ANP — which wins?** Unknown; they target overlapping layers with different governance. Isolate behind a gateway, adopt the one your partners support, and keep agent logic protocol-agnostic.

**Q4. Deterministic or model-based routing?** Deterministic capability/policy filtering first; model choice only among allowed candidates, with the decision logged for audit.

**Q5. What does the gateway meter?** Per caller, per agent, per skill: requests, tokens, cost, latency, error rate — the data for budgets, chargeback and health-based routing.

## Cheat sheet

- Gateway = routing + policy + budgets + tracing for an agent fleet.
- AG-UI = typed event/state streaming from agent to frontend.
- MCP tools, A2A delegation, AG-UI frontend: complementary layers.
- ACP/ANP: track, do not hard-couple; translate at the gateway.
- Route deterministically on policy; let models choose only within allowed sets.

## Primary sources & fact-check

Fact-check (2026-12-26): gateway designs must pin protocol revisions on both sides — A2A v1.0 (`A2A-Version: 1.0` on every request; empty means 0.3) and MCP (2026-07-28 stateless vs legacy handshake revisions) — rather than assuming one wire shape.

- [A2A Protocol specification (v1.0.0; `spec/a2a.proto` is the normative data model)](https://a2a-protocol.org/dev/specification/)
- [A2A Protocol — Agent Discovery / Agent Card](https://a2a-protocol.org/latest/topics/agent-discovery/)
- [Model Context Protocol — Architecture overview (host/client/server; tools, resources, prompts; elicitation)](https://modelcontextprotocol.io/docs/draft/learn/architecture)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
