---
title: Prompt/semantic caching
group: TRACK C — AI Engineering (builder track)
order: 175
---
# Prompt/semantic caching

## Definition
Prompt caching reuses computation for repeated prompt prefixes — the provider or engine stores KV state for a shared prefix so subsequent requests skip re-processing it. Semantic caching goes further: it stores responses keyed by embedding similarity, returning a previous answer when a new query is close enough in meaning. The first is exact and safe; the second is approximate and trades correctness risk for latency and cost savings. Confusing the two leads to stale or wrong answers served confidently.

## Intuition
Prompt caching is a chef keeping mise en place ready: the shared prep (system prompt, tool definitions, few-shot examples) is done once. Semantic caching is serving yesterday's dish because today's order sounds similar — sometimes fine, sometimes the customer asked for no nuts. The engineering is in knowing which reuse is exact, which is approximate, and what a wrong hit costs.

## How it works / Formal theory
Exact prefix caching: hash the token prefix; on hit, load KV blocks and prefill only the suffix. Requirements: identical token sequence, so stable content first, variable content last; a timestamp or user name in line one destroys reuse. Providers expose this with cache-write/read pricing — reads often priced at a fraction of normal input tokens, writes at a premium, with TTLs of minutes. Break-even depends on reuse count within TTL.

Semantic caching: embed the query, search a vector index of past queries, and return the stored response if cosine similarity exceeds a threshold τ (often 0.92–0.97, tuned per domain), with metadata filters for user, language, permissions, and freshness:

```text
hit if sim(q, q_cached) >= τ AND same tenant/permissions
       AND age < TTL AND no volatile facts in answer
expected saving = hit_rate × (model_cost + latency) - wrong_hit_cost
```

Volatile or personalised answers must never be semantically cached across users; a cached balance or medical answer is a breach, not an optimisation.

## Diagram

```text
  request --> [exact/prefix cache hit?] --yes--> cached KV / response
                    | no
                    v
              [semantic cache: embed query, nearest neighbour]
                    | similarity > threshold AND same tenant/policy
                    v
              cached answer  ---- else ----> [model call] --> store
  wrong-hit cost: stale or another user's answer served confidently
```

## Worked example
Hypothetical: a support assistant with a 3,000-token system-plus-policy prefix on every call. Prefix caching cut input cost per call by 68% and TTFT from 900 ms to 320 ms, after moving a per-request timestamp from the top of the prompt to the end. Semantic caching on FAQ-style questions: threshold 0.95 gave a 23% hit rate; manual review of hits found 1.5% materially wrong (similar question, different product version). Adding a product-version metadata filter and lowering TTL to 24 hours cut wrong hits to 0.3% while keeping a 19% hit rate.

## Comparisons & trade-offs
| Cache | Reuse basis | Risk | Saving |
|---|---|---|---|
| Exact prefix (KV) | Identical tokens | None to correctness | Input cost + TTFT |
| Exact response cache | Identical request | Staleness only | Full call |
| Semantic response cache | Embedding similarity ≥ τ | Wrong-but-similar answers | Full call + latency |
| Retrieval cache | Cached chunks/embeddings | Stale documents | Retrieval latency |

## Failure modes & traps
Cache poisoning: a manipulated or low-quality response stored and served to many users. Cross-tenant leakage through semantic hits ignoring permissions. Threshold set by gut feel; similarity distributions differ by domain, so calibrate τ on labelled pairs. Caching answers containing time-sensitive facts without TTL. Prefix cache silently missing due to invisible prompt changes — monitor hit rate, not assumptions. Semantic cache returning answers in the wrong language or tone for a similar query. And measuring hit rate as success while wrong-hit cost goes uncounted.

## Interview follow-ups
**Q: Prompt vs semantic caching?** A: Prompt caching reuses exact prefix computation, zero correctness risk. Semantic caching reuses whole answers for similar queries, with wrong-hit risk managed by threshold, filters, TTL.
**Q: How do you set τ?** A: Label query pairs same-answer or not, plot precision/recall over τ, choose for acceptable wrong-hit rate, re-calibrate as traffic shifts.
**Q: What must never be semantically cached?** A: Personalised, permissioned, volatile, or high-stakes answers; anything where a similar question deserves a different answer.
**Q: Prompt design for prefix caching?** A: Stable content first (system, tools, examples), variable content last; monitor hit rate and cache pricing break-even.
**Q: Cache invalidation strategy?** A: TTLs by volatility, version keys tied to prompt/model/policy versions, and purge on knowledge updates.

## Implementation notes
Instrument hit rate, wrong-hit rate from sampled review, latency saved, and cost saved as separate metrics; optimising hit rate alone invites threshold erosion. Version cache keys with model, prompt, and policy versions so deployments do not serve answers from retired configurations. For semantic caches, store the source query and answer metadata to audit hits, and log near-misses to tune τ. Apply per-tenant isolation by default and treat any cross-user reuse as a deliberate, reviewed decision. Set TTLs from answer volatility: static FAQs days, policy answers hours, anything transactional never. Test cache behaviour under knowledge updates — publish a changed fact and verify stale answers expire as designed. Finally, compare against simply using a smaller model for repeat questions; sometimes routing beats caching on risk-adjusted cost.

Cache economics deserve the same scrutiny as hit rates. Provider prefix caches typically charge a premium to write and a discount to read, with short TTLs, so a prefix reused twice an hour may cost more than it saves; compute break-even reuse within the TTL window from your actual traffic pattern. Semantic caches add embedding and vector-search cost per lookup, trivial individually but relevant at scale, plus the operational cost of reviewing wrong hits. The honest comparison is net saving after wrong-hit remediation, review labour, and infrastructure — several teams discover their semantic cache is a quality liability dressed as a cost saving.

## Deep dive — derivations, edge cases and decision rules

The two caches have different mathematics. Exact prefix caching is a pricing and latency calculation: if writing a cached prefix costs a premium and each read costs a fraction of normal input price, break-even is a reuse count within the TTL. Let uncached input price be $p$ per token, cache write $w p$, cache read $r p$, with typical $w > 1$ and $r \ll 1$. For a prefix reused $n$ times after the first write, caching wins when $w + nr < (n+1)$, i.e. $n > (w-1)/(1-r)$. Semantic caching is instead a classification problem: threshold $\tau$ on embedding similarity trades hit rate against wrong-hit rate, and expected value must price the wrong hits.

$$n^{*} > \frac{w - 1}{1 - r}, \qquad EV_{\text{semantic}} = h \cdot C_{\text{call}} - h \cdot \epsilon(\tau) \cdot C_{\text{wrong}} - C_{\text{lookup}}$$

Here $h$ is hit rate and $\epsilon(\tau)$ the fraction of hits that are materially wrong at threshold $\tau$. Because $\epsilon$ rises steeply as $\tau$ falls, the optimum is usually at a conservative threshold even though hit rate looks unimpressive. Similarity is also not transitive and not calibrated across domains: 0.95 cosine on support questions and 0.95 on medical questions imply very different wrong-hit risks, so $\tau$ must be fitted on labelled pairs from your own traffic.

Hypothetical worked example: a 4,000-token prefix, input price \$3 per million tokens, so uncached prefix cost is \$0.012 per call. Assume write premium $w = 1.25$ and read fraction $r = 0.1$. Break-even reuses: $n > 0.25/0.9 \approx 0.28$, so even a single reuse within TTL wins. At 20,000 calls/day with 90% prefix hits, daily prefix cost falls from $20000 \times 0.012 = \$240$ to roughly $18000 \times 0.0012 + 2000 \times 0.015 = \$21.60 + \$30 = \$51.60$, saving about \$188/day. Sensitivity: if TTL expiry forces rewrites every 5 minutes and traffic is sparse — say 2 calls per TTL window — writes dominate: per window cost $0.015 + 0.0012 = \$0.0162$ versus $2 \times 0.012 = \$0.024$ uncached, still winning but thinly; at 1 call per window it loses outright. For the semantic layer, suppose $h = 0.2$, call cost \$0.02, wrong-hit cost \$2 in support rework: value per query is $0.2 \times 0.02 - 0.2 \times \epsilon \times 2 = 0.004 - 0.4\epsilon$, positive only if $\epsilon < 1\%$. That inequality, not hit rate, should set $\tau$.

Edge cases: a single variable token early in the prompt — timestamp, user name, request id — destroys exact-prefix reuse for everything after it. Semantic caches leak across tenants if permission metadata is not part of the key, and they freeze answers through knowledge updates unless versioned. Negation is the classic semantic trap: "how do I enable X" and "how do I disable X" embed closely but need opposite answers. Cached answers also bypass new safety policies unless policy version is in the key.

Decision rules: (1) Always structure prompts stable-first and enable exact prefix caching when expected reuses per TTL exceed $n^{*}$ with margin. (2) Set $\tau$ from labelled pairs to keep measured wrong-hit rate below a pre-agreed budget, often 0.5–1%, not to maximise hits. (3) Never semantically cache personalised, permissioned, volatile or high-stakes answers; filter by tenant, language, product version and freshness. (4) Version every cache key with model, prompt and policy versions; purge on knowledge change. (5) Report net saving after wrong-hit remediation monthly; retire the semantic cache if it is not clearly positive.

Observability closes the loop. Log cache hits with the matched source query, similarity score and answer age, then sample hits for human or judge review to estimate $\epsilon(\tau)$ continuously rather than once at launch. Near-misses just below $\tau$ are equally valuable: they show how much hit rate a small threshold change would buy and what kinds of queries sit at the boundary. Without that telemetry, teams tune thresholds blind, and the first sign of trouble is a user complaint about a confidently wrong cached answer rather than a dashboard alert.

### Sources
- [Anthropic prompt caching documentation](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [GPTCache: An Open-Source Semantic Cache for LLM Applications (arXiv:2303.16303)](https://arxiv.org/abs/2303.16303)

## Cheat sheet
- Prefix cache: exact tokens, safe, needs stable-first prompt design.
- Semantic cache: similarity ≥ τ plus tenant/freshness filters; wrong hits are the price.
- Calibrate τ on labelled pairs; monitor wrong-hit rate.
- Never cache personalised/volatile/high-stakes answers across users.
- Version keys with model/prompt/policy; TTL by volatility.
