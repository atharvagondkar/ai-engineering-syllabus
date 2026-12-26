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

## Cheat sheet
- Record actor, versions, inputs/outputs (or hashes), evidence, tools, approvals, outcome.
- Append-only, hash-chained, WORM retention; audit access to the audit log.
- Retain referenced artefacts or replay fails.
- Balance retention duties with privacy minimisation and encryption.
- Test reconstruction regularly; dropped records are incidents.
