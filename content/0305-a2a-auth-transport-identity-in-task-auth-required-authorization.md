---
title: A2A auth: transport identity, in-task auth-required, authorization
group: Latest — Dec 2026 update
order: 305
---
# A2A auth: transport identity, in-task auth-required, authorization

## Definition

Agent2Agent (A2A) authentication is layered. Transport identity answers *who is calling* at the HTTP/gRPC boundary, using mechanisms declared in the Agent Card's security schemes: OAuth 2.0 bearer tokens, API keys, or mutual TLS (mTLS). In-task authentication handles a second, downstream credential the remote agent needs mid-execution — for example a user's consent to read their calendar — by pausing the task in `TASK_STATE_AUTH_REQUIRED` rather than failing it. Authorization is separate again: the server decides, per skill and per action, whether that authenticated caller may invoke it. Authentication proves identity; it never by itself grants a skill.

## Intuition

Think of entering a hospital. Showing staff ID at the door (transport identity) gets you into the building, not into the pharmacy. If a procedure needs the patient's own consent, work pauses while consent is obtained — that is auth-required, a resumable pause, not an error. And even staff with consent are checked against role: a nurse and a surgeon hold different permissions. Collapsing these three checks into "the request had a valid token" is how an agent that was allowed to summarise documents ends up able to issue refunds.

## How it works / Formal theory

The Agent Card advertises `securitySchemes` (for example an OAuth2 scheme with authorization-code + PKCE, device code for headless clients, or an mTLS scheme in A2A v1.0) and which schemes each skill requires. The client obtains a token from the identity provider — never from the agent itself — and presents it on every request. The server validates signature, issuer, audience, expiry and scopes before any task is created. Modern OAuth only: implicit and resource-owner password grants are deprecated in v1.0 (removed from the recommended flows) because tokens leak through URLs and agents should never handle user passwords — do not offer them.

If execution later needs credentials the transport token does not carry, the server transitions the task to `TASK_STATE_AUTH_REQUIRED` and describes what is needed; the client supplies it out of band by default (not as ordinary task-message content, unless an extension or prior agreement defines an in-band flow) and resumes the same taskId. Authorization then runs server-side per skill: scope checks, tenant checks (v1.0 adds a tenant field for multi-tenancy), and resource-level checks such as "this caller may read account A, not account B."

```text
allow = valid_token(iss, aud, exp, signature)
        AND scope ⊇ required_scopes(skill)
        AND tenant(caller) == tenant(resource)
        AND resource_policy(caller, action, resource)
if downstream_credential_missing and task_started:
    state -> TASK_STATE_AUTH_REQUIRED   # pause, do not fail, do not guess
```

Token hygiene matters more with agents than with browsers: short lifetimes (5–15 minutes for access tokens is a common target), audience-restricted tokens so a token minted for agent X cannot be replayed at agent Y, and no token forwarding — the remote agent exchanges or mints its own downstream token rather than passing yours along, which would hand it your full authority.

## Diagram

```text
+--------------------------------------------------------------------+
| A2A auth: transport identity, in-task auth-required, authorization |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Three layers: transport identity -> in-task auth-required pause |
| -> per-skill authorization                                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Card declares schemes; IdP issues tokens                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. v1.0: mTLS schemes, PKCE/device code, implicit/password         |
| deprecated - do not offer, TASK_STATE_AUTH_REQUIRED,...            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Short-lived, audience-bound tokens                              |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a travel-planning agent calls a payments agent. The card declares OAuth2 with scopes `quote:read` and `payment:execute`, plus mTLS for service identity. The planner's token carries only `quote:read`, so quoting succeeds and a payment attempt returns an authorization error before any task starts — the denied-skill test you should write first. For a real booking, the user approves in their banking app; the payments agent had paused the task in auth-required, receives the resulting credential, re-checks that the amount equals the quoted amount, and only then executes. If approval never arrives within, say, 10 minutes, the task expires cleanly with no charge and an auditable terminal state.

## Comparisons & trade-offs

| Mechanism | Proves | Strengths | Weaknesses |
| --- | --- | --- | --- |
| OAuth2 bearer (PKCE/device) | User or client identity + scopes | Fine-grained scopes, revocation, standard IdPs | Token theft = impersonation until expiry |
| mTLS | Workload identity, both directions | No bearer secret to leak, strong service auth | Certificate rotation/ops burden, no user context |
| API key | Possession of a shared secret | Trivial to implement | No scopes, no expiry discipline, leaks in logs |
| In-task auth-required | Downstream/user consent mid-task | Least privilege, consent at point of need | Extra round trips, tasks must be resumable |

## Failure modes & traps

- **Confusing discovery with trust:** fetching a card over HTTPS proves the domain, not that the skills are safe or the scopes honest.
- **Scope creep in one token:** minting a single broad token "to avoid auth-required pauses" destroys least privilege.
- **Audience confusion:** accepting tokens issued for a different service enables replay across agents.
- **Failing instead of pausing:** returning an error when a credential is missing forces clients to restart tasks and duplicate side effects.
- **Logging credentials:** bearer tokens or auth-required payloads in traces turn observability into a credential store.
- **Tenant check after retrieval:** filtering by tenant in the prompt rather than in the authorization layer leaks cross-tenant data.

## Interview follow-ups

**Q1. Why not just put all credentials in the first request?** Because the client often cannot know what the remote agent will need, and pre-sharing broad credentials violates data minimisation. Auth-required lets consent be scoped to the actual action, amount and moment.

**Q2. mTLS or OAuth for agent-to-agent calls?** Both, for different questions: mTLS authenticates the workload, OAuth carries user identity and scopes. Internal service meshes often do mTLS plus a short-lived scoped token.

**Q3. How do you test authorization?** Denied-skill tests: a token with `quote:read` attempting payment must fail before task creation; expired, wrong-audience and cross-tenant tokens must each fail distinctly and be logged without secrets.

**Q4. What if the user never completes auth-required?** The task sits paused until a TTL, then terminates in a defined state with no side effects, and the client can surface "waiting for approval" rather than a spinner forever.

**Q5. Where does authorization logic live?** Server-side, deterministic code in front of skill execution — never in the model's prompt, because a jailbroken model must not be able to talk its way past a scope check.

## Deep dive — derivations, edge cases and decision rules

### Three checks, three different failure probabilities

Transport identity, in-task authorisation, and per-skill permission are often collapsed into "the token was valid", but they fail independently. A bearer token with lifetime $\tau$ presented on a task that pauses for human consent with wait $W$ will have expired on resume with probability $P(W > \tau)$; if consent waits are exponential with mean $\mu = 20$ minutes and $\tau = 15$ minutes, that probability is $e^{-15/20} \approx 47\%$, so nearly half of resumed tasks would fail authentication unless the design refreshes credentials or separates the pause credential from the transport token. This arithmetic is why auth-required exists as a state rather than an error: the task must survive longer than any single credential, and the credential supplied on resume should be scoped to the pending action — this payment, this amount, this account — not a general-purpose token whose theft value extends beyond the task.

Scope design is a lattice problem. If skills require scope sets $S_1, \dots, S_k$ and callers receive the union for convenience, a compromised caller inherits every skill; least privilege means each token carries the minimal set for the intended call, and step-up authorisation mints a narrow, short-lived grant when execution crosses from read to write. The blast radius of a leaked token is roughly proportional to (scope breadth) $\times$ (remaining lifetime) $\times$ (rate limit), so halving lifetime and halving scope are interchangeable on paper but not operationally: short lifetimes are enforced by the issuer, while narrow scopes depend on every server checking them per skill rather than once at the door.

$$ \text{exposure} \;\propto\; |\text{scopes}| \times \tau \times \text{rate limit} $$



### A second quantified example (hypothetical)

Hypothetical: a clinical-trials agent must obtain participant consent before releasing lab results to a sponsor agent. Consent waits average 3 hours; transport tokens live 30 minutes. Without an auth-required pause, the sponsor would hold a task open across roughly six token refreshes, each refresh a chance to drop the workflow; with the pause, the task parks durably and resumes when consent lands. Of 1,200 hypothetical tasks, 4% never receive consent within the 72-hour TTL and expire cleanly, releasing their data reservations. Sensitivity check: if the consent credential were a general `records:read` token valid 24 hours instead of a single-release grant valid 10 minutes, a leaked credential's exposure window grows $144\times$ in lifetime alone, and its scope covers every participant rather than one release — the product of those two factors is the difference between an incident and a breach notification.

### Edge cases at the auth boundary

Confused-deputy attacks arise when the remote agent uses its own powerful credentials to act on a caller's behalf without checking that the caller was entitled to ask — the agent becomes a laundering service for authorisation. Consent phishing is the human version: an auth-required prompt that does not bind the approval screen to the exact amount, recipient, and task lets a malicious caller obtain approval for one action and execute another, which is why the executed parameters must be re-checked against approved parameters server-side. Audience confusion — a token minted for agent A replayed at agent B — is prevented only if every server validates the `aud` claim against its own identity.

### Decision rules

- If $P(W > \tau)$ for expected consent waits exceeds a few percent, then park in auth-required and re-credential on resume; do not stretch token lifetimes to cover human latency.
- If a skill writes, pays, or deletes, then require step-up authorisation scoped to the specific action parameters, and re-verify those parameters at execution.
- If a token's audience does not name your agent, then reject it even when signature and expiry are valid.
- If callers are services rather than browsers, then bind tokens to mTLS client certificates so a leaked bearer token has no replay value elsewhere.

### Sources

- [A2A Protocol specification](https://a2a-protocol.org/dev/specification/)
- [A2A Protocol — Agent Discovery and Agent Card](https://a2a-protocol.org/latest/topics/agent-discovery/)

## Cheat sheet

- Three layers: transport identity → in-task auth-required pause → per-skill authorization.
- Card declares schemes; IdP issues tokens; agent never collects passwords.
- v1.0: mTLS schemes, PKCE/device code, implicit/password deprecated — do not offer, `TASK_STATE_AUTH_REQUIRED`, tenant field.
- Short-lived, audience-bound tokens; exchange, never forward.
- Test the denial path first: wrong scope, wrong tenant, wrong audience, expired.

## Primary sources & fact-check

Fact-check (2026-12-26): in A2A v1.0 the implicit and resource-owner password OAuth flows are deprecated in the proto / removed from the recommended flows — do not offer them. In-task credentials are supplied out of band by default, not as ordinary task-message content, unless an extension or prior agreement says otherwise.

- [A2A Protocol specification (v1.0.0; `spec/a2a.proto` is the normative data model)](https://a2a-protocol.org/dev/specification/)
- [A2A Protocol — Agent Discovery / Agent Card](https://a2a-protocol.org/latest/topics/agent-discovery/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
