---
title: Data protection
group: Latest — Dec 2026 update
order: 278
---
# Data protection

> L7. AI security, safety & governance engineering (2026)

## Definition
Data protection for AI systems covers keeping personal and confidential data safe across prompts, retrieval, fine-tuning, logs and outputs: PII detection and redaction, secrets management, tenant isolation, permission-aware retrieval, retention and deletion, and audit logging. It operationalises privacy law and security policy inside pipelines where data flows through models, vector stores, caches and third-party APIs — each a new place data can leak or linger.

## Intuition
Every AI feature creates copies of data in places traditional systems never put it: prompts in provider logs, embeddings in a vector index, traces in an observability tool, examples in a fine-tuning set. Data protection is knowing where every copy lives, who can reach it, and how to delete it. Embeddings deserve special respect: they are not anonymous — they can leak the content they encode and must inherit the source document's permissions.

## How it works
Classify data first (public, internal, confidential, regulated PII/financial/health) and map flows: ingestion, chunking, embedding, retrieval, prompt assembly, provider call, response, logging, feedback, training. PII detection combines pattern recognisers (emails, cards, IDs with checksum validation), NER models and context rules; redaction replaces values with typed placeholders, tokenises reversibly in a vault when the workflow needs re-identification, or drops fields entirely. Apply at ingestion and again at prompt assembly, because users paste PII into chat. Permission-aware retrieval enforces document ACLs at query time using the caller's identity — filtering in the vector search itself (metadata filters, tenant-scoped indexes/namespaces), never retrieving then hiding, because counts, citations and model context would already leak. Secrets live in a secrets manager, injected at runtime, rotated, never in prompts, code or logs. Tenant isolation spans indexes, caches (cache keys include tenant), fine-tunes and logs. Retention: define TTLs for prompts, traces, embeddings and backups; deletion must propagate to vector stores, caches and datasets, with tombstones verified by tests. Audit logs capture who accessed what data via which feature, redacted of the data itself.

```
retrieval(query, principal) = search(index, query,
    filter = acl_allows(doc, principal) AND tenant = principal.tenant)
cache_key = hash(tenant, permissions_scope, prompt_version, normalised_prompt)
```

Provider diligence: data-processing agreements, zero-retention options, region pinning, sub-processor lists, and whether inputs train their models — verified contractually, not assumed.

## Diagram

```text
  data protection:
  classify data --> minimise what enters prompts/context
        --> ACL before retrieval (never filter after generation)
        --> encrypt in transit/at rest; redact logs/traces
        --> retention + erasure honoured across index, memory,
            backups, fine-tune sets; residency pinned per region
```

## Worked example (hypothetical)
Hypothetical: an HR assistant answering policy questions over documents with mixed sensitivity, including salary bands restricted to managers. Initial build indexes everything into one collection; a test employee account retrieves salary-band chunks — permission failure. Remediation: documents carry ACL metadata at ingestion; retrieval filters by caller groups inside the vector query; salary docs move to a separate index only manager-scoped tokens can query; semantic cache keys include permission scope; PII scanner redacts employee IDs pasted into questions before provider calls; traces store redacted prompts with 30-day TTL; deletion test proves removing a document purges chunks, embeddings and cache entries within an hour. A quarterly access review re-certifies group mappings, because stale group membership is the quiet failure mode.

Privacy engineering also covers the development lifecycle: synthetic or masked data in lower environments, access reviews for production datasets, and training-data records showing lawful basis per source. Data-subject rights workflows need runbooks with owners and deadlines, tested with dummy requests. When a new AI feature is proposed, a short data-protection impact assessment at design time is far cheaper than retrofitting controls after launch.

## Comparisons & trade-offs
| Control | Protects against | Trade-off |
|---|---|---|
| Redaction/tokenisation | Provider/log exposure | May break tasks needing real values |
| Permission-aware retrieval | Cross-user/tenant leakage | ACL metadata quality becomes critical |
| Tenant-scoped indexes | Isolation failures | More indexes to operate |
| Zero-retention provider terms | Third-party retention/training | Fewer provider choices, cost |
| Short TTLs + deletion propagation | Lingering copies, erasure requests | Debugging history shrinks |
| Audit logging | Undetected misuse | Log itself needs protection |

## Failure modes & traps
Treating embeddings as anonymised and sharing indexes across tenants. Filtering retrieved results after search instead of in the query. PII redaction that misses context-dependent identifiers (names plus rare attributes). Secrets pasted into prompts by users or tools, then logged. Fine-tuning on data without consent/licence basis, baking personal data into weights where deletion is near-impossible. Backups and traces exempted from retention policy. Group/ACL sync lag granting access after role changes.

## Interview follow-ups
**Q: Where do you enforce retrieval permissions?** A: Inside the search query with caller identity and ACL metadata; post-filtering leaks via context, counts and citations.
**Q: Are embeddings personal data?** A: Treat them as such: they encode source content, can be inverted approximately, and inherit source permissions and deletion duties.
**Q: Redact or tokenise?** A: Redact when values are not needed downstream; vault-tokenise when workflow must re-identify, with strict access control on the vault.
**Q: How do you honour deletion requests?** A: Data map of every copy — documents, chunks, embeddings, caches, logs, datasets, backups — with propagation jobs and verification tests.
**Q: What do you check before sending data to a provider?** A: Retention/training terms, region, sub-processors, security certifications, DPA, and whether zero-retention is actually enabled.

## Deep dive — derivations, edge cases and decision rules

### Why embeddings and caches are copies, not derivatives

An embedding is a lossy compression of its source text, and lossy is not the same as anonymous. Given access to the embedding model, an attacker can optimise a candidate text whose embedding approaches a target vector, recovering much of the original wording — enough to expose names, figures and diagnoses. Membership inference is cheaper still: checking whether a known person's record is in the index by measuring cosine similarity $\cos(\theta)$ to a probe. Caches create a second, quieter copy. A semantic cache that returns a previous answer without re-checking permissions effectively publishes that answer to whoever asks a similar question, and its key design decides whether that is a feature or a breach. The governing principle is inheritance: every derived artefact — chunk, embedding, cache entry, trace, fine-tuning example — carries the classification, ACL and retention clock of its source:

$$
\text{policy}(\text{derived}) = \text{policy}(\text{source}), \qquad \text{delete}(\text{source}) \Rightarrow \text{delete}(\text{all derived})
$$

If your pipeline cannot enumerate the derived artefacts for a given document, it cannot honour deletion, and that gap should be treated as a launch blocker for regulated data rather than a backlog item.

### Quantified scenario: a legal-discovery assistant

Imagine indexing 1.4 million documents for a law firm, averaging 6 chunks each — 8.4 million vectors. A client matter closes and its 22,000 documents must be purged. With lineage metadata, deletion targets about 132,000 vectors plus cache entries, verifiable by sampling queries that must return nothing from that matter. Sensitivity: vary the chunking so overlap doubles chunk count to 12 per document. Storage and index cost roughly double, retrieval recall improves marginally, but the deletion surface also doubles and purge verification time grows; worse, overlapping chunks mean a redacted passage may survive inside a neighbouring chunk that straddles the redaction boundary. Now vary retention instead: keeping prompt traces for 180 days rather than 30 multiplies the volume of client text sitting in the observability tool by six, for debugging value that decays after the first fortnight. Both variations show the same shape — convenience parameters set early quietly set the size of the liability.

### Edge cases engineers miss

PII hides in filenames, image EXIF data, spreadsheet cell comments and document metadata, not just body text. Redaction that replaces a name but leaves a rare job title plus city plus date still identifies the person — quasi-identifiers combine. Backups restore deleted data unless deletion tombstones replay after restore. Fine-tuning on support transcripts bakes personal data into weights where no delete key exists; the only remedy is retraining. Provider-side copies count too: an API with 30-day abuse-monitoring retention is a data location your register must list. Finally, group membership sync lag means a transferred employee may retain retrieval access for hours after their role changes, which matters most exactly when someone leaves under a cloud.

### Decision rules

If a document's ACL cannot be expressed as metadata the vector store can filter on, then keep it out of the shared index and use a separate collection. If deletion of a test document cannot be verified across index, cache and traces within your stated window, then do not ingest regulated data until it can. If redaction recall on a labelled sample falls below about 98% for direct identifiers, then add a second detector or human review for that data class. If a workflow needs real values downstream, then tokenise into a vault with its own access control instead of sending raw values to the model. If trace retention exceeds 30 days, then justify it in writing and redact prompts before storage. If a provider cannot contractually commit to no training on your inputs and a defined retention period, then route confidential data elsewhere or self-host.

### Sources

- Regulation (EU) 2016/679 (GDPR), EUR-Lex — https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0679
- NIST Privacy Framework — https://www.nist.gov/privacy-framework

## Cheat sheet
- Map every copy: prompts, embeddings, caches, traces, datasets, backups.
- ACL filter inside retrieval; tenant in index scope and cache keys.
- Redact at ingestion and prompt assembly; secrets never enter prompts/logs.
- Embeddings inherit source permissions and deletion obligations.
- TTLs plus tested deletion propagation; audit access without logging the data.
