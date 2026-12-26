---
title: Memory tiers
group: Latest — Dec 2026 update
order: 247
---
# Memory tiers

> L3. Context & memory engineering (2026)

## Definition

Memory tiers classify what an agent remembers by function and lifetime, borrowing from cognitive science: working memory (current context and task state), episodic memory (records of past events and interactions), semantic memory (distilled facts and preferences), and procedural memory (how to do things — skills, playbooks, learned routines). Each tier has different storage, retrieval, update, and forgetting rules; conflating them into one vector store of everything is the common design error.

## Intuition

You do not remember your life as a transcript. You remember episodes ("the deploy that broke in March"), facts ("the client prefers email"), and procedures ("how we run releases"), and you forget most detail on purpose. Agents need the same separation: raw history is too bulky to carry, facts need to be current and correctable, procedures need versioning and review. A memory system is mostly decisions about what to extract, what to keep, what to expire, and what never to store.

## How it works / Formal theory

Working memory: context window plus explicit task state; lifetime one run/session; managed by context engineering and compaction. Episodic: timestamped event records (conversations, task outcomes, tool results) stored externally, retrieved by similarity, recency, or entity; lifetime weeks to years with decay. Semantic: extracted facts/preferences ("user's timezone is IST", "account tier: enterprise") as structured records with provenance and confidence; updated by consolidation that merges new evidence and resolves conflicts. Procedural: skills, prompts, playbooks, fine-tuned behaviour; changed through reviewed updates, not silently by the agent.

```
write path:  episode -> extraction (facts, preferences) -> consolidation
             (dedupe, conflict resolution, confidence update) -> semantic store
read path:   query -> retrieve episodes + facts relevant to task
             -> rank by relevance * recency * confidence -> inject into context
forgetting:  TTLs, decay scores, user deletion, superseded-fact tombstones
```

Extraction quality decides everything downstream: extract too much and memory fills with trivia and contradictions; too little and the agent feels amnesiac. Consolidation must handle updates ("moved to Singapore" supersedes "based in Pune") — facts need valid-from timestamps and supersession links, not overwrite-and-hope. Retrieval ranking blends semantic similarity with recency and importance; pure similarity resurfaces ancient, superseded facts with high confidence.

Memory poisoning is the security tier: if untrusted content (web pages, documents, other users' messages) can write into long-term memory, an attacker plants instructions that fire in future sessions. Defences: only extract from trusted principals, label provenance on every memory, require confirmation for sensitive facts, and treat retrieved memories as data, not instructions — especially procedural-sounding ones.

## Diagram

```text
  memory tiers:
  working:   current run state, exact, ephemeral (context window)
  episodic:  past runs/events, retrieved by similarity+recency
  semantic:  durable facts/preferences, provenance + expiry
  procedural: skills/playbooks, versioned packages
  write policy + conflict rules matter more than storage choice
```

## Worked example

Hypothetical: a support copilot across sessions. Working: current ticket state. Episodic: past tickets for this customer with resolutions, retrieved by customer id + similarity. Semantic: facts extracted and consolidated — "billing contact: Priya", "prefers email over calls", "contract renews 2027-03", each with source ticket and date. Procedural: the refund playbook skill, versioned in git. A new ticket arrives: retrieval injects 3 relevant episodes and 6 semantic facts (~900 tokens). The agent greets with context, follows the playbook, resolves. Post-ticket, extraction proposes one new fact ("new billing contact: Arjun, from ticket #4821"); consolidation supersedes the old contact with a tombstone, keeping audit history. When the customer later asks "forget my phone number", deletion removes it from semantic store and redacts episodes — a designed path, not a hope.

## Comparisons & trade-offs

| Tier | Contents | Storage | Update rule | Main risk |
|---|---|---|---|---|
| Working | Context, task state | Window + state object | Every step | Rot, overflow |
| Episodic | Events, transcripts, outcomes | DB / vector index | Append, decay | Bulk, stale detail |
| Semantic | Facts, preferences | Structured records | Extract + consolidate | Wrong facts, conflicts |
| Procedural | Skills, playbooks, prompts | Git, versioned | Reviewed changes | Silent self-modification |
| (Anti-pattern) One vector blob | Everything mixed | Vector store | Append only | Contradictions, poisoning, no deletion |

## Failure modes & traps

- Storing everything verbatim and retrieving by similarity: superseded facts resurface, contradictions inject together, deletion is impossible.
- Extraction without provenance: a "fact" the model inferred once becomes ground truth forever. Store source, date, confidence.
- No conflict resolution: "based in Pune" and "based in Singapore" both retrieved; the model picks arbitrarily.
- Memory poisoning via untrusted content writing durable instructions. Gate writes by principal; label provenance; confirm sensitive entries.
- Privacy leakage across users: shared memory stores retrieving another user's facts. Scope every memory by user/tenant and enforce at retrieval, not in the prompt.
- Procedural drift: agent edits its own playbook based on one bad episode. Procedural changes go through review and evals.

## Interview follow-ups

**Q1. Episodic vs semantic memory — why separate?** Episodes are evidence (what happened, when); semantic facts are conclusions (what is true now). Separation lets facts be updated, corrected, and deleted while evidence remains auditable.

**Q2. How do you handle a fact changing?** Valid-from timestamps and supersession: new fact replaces old, old is tombstoned with a pointer, retrieval prefers current facts. Never silently overwrite without history where audit matters.

**Q3. How do you prevent memory poisoning?** Write access only from trusted principals, provenance labels, confirmation for sensitive facts, retrieved memory treated as data. Untrusted documents never write long-term memory directly.

**Q4. What decides retrieval ranking?** Relevance × recency × confidence/importance, scoped by user/tenant, with a token budget. Pure similarity is the naive baseline that resurfaces stale facts.

**Q5. How does forgetting work?** TTLs and decay for episodes, supersession for facts, explicit user deletion across tiers including derived records, and periodic consolidation that prunes trivia.

## Cheat sheet

- Working (context/state), episodic (events), semantic (facts), procedural (skills).
- Write path: episode → extraction → consolidation with provenance and confidence.
- Facts carry valid-from + supersession; retrieval ranks relevance × recency × confidence.
- Poisoning defence: trusted writers only, provenance labels, memory is data.
- Scope by user/tenant at retrieval; deletion must reach every tier.
