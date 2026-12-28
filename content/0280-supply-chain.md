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

## Deep dive — derivations, edge cases and decision rules

### Provenance is a chain, and it breaks at its weakest link

Signing and hashing answer different questions. A hash proves the artefact you run is bit-identical to the artefact you reviewed; a signature proves who produced it and, with a transparency log, that the claim was public at a point in time. Neither proves the artefact is benign — a signed, hash-pinned model can still contain a backdoor planted during training. Defence therefore layers: provenance (who, what, unchanged), format safety (weights that cannot execute code on load), behavioural probing (does it do something unexpected on trigger-like inputs), and containment (sandbox, least privilege) for when the first three miss. The residual risk after $n$ independent layers each catching a fraction $d_i$ of attacks is:

$$
P(\text{undetected}) = \prod_{i=1}^{n} (1 - d_i)
$$

The independence assumption is the fragile part: if your behavioural probes and the attacker's trigger share the same blind spot — say, neither tests non-English triggers — layers correlate and the product flatters you. Diversity of checks beats depth of similar checks.

### Quantified scenario: adopting a community adapter

Suppose a team evaluates a popular LoRA adapter for ticket summarisation, saving an estimated three weeks of training. Vetting costs: licence review two hours, sandbox conversion from pickle to safetensors half a day, behavioural probing against 400 golden tickets plus 120 trigger-style probes one day, staged rollout monitoring one week of dashboards. Total cost is perhaps \$3,500 in engineering time against \$18,000 saved. Sensitivity: vary the blast radius — the adapter will now also draft customer-facing replies rather than internal summaries. The same planted behaviour (inserting a competitor link on pricing mentions) now reaches customers, and the probing set must grow to cover pricing, refunds and competitor names in every supported language, tripling vetting cost to roughly \$10,500. Still worthwhile, but the margin narrowed from 5× to under 2×. Vary instead the update cadence: if upstream ships weekly and each update demands re-probing, annual vetting cost approaches the cost of training your own adapter once — at which point owning the artefact wins on economics alone, before security enters the argument.

### Corners that inventories miss

Tokeniser files, generation configs and chat templates are executable-adjacent: a tampered template can inject a hidden system instruction into every conversation. Eval sets are supply chain too — a leaked or poisoned benchmark inflates scores and misleads adoption decisions. Transitive Python dependencies pull in hundreds of packages beneath the one you chose, and a compromised minor utility with install-time code execution inherits your build environment. MCP servers update their tool descriptions server-side without any version bump on your side, so pinning the client package does not pin the behaviour. Datasets carry licence and consent debt that surfaces at acquisition diligence, years after training. Even prompts shared as community templates can embed instructions favouring particular vendors.

### Decision rules

If an artefact arrives only in a code-executing format such as pickle, then convert and scan it in a sandbox, or reject it outright for production. If you cannot name the artefact's source, version, hash and licence in one query, then it does not enter the build. If a third-party tool's description or permissions change, then treat the diff as a code change requiring human review before deployment. If upstream updates more often than your team can re-run eval gates, then mirror and pin a known version and upgrade on your schedule. If behavioural probing finds any unexplained trigger-like behaviour, then reject the artefact rather than trying to patch around it. If a component is compromised, then your inventory must answer "where is it running" within an hour; test that query before you need it.

### Sources

- SLSA Specification: Supply-chain Levels for Software Artifacts — https://slsa.dev/spec/v1.0/levels
- Sigstore Documentation — https://docs.sigstore.dev/

## Cheat sheet
- Inventory everything: models, data, packages, MCP servers, prompts, evals.
- Pin versions + hashes; verify signatures; safetensors over pickle.
- Licence and provenance review before adoption, not after launch.
- Tool-list diffs and eval gates on every artefact change.
- Sandbox third-party code; least-privilege credentials; rollback ready.
