---
title: 'Flat retries and two-call tool steps: retry from structured state, not transcript replay'
group: Latest — Dec 2026 update
order: 534
---
# Flat retries and two-call tool steps: retry from structured state, not transcript replay

> Agent token cost · AI Engineering

## Definition

A tool step costs two model calls: a decide leg that emits the tool call and an interpret leg that reads the result, with the transcript resent on both. A flat retry is a retry whose cost does not grow with attempt number, achieved by retrying from a minimal structured payload — goal, structured state, last error or feedback, previous prompt, attempt count — instead of replaying the full transcript with failed attempts appended. The opposite, transcript-replay retry, snowballs: each attempt resends a larger context than the last, so the third try costs more than the first for identical work. Flat retries keep per-attempt cost constant and make retry budgets meaningful.

> Evidence note: seed post by Olivier St-Amand, 2026-12-28 (verified by parent); its figures — up to 85% fewer tokens, QA loop 145K to 22K, −80% single-pass, retries kept flat with feedback plus previous prompt only — are author-reported, unverified. Creator and vendor claims likewise; hypothetical numbers labelled.

## Intuition

Retries are where agent bills quietly triple. The first attempt fails at a 10K-token transcript; the failure trace is appended; the retry resends 14K; that fails differently, appends again, and the third attempt resends 19K — the system pays the most for the attempt least likely to succeed, because the context is now polluted with its own failed reasoning. Meanwhile the information a retry actually needs is small: what the goal is, what facts are established, what just went wrong, and what was tried. Everything else in the transcript is either re-derivable from structured state or actively harmful. The seed's flat-retry report (author-reported) and the state-versus-context distinction from the wider sweep point the same way: state is the minimum facts; the transcript is an audit artefact, not a retry payload.

## How it works / Formal framework

- **Derive the two-leg cost.** With N tool steps and transcript growing by roughly b tokens per step from a base S, billed input across legs grows faster than linearly in N — each leg resends everything so far, so a long tool result is paid again on every remaining leg. Step count and result size, not token price, are the multipliers; truncate and distil tool results deterministically before they enter context.
- **Design the flat retry payload.** Goal; structured state (established facts, evidence references, decisions taken); last error or validator feedback in compact form; previous prompt where the retry is a regeneration; attempt count and remaining budget. What must never be dropped: user corrections, evidence already gathered (re-fetching it re-pays discovery legs), and side-effect receipts with idempotency keys, without which a retry can repeat a payment, a booking or a message.
- **Route by error class.** Transient failures (timeouts, rate limits) retry flat with backoff and jitter. Malformed output is prevented, not retried: structured outputs with a schema remove a whole failure class before it consumes attempts. Tool misuse gets a corrected instruction or a different tool, not an identical replay. Semantic failure — the approach itself is wrong — escalates to a stronger model or a human instead of a fourth identical try.
- **Cap, break, escalate.** Attempt caps per error class, circuit breakers per failing dependency, and a retry budget admitted against the per-task cost ceiling. Retry-cost share — the fraction of spend that is retries — is a first-class metric; when it climbs, something upstream is broken and retries are masking it.
- **Price the cache interaction honestly.** Prompt caching cheapens the repeated prefix but removes neither leg nor step; compaction or pruning that breaks the prefix cache can raise billed cost even as token count falls (a creator counterpoint works this arithmetic explicitly). Measure billed cost per successful task, split cache-read versus uncached per leg, before declaring a retry redesign cheaper.
- **Know when continued context wins.** Multi-hop tasks where evidence is genuinely hard to summarise into state, or where the model's partial reasoning is the asset, can justify continued-context retry — as a deliberate, budgeted exception with the snowball cost acknowledged, not as the default.

$$ \text{billed}(N) \approx 2NS + b\,N(N-1) \quad\text{(two legs, transcript growth } b \text{ per step)} \qquad \text{flat retry: } \text{cost}(\text{attempt } k) \approx \text{constant} $$

Migration from replay retries is incremental and measurable. First instrument attempt cost by attempt number; the snowball slope is usually visible within a day of traces and makes the case without argument. Then introduce structured state alongside the transcript — written at each step, read by nothing — and verify it captures the facts, corrections and receipts a retry would need, by replaying historical failures against state alone in shadow mode. Switch one error class at a time, transient failures first, comparing success rate and cost per successful task per class, with the replay path retained as a flagged fallback. Malformed-output retries should disappear entirely once structured outputs land, which is itself a check: if they do not, the schema is not actually being enforced. The end state is a retry policy that reads like a table — error class, payload, cap, escalation — rather than a loop that resends everything and hopes.

## Diagram

```text
Transcript-replay retry (snowball):
  attempt 1: [goal....................]            10K tokens
  attempt 2: [goal.... + failure trace.]           14K tokens
  attempt 3: [goal.... + fail + fail...]           19K tokens  <- pays most, succeeds least

Flat retry from structured state:
  attempt 1: [goal | state | prompt]               ~3K tokens
  attempt 2: [goal | state' | last error]          ~3K tokens
  attempt 3: [goal | state'' | last error]         ~3K tokens  <- constant, capped, escalates
                     |
        state = facts + evidence refs + receipts/idempotency keys
        transcript kept separately for audit, never replayed
```

## Worked example

Hypothetical numbers, labelled as such: a document-QA agent retries failed extractions by replaying the transcript; attempts average 12K, 17K and 23K input tokens, and retries account for 55% of the model bill while adding 4 points of success rate. The redesign stores extraction state as structured fields with evidence references, retries with goal plus state plus validator feedback (about 3K tokens, flat), prevents malformed output with a JSON schema, and caps attempts at two before human review. Hypothetical result: retry spend falls by roughly 80%, total cost per successful extraction falls about 40%, and success rate holds because the validator feedback — the only new information — is preserved while failed reasoning is dropped. Percentages are invented; the constant-versus-growing attempt cost is the transferable mechanism.

## Comparisons & trade-offs

| Retry shape | Attempt cost | Wins when | Loses when |
|---|---|---|---|
| Transcript replay | Growing (snowball) | Partial reasoning is the asset | Default choice; polluted context |
| Flat from structured state | Constant | State captures facts/evidence | State schema drops corrections |
| Fresh context, no state | Constant, minimal | Stateless regeneration | Re-pays discovery; repeats side effects |
| Continued context + compaction | Growing, slower | Long multi-hop evidence | Compaction breaks prefix cache |
| Escalate model/human | Higher, once | Semantic failure | Used for transient errors |
| Prevent via structured outputs | Zero retries | Malformed-output class | Schema cannot express the task |

## Failure modes & traps

- Dropping side-effect receipts from state, so a flat retry repeats a payment or sends a duplicate message.
- Summarising state so aggressively that user corrections and gathered evidence vanish, causing amnesia loops that re-fetch and re-ask.
- Retrying semantic failures identically until the cap, instead of routing by error class and escalating.
- Declaring victory on token count while compaction broke the prefix cache and billed cost rose.
- No attempt cap or circuit breaker, so a down dependency converts every task into maximum retry spend.
- Keeping failed reasoning in context "for learning" when it mostly teaches the model to repeat the failure.

## Mastery check

- Derive billed input for N tool steps with transcript growth b, and state where caching does and does not help.
- Write the flat retry payload for a real loop, listing what must never be dropped and why.
- Route five failure examples by error class: retry flat, prevent, correct, escalate, or fail.
- Explain how compaction can raise billed cost while reducing tokens, with the cache arithmetic.

## Sources

- Olivier St-Amand, 2026-12-28 — https://lnkd.in/p/dQHnbNnY (85%/145K-to-22K/−80% author-reported, unverified)
- Avi Chawla — https://www.linkedin.com/posts/avi-chawla_compacting-an-agents-context-can-still-raise-activity-7496903893767888896-aGBc (author claims unverified)
- Claude docs, Manage tool context — https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context
- OpenAI, Prompt Caching 201 — https://developers.openai.com/cookbook/examples/prompt_caching_201 (vendor-reported)
