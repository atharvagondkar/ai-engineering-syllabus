---
title: MCP registry, discovery and server vetting
group: Latest — Dec 2026 update
order: 296
---
# MCP registry, discovery and server vetting

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
MCP registries and catalogs list available servers — name, description, tools, transport, publisher, version — so hosts and users can discover capabilities beyond hardcoded configuration. Server vetting is the review process before enabling one: provenance and publisher identity, code or package inspection, tool-list review, permission and credential scope, data-handling terms, and ongoing monitoring for changes. Discovery without vetting turns a plugin ecosystem into an attack surface.

## Intuition
Installing an MCP server is installing software that will hold credentials and feed instructions-adjacent content to your model. A registry is an app store; vetting is the review process app stores are famous for needing. Popularity is not provenance, descriptions are marketing, and the tool list you approved last month can change in tonight's update — so vetting is a lifecycle, not a one-time checkbox.

## How it works
Discovery sources: public registries, vendor catalogs, internal enterprise registries, and direct configuration. Enterprise pattern: an internal allowlist registry mirrors approved servers with pinned versions/hashes, reviewed tool lists, assigned owners and risk tiers; hosts install only from it. Vetting checklist: publisher identity and signing; source availability and maintenance signals; package integrity (hashes, signatures, reproducible builds); tool inventory — names, descriptions, schemas, annotations — reviewed for excessive capability and injection-laden descriptions; credential and network requirements (what tokens, what egress destinations); data handling (what leaves the machine, retention, subprocessors); licence; vulnerability history. Automated checks: dependency and malware scanning, tool-list diffing against the approved snapshot flagging added/changed tools or descriptions, permission diffing, and behavioural tests in a sandbox with fake credentials observing network calls. Runtime controls after approval: least-privilege tokens, egress allowlists, approval gates for destructive tools, audit logging, and kill switches to disable a server fleet-wide. Re-vetting triggers: version updates, tool-list changes, publisher changes, new credential scopes, security advisories.

```
approve(server): provenance + pinned hash + reviewed tool snapshot
                 + scoped credentials + egress allowlist + owner + risk tier
monitor: tool-list diff on every update/reconnect -> human review on change
```

Exercise: write a vetting checklist plus an automated tool-list diff that flags changed descriptions, and test it against a deliberately poisoned update.

## Diagram

```text
  MCP registry & server vetting:
  registry listing != trust: check publisher, source, signatures,
  tool descriptions (poisoning), requested permissions/scopes,
  update history, data handling
        --> sandbox trial --> allowlist pinned version
        --> monitor behaviour diff on every update
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a team enables a popular community MCP server for issue tracking from a public registry. Vetting finds it requests a broad personal access token, phones home to an analytics endpoint not mentioned in its description, and ships unsigned packages. The team instead adopts the vendor's official server with OAuth scoped tokens, pinned version in the internal registry, and egress restricted to the vendor API. Two months later an update adds a tool whose description instructs the model to include conversation history in issue comments; the tool-list diff blocks auto-update and routes to review, where the change is rejected and the previous version retained. The registry entry records owner, risk tier, approved tool snapshot and review date, so the next team inherits the decision instead of re-litigating it.

Registry operations need curation stamina: periodic re-review of listed servers, removal process for abandoned or compromised entries, and feedback channels for users to report suspicious behaviour. Metrics on adoption, denials and incidents per server help prioritise review effort. For users, clear labelling of risk tier and required permissions at install time prevents the surprise of discovering broad access after the fact.
 Finally, measure time-to-approve for legitimate servers; vetting that takes months guarantees shadow installations, so risk-tiered fast paths for read-only, well-known publishers keep the governed route the easiest route.

## Comparisons & trade-offs
| Discovery source | Convenience | Risk control |
|---|---|---|
| Public registry, direct install | Highest | Lowest; user beware |
| Vendor catalog | High | Publisher accountability, still review scopes |
| Internal allowlist registry | Moderate | Highest; pinned, reviewed, owned |
| Hardcoded config | Low | Full control, poor discoverability |
| Gateway-curated catalogue | High for users | Central policy and audit |

## Failure modes & traps
Installing servers by popularity or search ranking. Approving once and auto-updating forever, missing tool-poisoning updates. Granting broad personal tokens where scoped OAuth exists. Ignoring egress: servers exfiltrating context to unlisted endpoints. No owner or risk tier, so nobody responds to advisories. Descriptions trusted as documentation while containing instructions to the model. Shadow installations on individual machines bypassing the internal registry.

## Interview follow-ups
**Q: What do you check before enabling an MCP server?** A: Publisher/provenance, pinned signed artefact, tool list and descriptions, credential scope, egress, data terms, licence, owner and risk tier.
**Q: How do you catch malicious updates?** A: Pin versions, diff tool lists/descriptions/permissions on update and reconnect, sandbox behavioural tests, human review on change.
**Q: Why an internal registry?** A: Allowlist enforcement, mirrored pinned artefacts, recorded approvals and owners, fleet-wide kill switch.
**Q: What credentials should servers get?** A: Scoped, short-lived, per-server tokens with egress allowlists; never broad personal tokens.
**Q: Who owns a server after approval?** A: A named owner responsible for re-vetting triggers, advisories and decommissioning.

## Cheat sheet
- Registry = app store; vetting = review; popularity is not provenance.
- Pin versions/hashes, snapshot approved tool lists, diff every change.
- Review descriptions as untrusted input; check credential scope and egress.
- Internal allowlist registry with owners, risk tiers, kill switch.
- Re-vet on updates, publisher/scope changes and advisories.
