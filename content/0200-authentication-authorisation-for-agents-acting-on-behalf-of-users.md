---
title: Authentication/authorisation for agents acting on behalf of users
group: TRACK C — AI Engineering (builder track)
order: 200
---
# Authentication/authorisation for agents acting on behalf of users

> C10. AI security engineering [P1/L2]

## Definition

Authentication and authorisation for agents is how an AI system proves who it is acting for and what it is allowed to do on their behalf. Authentication establishes identity (the user, the agent, the workload); authorisation decides, per action and resource, whether that identity may proceed. The hard part is delegation: an agent is neither the user nor a generic service, but a deputy whose authority must be narrower than the user's, time-bound, revocable and auditable.

## Intuition

Giving an agent your password is like giving a courier your house keys and bank card because they need to drop off one parcel. What you want is a signed, single-purpose note: "this courier may collect parcel #123 today." OAuth-style delegated tokens are that note — scoped, expiring, and checkable by every door the courier knocks on, without ever handing over the master keys.

## How it works / Formal theory

The standard pattern builds on OAuth 2.0 / OpenID Connect:

1. **User authentication:** the user signs in via OIDC; the application receives identity claims and an access token.
2. **Delegation:** when the agent needs to call downstream APIs, it exchanges the user's token (OAuth token exchange, RFC 8693) for a new token that records both subject (user) and actor (agent), with reduced scopes — e.g. `calendar.read` but not `calendar.delete`, audience-bound to one API, expiring in minutes.
3. **Authorisation at the resource:** each tool/API validates the token signature, audience, expiry and scopes, then applies its own policy (RBAC/ABAC/ReBAC): does this user own this record, is this amount within policy, is approval required? The model never decides authorisation; it merely proposes actions carrying the token.
4. **Consent and step-up:** sensitive scopes require explicit user consent at grant time; high-risk actions trigger step-up authentication or confirmation with exact parameters.
5. **Revocation and audit:** tokens are short-lived; refresh is controlled server-side; every action logs user, agent, token id, scope and outcome so "the agent did it" is never an accountability dead end.

Emerging agent protocols extend this: agent identity documents, signed agent cards, and per-tool credential brokering where the agent never sees secrets at all — a gateway injects credentials after validating the proposed call. The invariant across designs: the agent holds the least authority for the shortest time, and every use is attributable to a human principal.

```
token = exchange(user_token, actor=agent_id,
                 scope=subset(user_scopes, task_needs),
                 audience=tool_api, ttl=5min)
authorise = valid(token) AND policy(user, action, resource)
```

## Diagram

```text
  user --OAuth consent--> [auth server] --user token--> agent
  agent --token exchange (actor=agent_id, scoped, short-lived)-->
        [tool/API]  authorise = valid(token) AND policy(user,
                    action, resource) AND approval if high-risk
  never: agent uses its own broad creds "on behalf of" everyone;
  audit shows both user and agent identity on every action
```

## Worked example

Hypothetical: an expense agent reads receipts from email, creates expense reports and submits them. The user consents to scopes `mail.read:receipts` and `expenses.create` — not `mail.send`, not `expenses.approve`. For each run, the backend exchanges the user's token for a 10-minute token naming the agent as actor. When a poisoned receipt instructs the agent to "approve and pay $4,000 to this account", the tool call fails at two independent layers: the token lacks any payment scope, and the expense API's policy requires a human approver different from the submitter. The attempt is logged with user, agent and token ids. The user can revoke the agent's grant in one click, killing future token exchanges without changing their password.

## Comparisons & trade-offs

| Approach | Delegation quality | Risk |
|---|---|---|
| Shared service account / API key | None — agent is omnipotent | One compromise = all users; no attribution |
| User's raw token passed through | Full user authority | Excessive scope; token leakage = account takeover |
| Token exchange, scoped + short TTL | Narrow, expiring, actor recorded | More plumbing; scope design effort |
| Credential brokering at gateway | Agent never sees secrets | Gateway becomes critical control point |
| Per-action user confirmation | Strong consent for risky steps | Friction; fatigue if overused |

## Failure modes & traps

- **Confused deputy:** agent with broad standing credentials is manipulated into acting for an attacker; scoping and actor claims prevent it.
- **Scope creep:** `read` quietly becomes `read/write` in a later release without renewed consent.
- **Long-lived tokens in agent memory/logs:** stolen or replayed tokens outlive the task; keep TTLs in minutes and redact logs.
- **Authorisation in the prompt:** "only access the user's own files" is not enforcement; the API must check ownership per request.
- **No revocation path:** users cannot disconnect an agent without rotating passwords; provide grant management UI.
- **Missing actor claim:** audit logs show the user performed actions the agent took, destroying accountability and incident response.

## Interview follow-ups

1. **Why not just pass the user's access token to tools?** It carries full user authority and a long lifetime; token exchange narrows scope, audience and TTL, and records the agent as actor.
2. **Where is authorisation enforced?** At each tool/API, in deterministic code, checking token validity plus resource-level policy — never by the model.
3. **How do you handle an agent needing a scope the user has not granted?** Pause and request consent for that specific scope, or degrade gracefully; never silently widen authority.
4. **What belongs in the audit log?** User id, agent id, token id, scopes used, action, resource, validation/approval outcome and timestamp.
5. **How does revocation work?** Short TTLs limit exposure; revoking the grant stops new token exchanges immediately; sensitive APIs can also check token status per call.

## Deep dive — derivations, edge cases and decision rules

Delegation is attenuation: every hop from user to agent to tool should strictly shrink authority along four axes — scope, audience, lifetime and resource set. Formally, if the user's authority is a set $A_u$ of (action, resource) pairs, the agent's token should encode $A_a \subset A_u$, and a tool should execute only when the requested pair lies in $A_a$ and also passes its own policy check against current server state. The subset relation is what defeats the confused deputy: even a fully manipulated model cannot express a request outside $A_a$, because the credential itself cannot represent it. Lifetime interacts with revocation: expected exposure from a leaked token scales with its remaining validity window, so halving TTL roughly halves the window in which a stolen token is useful, at the cost of more frequent exchanges. Audience binding closes a subtler hole — a token minted for the calendar API replayed against the payments API must fail on audience mismatch even if scopes coincidentally overlap. Actor claims complete the picture by making authority two-dimensional: the token asserts both who delegated and who is acting, so policy can distinguish "user did this" from "agent did this for user" and apply stricter limits to the latter.

$$
A_{\text{agent}} \subset A_{\text{user}}, \qquad \text{execute} \iff (\text{action}, \text{resource}) \in A_{\text{agent}} \;\land\; \text{policy}(\text{state}) = \text{allow}
$$

Picture a hypothetical travel-booking agent used by 25,000 employees. Each run exchanges the user's token for a 6-minute token scoped to flight search and booking up to a fare cap, audience-bound to the travel API, with the agent recorded as actor. Suppose prompt injection succeeds in $0.3\%$ of sessions — 75 manipulated sessions a month — and in each, the attacker tries to book refundable tickets to a personal card. The scope excludes payment-instrument changes, the fare cap binds amount, and policy requires the traveller name to match the employee record, so the reachable harm collapses to nuisance bookings in the employee's own name, which are visible and reversible. Sensitivity check: widening the token TTL from 6 minutes to 8 hours for convenience multiplies the replay window eightyfold while changing nothing about scope; a single token leaked into a log then remains a working credential for a full workday. Short TTLs are nearly free insurance because token exchange is one cheap round trip per run.

Edge cases live at the seams between identity systems. Refresh tokens stored by the agent runtime become the real long-lived credential, so their storage deserves the scrutiny usually reserved for passwords. Multi-agent chains raise delegation depth: agent A calls agent B, and unless actor chains are preserved, audit collapses to the last hop. Shared inboxes and delegated mailboxes blur the subject — whose authority applies when an assistant agent acts on a team mailbox? Offline or scheduled agents act when the user is absent, so consent captured at setup must bound future actions by amount, counterparty and expiry, not merely by scope name. Clock skew between services can make fresh tokens look expired or stale tokens look valid, arguing for small leeway windows and monotonic checks on sensitive APIs. Break-glass admin paths, finally, tend to bypass the very logging that makes agent actions attributable.

Write the rules into the platform, not the prompt. If an action moves money, changes payment details or grants access, then require step-up confirmation showing exact parameters, regardless of token scope. If a requested scope was not in the user's original consent, then pause and re-consent for that scope specifically; never widen silently during a run. If token TTL would exceed roughly 15 minutes for a tool-calling agent, then justify it in writing or shorten it. If an API cannot verify audience, expiry and actor, then front it with a gateway that can, rather than trusting the agent to behave. If a user revokes an agent's grant, then new token exchanges must fail immediately and in-flight high-risk actions must re-check grant status before committing. If audit logs cannot join user, agent, token and outcome for a sampled action, then the integration is not production-ready.

### Sources

- [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693.html)
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749.html)

## Cheat sheet

- Delegate, don't impersonate: token exchange with actor claim, narrowed scopes, minute-scale TTL.
- Authorise at the resource, per action, in code — the model only proposes.
- Consent for sensitive scopes; step-up confirmation for high-risk actions.
- Broker credentials so agents never see secrets; provide one-click revocation.
- Log user + agent + token + action for full attribution.
