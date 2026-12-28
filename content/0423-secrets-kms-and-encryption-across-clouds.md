---
title: Secrets, KMS and encryption across clouds
group: Latest — Dec 2026 update
order: 423
---
# Secrets, KMS and encryption across clouds

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Secrets management and key management are two distinct controls. A secrets manager stores sensitive values — API keys, database passwords, tokens — with access control, audit, and rotation: AWS Secrets Manager, Google Secret Manager, Azure Key Vault (secrets). A key management service (KMS) creates and guards cryptographic keys that never leave the HSM-backed service, performing encrypt/decrypt operations on request: AWS KMS, Google Cloud KMS, Azure Key Vault keys / Managed HSM. Encryption across clouds combines both: data encrypted with data keys, data keys wrapped by KMS master keys — envelope encryption — with customer-managed keys (CMEK) when the customer, not the provider, controls the wrapping key.

## Intuition

You would not tape the safe combination to the safe. Hard-coded API keys in code or environment files are exactly that. A secrets manager is the office safe with a sign-out log: applications authenticate with their workload identity, fetch only the secrets they are authorised for, and every access is audited. KMS goes further: the master key itself never leaves the vault; you bring data to the key, not the key to the data. Revoking a KMS key therefore crypto-shreds everything wrapped under it — powerful for offboarding and deletion, dangerous if done by accident.

## How it works / Formal theory

Envelope encryption: generate a random data-encryption key (DEK) per object or dataset, encrypt data locally with AES-256-GCM, then ask KMS to encrypt (wrap) the DEK with a key-encryption key (KEK). Store the wrapped DEK beside the ciphertext. Decryption reverses the steps and requires KMS permission, which is where policy, audit, and revocation live.

```text
ciphertext   = AES-256-GCM(DEK, plaintext, AAD = tenant_id || object_id)
wrapped_DEK  = KMS.Encrypt(KEK, DEK, encryption_context = {tenant, purpose})
decrypt: DEK = KMS.Decrypt(wrapped_DEK)  # IAM policy + audit log evaluated here
rotation: new KEK version wraps new DEKs; old versions retained for decrypt only
```

Rotation has two layers: KEK rotation (automatic, typically annual, transparent because old versions still decrypt) and secret rotation (changing the actual password/key value, ideally automated with overlapping validity so consumers never see downtime). CMEK versus provider-managed keys is a control question: CMEK lets you disable the key to cut off access, set rotation, and prove separation of duties to auditors, at the cost of owning availability — delete or disable the key and the data is gone. Per-tenant keys enable crypto-shredding for deletion requests and blast-radius limits, but multiply key count and KMS request costs; KMS calls are billed per request, so caching wrapped-DEK decryptions briefly in memory is standard. Workload identity (IAM roles, service accounts, managed identities) replaces static credentials for fetching secrets; the application proves who it is via the platform, not via a stored password.

## Diagram

```text
+--------------------------------------------------------------------+
| Secrets, KMS and encryption across clouds                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Secrets: Secrets Manager / Secret Manager / Key Vault           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Envelope encryption: AES-256-GCM DEK for data, KMS KEK wraps    |
| the DEK, encryption context binds tenant/purpose                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. CMEK = customer controls lifecycle and revocation               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Rotate secrets with overlapping validity                        |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a RAG store holds documents for 200 enterprise tenants in object storage, encrypted with per-tenant DEKs wrapped by a CMEK in Cloud KMS/AWS KMS/Key Vault. Ingestion generates a DEK per document batch; search services decrypt DEKs through KMS with encryption context binding tenant id, so a wrapped DEK stolen from tenant A cannot be unwrapped under tenant B's context. KMS request volume: 40,000 decrypt calls/day at a hypothetical $0.03 per 10,000 requests is negligible; the real cost is latency, so DEKs are cached in memory for 5 minutes. Rotation drill: KEK rotates annually automatically; a compromised model-provider API key in Secrets Manager is rotated by issuing a new key, updating the secret version, waiting for fleet refresh (15 minutes), then revoking the old key — zero downtime because both keys were valid during overlap. Tenant offboarding: disable that tenant's key material and delete wrapped DEKs, rendering residual backups cryptographically unreadable, with the audit log as evidence.

## Comparisons & trade-offs

| Dimension | AWS | Google Cloud | Azure |
|---|---|---|---|
| Secrets store | Secrets Manager | Secret Manager | Key Vault (secrets) |
| Key service | KMS | Cloud KMS | Key Vault keys / Managed HSM |
| HSM backing | FIPS 140-2/3 HSMs, CloudHSM option | Cloud HSM | Managed HSM, Dedicated HSM |
| CMEK pattern | KMS CMK per service | CMEK per service | Customer-managed keys in Key Vault |
| Rotation | Automatic KEK + Lambda secret rotation | Automatic KEK; secret versioning | Auto-rotation policies for keys/secrets |
| Identity to fetch | IAM roles | Service accounts | Managed identities |

## Failure modes & traps

- **Secrets in code, images, or prompts**: keys leak through git history, container layers, and LLM context; scan repos and never put secrets in prompts.
- **One shared secret for all tenants/services**: a single leak compromises everything and rotation becomes a flag day.
- **Disabling a CMEK casually**: data becomes unrecoverable, including backups; key deletion needs waiting periods and dual approval.
- **Rotation without overlap**: consumers cache the old secret, the old value is revoked instantly, and the fleet fails authentication.
- **KMS as a bottleneck**: per-request decrypt calls on the hot path add latency and throttling risk; cache DEKs with short TTLs.
- **Audit logs unmonitored**: unusual decrypt volume is an exfiltration signal; alert on it like a security event.

## Interview follow-ups

**Q1. Secrets manager versus KMS — what is the difference?** Secrets managers store values you retrieve; KMS holds keys you never retrieve, performing crypto operations under policy and audit. Passwords go in the former, wrapping keys in the latter.

**Q2. Explain envelope encryption and why it exists.** DEKs encrypt data locally at speed; KEKs in KMS wrap DEKs, giving central policy, audit, rotation, and revocation without sending bulk data to KMS.

**Q3. When do you choose CMEK over provider-managed keys?** When regulation, customer contracts, or deletion guarantees require customer control of key lifecycle — accepting that key loss means data loss.

**Q4. How do you rotate a leaked API key with zero downtime?** Issue new key, publish as new secret version, let consumers refresh, verify traffic on the new key, then revoke the old one; overlap is the whole trick.

**Q5. How do per-tenant keys help deletion requests?** Destroying a tenant's key material crypto-shreds all ciphertext wrapped under it, including backups, with KMS audit logs as proof.

## Deep dive — derivations, edge cases and decision rules

### Envelope encryption, derived

Envelope encryption exists because KMS/HSM operations are slow, rate-limited and billed per call, while bulk data needs fast local ciphers. A random data-encryption key (DEK) encrypts the payload with AES-GCM locally; only the DEK — tens of bytes — is wrapped by the key-encryption key (KEK) inside KMS, Cloud KMS or Key Vault. If a service handles $R$ objects/second and caches each unwrapped DEK for $t$ seconds across $n$ instances, KMS call rate falls from $R$ to roughly $n/t$ per key, decoupling throughput from KMS quotas. The security bound is set by nonce uniqueness: with random 96-bit GCM nonces, collision probability after $q$ messages under one DEK is about $q^2/2^{97}$, negligible until $q$ approaches $2^{32}$, which caps how much data one DEK should encrypt.

$$C=\text{AES-GCM}_{DEK}(P),\quad W=\text{Wrap}_{KEK}(DEK),\quad \Pr[\text{nonce collision}]\approx\frac{q^2}{2^{97}},\quad \text{KMS rate}\approx\frac{n}{t}$$

Encryption context / additional authenticated data binds the wrapped DEK to tenant, purpose and object id, so transplanting ciphertext between tenants fails authentication rather than decrypting. Key rotation then becomes cheap: rotating the KEK re-wraps DEKs (small) instead of re-encrypting data (large), and crypto-shredding a tenant means destroying its KEK/DEKs, rendering all copies — including backups — unreadable, provided no plaintext DEK cache outlives the destruction.

### Second hypothetical (distinct from the worked example)

Hypothetical: an agent platform encrypts 5,000 session transcripts/second across 200 instances, each transcript 20 KB. Calling KMS per transcript is 5,000 calls/s — near typical per-key quotas and adding milliseconds each. With per-instance DEK caching at $t=300$ s, KMS calls fall to $200/300\approx0.7$/s, and each DEK encrypts about $25\times300=7{,}500$ transcripts, far below nonce-risk territory. Sensitivity: shortening cache life to 10 s for faster revocation raises KMS load to 20 calls/s (still fine) but widens the window in which a compromised instance holds usable DEKs only modestly; the real exposure is instance compromise itself, which yields whatever DEKs are cached, so per-tenant DEKs bound the blast radius better than shorter TTLs. If transcripts grew to 5 MB, local AES cost stays trivial while network and storage dominate — envelope design is insensitive to payload size, which is its point.

### Edge cases and failure modes

The classic failures are operational, not cryptographic: a KEK scheduled for deletion with data still wrapped under it; key policies that grant decrypt to an entire account or a broad service role; secrets pasted into prompts, logs or IaC state; and rotation that updates the secret store but not long-lived workers caching the old value. Cross-cloud designs must decide where the root of trust lives — external key stores and hold-your-own-key options add latency and an availability dependency: if the external KMS is down, decryption stops, so failover semantics need rehearsing. Agent-specific risk: tools that receive decrypted secrets in context can leak them through prompt injection, so inject credentials at the tool boundary (gateway/vault) and never into the model's context window. Audit logs of every decrypt call are the detection surface; alert on decrypt volume anomalies per principal.

### Decision rules

- If KMS call rate would exceed ~10% of quota or add >5% to p95 latency, then cache DEKs with a TTL matched to your revocation requirement.
- If tenants require provable erasure or isolation, then per-tenant keys with crypto-shredding; if not, per-service keys with strong context binding suffice.
- If a secret must reach a third-party API, then broker it through a gateway/vault so the model never sees it; if the model can see it, assume it can leak.
- If key deletion is requested, then require an inventory proof that no wrapped DEKs remain, plus a waiting period with alarms on attempted use.

### Sources

- [AWS KMS — Concepts: envelope encryption and key hierarchy](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)
- [Microsoft Learn — Azure Key Vault overview](https://learn.microsoft.com/en-us/azure/key-vault/general/overview)

## Cheat sheet

- Secrets: Secrets Manager / Secret Manager / Key Vault. Keys: KMS / Cloud KMS / Key Vault keys + Managed HSM.
- Envelope encryption: AES-256-GCM DEK for data, KMS KEK wraps the DEK, encryption context binds tenant/purpose.
- CMEK = customer controls lifecycle and revocation; key loss = data loss.
- Rotate secrets with overlapping validity; KEK rotation is automatic and decrypt-compatible.
- Fetch secrets via workload identity, never static credentials; cache DEKs briefly.
- Monitor KMS decrypt anomalies; guard key deletion with waiting periods and dual control.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
