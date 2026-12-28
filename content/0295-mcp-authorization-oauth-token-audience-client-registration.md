---
title: MCP authorization: OAuth, token audience, client registration
group: Latest — Dec 2026 update
order: 295
---
# MCP authorization: OAuth, token audience, client registration

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
Remote MCP servers are protected as OAuth 2.0 resource servers: clients obtain access tokens from an authorization server and present them as bearer tokens; servers validate signature, expiry, issuer, audience (the token must be issued for this server/resource) and scopes before executing tools. Resource indicators bind tokens to specific servers, client registration (dynamic or pre-registered) establishes client identity, and token passthrough to downstream APIs is forbidden because it creates confused-deputy vulnerabilities.

## Intuition
A bearer token is a hotel key card: it should open one room, for one guest, for a limited time. Audience validation checks the card was issued for this hotel; scopes check which doors; expiry checks the stay. The classic MCP failure is a server accepting a key card from any hotel — or worse, handing the guest's master key to every downstream service it calls, so a compromise anywhere becomes compromise everywhere.

## How it works
Flow: client discovers the server's authorization requirements (protected-resource metadata pointing to the authorization server), registers or uses pre-registered client credentials, runs an OAuth flow appropriate to the client type (authorization code with PKCE for user-facing hosts, client credentials for service-to-service), requesting scopes and a resource indicator naming the MCP server. Server-side validation on every request: token signature against issuer JWKS, `exp`/`nbf`, `iss` allowlist, `aud` equals this server's resource identifier, scopes sufficient for the specific tool being called — read tools and destructive tools should not share one blanket scope. Authorisation then combines token scopes with per-user/per-tenant policy in tool implementations. Downstream calls use separate credentials: token exchange or the server's own service identity with on-behalf-of claims, never forwarding the client's token. Dynamic client registration risks: anyone can register clients, so authorization servers must constrain redirect URIs, require software statements or approval for sensitive scopes, and rate-limit registration; hosts should prefer pre-registered clients for enterprise deployments. Token storage in hosts: OS keychain/secure storage, short lifetimes with refresh rotation, revocation on disconnect. Errors follow OAuth conventions (401 with WWW-Authenticate pointing to resource metadata) so clients can discover and retry authentication.

```
validate(token): signature ok AND iss trusted AND aud == this_server
                 AND exp valid AND scope covers tool AND tenant policy allows
downstream: exchange token or use server identity; NEVER pass client token through
```

Exercise: protect a remote MCP server with scoped tokens and test scope denial, wrong-audience rejection and expired-token handling.

## Diagram

```text
  MCP authorisation (remote servers):
  client --OAuth 2.1--> auth server --> access token (aud = server)
  client --token--> MCP server: validate iss, aud, exp, scopes
  per-tool scope checks (crm.read vs crm.write); token passthrough
  to downstream APIs is forbidden -- exchange, don't forward
  DCR deprecated in 2026-07-28; Client ID Metadata Documents instead
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a company exposes a CRM MCP server remotely. Initial build validates tokens from the corporate IdP but skips audience checks; a token issued for an internal wiki app is accepted by the CRM server — same issuer, wrong resource. Security review also finds the server forwarding user tokens to the CRM API, meaning a compromised MCP server could replay them elsewhere. Remediation: audience validation against the CRM server's resource identifier, scopes split into `crm.read` and `crm.write` with write tools requiring the latter plus host approval, downstream calls switched to token exchange producing short-lived CRM-scoped tokens, dynamic registration disabled in favour of pre-registered host clients, and audit logs recording subject, client, tool and scope decision. Penetration tests then verify wrong-audience, expired and under-scoped tokens all fail closed.

Operational practice includes token lifecycle management: rotation of signing keys with JWKS caching and overlap windows, revocation procedures for compromised clients, and alerting on authorisation failure spikes that may indicate attack or misconfiguration. Audit logs should capture subject, client, scopes and tool for every call, enabling both incident response and access reviews. Test the full matrix — expired, wrong audience, insufficient scope, revoked — in CI, not just the happy path.

## Comparisons & trade-offs
| Control | Prevents | Notes |
|---|---|---|
| Audience/resource validation | Tokens for other services being replayed here | The most-skipped check; make it mandatory |
| Per-tool scopes | Read-only users invoking write/destructive tools | Design scope taxonomy with tool risk |
| No token passthrough | Confused deputy, credential replay | Use token exchange/server identity downstream |
| Pre-registered clients | Rogue dynamic registration | Preferred for enterprise; DCR needs constraints |
| Short expiry + rotation | Stolen token window | Refresh handling in host secure storage |

## Failure modes & traps
Validating signature but not audience — any token from the issuer works. One broad scope for all tools including destructive ones. Forwarding client tokens downstream. Dynamic registration with arbitrary redirect URIs enabling phishing flows. Tokens in URLs, logs or tool arguments. Long-lived tokens stored in plaintext config. Authorisation decided by model intent rather than token claims plus server policy.

## Interview follow-ups
**Q: Why is audience validation critical?** A: Without it, tokens issued for other resources from the same issuer are accepted — a replay/confused-deputy hole.
**Q: What is token passthrough and why banned?** A: Forwarding the client's token to downstream APIs; a compromised server can replay it, and downstream cannot distinguish principals — use token exchange instead.
**Q: How do scopes map to tools?** A: Least-privilege per tool risk: read vs write vs destructive scopes, checked server-side per call plus tenant policy.
**Q: Dynamic vs pre-registered clients?** A: Dynamic aids open ecosystems but needs redirect/scope constraints; enterprise deployments prefer pre-registration and approval.
**Q: How should auth errors look?** A: 401 with WWW-Authenticate and resource metadata so clients can discover the authorization server and re-authenticate.

## Deep dive — derivations, edge cases and decision rules

Token validation is a conjunction, and conjunctions fail at their weakest term. A request should be authorised only when signature, issuer, expiry, audience, scope and tenant policy all pass; an attacker needs just one term to be unchecked or checkable with data they control. Audience is the term most often skipped because same-issuer tokens look legitimate — the signature verifies, the user is real — yet the token was minted for a different resource, so accepting it converts every other application sharing that issuer into a credential source for your server. Resource indicators exist to make the intended audience explicit at issuance time, so the check at validation time is a string comparison rather than a guess:

$$
\text{allow}=\text{sig}\wedge\text{iss}\in\mathcal{I}\wedge\text{exp}>\text{now}\wedge\text{aud}=\text{this resource}\wedge\text{scope}\supseteq\text{tool requirement}
$$

Token lifetime sets the exposure window when one leaks. If tokens live $T$ minutes and theft is equally likely at any point in the lifetime, expected remaining validity is $T/2$, which is why short access tokens with rotating refresh tokens beat long-lived bearer tokens even when both are stored carefully. Validation cost also deserves a thought: verifying a signature locally against a cached JWKS is microseconds, while introspecting every token at the authorization server adds a network round trip and a dependency — the usual compromise is local validation for access tokens, with revocation handled by short lifetimes and a denylist for emergencies.

Hypothetically, a remote MCP server issues 15-minute access tokens and sees 40,000 tool calls a day. Expected exposure from a single stolen token averages 7.5 minutes of validity. Sensitivity check: stretching lifetime to 8 hours for convenience raises expected exposure to 4 hours — a 32-fold increase in the window during which a leaked token from a log file or a compromised laptop remains useful — while saving users almost nothing if refresh rotation is implemented properly. Scope granularity has a similar quantitative flavour: one blanket `crm.all` scope means any compromised read-only integration can invoke write and delete tools, whereas splitting into read, write and destructive scopes confines a leaked read token to read tools. The cost of splitting is design effort in the scope taxonomy, paid once.

Edge cases accumulate around registration and discovery. Dynamic client registration with arbitrary redirect URIs lets an attacker register a lookalike client and phish authorisation codes; constraining redirect URIs, requiring approval for sensitive scopes, or preferring pre-registered clients and client ID metadata documents closes that path. Discovery metadata fetched over plain HTTP, or from an attacker-influenced URL, can point clients at a rogue authorization server, so metadata endpoints need HTTPS and validation. Clock skew between issuer and server causes spurious expiry failures; allow a small leeway, tens of seconds, not minutes. Tokens appearing in URLs, tool arguments or logs must be treated as compromised, because each of those places is copied more widely than anyone expects. Finally, scope checks must run per tool call on the server: a host that filters its tool list is a UX convenience, not an authorisation boundary.

Rules: if `aud` does not exactly match this server's resource identifier, then reject, however valid the signature looks. If a tool can destroy or exfiltrate, then it needs its own scope beyond read/write, plus host approval. If access tokens live longer than about an hour, then justify it against the $T/2$ exposure argument or shorten them. If a downstream API needs the user's authority, then use token exchange to mint a narrowly scoped token; never forward the client's. If dynamic registration is enabled, then constrain redirect URIs and sensitive scopes, and alert on registration spikes.

Audit closes the loop that validation opens. Recording subject, client, tool, scope decision and audience for every call — without recording the token itself — lets reviewers answer who did what under which grant, and lets anomaly detection spot a client suddenly exercising scopes it never used before. Authorisation that cannot be reconstructed after an incident will be assumed, by regulators and customers alike, not to have existed at all.

### Sources
- [MCP specification: Authorization](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707)

## Cheat sheet
- Validate signature, issuer, expiry, audience and scope on every request.
- Resource indicators bind tokens to this MCP server specifically.
- Never pass client tokens downstream; exchange or use server identity.
- Scope per tool risk; destructive tools need more than read scope.
- Constrain dynamic registration; store tokens securely; rotate refresh tokens.
