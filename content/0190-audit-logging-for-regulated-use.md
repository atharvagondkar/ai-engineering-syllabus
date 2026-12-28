---
title: Audit logging for regulated use
group: TRACK C — AI Engineering (builder track)
order: 190
---
# Audit logging for regulated use

## Definition
Audit logging for regulated use is the tamper-evident, retention-managed record of who or what did what in an AI system: inputs and outputs or their hashes, model and prompt versions, tool actions, approvals, data accessed, and decisions made. In regulated contexts — finance, healthcare, legal, employment — it must support reconstruction of individual decisions, regulatory inquiry, and dispute resolution, often years later, while respecting privacy law on the very data it records.

## Intuition
An audit log is the system's sworn memory. When a customer, regulator, or court asks why the AI denied, priced, flagged, or advised something, "the model probably saw..." is not an answer. The log must let you replay the decision: exact versions, exact inputs, exact outputs, human approvals, and the policy in force — or honestly state the limits of reconstruction.

## How it works / Formal theory
Record per decision: timestamp (synchronised clocks), actor identity (user, service, model version, human approver), release identifiers (prompt/model/config versions), input/output hashes with payloads stored under access control where required, retrieved document ids, tool calls and results, guardrail decisions, and final outcome. Integrity via append-only storage, hash chaining (each record includes the previous record's hash), WORM/object-lock retention, and periodic anchoring:

```text
record_n = {ts, actor, release_id, input_hash, output_hash,
            tools[], approvals[], outcome, prev_hash}
hash_n   = H(record_n)   # tampering breaks the chain
retention: per regulation (often years); legal hold overrides deletion
access:    role-based, itself audited; privacy minimisation by design
```

Reconstruction also needs artefacts retained: prompt/model versions, retrieval index snapshots or document versions, and policy configurations — a log pointing at deleted versions proves little. Balance against privacy: data minimisation, pseudonymisation, encryption, and erasure rights that may conflict with retention duties, resolved with legal guidance per jurisdiction.

## Diagram

```text
  decision --> record_n {ts, actor, release_id, input/output hash,
                         tools, approvals, outcome, prev_hash}
  hash_n = H(record_n)   prev_hash = hash_{n-1}  (tamper breaks chain)
        |
        v
  append-only / WORM storage, object lock, periodic anchoring
  retain artefacts too: prompt/model/index versions it points to
```

## Worked example
Hypothetical: a lender's AI-assisted document review flagged an application; the applicant disputed the outcome. Audit records reconstructed the decision: document versions received, extraction model and prompt release, fields extracted with confidence, rule that triggered referral, human reviewer who confirmed, and timestamps throughout. The review found the extraction had misread a date — a fixable error, evidenced rather than argued. Without the log, the firm faced an unanswerable complaint and regulatory exposure; with it, a corrected decision and a targeted eval case.

## Comparisons & trade-offs
| Logging level | Reconstruction | Privacy/cost risk |
|---|---|---|
| Metadata only (hashes, versions) | Proves what ran, not content | Low |
| Full payloads, access-controlled | Complete replay | High; sensitive-data store |
| Payloads pseudonymised/encrypted | Replay with controls | Medium; key management |
| Sampled logging | Statistical oversight | Individual decisions unprovable |

## Failure modes & traps
Logs that record outputs but not versions, making replay impossible after upgrades. Mutable log storage where records can be edited undetectably. Clock skew across services scrambling event order. Retention shorter than regulatory or dispute windows, or deletion jobs destroying records under legal hold. Audit store as an unprotected PII honeypot with broad employee access. Human approvals recorded without identity or payload shown. Retrieval context omitted, so the model's evidence cannot be reviewed. And audit logging designed after launch, when early decisions are already unreconstructable.

## Interview follow-ups
**Q: What must an audit record contain?** A: Timestamp, actor, release versions, input/output references or hashes, retrieved evidence, tool actions, approvals, outcome, integrity hash.
**Q: Tamper evidence how?** A: Append-only/WORM storage, hash chaining, access auditing, periodic verification.
**Q: Privacy versus retention tension?** A: Minimisation, pseudonymisation, encryption, role-based access, jurisdiction-specific retention with legal input.
**Q: Reconstruction prerequisites?** A: Retained prompt/model/policy versions and document/index versions the log references.
**Q: Audit log versus observability traces?** A: Audit is long-retention, tamper-evident, decision-focused; traces are short-retention operational debugging. Different stores and rules.

## Implementation notes
Design audit logging with compliance and legal stakeholders before launch, mapping each decision type to its retention, access, and reconstruction requirements. Separate audit storage from operational logs with distinct permissions and retention. Test reconstruction quarterly: pick random past decisions and replay them end to end, timing the exercise. Encrypt payloads with managed keys and log every access to audit records themselves. Handle erasure requests through a documented process reconciling privacy rights with retention duties. Include model/provider identifiers sufficient to answer which system made a decision, especially across vendor changes. Monitor audit pipeline health — dropped records are compliance incidents, so alert on gaps and verify hash chains routinely. Train support and compliance teams to use the records; an audit log nobody can query under pressure fails its purpose.

Audit readiness should be demonstrated, not asserted: internal audits that sample decisions and reconstruct them against the clock expose missing artefacts while stakes are low. Coordinate with model providers on what records they retain and for how long, since your reconstruction may depend on their logs after an incident. Where decisions affect individuals' rights or access, involve legal and ethics review in defining explanation content — the log must support a human-meaningful explanation, not only an engineering replay. Retention schedules, access reviews, and chain verification belong on a compliance calendar with named owners, reviewed as regulations evolve.

## Deep dive — derivations, edge cases and decision rules

### Hash chains turn editing into evidence

An audit log earns trust when tampering is detectable, not merely prohibited. Chaining achieves this by folding each record's predecessor into its digest:

$$h_n = H(h_{n-1}\,\|\,\mathrm{canon}(r_n))$$

Altering any historical record $r_k$ changes $h_k$ and therefore every subsequent digest, so a verifier who recomputes the chain finds the first inconsistency at exactly the edited position. The chain alone, however, only proves internal consistency: an attacker who can rewrite the whole log can recompute a perfectly consistent chain. Anchoring closes that hole — periodically publishing or timestamping the current head digest $h_n$ somewhere outside the operator's control (a transparency log, a regulator's portal, even a signed email archive) means history before the anchor cannot be rewritten without detection. Verification cost is linear in records since the last anchor, which motivates checkpointing: verify from the most recent trusted anchor rather than genesis. What gets hashed matters as much as the chaining. Hashing payloads while storing them separately under access control lets you prove a payload is the one recorded, without making the audit log itself a readable copy of every sensitive input; but the proof is only useful if the payload store's retention matches the log's.

### Retention arithmetic for a benefits-eligibility system

Consider a hypothetical public-benefits assistant recording $850{,}000$ auditable decisions a day. A compact record — timestamps, actor, release ids, input and output hashes, retrieved document ids, tool calls, approval identity, outcome — averages $2.3$ KB. That is about $1.96$ GB a day, $714$ GB a year, and roughly $5.0$ TB over a seven-year retention period, or $15$ TB with three-way replication. Sensitivity check: embedding full prompts and outputs instead of hashes inflates the average record to, say, $40$ KB, and seven years becomes about $87$ TB before replication — a $17\times$ increase that also concentrates personal data in the most access-sensitive store you own. The hybrid design (hashes in the chain, payloads encrypted in a separate vault with its own access log) keeps the chain small while preserving reconstructability. A second sensitivity runs through verification: recomputing seven years of chain at $850{,}000$ hashes a day means about $2.2$ billion hash operations, trivially parallel but only if records are stored in an order-preserving, exportable format; a proprietary blob that requires the original vendor's tooling to verify is an audit log in name only.

### Reconstruction gaps that only appear in disputes

Logs that capture outputs but not the retrieved evidence cannot answer the regulator's actual question: what did the system see when it decided? Model identifiers without provider-side version detail fail similarly when the vendor silently updates behind a stable name. Human approvals recorded as a boolean, without the approver's identity and the exact payload displayed, prove a click happened, not that a person reviewed the consequential fields. Clock skew across services scrambles causal order, making a tool result appear to precede the call that produced it. Erasure rights collide with retention duties: deleting payloads on request while keeping hashes preserves chain integrity, but only if the design anticipated it; deleting records themselves breaks the chain and looks, to an auditor, exactly like tampering. Legal holds must override lifecycle deletion automatically, because a retention job does not know about litigation.

### Rules for logs that must survive scrutiny

- If a decision can be disputed, then its record must include release ids, retrieved document ids and approval identity, not just input and output text.
- If the chain head is not anchored externally at least daily, then treat tamper-evidence as unproven and say so in compliance documentation.
- If audit-pipeline drops exceed zero for regulated decision types, then alert as a compliance incident; a gap in the chain is itself a finding.
- If payload retention is shorter than log retention, then document which reconstructions become impossible after payload expiry, before a dispute discovers it.
- If a random past decision cannot be reconstructed end to end within one business day during quarterly drills, then the logging design, not the drill, gets fixed.

### Sources

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5)
- [RFC 3161: Internet X.509 Public Key Infrastructure Time-Stamp Protocol](https://www.rfc-editor.org/rfc/rfc3161)

## Cheat sheet
- Record actor, versions, inputs/outputs (or hashes), evidence, tools, approvals, outcome.
- Append-only, hash-chained, WORM retention; audit access to the audit log.
- Retain referenced artefacts or replay fails.
- Balance retention duties with privacy minimisation and encryption.
- Test reconstruction regularly; dropped records are incidents.
