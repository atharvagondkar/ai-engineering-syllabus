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

## Deep dive — derivations, edge cases and decision rules

Deprecation is a cost-transfer decision, and sampling shows why. Under sampling, a server's model spend lands on whichever host user happens to connect, so the server operator's marginal cost per request is near zero while the aggregate cost is real but invisible to them. That invisibility removes every incentive to economise: no reason to cache, truncate inputs, pick a smaller model or set `maxTokens` tightly. Moving the call into the server makes the operator's bill proportional to their design choices, which is precisely the feedback loop you want. The migration arithmetic is then straightforward — the server's new monthly model bill is calls times tokens times unit price, and it should be forecast before the switch, not discovered after.

$$
\text{monthly cost}=N_{\text{calls}}\times\left(T_{\text{in}}p_{\text{in}}+T_{\text{out}}p_{\text{out}}\right), \qquad \text{budget per tenant}=\frac{\text{monthly cost}}{\text{active tenants}}
$$

Roots had the mirror-image problem: enforcement by politeness. A host declaring roots tells a well-behaved server where to work, but the server process typically runs with the user's full filesystem permissions, so a buggy or malicious server can read outside the roots and the protocol provides no mechanism to stop it. Replacing roots with explicit parameters only helps if the server then enforces an allowlist itself — canonicalising paths, resolving symlinks before checking the prefix, and rejecting traversal — or runs inside an OS sandbox where the boundary is real. The general principle: a boundary that the constrained party can ignore is documentation, not security.

Consider a hypothetical contract-review server migrating off sampling. It handles 35,000 documents a month; each summarisation sends about 6,000 input tokens and returns 400. At illustrative prices of \$0.50 per million input tokens and \$1.50 per million output, monthly cost is $35{,}000\times(0.003+0.0006)\approx\$126$ — trivial, which is exactly why owning the call is attractive: the operator gains model pinning, redaction and logs for pocket change. Sensitivity check: if documents grow tenfold to 60,000 input tokens, cost rises to about \$1,071 a month, and suddenly chunking, caching by document hash and a smaller extraction model become worthwhile engineering. Under sampling, that tenfold growth would have been billed silently to thousands of host users, none of whom could see or control it. The roots side has a similar sensitivity: an allowlist check that compares raw string prefixes passes `/workspace/../.ssh` style traversal, so the check must run on the canonicalised, symlink-resolved path or it is decorative.

Migration edge cases: hosts that never implemented sampling capability detection will send errors your fallback must handle gracefully during the transition window. Direct provider calls introduce a new secret to protect — a key embedded in a distributed local server package is effectively public, so local servers should read the user's own key from environment or keychain, while remote servers use workload identity. Data-residency terms change when the server operator becomes the model customer; enterprise reviewers will ask whose subprocessors now see the data. Removing roots support can break hosts that relied on it to scope a server, so the replacement (explicit paths, resource URIs, config) needs documentation and a clear error when neither is provided. Logging deprecated-path usage is what turns a guessed removal date into an evidence-based one.

Decision rules: if a server needs model inference, then it calls a provider directly with its own credentials, budgets and pinned model, full stop. If filesystem access is required, then enforce canonicalised allowlists server-side and test traversal and symlink escapes in CI. If deprecated-path usage is still above roughly 1% of sessions near the removal date, then extend dual support once, publicly, rather than breaking hosts silently. If the forecast model bill after migration exceeds the product's per-tenant margin, then add caching and input truncation before migrating, not after the first invoice. If a host genuinely owns the context and model choice, then invert the flow — server returns structured data, host reasons — instead of resurrecting sampling.

### Sources
- [MCP specification: Sampling](https://modelcontextprotocol.io/specification/2025-06-18/client/sampling)
- [MCP specification: Roots](https://modelcontextprotocol.io/specification/2025-06-18/client/roots)

## Cheat sheet
- Sampling → direct provider API with server's own key, budget, logging.
- Roots → tool params/resource URIs + allowlists + sandbox enforcement.
- Detect capabilities/versions; dual-support briefly; log and remove.
- Cross-boundary delegation of cost/credentials ages poorly — own it explicitly.
- Test traversal/symlink enforcement after roots migration.
