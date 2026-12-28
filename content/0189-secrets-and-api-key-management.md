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

## Deep dive — derivations, edge cases and decision rules

### Exposure windows multiply, they do not add

A credential's risk is roughly the product of how long it is valid, how much it can do, and how quickly misuse is noticed. Short-lived tokens attack the first term directly. If a static key rotates every $90$ days, a leak at a random moment has an expected remaining lifetime of $45$ days; a $15$-minute token leaked at a random moment has about $7.5$ minutes. The ratio is $45\times24\times60/7.5=8{,}640$, so short lifetimes shrink the exposure window by nearly four orders of magnitude before any other control is considered. Entropy governs a different attack: a uniformly random $128$-bit secret cannot be brute-forced, but most real compromises are not guessing — they are copying, from repositories, logs, traces, screenshots and prompts. That is why scoping and caps dominate entropy in practice. Expected loss from a leaked inference key is bounded by

$$L \le \min(\text{spend cap},\ \text{burn rate}\times\text{time to revoke})$$

and both terms on the right are engineering choices. A key with no cap and a weekly usage review has an effectively unbounded $L$; a key capped per day with hourly anomaly alerts has a small, knowable one. Rotation with overlap — new credential valid before the old is revoked — converts rotation from a flag day into a routine, which matters because procedures that hurt are procedures that get skipped.

### Capping the damage from a leaked summarisation key

Take a hypothetical document-summarisation service whose provider key leaks into a public gist. The key is scoped to one model, capped at $\$250$ per day, and usage alerts fire when hourly spend exceeds twice the trailing baseline of $\$9$ an hour. An attacker burning at the cap rate spends at most about $\$10.40$ an hour if the cap is enforced smoothly, so even a $6$-hour detection-and-revoke delay costs roughly $\$63$, and the absolute worst case is the $\$250$ daily ceiling. Sensitivity check: remove the cap and let the attacker run $40$ parallel high-throughput jobs at a combined $\$180$ an hour; the same $6$ hours now cost $\$1{,}080$, and a leak noticed only on the monthly invoice could reach six figures. Tightening detection instead — alerts at $15$-minute granularity with automatic key suspension at $4\times$ baseline — cuts the uncapped scenario's loss to roughly $\$45$ before suspension, showing that detection speed and caps are substitutes within limits. Neither helps if the key also reads stored files, which is why capability scope, not just spend, belongs in the bound.

### Where secrets hide in LLM systems specifically

Prompts are the obvious trap: anything in a system prompt should be treated as extractable, so keys, internal URLs with tokens, and customer data do not belong there. Traces and eval datasets replicate the problem at rest, copying headers or tool arguments into stores with wider read access and longer retention than production. Fine-tuning and feedback corpora memorise credentials that users pasted into chats, and the model may regurgitate them to strangers. Agent tooling adds a confused-deputy path: the harness holds powerful credentials and a prompt-injected model asks it to use them, so per-operation scoping and audience-bound tokens matter more than vault brand. Rotation itself has an edge — overlapping validity doubles the number of live secrets during the window, and forgetting to revoke the old one afterwards silently converts rotation into accumulation.

### Credential rules with teeth

- If a credential can be short-lived (under an hour) via workload identity or token exchange, then a static key needs written justification and an expiry date.
- If a key's daily spend cap exceeds what the owning feature legitimately spends in a day by more than $2\times$, then lower the cap; headroom is attacker budget.
- If secret scanning finds a live credential anywhere, then revoke first and investigate second — revocation is reversible, exfiltration is not.
- If a key has not been used in $30$ days, then disable it automatically and let the owner re-request; dormant keys are pure liability.
- If rotation requires downtime or manual steps in more than two places, then fix the mechanism before the next scheduled rotation, because the current one will be deferred.

### Sources

- [HashiCorp Vault documentation: Leases](https://developer.hashicorp.com/vault/docs/concepts/lease)
- [NIST SP 800-57 Part 1 Rev. 5, Recommendation for Key Management](https://doi.org/10.6028/NIST.SP.800-57pt1r5)

## Cheat sheet
- Vault storage, runtime injection, audited access.
- Scope per service/environment; spend caps and rate limits per key.
- Rotate with overlap; revoke fast on suspicion.
- Never in prompts, traces, logs, or training data.
- Agents never hold credentials; harness injects per tool call.
