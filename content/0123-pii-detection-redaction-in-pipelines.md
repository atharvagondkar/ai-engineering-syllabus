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

## Deep dive — derivations, edge cases and decision rules

### Mechanism: detection as a base-rate problem
A PII detector is a classifier, and its usefulness in a pipeline is governed by Bayes' rule, not by sensitivity alone. For an entity type with prevalence $\pi$ among candidate strings, sensitivity $Se$, and false-positive rate $f$ on non-PII candidates, the probability that a flagged span truly is PII is:

$$\text{precision} = \frac{Se\,\pi}{Se\,\pi + f\,(1-\pi)}$$

Structured identifiers escape this trap through checksum validation: a card number must satisfy the Luhn checksum, and an IBAN must satisfy a mod-97 check, which drives $f$ toward a tenth or hundredth of its pattern-only value because random digit strings rarely validate. Names and addresses have no checksum, so they rely on named-entity recognition plus context words, and their precision collapses in text where the candidate prevalence is low. Redaction operators then trade utility against risk: typed placeholders preserve semantics, salted hashes preserve joinability, and tokenisation preserves reversibility at the cost of a vault. Hashing low-entropy values such as phone numbers without a secret salt is enumeration, not protection, because the input space is small enough to brute force completely.

### Second worked example (hypothetical)
Hypothetical: card-like digit strings appear in support tickets with prevalence $\pi = 0.004$ among flagged candidates, and a pattern detector has sensitivity $Se = 0.99$. With a false-positive rate $f = 0.001$, precision is $(0.99 \times 0.004)/(0.99 \times 0.004 + 0.001 \times 0.996) = 0.00396/0.004956 \approx 0.80$, so one redaction in five destroys a harmless order number. Sensitivity: if $f$ worsens to $0.01$ because order numbers share the card format, precision falls to $0.00396/(0.00396+0.00996) \approx 0.285$, and nearly three quarters of redactions are false. Adding Luhn validation that rejects 90% of false candidates returns $f$ to $0.001$ and precision to about 0.80 without touching sensitivity. Conversely, raising sensitivity from 0.99 to 0.999 barely moves precision but halves missed cards from 1% to 0.1% of true cards — the right trade for a high-risk identifier, since a leaked card is far costlier than a masked order number.

### Edge cases and failure modes
Obfuscation defeats patterns: spaced digits, spelled-out emails, homoglyphs, and OCR errors all evade recognisers tuned on clean text. Overlapping spans — a name inside an email address inside a quoted thread — need deterministic precedence or partial redaction leaves fragments. Quasi-identifiers re-identify after direct identifiers are removed, especially in small populations where postcode plus birth date is unique. Multilingual text breaks English-trained NER silently, with recall dropping while dashboards stay green. Redacting documents but not the embeddings, caches, logs, or prompt traces derived from them leaves the data recoverable. Audit logs that store original spans for debugging recreate the liability the pipeline exists to remove.

### Decision rules
Set per-type recall floors before launch: at least 0.99 for credentials, government IDs, and payment cards on a labelled sample; at least 0.95 for names, backed by access control where recall cannot reach the floor. Require checksum validation wherever the identifier format provides one. Measure precision and recall separately per language and document type, and block ingestion for any slice never measured. Choose placeholders over masking when downstream models need semantics, and salted hashing only when joins are demonstrably required. Sample production redactions continuously; a recall estimate older than the last data-source change is stale.

Threshold choice deserves the same rigour as model choice. Recogniser scores are not calibrated probabilities, so a threshold of 0.5 means different things for different entity types and languages; tune it per type against the labelled sample, favouring recall where the identifier is high-risk. Also test the pipeline adversarially with synthetic documents containing known PII in awkward formats — line breaks inside card numbers, names in signatures, identifiers in filenames and metadata — because real leaks concentrate in exactly those unglamorous places. Finally, verify redaction end to end by searching downstream stores for canary values planted upstream; a canary that survives into an index or log proves a bypass that unit tests of the detector alone would never reveal.

### Sources
- [Presidio documentation](https://data-privacy-stack.github.io/presidio/)
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework)

## Cheat sheet
- Minimise first: do not ingest personal data the system does not need.
- Layer regex+checksum, NER, and context rules; measure precision/recall per type.
- Replace with typed placeholders to preserve meaning.
- Salt hashes; vault tokens; never log originals in audit trails.
- Redact before indexing/training/logging; propagate deletions everywhere.
- Quasi-identifiers re-identify — generalise and access-control as well.

## Practical checklist
Begin with a data inventory: which fields and free-text sources can contain personal data, who may access them, and how long each copy lives. Build a labelled evaluation sample per language and document type, because detector quality varies sharply across both. Route low-confidence detections to human review only where the risk justifies it, and sample redactions continuously in production rather than trusting a one-time test. Coordinate with legal and security teams on entity definitions, since what counts as personal data is a policy decision that engineering then implements and measures.
