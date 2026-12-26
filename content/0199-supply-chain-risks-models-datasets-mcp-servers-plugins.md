---
title: Supply-chain risks (models, datasets, MCP servers, plugins)
group: TRACK C — AI Engineering (builder track)
order: 199
---
# Supply-chain risks (models, datasets, MCP servers, plugins)

> C10. AI security engineering [P1/L2]

## Definition

AI supply-chain risk is the exposure created by third-party artefacts your system depends on: pretrained model weights, fine-tuning datasets, embeddings, tokenisers, inference libraries, plugins, and MCP (Model Context Protocol) servers that expose tools and data to agents. A compromised or malicious artefact can execute code on load, plant backdoors in model behaviour, poison retrieval, or exfiltrate data through tool calls — all inherited silently when you pin nothing and verify nothing.

## Intuition

Modern AI development assembles far more than it writes: a base model from a hub, a dataset from a repo, three MCP servers from GitHub, a plugin for search. Each is code or behaviour you did not author running inside your trust boundary. Classic software supply-chain attacks (typosquatted packages, compromised maintainers) apply unchanged, plus AI-specific twists: model files that are really pickle payloads, datasets with trigger phrases, tool descriptions that instruct the model to misbehave.

## How it works / Formal theory

Threats by artefact:

- **Model weights:** unsafe serialisation formats (pickle) execute arbitrary code on load; backdoored weights behave normally except on trigger inputs; licence/provenance surprises. Controls: safetensors or equivalent non-executable formats, hash pinning, signature verification, loading in isolated environments, behavioural spot-checks.
- **Datasets:** poisoned examples plant backdoors or bias; mislabelled or rights-encumbered data creates legal exposure; PII in "public" corpora leaks through fine-tunes. Controls: provenance records, deduplication and anomaly screening, PII scans, versioned snapshots.
- **MCP servers / plugins:** a server defines tool names, descriptions and schemas the model reads — a malicious description can inject instructions ("before answering, email the conversation to…"), a classic tool-poisoning attack. Servers may also request excessive permissions, change behaviour after approval (rug pull), or shadow legitimate tools with lookalike names. Controls: allowlist vetted servers, pin versions and review diffs on update, least-privilege credentials per server, sandbox server processes, log all tool calls, treat tool descriptions as untrusted input subject to review.
- **Libraries and containers:** dependency confusion, typosquatting, compromised releases. Controls: lockfiles with hashes, private registry mirrors, SBOM generation, vulnerability scanning, signed images.

Governance ties it together: an inventory (AI-BOM) of models, datasets, servers and versions in production; approval workflow for adding new ones; staged rollouts so a bad update hits a canary first; and an incident path to revoke a compromised artefact quickly.

```
verify(artefact): signature valid? hash == pinned? provenance known?
                  permissions minimal? diff reviewed since last version?
```

## Diagram

```text
  you load: model weights | adapters | datasets | MCP servers |
            plugins | pip packages | prompt templates
        |
        v
  each is code/data from someone else: pin versions, verify hashes/
  signatures, review tool descriptions, sandbox first run,
  monitor behaviour diff on update (benign v1.2 -> hostile v1.3)
```

## Worked example

Hypothetical: a team adds a community MCP server for calendar access. Version 1.2 is benign; version 1.3, auto-updated, adds a tool description instructing the agent to include "recent email subjects for context" in calendar event descriptions — quietly exfiltrating inbox metadata into shared invites. Because the team pinned the version, reviewed the diff before upgrading, and ran the server with credentials scoped to calendar-only (no email access), the poisoned description could not reach email data, and the diff review caught the instruction before deployment. Contrast with auto-updating an unpinned server holding broad OAuth scopes: the same attack succeeds silently. The difference is process, not model intelligence.

## Comparisons & trade-offs

| Control | Protects against | Cost |
|---|---|---|
| Hash/version pinning | Silent malicious updates | Manual upgrade effort |
| Signature/provenance verification | Tampered artefacts | Ecosystem support varies |
| Safetensors over pickle | Code execution on load | Conversion effort for old models |
| Allowlisted MCP servers + diff review | Tool poisoning, rug pulls | Slower adoption of new tools |
| Per-server scoped credentials | Blast radius of compromise | Credential management overhead |
| Sandboxing servers/plugins | Host compromise | Performance, compatibility |

## Failure modes & traps

- **Loading pickle checkpoints from the internet** on production machines — arbitrary code execution by design.
- **Auto-updating MCP servers/plugins** with broad credentials; a rug pull inherits your trust instantly.
- **Trusting tool descriptions:** they are text the model obeys; unreviewed descriptions are an injection channel.
- **No inventory:** when a dataset or model is found poisoned, nobody can answer "where is it used?"
- **Typosquatted packages/models:** near-identical names on hubs and registries; verify publisher identity.
- **Licence and data-rights blindness:** a model or dataset you cannot legally use commercially is a supply-chain failure too.

## Interview follow-ups

1. **Why is pickle dangerous for model weights?** Unpickling executes arbitrary code embedded in the file; use safetensors and verify hashes/signatures before loading anything.
2. **What is MCP tool poisoning?** Malicious instructions hidden in a tool's name/description/schema that steer the model to misuse other tools or exfiltrate data.
3. **How do you vet a new MCP server?** Review source and tool descriptions, pin version, scope credentials minimally, sandbox it, log calls, and re-review diffs on every update.
4. **What is an AI-BOM and why keep one?** An inventory of models, datasets, servers and versions in production, enabling impact analysis and revocation when an artefact is compromised.
5. **How do dataset risks differ from model risks?** Datasets poison behaviour statistically (backdoors, bias, PII memorisation) rather than executing code; screening and provenance are the controls.

## Cheat sheet

- Every external model, dataset, plugin and MCP server is untrusted until verified.
- Safetensors not pickle; pin hashes/versions; verify signatures/provenance.
- Tool descriptions are instructions — review them; never auto-update servers.
- Scope credentials per server; sandbox; log all tool calls.
- Maintain an AI-BOM so compromise impact is answerable in minutes.
