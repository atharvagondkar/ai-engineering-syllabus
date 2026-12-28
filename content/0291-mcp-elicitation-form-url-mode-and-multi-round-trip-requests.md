---
title: MCP elicitation (form + URL mode) and multi round-trip requests
group: Latest — Dec 2026 update
order: 291
---
# MCP elicitation (form + URL mode) and multi round-trip requests

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
Elicitation lets an MCP server request structured input from the user mid-task, through the host, instead of failing or guessing. In form mode the server supplies a JSON Schema (`requestedSchema`) describing fields, and the host renders a form and returns validated values. In URL mode the server directs the user to a web page for sensitive interactions — authentication, payment, credential entry — so secrets never pass through the model or form fields. Multi round-trip requests generalise this: a tool call can pause, ask, and resume with the answer across several exchanges.

## Intuition
Without elicitation, agents either interrogate users through chat (slow, unstructured, error-prone) or barrel ahead with assumptions. Elicitation is the agent raising a hand and handing you the right form: "I need the travel dates and seat preference" as typed fields, or "complete payment on this secure page" as a redirect. The host mediates every request, so the user sees who is asking and can accept, decline or cancel — consent stays visible.

## How it works
Flow: during `tools/call`, the server sends an elicitation request with a message explaining why, and either a schema (form mode) or a URL (URL mode). The host checks client capability, renders UI identifying the requesting server, and returns one of accept (with content validated against the schema), decline, or cancel. Servers must handle all three gracefully: decline/cancel ends or reroutes the task without penalty loops of re-asking. Schema design: flat objects, primitive types, enums for choices, clear titles/descriptions, optional fields marked, defaults where safe; validate server-side anyway, because hosts and users can return anything. URL mode rules: sensitive data (passwords, payment details, OAuth consent) only via URL, opened in a browser context the server controls over HTTPS, with the server verifying completion server-side rather than trusting the client's word. Multi round-trip patterns chain elicitations — missing fields, then confirmation of a consequential action with a summary, then optional preferences — each round carrying state so the task resumes coherently. Hosts may also elicit on behalf of policy (approval gates) using the same UX. Timeouts, abandonment and partial completion must leave the underlying task in a defined state: not booked, not charged, resumable or cleanly cancelled.

```
server -> host: elicitation/create { message, requestedSchema }   (form)
             or { message, url }                                  (URL mode)
host -> server: { action: accept, content: {...} } | decline | cancel
server: validate content, resume task; on decline/cancel, stop gracefully
```

Security: the requesting server's identity is shown to prevent phishing-style elicitation; URL mode destinations should be verified/allowlisted where possible; form schemas must never request secrets.

## Diagram

```text
  MCP elicitation (multi round-trip, 2026-07-28):
  client --tools/call--> server needs input
  client <-- InputRequiredResult {inputRequests, requestState}
  user answers form (form mode) or opens URL (URL mode:
  OAuth/payment -- secrets never via form/model)
  client --retry tools/call + inputResponses--> server completes
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a travel-booking MCP server. The model calls `book_flight` with route and dates but no seat or baggage choice. Instead of guessing, the server elicits a form: seat preference enum, baggage boolean, meal choice — the user accepts with values, the server prices the itinerary, then elicits a confirmation showing total price and cancellation terms before committing. Payment goes via URL mode to the provider's checkout; the server confirms payment server-side via webhook, then completes the booking and returns the reference. A second user declines the confirmation; the server releases the held fare and reports cleanly, no charge, no orphaned reservation. Exercise: implement a booking tool that elicits missing fields and confirms before committing, handling decline/cancel paths in tests.

## Comparisons & trade-offs
| Mode | Carries | Rendered by | Use | Never |
|---|---|---|---|---|
| Form elicitation | Structured non-sensitive fields | Host UI from schema | Missing parameters, choices, confirmations | Passwords, payment, secrets |
| URL elicitation | Redirect to web flow | Browser, server's page | Auth, payment, consent, complex UI | Assuming completion without server verification |
| Chat question | Free text via model | Conversation | Open-ended clarification | Typed data needing validation |
| Approval gate | Host policy decision | Host UI | Risky tool calls | Delegating to server honesty |

## Failure modes & traps
Requesting secrets in form fields, exposing them to host logs and model context. Elicitation spam: asking field by field instead of one well-designed form, training users to cancel. Ignoring decline/cancel and retrying the same ask in a loop. Trusting returned content without server-side validation. URL mode to unverified destinations enabling phishing; host must show requesting server identity. Tasks left half-committed when users abandon mid-flow. Schemas with nested complexity hosts render poorly.

## Interview follow-ups
**Q: Form vs URL mode — the rule?** A: Non-sensitive structured data via form schema; anything secret or payment/auth via URL mode on the server's HTTPS page, verified server-side.
**Q: What must servers do on decline/cancel?** A: Stop or reroute gracefully, leave no partial side effects, never loop re-asking.
**Q: Why elicit instead of asking in chat?** A: Typed validation, better UX, fewer model round-trips, and consent/identity shown by the host.
**Q: How do multi round-trip requests maintain state?** A: Server-side task state keyed to the session/task, each elicitation resuming the paused operation with validated inputs.
**Q: What are the phishing risks?** A: Malicious servers eliciting credentials or redirecting to lookalike pages; hosts display server identity, forbid secret fields, and users complete sensitive flows only via URL mode.

## Deep dive — derivations, edge cases and decision rules

Multi round-trip elicitation is a chain of consent events, and chains multiply failure. If each round is accepted with probability $p_i$ — the user understands the ask, trusts the requesting server, and bothers to complete it — then end-to-end completion is the product $\prod p_i$, not the average. This is why elicitation design is mostly about reducing rounds and fields: every additional question taxes completion multiplicatively, while a single well-composed form taxes it once. The same multiplication explains why confirmation rounds should be reserved for genuinely consequential actions; a confirmation on a trivial step spends user trust that a later, important confirmation will need.

$$
P(\text{complete})=\prod_{i=1}^{k} p_i, \qquad \text{fields per form} \le 7 \text{ before abandonment climbs steeply}
$$

State handling is the mechanism underneath. In the stateless pattern, the server returns an input-required result carrying the questions plus opaque request state; the client retries the original call with the answers attached. That state token is a capability: whoever presents it resumes the task, so it must be unguessable, bound to the principal, short-lived, and ideally signed or server-side stored so a client cannot tamper with amounts, recipients or prior answers embedded in it. Idempotency matters on retry — if the client's retry is duplicated by a network hiccup, the server must recognise the same round rather than booking twice. Form schemas deserve the same suspicion as any API input: the host renders them, but a malicious or buggy host can return values outside the schema, so server-side validation against `requestedSchema` is mandatory, and enum fields should be checked against the exact offered set.

Hypothetically, a visa-application assistant elicits in four rounds: personal details, travel history, document uploads via URL mode, and a final fee confirmation. If each round completes at $p=0.92$, overall completion is $0.92^4 \approx 71.6\%$ — nearly three in ten users who started never finish, even though each individual step looks healthy in isolation. Sensitivity check: consolidating the first two rounds into one form ($k=3$) lifts completion to about $77.9\%$ at the same per-round rate, while letting per-round completion slip to $0.80$ through confusing field labels drops four-round completion to $41\%$. The lesson for instrumentation is to report funnel completion end-to-end, because per-round dashboards will each show green while the product bleeds users between rounds. Decline and cancel rates per round are diagnostic gold: a spike at the fee confirmation usually means price surprise, not form friction.

Edge cases: a user accepts a form, then abandons the URL-mode payment tab — the server must expire the hold and release inventory rather than waiting forever. A host without elicitation capability receives a tool that requires it; the server should fail with a clear, actionable error, not loop. Schemas requesting fields the host renders poorly, such as deeply nested objects, produce garbage values that validation must catch. URL mode destinations that redirect through multiple domains train users to enter credentials anywhere; keep the domain stable and recognisable. Finally, elicitation fatigue is a security issue: users habituated to clicking accept on frequent low-stakes forms will accept a malicious server's form too, so hosts should visually distinguish requesting servers and reserve interruptive UX for meaningful asks.

Rules: if a task needs more than three elicitation rounds, then redesign to batch fields or pre-fill from known context. If any field is a secret, payment detail or credential, then it goes through URL mode, with no exceptions for convenience. If request state cannot be bound to the principal and expired within minutes, then do not offer resumable elicitation for consequential actions. If decline or cancel arrives, then stop, release holds, and never re-ask the same question in the same task. If measured end-to-end completion falls below the product's funnel target, then cut rounds before polishing field labels.

### Sources
- [MCP specification: Elicitation](https://modelcontextprotocol.io/specification/2025-06-18/client/elicitation)
- [JSON Schema Core specification](https://json-schema.org/draft/2020-12/json-schema-core)

## Cheat sheet
- Elicitation: server asks, host renders, user accepts/declines/cancels.
- Form mode = schema-validated non-sensitive fields; URL mode = secrets/payment/auth.
- Validate returned content server-side; handle decline/cancel without side effects.
- Confirm consequential actions with a summary before committing.
- Show requesting server identity; never collect secrets in form fields.
