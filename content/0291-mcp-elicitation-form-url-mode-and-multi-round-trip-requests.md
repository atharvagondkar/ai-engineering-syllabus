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

## Cheat sheet
- Elicitation: server asks, host renders, user accepts/declines/cancels.
- Form mode = schema-validated non-sensitive fields; URL mode = secrets/payment/auth.
- Validate returned content server-side; handle decline/cancel without side effects.
- Confirm consequential actions with a summary before committing.
- Show requesting server identity; never collect secrets in form fields.
