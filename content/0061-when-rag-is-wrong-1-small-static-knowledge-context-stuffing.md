---
title: When RAG is wrong (1): small static knowledge → context stuffing
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 61
---
# When RAG is wrong (1): small static knowledge → context stuffing

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
Context stuffing places an entire small, static knowledge base directly into the model's context on every request, instead of retrieving chunks from an index. When the corpus is small enough to fit comfortably, changes rarely, and fits the latency and cost budget — especially with prompt caching — retrieval infrastructure is unnecessary complexity and a source of recall failures.

## Intuition
If the whole handbook is twenty pages, hand the analyst the handbook. Building a search engine over twenty pages adds ways to miss the right page. Retrieval earns its keep when the library outgrows the desk; below that threshold, direct inclusion is simpler and more reliable.

## How it works / Formal theory
Decision variables: corpus size in tokens, update frequency, query volume, per-request cost, latency, and permission complexity. With prompt caching, a stable stuffed prefix is billed at a steep discount after first use and adds modest latency; without caching, stuffing 50k tokens into every request at high volume is expensive. Accuracy also matters: models use well-structured full documents effectively up to a point, then distraction and lost-in-the-middle effects grow, so "fits in window" is not the same as "used reliably".

```
stuff if: corpus_tokens <= ~30-50% of window AND updates are infrequent
          AND cached cost/request acceptable AND single permission scope
retrieve if: corpus large, fast-changing, per-user permissions, or high query volume
hybrid: stuff the stable core (policy summary), retrieve the long tail
```

Structure stuffed content for model use: clear headings, table of contents, version and date stamps, and the question restated after the corpus. Version the stuffed bundle like a prompt, with regression tests on change.

## Diagram

```text
+-----------------------------+
| Small static corpus         |
+-----------------------------+
               |
               v
+-----------------------------+
| Fits context budget?        |
+-----------------------------+
               |
               v
+-----------------------------+
| Stuff full text + cache     |
+-----------------------------+
               |
               v
+-----------------------------+
| Answer; else retrieve (RAG) |
+-----------------------------+
               |
             `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: a startup's support bot answers from a 38-page help centre, about 26,000 tokens, updated monthly. A RAG build would take weeks and still miss chunks. Instead the full help centre is stuffed with caching; per-request cached input cost is small, answers cite section headings, and accuracy on 300 test questions is 91% versus 84% for a quick prototype retriever. When the help centre grows past 120 pages and per-plan permissions appear, the team migrates to retrieval — the threshold was crossed on size and permissions, not fashion.

## Comparisons & trade-offs
| Dimension | Context stuffing | RAG retrieval |
|---|---|---|
| Recall | Perfect presence | Recall@k < 1, misses happen |
| Cost/request | High uncached, low cached | Low, proportional to top-k |
| Latency | Prefill on large prefix | Search + small context |
| Freshness | Redeploy bundle | Incremental index updates |
| Permissions | Single scope only | Per-user ACL filtering |
| Complexity | Minimal infra | Ingestion, index, rerank ops |

## Failure modes & traps
- Stuffing past the point of reliable use; presence does not guarantee attention.
- Ignoring uncached cost at high query volume.
- Corpus quietly growing until stuffing breaks latency and budget.
- Per-user permission differences forced into one stuffed bundle — leakage risk.
- Stale bundle deployed while source documents changed.
- No citations structure, so answers cannot be verified to sections.

## Practical playbook
Measure before choosing: tokenise the corpus, estimate cached and uncached cost at forecast volume, and test answer accuracy stuffed versus a baseline retriever on labelled questions. If stuffing wins, engineer it properly: a versioned bundle built by pipeline from source documents, with headings and dates, deployed with the prompt and regression-tested on each content change. Monitor corpus growth and set a migration trigger in advance — token threshold, permission requirement, or update frequency — so the move to retrieval is planned rather than forced by an incident. Consider the hybrid middle ground used by many mature systems: stuff stable core knowledge (policies, product facts) for reliability, retrieve from the large changing tail. Revisit the decision when model windows, cache pricing, or corpus size shift materially; the right answer is a function of current numbers, not architecture identity.

Also weigh operational simplicity honestly: no embedding pipeline, no index freshness, no reranker to tune means a small team ships sooner and debugs by reading one bundle. That simplicity has real value until scale or permissions revoke it.

Testing stuffed bundles needs the same rigour as retrieval evaluation: questions covering every section, edge cases near document boundaries, and adversarial questions whose answers are absent, verifying the model abstains rather than improvising from general knowledge. Because the entire corpus is present, failures are almost pure generation or attention failures, which makes debugging unusually clean. Track accuracy as the bundle grows; a declining trend is the earliest migration signal, appearing before cost or latency force the issue.

## Interview follow-ups
**Q1: When is RAG overkill?** Small static corpus, single permission scope, cacheable prefix, accuracy verified stuffed.
**Q2: Stuffing risks at scale?** Cost, latency, distraction/lost-in-the-middle, permission leakage, stale bundles.
**Q3: How does caching change the maths?** Stable prefixes bill at large discounts, making stuffing viable far beyond naive token pricing.
**Q4: Migration trigger to retrieval?** Corpus growth, per-user permissions, update frequency, or accuracy decay — defined in advance.
**Q5: Hybrid pattern?** Stuff the stable core, retrieve the long tail.

## Cheat sheet
- Stuff small, static, single-scope corpora; retrieve large/changing/permissioned ones.
- Cached prefix economics decide viability at volume.
- Presence ≠ attention: test accuracy, watch distraction.
- Version the bundle; regression-test content changes.
- Predefine the migration trigger to RAG.
