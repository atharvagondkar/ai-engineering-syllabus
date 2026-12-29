---
title: 'RAG context assembly & chunk-drop observability: packing policy, drop-by-rank reason codes, assembly manifest'
group: Latest — Dec 2026 update
order: 514
---
# RAG context assembly & chunk-drop observability: packing policy, drop-by-rank reason codes, assembly manifest

> L4. RAG & retrieval engineering (2026)

## Definition

Context assembly is the deterministic stage after reranking that decides which chunks enter the prompt under a token budget, in what form and in what order. Treated as glue code it silently withholds evidence; treated as a tested stage it emits an assembly manifest per request — included and dropped chunk IDs, rerank position, token cost, reason code (oversized-skip, stop-at-oversized, dedupe, score-floor, budget-exhausted, reorder-trim), packing policy and assembler version, and per-section token totals. The core policy choice is skip-oversized (uses the budget fully but breaks rank order and can fill the prompt with weak evidence) versus stop-at-oversized (preserves the relevance prefix but wastes space, and one oversized rank-1 chunk can drop ranks 1-2 while rank 9 survives under other rules) versus truncate/compress-then-pack. Drop rate by rerank position, admitted-vs-skipped and in-prompt recall turn these decisions into observable, alertable metrics.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; author claims are labelled unverified and are starting points, not authority. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

Retrieval answers 'what is relevant?'; assembly answers 'what does the model actually get to see?' Those differ whenever the budget binds, which in multi-turn products is most of the time. Without a manifest, a wrong answer triggers the wrong debugging ritual — new embeddings, bigger k, reranker tuning — while the gold chunk sits in a log nobody wrote, dropped for a reason nobody recorded. The manifest is to assembly what a trace is to a distributed system: it makes one request fully auditable and aggregates into drop-by-rank curves that show exactly where evidence dies. Reason codes matter because each implies a different fix: oversized-skip wants span extraction, dedupe wants better near-duplicate detection, budget-exhausted wants history compaction or a bigger evidence floor.

## How it works / Formal framework

- **Choose and log the packing policy.** Skip, stop, or compress-then-pack, versioned as config. Log which policy and version assembled each prompt so quality can be sliced by policy and rollbacks are exact.
- **Emit the assembly manifest.** Included/dropped IDs, rank, tokens, reason code, section totals (system/tools/history/evidence/question/output reserve), model and tokenizer version. Store IDs and counts, not raw customer text, where possible.
- **Reason-code every drop.** Oversized-skip, stop, dedupe, score-floor, budget, reorder-trim, permission. Uncoded drops are undebuggable drops; alert on rank-1/2 drops by reason.
- **Protect the top of the ranking.** Evidence floor history cannot eat; span extraction or compression for oversized top-2 chunks instead of whole-chunk dropping; relevance floor so skip-packing cannot fill with filler.
- **Dedupe before budgeting.** Near-duplicates removed before tokens are spent, so five copies of one paragraph cannot crowd out ranks 4-5 with distinct evidence.

The quantitative spine is:

$$B_{\text{evidence}}=W-T_{\text{system/tools}}-T_{\text{history}}-T_{\text{question}}-T_{\text{output reserve}}\qquad \text{drop rate}(r)=\frac{\text{dropped at rank }r}{\text{requests}}$$

Assembly is constrained selection: maximise evidence value subject to the evidence budget. The manifest records the constraint, the selection and every rejection, which is what makes the optimisation debuggable instead of vibes.

## Diagram

```text
Reranked chunks with scores
        |
        v
Assembler: dedupe, budget, packing policy
        |
        v
Manifest: included/dropped + reason codes
        |
        v
Rendered prompt to model
        |
        v
Drop-by-rank dashboard + rank-1 alert
```

## Worked example

Hypothetical worked example (illustrative numbers only). Window 8,192 tokens; system and tools 1,900; history 2,600; question 120; output reserve 1,000; headers and separators about 40 tokens per chunk. True evidence budget is roughly 2,572 tokens. Reranked chunks cost 1,480 (rank 1), 920, 640, 510 and 430 tokens including headers. Stop-at-oversized after rank 1 admits ranks 1-2 only if both fit — here 1,480+920=2,400 fits, rank 3 does not, stop wastes 172 tokens. Skip-oversized admits ranks 1, 2 and then skips 640 and 510 to admit 430, using 2,830 — over budget once headers are miscounted, which is why rendered counting matters. The dangerous case: rank 1 alone costs 2,900, over the whole budget. Skip drops the gold chunk and packs ranks 2-5; stop returns near-empty context. The tiered fix extracts the relevant 700-token span from rank 1, then skip-packs the rest above a relevance floor. The manifest records every branch, so the next wrong answer is a query, not an investigation.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Skip-oversized | Full budget use, rescues small chunks | Breaks rank order; weak filler; gold can vanish | Heterogeneous corpora with relevance floor |
| Stop-at-oversized | Predictable relevance prefix | Wastes space; fat rank 1 starves all | Homogeneous chunks, high-trust evidence |
| Compress/extract then pack | Top evidence survives oversized chunks | Compression fidelity must be evaluated | Policies, manuals, tables, appendices |
| No manifest, log final prompt only | Zero instrumentation effort | Cannot attribute drops or aggregate by rank | Never in production |

Policy choice is corpus-dependent: measure rendered chunk-size distribution first. Homogeneous support articles tolerate stop; heterogeneous policy corpora need extraction plus skip with a floor. Either way the manifest is non-negotiable.

## Failure modes & traps

- Logging the assembler's return value instead of the wire payload actually sent; provider truncation then stays invisible.
- Counting chunk text but not headers, separators and citation tags, so the budget arithmetic is fiction.
- Deduping after budgeting, letting near-duplicates spend the tokens distinct evidence needed.
- Alerting on average drop rate while rank-1 drops hide inside it; slice by rank always.
- Changing packing policy without a version bump, making before/after quality unattributable.

## Interview follow-ups

**1. What exactly goes in the manifest?**
Request ID, model/tokenizer/policy versions, section token totals, included IDs with rank and cost, dropped IDs with rank and reason, cited chunk IDs when available. IDs and counts over raw text for privacy and size.

**2. Rank 1 is oversized. Skip, stop or extract?**
Extract or compress the relevant span for top-2 chunks, then skip-pack the remainder above a relevance floor, inside a protected evidence budget. Dropping your best evidence whole is the last resort, and it must be logged and alerted.

**3. How do you evaluate a packing-policy change?**
Shadow-assemble both policies on live traffic, compare manifests and sampled answer quality, then A/B by conversation with in-prompt recall, drop-by-rank, correctness and cost as metrics.

**4. Where does permission filtering belong?**
Before selection and budgeting, so unauthorised chunks never spend budget or leak via counts; the manifest records permission drops by reason without exposing content.

**5. What is in-prompt recall and why add it?**
Gold chunks present in the rendered prompt divided by gold chunks expected. Beside recall@k it isolates assembly loss from retrieval loss, which decides which team fixes what.

## Mastery check

- Implement a manifest with reason codes and drop-by-rank aggregation on a toy packer.
- Choose packing policy from measured chunk-size distribution, not habit.
- Explain skip vs stop failure shapes with numbers.
- Alert on rank-1/2 drop rate by reason and turn depth.

## Sources

- Shyam Sundar D, 2026-12-28, seed post on context assembly after the last retrieval metric — https://lnkd.in/p/dKj3vxh8 (author claims unverified)
- Hasan Javed, 2026-11-23, admitted-vs-skipped chunks under token budgets — https://www.linkedin.com/posts/hasanjaved1_aiengineering-systemarchitecture-rag-activity-7530556842247188480-QYFc (author claims unverified)
- Alex Matos, 2026-09-07, context assembly as a real architecture stage — https://www.linkedin.com/posts/alexandre-matos_i-have-spent-the-last-few-years-building-activity-7502788737714638848-S1qL (author claims unverified)
- Re-verify fast-changing vendor, library and pricing claims against primary documentation; treat reported numbers as author claims until replicated on your own corpus and model.
