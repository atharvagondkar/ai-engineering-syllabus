---
title: MCP sampling and roots: deprecated features and migrations
group: Latest — Dec 2026 update
order: 292
---
# MCP sampling and roots: deprecated features and migrations

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
Sampling and roots were early MCP client features. Sampling let a server request LLM completions from the host's model — borrowing the host's intelligence mid-tool-call. Roots let hosts tell servers which filesystem directories they may access. Both are deprecated in newer protocol revisions (sampling and roots deprecated as of the 2026-07-28 revision in the draft lineage): servers should call model provider APIs directly, and filesystem boundaries should be expressed via tool parameters, resource URIs and server configuration instead.

## Intuition
Sampling was elegant — a server could summarise or classify without its own API key — but it blurred accountability: whose model, whose budget, whose data policy, and could a malicious server spend the user's tokens or extract context through crafted prompts? Roots similarly tried to communicate boundaries the server was trusted to honour. Deprecation reflects a maturing protocol: explicit credentials, explicit parameters, enforcement outside the server's goodwill.

## How it works
Migration for sampling: replace `sampling/createMessage` calls with direct provider API integration inside the server — its own API key or workload identity, its own model choice, budgets, logging and data-processing terms. This changes trust boundaries for the better: the server operator is accountable for model spend and data handling, prompts are visible in server logs, and hosts no longer need to mediate arbitrary completion requests from third-party servers. Where a server genuinely needs host-context-aware generation, the host can orchestrate: server returns structured intermediate results, host/model decides next steps, tools stay dumb and deterministic. Migration for roots: pass explicit paths/URIs as tool arguments (validated server-side against allowlisted directories), expose files as resources with URIs the host selects, and configure allowed directories in server deployment config rather than negotiating per session. Enforcement belongs in the server implementation and OS sandbox — path canonicalisation, symlink checks, read-only mounts — not in a protocol hint. Compatibility strategy: detect peer capabilities and protocol version, support old hosts during a transition window, log usage of deprecated paths, and remove them on a published schedule. Tests should cover both paths until removal, then verify clean failure with a clear error rather than silent misbehaviour.

```
old: server --sampling/createMessage--> host model (host pays, host policy?)
new: server --provider API (own key, own budget, own logs)--> model
old: host --roots/list--> server (please stay in these dirs)
new: tool args + resource URIs + server-side allowlist + sandbox enforcement
```

The general lesson: protocol features that delegate cost, credentials or enforcement across trust boundaries age poorly; explicit ownership ages well.

## Diagram

```text
  deprecated in MCP 2026-07-28 (removable >= 2027-07-28):
  sampling (server asks host model) --> call provider API directly
  roots (client-declared dirs) ------> tool args / server config
  logging ----------------------------> stderr / OpenTelemetry
  OAuth Dynamic Client Registration --> Client ID Metadata Docs
  deprecated != removed: migrate on your schedule, within window
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a document-processing MCP server uses sampling to summarise extracted text with the host's model. Problems surface in enterprise review: summaries bill to whichever user connected, data-processing terms are the host's not the vendor's, and a prompt-injected document can steer the borrowed model. Migration: the server calls a provider API directly with its own key, a pinned small model, per-tenant budgets and redaction before summarisation; hosts see identical tool signatures. Roots usage — the server asked hosts for workspace directories — is replaced by explicit file resource URIs the user selects, plus a server-side allowlist and path validation; a test with `../` traversal and symlinks verifies enforcement. Rollout keeps sampling fallback for one release behind capability detection, logs its usage to zero, then removes it.

## Comparisons & trade-offs
| Concern | Sampling/roots (deprecated) | Replacement |
|---|---|---|
| Model access | Borrow host model/budget | Server's own provider API, key, budget |
| Accountability | Blurred host vs server | Server operator owns spend and data terms |
| Filesystem scope | Host-declared roots, server honours | Tool params, resource URIs, allowlists, sandbox |
| Security review | Hard to audit cross-boundary calls | Explicit credentials and enforcement points |
| Compatibility | Legacy hosts | Capability detection, transition window, removal date |

## Failure modes & traps
Keeping deprecated paths indefinitely "just in case", retaining the risk. Migrating sampling to a direct API but embedding a shared key in distributed server code. Replacing roots with unchecked path parameters — worse than before. Forgetting budget/rate-limit controls the host previously provided. Breaking older hosts without capability detection or clear errors. Assuming deprecation means immediate removal in every host; check actual version support.

## Interview follow-ups
**Q: Why was sampling deprecated?** A: Blurred cost, credential and data-policy accountability, and let servers spend user tokens or probe context; direct provider APIs make ownership explicit.
**Q: What replaces roots?** A: Explicit tool parameters and resource URIs, server-side allowlists, path canonicalisation and sandboxing — enforcement, not hints.
**Q: How do you migrate without breaking hosts?** A: Capability/version detection, dual support for a window, usage logging, published removal schedule, clear errors after removal.
**Q: What changes in trust boundaries after migration?** A: Server operator owns model spend, data terms and filesystem enforcement; host mediates consent and tool approval only.
**Q: When might host-orchestrated generation still be right?** A: When the host's context/model is the point — server returns structured data, host model reasons, tools remain deterministic.

## Cheat sheet
- Sampling → direct provider API with server's own key, budget, logging.
- Roots → tool params/resource URIs + allowlists + sandbox enforcement.
- Detect capabilities/versions; dual-support briefly; log and remove.
- Cross-boundary delegation of cost/credentials ages poorly — own it explicitly.
- Test traversal/symlink enforcement after roots migration.
