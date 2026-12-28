---
title: AG-UI: agent-to-frontend protocol
group: Latest — Dec 2026 update
order: 242
---
# AG-UI: agent-to-frontend protocol

> L2. Protocols: MCP, A2A, AG-UI (2026)

## Definition

AG-UI (Agent–User Interaction Protocol), from the CopilotKit team, is an event-based protocol between an agent backend and a frontend application. Instead of the frontend polling or parsing ad-hoc stream chunks, the agent emits a typed event stream — run started/finished, text message deltas, tool call start/args/result, state snapshots and deltas, and custom events — typically over HTTP with Server-Sent Events. It also defines the return path: user messages, tool results from frontend-executed tools, shared state updates, and interrupts for human steering.

## Intuition

Chat UIs for agents fail in predictable ways: the spinner that never explains itself, tool calls invisible until they finish, agent state and UI state diverging, no way to interrupt or correct mid-run. AG-UI treats the frontend as a first-class participant in the agent loop: the UI renders streaming text, shows tool calls as they form, displays live shared state (a plan, a document, a cart), and can pause the agent for approval. It is to agent frontends what MCP is to tools — a standard seam so any compliant frontend can drive any compliant agent backend.

## How it works / Formal theory

Event taxonomy (verify exact names against the current spec): lifecycle events (`RUN_STARTED`, `RUN_FINISHED`, `RUN_ERROR`, step started/finished), text events (`TEXT_MESSAGE_START/CONTENT/END` with delta content), tool events (`TOOL_CALL_START`, `TOOL_CALL_ARGS` streamed, `TOOL_CALL_END`, `TOOL_CALL_RESULT`), state events (`STATE_SNAPSHOT` full state, `STATE_DELTA` as JSON Patch operations), message snapshots for history sync, and custom/activity events for domain-specific rendering. The client sends a run request containing thread id, run id, messages, tools available on the frontend, context, and current shared state.

```
POST /agent  {threadId, runId, messages[], tools[], state, context[]}
  <- RUN_STARTED
  <- TEXT_MESSAGE_START / CONTENT("Checking") / CONTENT(" your orders…")
  <- TOOL_CALL_START(get_orders) / ARGS deltas / TOOL_CALL_END
  <- TOOL_CALL_RESULT([...])
  <- STATE_DELTA [ {op:"replace", path:"/cart/total", value: 1299} ]
  <- RUN_FINISHED
```

Shared state is the distinctive piece: agent and UI both read/write a common state object (the document being edited, the itinerary being built), synchronised via snapshots and JSON Patch deltas, so the UI renders structured state rather than scraping chat text. Frontend tools invert execution: the agent calls a tool the browser implements (open a modal, read the current selection, navigate), and the result returns in the next run request. Human-in-the-loop interrupts pause the run with a pending question/approval rendered natively in the UI; the user's answer resumes it. Thread/run ids give continuity across reconnects; the frontend can re-sync from a messages/state snapshot after a dropped connection.

## Diagram

```text
  AG-UI: agent <--> frontend event stream
  agent emits: run started | text delta | tool call | state patch
               | step finished | run finished / error
  frontend renders: streaming text, tool cards, shared state UI,
  human-in-the-loop prompts -- no polling, no bespoke socket code
```

## Worked example

Hypothetical: an AI travel planner embedded in a booking site. Shared state holds the itinerary (flights, hotel, total price). User: "Find me a cheaper return flight." The agent streams text ("Searching returns under your budget…"), emits a tool call to `search_flights` rendered as a live card, then a `STATE_DELTA` replacing the return flight and total — the itinerary panel updates in place while chat explains the change. The agent then requests approval via interrupt before holding the fare: UI shows Approve/Reject with the exact price; approval resumes the run, rejection sends the agent back to search. A frontend tool `highlight_on_map` lets the agent point at the hotel location in the existing map component. Without the protocol, each of these — streaming, tool rendering, state sync, approval — would be bespoke WebSocket messages the next agent backend would have to reimplement.

## Comparisons & trade-offs

| Approach | Streaming text | Tool-call rendering | Shared state | Interrupts/steering | Portability |
|---|---|---|---|---|---|
| Plain chat completions SSE | Yes | Parse chunks yourself | No | No | Model-specific |
| Ad-hoc WebSocket protocol | Yes | Custom | Custom | Custom | None — your invention |
| AG-UI | Typed events | First-class events | Snapshot + JSON Patch deltas | Built-in pattern | Any AG-UI frontend/backend |
| A2A | Task events | Artifacts, not UI | Task-scoped | input-required | Agent-to-agent, not UI |
| MCP | No UI concept | Tool results to host | Resources | Elicitation | Host-to-tools |

## Failure modes & traps

- Rendering raw tool arguments (including secrets or internal ids) straight into the UI because the events make it easy. Filter and present human-meaningful summaries.
- State divergence: UI edits shared state while the agent run is mid-flight, then a stale snapshot overwrites the user's change. Version state, apply deltas in order, reconcile on reconnect.
- Treating streamed text as final: partial deltas may be revised by tool results. UI should distinguish in-progress from committed content.
- Approval fatigue: interrupting for every tool call trains users to click Approve blindly. Interrupt only for consequential or irreversible actions, with exact details shown.
- No reconnect/resync story: dropped SSE connection loses the run. Thread ids plus snapshot events exist precisely for this; implement re-sync.
- Frontend tools as an injection surface: agent-triggered browser actions (navigation, form fill) need the same authorisation thinking as server tools.

## Interview follow-ups

**Q1. Where does AG-UI sit relative to MCP and A2A?** MCP connects agents to tools/data, A2A connects agents to peer agents, AG-UI connects agents to the user-facing frontend. A full stack can use all three seams.

**Q2. Why shared state instead of chat text?** Structured state renders as real UI (tables, documents, carts), stays editable by both sides, and avoids scraping prose for facts. Deltas keep sync cheap.

**Q3. How do human approvals work?** The agent run interrupts with a pending action; the UI renders exact details; the user's decision returns with the resumed run. Consequential actions only, to avoid fatigue.

**Q4. What are frontend tools?** Tools the agent calls but the browser executes — UI actions like highlighting, navigating, reading selection. They need authorisation and argument filtering like any tool.

**Q5. How do you handle a dropped connection mid-run?** Reconnect with thread/run ids, request messages and state snapshots, apply subsequent deltas; the run's identity survives the transport.

## Deep dive — derivations, edge cases and decision rules

Shared state synchronisation is where AG-UI earns or loses its keep, so it is worth deriving the cost of the two sync primitives. A `STATE_SNAPSHOT` ships the whole state object: simple, self-healing, and $O(|S|)$ bytes every time. A `STATE_DELTA` ships JSON Patch operations, each naming a path and a new value, so its cost is proportional to what changed rather than to total state size. The catch is that deltas are only meaningful against the exact base state they were computed from; apply a patch to a diverged copy and you get silent corruption or a failed operation. Hence the protocol's pairing: snapshots establish a known base at run start and after reconnects, deltas keep that base current cheaply during the run, and any gap in the event sequence forces a fresh snapshot instead of guesswork. Text and tool-call events follow the same start/delta/end discipline, letting the frontend render partial output while knowing precisely which parts are still provisional.

For $m$ updates to state $S$ with patches $\Delta_i$, the two strategies cost

$$C_{snapshot} = m|S|, \qquad C_{delta} = |S| + \sum_{i=1}^{m} |\Delta_i|$$

so deltas win whenever average patch size stays well below full state size.

Put numbers on a hypothetical collaborative trip-planning app whose shared state — itinerary, traveller preferences, price watches — serialises to 180 KB. An agent run emits about 40 state updates. Snapshot-per-update would move $40 \times 180 = 7{,}200$ KB per run; deltas averaging 0.9 KB move 36 KB plus one initial snapshot, roughly 216 KB total, a 33-fold reduction. At 50,000 runs a day that is the difference between about 360 GB and about 11 GB of egress. Now vary one input: let the state grow to 900 KB because the team starts embedding full hotel descriptions and review text in shared state. Snapshot cost balloons to 36 MB per run, while delta cost barely moves if edits stay small — but the initial snapshot and every reconnect resync now cost 900 KB, so a flaky mobile client reconnecting six times per run pays 5.4 MB before any delta arrives. The sensitivity lesson cuts both ways: deltas protect you from update frequency, snapshots expose you to state size, and the real fix for the second is keeping bulky, rarely edited content out of shared state entirely, referenced by identifier instead.

Failure modes are mostly about ordering and authority. If the user edits state in the UI while a run is mid-flight, the agent's next delta may be computed against a stale base; version counters or run-scoped write ownership prevent the agent silently overwriting the human. Tool-call argument deltas can contain secrets or internal identifiers, and because events make rendering easy, teams leak them into the DOM — filter at emission, not at display. Interrupts that fire too often train approval fatigue, while interrupts that show summarised rather than exact amounts create consent that is not informed. A dropped SSE connection mid-tool-call leaves the UI unsure whether the tool executed; thread and run identifiers plus a messages snapshot on reconnect resolve this only if the backend persists run state rather than treating the stream as the state. Custom events are a quiet trap too: once the frontend depends on an undocumented custom event, you have rebuilt the ad-hoc protocol AG-UI was meant to replace.

Practical thresholds: if shared state exceeds roughly 50 KB or updates arrive more than a few times per run, then deltas are mandatory and snapshot-only sync is a cost bug. If state contains anything the user can edit concurrently, then add explicit versioning and reject or rebase stale deltas rather than applying them blindly. If an action is irreversible or spends above a small threshold, then interrupt with exact figures; if it is reversible and cheap, then execute and offer undo instead of asking. If reconnects are common in your traffic, then budget resync cost explicitly and keep state lean enough that a snapshot is never painful. If a frontend tool can navigate, submit forms, or read sensitive page content, then gate it with the same authorisation review you would give a server-side tool.

### Sources

- AG-UI protocol documentation: https://docs.ag-ui.com/introduction
- JSON Patch, RFC 6902: https://www.rfc-editor.org/rfc/rfc6902

## Cheat sheet

- Typed event stream: lifecycle, text deltas, tool calls, state snapshot/delta, custom.
- Shared state via JSON Patch; UI renders structure, not scraped prose.
- Frontend tools + interrupts make the UI a loop participant, not a spectator.
- Thread/run ids + snapshots = reconnect and resync.
- MCP = tools, A2A = peers, AG-UI = frontend. Filter what events expose.
