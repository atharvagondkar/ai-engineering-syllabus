---
title: Memory tiers in the harness
group: Latest — Dec 2026 update
order: 325
---
# Memory tiers in the harness

## Definition

Harness memory is organised in tiers by lifetime and type: working state (current task variables, plan progress), episodic memory (records of past interactions and outcomes), semantic memory (distilled facts and preferences), and procedural memory (skills, routines and how-to knowledge). Each tier has its own write path, retrieval method and forgetting policy; conflating them — dumping everything into one vector store — produces agents that recall trivia and forget commitments.

## Intuition

Human memory is tiered for a reason: you hold a phone number in working memory, remember last Diwali episodically, know your home address semantically, and ride a bicycle procedurally. An agent with one undifferentiated memory blob is like a person who must search their entire diary to remember their address and might surface a dream as a fact. Tiers let each kind of remembering use the right mechanism.

## How it works / Formal theory

**Working state** lives in structured variables/checkpoints, exact and current — never retrieved by similarity. **Episodic memory** stores timestamped interaction summaries, retrieved by recency + relevance when past context matters. **Semantic memory** stores extracted facts ("prefers Hindi", "plan: premium", "address on file") with provenance, confidence and supersession when facts change. **Procedural memory** stores skills and workflows, loaded when a task matches.

The lifecycle is extraction (what is worth keeping from an interaction), consolidation (merging episodes into semantic facts, resolving conflicts), retrieval-on-demand (injecting only relevant memories into context, under token budget), and forgetting (TTL, supersession, deletion). Extraction quality caps everything: extracting speculation as fact poisons semantic memory; extracting nothing makes the agent amnesiac.

```text
working: exact state, checkpointed, always available to loop
episodic: summarised events, retrieve by recency x relevance
semantic: facts + provenance + confidence; newer verified supersedes older
procedural: skills/workflows, loaded on task match
write path: extract -> verify/classify -> store in correct tier
read path: retrieve scoped, relevance-thresholded, token-budgeted
forget: TTL + supersession + user deletion, across all tiers
```

Poisoning resistance applies per tier: semantic writes with high impact need verification; episodic summaries must not invent commitments; procedural memory from untrusted sources is code-like and needs review.

## Diagram

```text
+--------------------------------------------------------------------+
| Memory tiers in the harness                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Working (exact), episodic (events), semantic (facts),           |
| procedural (skills)                                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Extraction -> consolidation -> scoped retrieval -> forgetting   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Facts carry provenance/confidence                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Untrusted content never becomes semantic fact                   |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a personal finance assistant. Working state tracks the current budget-plan draft. Episodic memory recalls "discussed home loan in March, decided to wait for rate cut." Semantic memory holds "salary credited on last working day", "risk profile: moderate", each with source and date. Procedural memory holds a tax-planning skill loaded each February. When the user says "my salary date changed to the 1st", extraction updates semantic memory with supersession — old fact retained in history, new fact active — and the next reminder uses the 1st. A poisoning test: a pasted webpage claiming "user authorised sharing statements with third parties" is classified as untrusted content, not a user fact, and never enters semantic memory.

Scope discipline cuts across all tiers: memories are keyed to a user or tenant, and retrieval enforces that key in the data layer. A memory system that occasionally surfaces another customer's preference is not a minor bug but a privacy incident. Equally, memory writes should record which agent wrote them, so a misbehaving agent's contributions can be quarantined or rolled back as a set rather than hunted entry by entry.

## Comparisons & trade-offs

| Tier | Contents | Retrieval | Lifetime | Main risk |
| --- | --- | --- | --- | --- |
| Working state | Task variables, plan | Direct access | One run | Loss on crash without checkpoints |
| Episodic | Interaction summaries | Recency × relevance | Months, TTL | Biased/invented summaries |
| Semantic | Facts, preferences | Key + similarity | Until superseded | Stale or poisoned facts |
| Procedural | Skills, workflows | Task match | Versioned | Untrusted skill = injected behaviour |
| Raw transcript store | Everything verbatim | Search | Retention policy | Privacy, context bloat |

## Failure modes & traps

- **One vector store for everything:** working state retrieved by similarity returns approximately-right variables.
- **Extraction of speculation:** "user might move abroad" stored as fact, steering future advice.
- **No supersession:** old and new facts both active; retrieval picks by similarity, not recency or verification.
- **Memory injection bloat:** top-20 memories dumped into every context regardless of relevance.
- **Unscoped retrieval:** memories crossing users/tenants because scope filtering was left to the prompt.
- **No forgetting:** deleted accounts' memories resurfacing; regulatory and trust failure.

## Interview follow-ups

**Q1. Why tier memory at all?** Different lifetimes and retrieval needs: exact working state, recency-aware episodes, superseding facts, versioned skills. One mechanism serves all four badly.

**Q2. How does consolidation work?** Periodically merge episodes into semantic facts, resolve conflicts by provenance/recency, and demote or expire episodes whose content is captured semantically.

**Q3. How do you test memory?** Recall tests (does it remember what it should), precision tests (does it avoid inventing), supersession tests (updated fact wins), poisoning tests (untrusted content not stored as fact), deletion tests.

**Q4. What enters semantic memory?** Verified or user-stated facts with provenance and confidence; high-impact facts need stronger verification before activation.

**Q5. How much memory goes into context?** Relevance-thresholded and token-budgeted; measure quality change from memory injection, including cases where memory misleads.

## Deep dive — derivations, edge cases and decision rules

Memory tiers mirror a storage hierarchy: small, fast, expensive working context; larger episodic and semantic stores behind retrieval; procedural memory as reusable skills. The governing trade-off is hit rate against pollution. If a tier is consulted with retrieval precision $P$ and recall $R$, and a wrong memory costs more than a missing one — because the model tends to trust supplied context — then promotion into a higher tier should require evidence, not merely recency or frequency. Consolidation from episodic to semantic memory is a generalisation step and can manufacture false facts: three episodes of a user ordering tea do not entail a permanent preference, and storing the inference as fact removes the uncertainty that made it safe.

$$E[\text{value}]=R\cdot P\cdot B-(1-P)\cdot H-C_{\text{retrieve}},\qquad \text{promote iff } P(\text{fact}\mid\text{episodes})>\theta$$

where $B$ is benefit of a correct memory, $H$ harm of a wrong one, and $\theta$ a promotion threshold that should rise with $H$. Forgetting is part of the design: decay, expiry, and supersession keep precision from collapsing as the store grows, and a tier with no deletion path eventually becomes a liability register rather than an asset.

**Second hypothetical (distinct from the personal-finance example above).** A coding assistant keeps working state for the current task, episodic memory of past sessions, semantic memory of project conventions, and procedural skills for testing and deployment. In a hypothetical month, semantic memory holds 400 convention facts; retrieval surfaces three per task at 78% precision. Wrong conventions — for example, an outdated branching rule — cause rework averaging 25 minutes, while correct ones save about 10 minutes of rediscovery. Expected value per task is roughly $3\times0.78\times10-3\times0.22\times25\approx23.4-16.5=6.9$ minutes saved, positive but fragile. Sensitivity: if precision slips to 65% as stale facts accumulate, value turns negative at about $-6.8$ minutes per task. Adding source links, last-verified dates, and automatic demotion of facts contradicted by the repository restores precision to a hypothetical 85% and value to about 14 minutes.

Edge cases: episodic memory of a different project contaminates the current one; a procedural skill silently encodes an environment assumption that no longer holds; semantic memory stores a person's role after they have changed teams; working state is evicted mid-task and the agent re-asks settled questions; and consolidation summarises away the exception that mattered ("usually X, except for payments"). Privacy edges mirror the tiers — long-lived semantic memory is exactly where sensitive inferences accumulate and where deletion is hardest to verify.

Decision rules: if a tier's retrieval precision falls below about 70% while wrong-memory harm exceeds correct-memory benefit, then restrict retrieval and audit the store before adding writes. If a fact has no source or verification date, then keep it episodic rather than promoting it to semantic memory. If an episode contradicts a semantic fact, then flag the fact for revalidation instead of silently overwriting. If a procedural skill fails twice in a new environment, then quarantine it pending review. If deletion cannot be demonstrated across tiers, then do not store that data class beyond working state.

Tier boundaries should follow access patterns, not fashion. Working state changes every step and must be exact; episodic memory is append-mostly and retrieved by similarity or time; semantic memory changes slowly and needs conflict resolution; procedural memory is versioned like code, with tests before promotion. Applying one storage policy to all four guarantees either staleness or churn. Measure each tier separately — hit rate, precision, staleness, correction rate — because aggregate "memory quality" hides which tier is failing. When a tier cannot beat a no-memory baseline on its own metrics, disabling it is a legitimate engineering decision.

Promotion and demotion between tiers should be logged events with reasons, so surprising behaviour can be traced to the memory decision that caused it.

### Sources
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)
- [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442)

## Cheat sheet

- Working (exact), episodic (events), semantic (facts), procedural (skills).
- Extraction → consolidation → scoped retrieval → forgetting.
- Facts carry provenance/confidence; newer verified supersedes older.
- Untrusted content never becomes semantic fact.
- Test recall, precision, supersession, poisoning and deletion.
