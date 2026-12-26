---
title: Secrets and API-key management
group: TRACK C — AI Engineering (builder track)
order: 189
---
# Secrets and API-key management

## Definition
Secrets and API-key management covers how credentials for model providers, tools, and internal services are created, stored, scoped, rotated, and revoked in LLM systems. Keys are bearer instruments: whoever holds one can spend your budget, access your data, and impersonate your application. Management means vault storage, least-privilege scoping, short lifetimes, rotation without downtime, and never letting secrets enter prompts, logs, traces, or training data.

## Intuition
An API key in a prompt is a house key taped to the front door with a note. LLM systems create novel leak paths — model outputs, traces, feedback datasets, agent tool calls — so secret hygiene must be designed for an environment where text flows everywhere and gets stored by default. The goal is that no single leak, log, or manipulated model can hand an attacker your credentials or an unbounded bill.

## How it works / Formal theory
Principles: store secrets in a dedicated manager (cloud KMS-backed vaults, HashiCorp Vault-style systems) with access policies and audit; inject at runtime via environment or sidecar, never commit to code or bake into images; scope keys per service, environment, and capability with spend limits where providers support them; rotate on schedule and immediately on suspicion, with overlapping validity for zero downtime; prefer short-lived tokens and workload identity (OIDC federation) over static keys where available.

```text
lifecycle: create (scoped, capped) -> store in vault -> inject at runtime
           -> monitor usage/anomalies -> rotate (overlap) -> revoke
never: in prompts, model context, traces, logs, tickets, training data
detect: secret scanning in repos/CI, provider usage alerts, canary keys
```

For agents, credentials are injected by the harness per tool call, scoped to that operation; the model never sees them and cannot exfiltrate what it does not hold.

## Diagram

```text
  app --> [secret manager: AWS Secrets Manager / GCP Secret Manager
           / Azure Key Vault] --> short-lived credential at runtime
  never: keys in code, prompts, logs, client apps, git history
  per-env, per-service keys; rotation + revocation tested;
  leak response: revoke first, then investigate usage logs
```

## Worked example
Hypothetical: a leaked provider key in a public repository was scraped within minutes and used for $4,000 of inference before usage alerts fired. Remediation: keys moved to a vault with per-service scoping and monthly spend caps, secret scanning added to CI and pre-commit, rotation automated quarterly with overlap, and provider alerts set at 2× hourly baseline. A later attempted leak via an agent trace was harmless: traces contained key identifiers and hashes, never key material, and the scoped key could only call one model with a capped budget.

## Comparisons & trade-offs
| Practice | Protects against | Cost |
|---|---|---|
| Vault + runtime injection | Repo/image leaks, casual access | Platform setup |
| Per-service scoped keys + caps | Blast radius, bill shock | Key inventory management |
| Short-lived tokens / workload identity | Stolen-credential window | Provider/platform support varies |
| Automated rotation | Undetected compromise duration | Overlap handling, testing |
| Secret scanning | Accidental commits | False positives to tune |

## Failure modes & traps
Keys in prompts or system messages, extractable by users or injection. Secrets in traces and logs with broad internal access. One shared key across environments and services, making rotation a flag day and attribution impossible. No spend caps, so a leak becomes an unbounded bill. Rotation procedures that break production, teaching teams to avoid rotating. Keys pasted into tickets, chats, and screenshots during debugging. Training or feedback datasets containing credentials harvested from production text. And forgotten keys for departed vendors or prototypes, still valid years later.

## Interview follow-ups
**Q: Where do keys live?** A: Vault/KMS-backed secret manager, injected at runtime, audited access; never code, images, prompts, or logs.
**Q: Agent tool credentials?** A: Harness-injected per call, scoped to the operation, invisible to the model.
**Q: Rotation without downtime?** A: Overlapping validity: issue new, deploy, verify, revoke old; automate and rehearse.
**Q: Leak response?** A: Revoke first, then investigate usage, rotate dependent secrets, review logs, add scanning/caps to prevent recurrence.
**Q: Limiting bill shock?** A: Per-key spend caps, rate limits, usage anomaly alerts, separate keys per service/environment.

## Implementation notes
Inventory every key: owner, scope, creation date, last rotation, where used — unknown keys get revoked. Automate scanning across repositories, container images, and documents, with a fast revocation path when scanning fires. Redact secrets at log and trace capture using pattern filters, and test redaction with canary values. Prefer provider features for scoped keys, project isolation, and hard budget caps; where unavailable, enforce caps in your gateway. Include secret handling in code review checklists and onboarding. Run tabletop exercises for a leaked key: who revokes, who checks usage, who communicates. Treat rotation as routine maintenance with metrics, not an emergency procedure. In LLM systems specifically, audit every path where text is stored — traces, feedback, eval sets, fine-tuning data — for credential contamination, since models faithfully memorise and repeat what they are fed.

Key management extends to the long tail of credentials LLM systems accumulate: vector database tokens, tool API keys, webhook secrets, evaluation platform keys, each a potential entry point. Apply the same vaulting, scoping, and rotation discipline uniformly rather than reserving it for the main provider key. Webhook and callback secrets deserve signature verification so forged tool results cannot inject instructions. Periodically test that revoked keys actually fail and that rotation automation works in staging; untested revocation is a hope, not a control. The inventory review — every key, owner, scope, last used — remains the highest-value routine in this area.

## Cheat sheet
- Vault storage, runtime injection, audited access.
- Scope per service/environment; spend caps and rate limits per key.
- Rotate with overlap; revoke fast on suspicion.
- Never in prompts, traces, logs, or training data.
- Agents never hold credentials; harness injects per tool call.
