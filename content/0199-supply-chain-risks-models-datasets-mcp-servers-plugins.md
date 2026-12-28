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

## Deep dive — derivations, edge cases and decision rules

Supply-chain exposure compounds multiplicatively because each artefact is an independent chance to inherit someone else's compromise. If a system depends on $m$ external components and component $j$ has annual compromise probability $q_j$, the chance of at least one incident is $1 - \prod_{j=1}^{m}(1-q_j)$, which for small $q_j$ is approximately $\sum_j q_j$. The practical reading: adding the fortieth plugin adds roughly as much risk as the fourth did, so inventory growth must be matched by verification effort, and removing a dependency is a security control in its own right. Pinning changes the time dimension of the same equation. An unpinned dependency converts every upstream release into an unreviewed production change, so exposure scales with release frequency; a pinned, hash-verified dependency converts that stream into discrete, reviewable upgrade events. Dataset poisoning has its own dose-response curve: backdoor success typically rises with the fraction of poisoned examples, and a few hundred crafted examples can suffice even in large corpora when the trigger is distinctive, which is why provenance and anomaly screening matter more than corpus size as a defence.

$$
P(\text{at least one compromise}) = 1 - \prod_{j=1}^{m}(1-q_j) \approx \sum_{j=1}^{m} q_j \quad (q_j \ll 1)
$$

Consider a hypothetical support agent assembled from a hosted model, 6 community MCP servers, 23 Python packages with transitive dependencies, and a fine-tuning set scraped from public forums. Assign illustrative annual compromise probabilities: $0.2\%$ for the model provider, $1.5\%$ each for the lightly maintained MCP servers, $0.1\%$ averaged across packages, and $3\%$ that the scraped data contains a planted trigger or disallowed personal data. The aggregate is roughly $0.2 + 6 \times 1.5 + 23 \times 0.1 + 3 = 14.5\%$ per year — dominated not by the famous model but by the long tail of small servers. Sensitivity check: replacing four community servers with first-party implementations at $0.2\%$ each cuts the total to about $9.3\%$, while merely adding signature verification without removing anything might halve the package term and barely move the headline. The arithmetic argues for consolidation and credential scoping, which shrink impact when — not if — one component misbehaves.

The awkward cases are semantic rather than cryptographic. A tool description can be perfectly signed, hash-pinned and still malicious, because the attack is the text itself instructing the model; verification proves origin, not intent. Model weights in safe formats can still encode backdoored behaviour that activates on a rare trigger phrase, invisible to checksums and ordinary evals. Transitive dependencies hide inside MCP servers and inference libraries, so the inventory you reviewed is a fraction of the code that runs. Licence and consent failures behave like slow-motion supply-chain incidents: a dataset that cannot legally be used commercially forces retraining on a deadline. Even prompt templates and few-shot examples copied from public gists are artefacts — they may contain instructions, biases or leaked data that your evals never exercised.

Set admission rules per artefact class. If a model file is not in a non-executable format with a verified hash, then it does not load outside an isolated sandbox, full stop. If an MCP server requests scopes broader than its stated function, then it is rejected or run with brokered, narrowed credentials until the mismatch is explained. If a dependency update changes tool descriptions, schemas or requested permissions, then the diff gets human review before deployment, however small the version bump looks. If a dataset lacks provenance records covering source, licence and personal-data screening, then it stays out of fine-tuning regardless of benchmark appeal. If the AI-BOM cannot answer "where is artefact X running?" within minutes during a drill, then new artefact admissions pause until inventory catches up — unanswerable impact is itself the vulnerability.

### Sources

- [Model Context Protocol specification](https://modelcontextprotocol.io/specification/2025-06-18)
- [SLSA specification](https://slsa.dev/spec/v1.0/levels)

## Cheat sheet

- Every external model, dataset, plugin and MCP server is untrusted until verified.
- Safetensors not pickle; pin hashes/versions; verify signatures/provenance.
- Tool descriptions are instructions — review them; never auto-update servers.
- Scope credentials per server; sandbox; log all tool calls.
- Maintain an AI-BOM so compromise impact is answerable in minutes.
