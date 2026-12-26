---
title: PII detection/redaction in pipelines
group: TRACK C — AI Engineering (builder track)
order: 123
---
# PII detection/redaction in pipelines

> C2. Data engineering for AI [P1/L2–L3]

## Definition
PII detection and redaction in pipelines means finding personally identifiable information — names, emails, phone numbers, account identifiers, addresses, government IDs, health or financial details — in data flowing toward training sets, retrieval indexes, logs, and prompts, then removing, masking, tokenising, or access-restricting it according to policy. It is a data-minimisation control: systems should not hold or expose personal data they do not need.

## Intuition
Every copy of personal data is a liability that can leak through a breach, a log file, a model memorising training text, or a retrieval system quoting a private document to the wrong user. Redaction at ingestion is far cheaper than hunting copies later. But over-redaction destroys utility — a support classifier may need to know a ticket mentions a card without seeing the card number — so the craft is replacing values with typed placeholders that preserve meaning.

## How it works / Formal theory
Detection layers combine: regular expressions and checksum validation for structured identifiers (card numbers pass the Luhn check; IBANs have mod-97 checksums); dictionaries and allow/deny lists; named-entity recognition models for names, locations, and organisations; and context rules, since “Jordan” may be a person, a country, or a shoe. Tools such as Microsoft Presidio combine recognisers with configurable operators. Redaction operators include removal, masking (`****1234`), hashing with a salt for joinability, tokenisation with a vault for reversibility under strict control, and generalisation (exact age to age band).

Quality is measured like any classifier, per entity type:
```
precision = true_PII_redacted / all_redactions
recall    = true_PII_redacted / all_true_PII
```
Recall usually matters more for high-risk identifiers, precision for utility. Pipelines should redact before indexing or training, scan logs and prompts as well as documents, and keep an audit record of what was redacted where — without storing the original values in the audit log. Access control and encryption complement redaction; they do not replace minimisation.

## Diagram

```text
+--------------------------+
| Raw text                 |
+--------------------------+
              |
              v
+--------------------------+
| PII detectors            |
+--------------------------+
              |
              v
+--------------------------+
| Redact / tokenise        |
+--------------------------+
              |
              v
+--------------------------+
| Verify recall on samples |
+--------------------------+
              |
              v
+--------------------------+
| Safe pipeline data       |
+--------------------------+
```

## Worked example
Hypothetical: 1.2 million support tickets are prepared for a retrieval assistant. A layered detector finds emails in 18% of tickets, phone numbers in 9%, and card-like numbers in 0.4%. Luhn validation shows most card-like strings are actually order numbers, cutting false positives by 80%. On a hand-labelled sample of 1,000 tickets, recall is 0.99 for emails, 0.96 for phone numbers, and 0.88 for person names; names are therefore also protected by tenant-level access filters rather than redaction alone. Placeholders such as `[EMAIL]` and `[CARD]` preserve ticket meaning, and retrieval quality on the evaluation set is unchanged after redaction.

## Comparisons & trade-offs
| Method | Strength | Weakness | Use when |
|---|---|---|---|
| Regex + checksum | Precise for structured IDs, fast | Misses names, free-form addresses | Cards, IBANs, emails, phone formats |
| NER model | Finds names, places, orgs in context | False positives/negatives, language limits | Unstructured text |
| Masking | Preserves format hints | Partial data may still identify | Display, support workflows |
| Salted hashing | Joinable without storing value | Dictionary attacks if unsalted/low entropy | Analytics joins |
| Tokenisation vault | Reversible under control | Vault becomes high-value target | Regulated workflows needing reversal |
| Full removal / placeholder | Safest, preserves semantics | Loses exact value | Training data, retrieval corpora |

## Failure modes & traps
- **Redacting after indexing:** embeddings and chunks already contain the data; deletion must propagate to vectors, caches, and backups.
- **Logs as the leak:** prompts and tool outputs logged verbatim bypass document redaction entirely.
- **Quasi-identifiers:** postcode + birth date + gender can re-identify a person even with names removed.
- **Format variants:** spaced card numbers, spelled-out emails (“name at example dot com”), and OCR errors evade naive patterns.
- **Hashing without salt** on low-entropy values such as phone numbers is trivially reversible by enumeration.
- **No measurement:** claiming “PII removed” without per-type precision/recall on labelled samples is an assertion, not a control.

## Interview follow-ups
**Q1: Where in the pipeline do you redact?** As early as possible — at ingestion, before indexing, training, or logging — with raw data confined to a restricted zone if retention is justified.
**Q2: Precision or recall first?** Recall for high-risk identifiers like credentials and government IDs; balance for names where over-redaction harms utility, backed by access control.
**Q3: How do you handle re-identification risk?** Generalise quasi-identifiers, enforce k-anonymity-style thresholds for releases, and test with linkage attempts.
**Q4: A user exercises deletion rights. Scope?** Source records, chunks, embeddings, caches, logs, backups per retention policy, and assessment of models trained on the data.
**Q5: LLM-based PII detection?** Useful as a second pass for context-heavy cases, but validate cost, latency, and its own data exposure; deterministic recognisers handle structured IDs better.

## Cheat sheet
- Minimise first: do not ingest personal data the system does not need.
- Layer regex+checksum, NER, and context rules; measure precision/recall per type.
- Replace with typed placeholders to preserve meaning.
- Salt hashes; vault tokens; never log originals in audit trails.
- Redact before indexing/training/logging; propagate deletions everywhere.
- Quasi-identifiers re-identify — generalise and access-control as well.

## Practical checklist
Begin with a data inventory: which fields and free-text sources can contain personal data, who may access them, and how long each copy lives. Build a labelled evaluation sample per language and document type, because detector quality varies sharply across both. Route low-confidence detections to human review only where the risk justifies it, and sample redactions continuously in production rather than trusting a one-time test. Coordinate with legal and security teams on entity definitions, since what counts as personal data is a policy decision that engineering then implements and measures.
