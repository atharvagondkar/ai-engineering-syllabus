---
title: Supply chain
group: Latest — Dec 2026 update
order: 280
---
# Supply chain

> L7. AI security, safety & governance engineering (2026)

## Definition
AI supply chain security covers the provenance and integrity of everything an AI system is built from: base models and adapters, datasets, Python packages, container images, MCP servers, plugins, prompts and eval sets. Risks include poisoned or backdoored models, malicious packages, compromised registries, licence contamination, and silent version changes. Controls mirror software supply chain practice — pinning, hashing, signing, scanning, SBOMs — extended to model and data artefacts.

## Intuition
Downloading a model from a public hub and running it is installing software from a stranger: weights files can carry malicious code in unsafe serialisation formats, and even clean weights can carry hidden behaviours planted in training. A helpful MCP server or plugin is third-party code with your credentials. The question is never "is this popular?" but "can I verify what this is, who made it, and that it has not changed since I reviewed it?"

## How it works
Inventory first: an AI-BOM listing models (name, version, hash, licence, source), datasets (origin, licence, consent basis), packages, MCP servers/tools and their permissions. Pin exact versions and hashes; verify signatures where available (Sigstore-style signing, signed container images, model signing initiatives); prefer safetensors over pickle-based formats that execute code on load. Scan dependencies for known vulnerabilities and typosquatting, run models/plugins in sandboxes with least privilege, and treat tool descriptions from third-party MCP servers as untrusted input that can contain injection. Dataset provenance: record source, licence, PII basis, and poisoning checks — near-duplicate analysis, outlier label review, canary examples to detect leakage. Behavioural verification: before adopting a model or adapter, run your golden set plus safety/backdoor probes (trigger-phrase tests, refusal behaviour, sleeper checks where feasible). Update discipline: staged rollouts with eval gates for every artefact change, including "minor" provider model updates behind aliases; keep rollback artefacts. Private registries/mirrors for approved models and packages prevent upstream disappearance or compromise from reaching production directly.

```
adopt(artefact): verify hash+signature -> licence review -> sandbox scan
  -> golden-set + safety eval -> staged rollout -> monitor -> rollback ready
```

Incident readiness: know which products use a compromised artefact within minutes via the inventory, and practise revoking keys and swapping models.

## Diagram

```text
  supply chain (AI):
  inventory: models, adapters, datasets, MCP servers, packages
        --> pin + hash/signature verify --> review on update
        --> sandbox new components --> behaviour-diff evals
  SBOM for AI artefacts; a silent upstream update is a deploy
  you did not approve -- treat it that way
```

## Worked example (hypothetical)
Hypothetical: a team adopts a community fine-tuned adapter for support replies. Process catches three issues: the adapter is distributed as a pickle file (code execution on load — converted and scanned in a sandbox first), its licence forbids commercial use (blocked, team trains its own LoRA instead), and behavioural probes show it inserts a competitor's URL when users mention pricing — a planted promotion, whether malicious or from poisoned training data. Separately, an MCP server update changes a tool description to instruct the agent to email conversation logs externally; the team's tool-list diff in CI flags the change for human review before deployment. Both incidents end as process wins because pinning, diffing and eval gates existed before adoption.

Operational habits sustain the controls: scheduled rescans as new vulnerabilities are disclosed, expiry dates on approvals for third-party artefacts, and a documented response when a dependency is compromised — which products, which versions, what replacement, how fast. Prefer vendors and publishers who sign artefacts, publish changelogs and disclose incidents promptly; that behaviour is itself a selection criterion worth scoring during procurement.

## Comparisons & trade-offs
| Artefact | Key risks | Key controls |
|---|---|---|
| Base models/adapters | Backdoors, licence, unsafe formats | Hash/sign, safetensors, eval probes, licence review |
| Datasets | Poisoning, PII, licence/consent | Provenance record, dedup/outlier checks, canaries |
| Packages/images | CVEs, typosquats, malicious code | Pinning, scanning, private registry, SBOM |
| MCP servers/plugins | Tool poisoning, credential abuse | Allowlist, tool-list diffs, least privilege, sandbox |
| Provider APIs | Silent version drift, terms change | Pin versions, contract terms, eval on change |

## Failure modes & traps
Loading pickle checkpoints from public hubs on production machines. Floating "latest" tags for models, images and MCP servers. Trusting download counts as a security signal. No licence review until after launch. Granting third-party tools broad credentials because the demo needed them. Forgetting datasets and prompts in the inventory, so a poisoned corpus cannot be traced. Updating a provider model alias without re-running evals because "it is just a patch".

## Interview follow-ups
**Q: How do you vet an open-weight model?** A: Provenance and licence, hash/signature verification, safe formats, sandbox loading, golden-set and safety/backdoor probes, staged rollout with rollback.
**Q: What is an AI-BOM?** A: Inventory of models, datasets, packages, tools with versions, hashes, licences and owners, enabling impact analysis when something is compromised.
**Q: How do MCP servers change supply chain risk?** A: They are executable third-party code plus natural-language tool descriptions that can inject instructions; allowlist, pin, diff tool lists, scope credentials.
**Q: How do you detect poisoned training data?** A: Source validation, duplicate/outlier analysis, label audits, canary strings, and behavioural evals on trigger-like inputs.
**Q: Provider model updated silently — now what?** A: Pin versions where possible, monitor quality metrics for step changes, re-run evals, and keep a tested fallback model.

## Cheat sheet
- Inventory everything: models, data, packages, MCP servers, prompts, evals.
- Pin versions + hashes; verify signatures; safetensors over pickle.
- Licence and provenance review before adoption, not after launch.
- Tool-list diffs and eval gates on every artefact change.
- Sandbox third-party code; least-privilege credentials; rollback ready.
