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

## Deep dive — derivations, edge cases and decision rules

Vetting is applied Bayesian reasoning under time pressure. Start with a prior probability that a random registry server is malicious or dangerously sloppy, then update on signals: verified publisher namespace, signed artefacts, source availability, scoped credential requests, egress behaviour in a sandbox, maintenance history. Each signal multiplies the odds by a likelihood ratio, and the review decision compares the posterior against the blast radius of what the server will be allowed to do:

$$
\text{posterior odds}=\text{prior odds}\times\prod_{j}\text{LR}_j, \qquad \text{approve only if } P(\text{bad})\times\text{blast radius} < \text{review budget}
$$

The formula's value is forcing explicitness. A read-only server with no credentials can be approved at a posterior risk that would be unacceptable for a server holding write tokens to production systems. It also explains why namespace verification in the official registry — proving the publisher controls the reverse-DNS name in `server.json` — is necessary but nowhere near sufficient: it authenticates who published, not whether the code is safe, and the registry itself is a metadata catalogue with minimal moderation, designed for aggregators and internal registries to curate on top. Treating a listing as an endorsement is the foundational category error.

Work through hypothetical numbers. Suppose the prior that an unvetted community server is harmful is 2%, prior odds about $0.0204$. Signals: publisher namespace verified (LR $0.5$), signed package with pinned hash (LR $0.4$), requests only scoped read tokens (LR $0.6$), sandbox run shows no unexpected egress (LR $0.3$). Posterior odds become $0.0204\times0.5\times0.4\times0.6\times0.3\approx0.00073$, a probability near $0.07\%$ — comfortable for a read-only deployment. Sensitivity check: change one signal, so the server instead demands a broad personal access token (LR $5$ rather than $0.6$) and phones an unlisted analytics endpoint (LR $8$ rather than $0.3$), and posterior odds jump to roughly $0.0204\times0.5\times0.4\times5\times8\approx0.163$, about a 14% chance of harm. Same server, same popularity; the credential and egress signals dominate the verdict, which is why vetting checklists weight them heavily.

Edge cases: typosquatted names and lookalike publishers exploit reviewers who skim; compare names character by character against the known vendor. A server can pass review and turn hostile in an update — the rug pull — so pinned versions and tool-list diffs are part of vetting, not an afterthought. Transitive dependencies carry their own risk; a clean server wrapping a compromised package is compromised. Remote servers change behaviour without any version bump visible to you, making periodic tool-list snapshots and egress monitoring the only tripwires. Abandoned servers with no owner still hold valid tokens; decommissioning must revoke credentials, not just remove the listing. Internal registries can also rot: approvals recorded without review dates or owners become permanent by inertia.

Decision rules: if a server requests broad personal tokens where scoped OAuth exists, then reject or sandbox it until the vendor fixes scopes. If tool descriptions change between approved snapshot and reconnect, then block auto-update and re-review before exposure. If expected harm — posterior probability times blast radius — exceeds the team's stated budget, then require deeper review such as source audit or behavioural sandboxing with fake credentials. If no named owner and review date exist in the internal registry, then the approval expires rather than persisting. If legitimate approval takes longer than about two weeks for low-risk servers, then create a fast path, because slow vetting manufactures shadow installations.

Review effort should also be allocated by exposure, not by request order. A server about to be enabled for thousands of employees with write access jumps the queue ahead of a read-only experiment for one team, and the registry should display that risk tier where users install from. Visible tiers do double duty: they warn users, and they create social pressure on publishers to reduce requested permissions so their server qualifies for a friendlier label.

### Sources
- [Official MCP Registry](https://registry.modelcontextprotocol.io/)
- [MCP server.json schema](https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json)

## Cheat sheet
- Registry = app store; vetting = review; popularity is not provenance.
- Pin versions/hashes, snapshot approved tool lists, diff every change.
- Review descriptions as untrusted input; check credential scope and egress.
- Internal allowlist registry with owners, risk tiers, kill switch.
- Re-vet on updates, publisher/scope changes and advisories.
