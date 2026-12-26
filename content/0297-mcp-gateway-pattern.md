---
title: MCP gateway pattern
group: Latest — Dec 2026 update
order: 297
---
# MCP gateway pattern

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
An MCP gateway is an intermediary that fronts many MCP servers behind one endpoint for hosts: it authenticates users, enforces per-user/per-team tool allowlists and policy, namespaces and filters tools, rate-limits, audits every call, and routes to backend servers. It applies API-gateway governance to the MCP ecosystem, trading an extra hop and a potential single point of failure for central control.

## Intuition
Without a gateway, every host on every laptop holds credentials for every server, policy is whatever each user configured, and audit is archaeology. The gateway is the corporate front desk: visitors check in once, receive a badge listing which rooms they may enter, and every door they open is logged. Servers behind it trust the gateway's authenticated identity assertions instead of facing the whole internet themselves.

## How it works
Request path: host connects to the gateway as its single MCP server; gateway authenticates the user/host (OAuth), loads entitlements, and presents a merged, namespaced tool list filtered to what that principal may use — tool filtering is itself a security control, since tools the model cannot see it cannot be tricked into calling. On `tools/call`, gateway re-checks authorisation, applies policy (approval requirements, argument constraints, data-loss-prevention scans), rate limits and budgets, then routes to the backend server with credentials it holds or exchanges — backend tokens never reach laptops. Responses are scanned for secrets/PII where policy requires, logged with principal, tool, arguments (redacted), latency and outcome, and returned. Cross-cutting services: server registry and health checks, tool-list change detection, version pinning, caching of discovery, circuit breakers per backend, and unified observability. Deployment: highly available replicas, stateless request handling, regional placement near backends to limit added latency; bypass procedures for gateway outage must be explicit decisions, not accidental direct connections. Latency budget: gateway adds milliseconds for auth/policy plus network hop — measure p95 and keep policy checks fast, caching entitlements with short TTLs.

```
host -> gateway: authn, entitlements, filtered namespaced tool list
tools/call -> policy check -> rate limit -> route (backend creds) -> scan/log -> result
backends trust gateway identity assertions; users never hold backend tokens
```

Exercise: build a minimal gateway proxying two servers with per-user tool allowlists and audit logs.

## Diagram

```text
  MCP gateway pattern:
  hosts/clients --> [gateway: authN/Z, allowlisted servers,
                     tool filtering, rate limits, audit, FinOps]
                        +--> server A   +--> server B   +--> C
  one enforcement point for many servers; gateway routes on
  Mcp-Method / Mcp-Name headers (2026-07-28) without body parsing
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a 2,000-person company standardises on fifteen MCP servers. Before: personal tokens scattered, two servers with broad database access enabled by default, no central audit. After gateway rollout: SSO-authenticated access, teams see only entitled tools (finance tools invisible to engineering), destructive tools require approval enforced at the gateway, backend credentials rotated centrally, and a security team dashboard shows tool usage, denials and anomalies. An incident where a server update poisons a tool description is contained by disabling that server at the gateway fleet-wide in minutes. Costs: p95 added latency 35 ms hypothetically, gateway on-call rotation, and careful HA design after an early single-replica outage blocks all agent work for an hour — the lesson that governance centralisation demands reliability investment.

Gateway policy authoring should be treated as code: versioned, reviewed, tested with simulated requests, and rolled out progressively with denial-rate monitoring so a bad policy does not silently block legitimate work. Provide teams self-service visibility into their entitlements and usage, reducing support load and shadow workarounds. Periodically audit whether filtered-out tools and stale entitlements still match team needs.
 Capacity planning must include policy evaluation and logging overhead at peak tool-call rates, tested with load that resembles real agent fan-out rather than single requests.

## Comparisons & trade-offs
| Aspect | Direct host→servers | Via MCP gateway |
|---|---|---|
| Credentials | On every laptop, broad | Central, scoped, rotatable |
| Policy/allowlist | Per-user configuration | Central, per-principal tool filtering |
| Audit | Fragmented or absent | Unified call logs |
| Latency/availability | Direct, independent failures | Extra hop; HA required |
| Onboarding new server | Every host reconfigures | Register once, entitle teams |
| Blast radius | Per-user compromise | Gateway compromise is serious; harden it |

## Failure modes & traps
Gateway as unmonitored single point of failure for all agent work. Tool filtering treated as cosmetic while call-time authorisation is skipped — always re-check on `tools/call`. Identity assertions to backends that backends do not verify. Logging full arguments with secrets/PII into broadly accessible stores. Policy checks so slow or brittle that teams route around the gateway. Namespacing collisions hiding which backend a tool belongs to during incidents.

## Interview follow-ups
**Q: What does an MCP gateway buy you?** A: Central auth, per-principal tool filtering, policy, rate limits, credential custody and audit across many servers and hosts.
**Q: Why filter tool lists per user?** A: Tools the model cannot see cannot be invoked or injected into use; it also reduces context bloat and confusion.
**Q: What are the costs?** A: Added latency, HA/reliability burden, and a high-value target that needs serious hardening.
**Q: How do backends trust the gateway?** A: Verified identity assertions/mTLS and scoped exchanged tokens; backends still enforce their own authorisation.
**Q: Gateway down — then what?** A: HA replicas, health-based routing, and an explicit, governed degraded mode rather than silent direct connections.

## Cheat sheet
- Gateway: auth, entitlements, filtered namespaced tools, policy, audit, routing.
- Re-authorise on every tools/call; filtering alone is not enforcement.
- Backend credentials stay central; users hold only gateway access.
- Budget latency, build HA, monitor denials and anomalies.
- Fleet-wide kill switch per server is a headline feature.
