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

## Deep dive — derivations, edge cases and decision rules

Stuffing is best analysed as buying perfect *presence* at a per-request token price, while retrieval buys cheap requests at the price of imperfect presence. Let the corpus be $C$ tokens, the retrieved context $R$ tokens, the uncached input price $p$ per token, the cache-read multiplier $m_r$ (often near $0.1$), the cache-write multiplier $m_w$ (often above $1$), and the cache hit rate $h$. The expected stuffed input cost per request is then

$$E[\text{cost}_{\text{stuff}}] = Cp\left[h m_r + (1-h)m_w\right], \qquad E[\text{cost}_{\text{RAG}}] \approx Rp + c_{\text{search}},$$

where $c_{\text{search}}$ covers embedding the query, vector search, and any reranker call. Stuffing wins on variable cost exactly when $h$ exceeds the break-even hit rate obtained by setting the two sides equal. Note what is absent from this equation: accuracy. Presence is not use. Attention must still locate the relevant passage among $C$ distractors, and the lost-in-the-middle results show retrieval accuracy degrading when the needed evidence sits mid-context in long inputs, even though it is unambiguously present. So the real objective is cost per correct answer, $\text{cost}/A$, where $A$ is measured accuracy for each design on the same question set; a design that is cheaper per request but five points less accurate can easily lose once escalations to humans are priced in.

A second mechanism is prefill latency. Without a cache hit, time-to-first-token grows roughly linearly in $C$ because every stuffed token must pass through the transformer before generation begins; with a hit, the stored key–value states for the prefix are reused and that cost mostly vanishes. This makes hit rate a latency variable as well as a billing variable, and it makes prefix stability an engineering requirement: a timestamp, a per-user greeting, or a reshuffled document order placed before the corpus silently invalidates the cached prefix on every request, converting an apparently cheap design into the most expensive one available.

**Second worked example (hypothetical).** Suppose $C=25{,}000$ tokens, $R=6{,}000$, $p=\$3$ per million input tokens, $m_r=0.1$, $m_w=1.25$, and negligible search cost. Retrieval input costs $6{,}000 \times 3/10^6 = \$0.018$ per request. Stuffing costs $0.075 \times [0.1h + 1.25(1-h)]$ dollars. Equating: $0.1h+1.25(1-h)=0.24$, so $h=(1.25-0.24)/1.15 \approx 0.88$. Sensitivity: at $h=0.95$ stuffing costs about $\$0.0144$ and wins; at $h=0.5$ it costs about $\$0.0506$, nearly triple retrieval; with caching disabled entirely it is $\$0.075$, over four times retrieval. The same corpus at 20,000 requests a day therefore swings between roughly $\$288$ and $\$1{,}012$ daily on hit rate alone — measure $h$ in production logs before trusting any spreadsheet, and re-measure after every prompt-template change.

Edge cases cluster around silent change. A corpus that grows 2% a week crosses the reliable-use threshold without any single alarming deploy, so alert on $C$ itself, not just on errors. Contradictory versions stuffed together (last year's refund policy beside this year's) produce answers that blend both; retrieval at least surfaces which chunk was used, whereas stuffing hides the conflict inside one prefix — deduplicate and date-stamp aggressively. Multi-turn conversations compound the problem: history grows on top of $C$, so a bundle that fits turn one may crowd out reasoning room by turn eight. Tables and numeric grids tokenise poorly and are exactly where mid-context attention is weakest; converting critical tables to compact labelled rows often helps more than adding instructions. Finally, one stuffed bundle means one permission scope: the moment two user classes may see different subsets, stuffing either leaks or forks into per-class bundles whose cache hit rates each collapse.

Decision rules: stuff when $C$ is under roughly a third of the usable window, updates are weekly or slower, one permission scope covers all readers, measured $h$ clears the break-even from the formula above with margin, and accuracy on a position-stratified test set (questions whose answers sit at the start, middle, and end of the bundle) matches or beats the retriever. Migrate to retrieval when any one of those fails persistently, and prefer the hybrid — stuff the small stable core such as definitions and policy summaries, retrieve the long tail — when the corpus has a clear head–tail split. Re-run the break-even whenever pricing, model, or corpus size changes; the threshold is arithmetic, not architectural taste.

### Sources

- Liu et al., "Lost in the Middle: How Language Models Use Long Contexts" — https://arxiv.org/abs/2307.03172
- Anthropic, "Prompt caching" documentation — https://platform.claude.com/docs/en/build-with-claude/prompt-caching

## Cheat sheet
- Stuff small, static, single-scope corpora; retrieve large/changing/permissioned ones.
- Cached prefix economics decide viability at volume.
- Presence ≠ attention: test accuracy, watch distraction.
- Version the bundle; regression-test content changes.
- Predefine the migration trigger to RAG.
