---
title: 'Eliminating discovery tool calls: deterministic upfront context injection vs model-directed fetching'
group: Latest — Dec 2026 update
order: 533
---
# Eliminating discovery tool calls: deterministic upfront context injection vs model-directed fetching

> Agent token cost · AI Engineering

## Definition

A discovery tool call is a tool step in which the model fetches context the system could have supplied deterministically before the first model call: the user record, the order, permissions, configuration, the document the user just uploaded. Eliminating discovery calls means classifying every piece of context as known-in-advance — predictable, bounded, permission-checkable, fetchable in code — versus genuinely discovered, where what to fetch depends on intermediate findings, and moving the first class out of the agent loop entirely: fetch it in parallel code, distil it, and inject it into the initial prompt. Each deleted step saves two model calls, the decide leg that would have emitted the fetch and the interpret leg that would have read its result, both at full transcript length.

> Evidence note: seed post by Olivier St-Amand, 2026-12-28 (verified by parent); its figures — up to 85% fewer tokens, QA loop 145K to 22K, −80% single-pass, 6 fewer calls from dropping LLM wrappers — are author-reported, unverified. Creator and vendor claims likewise; hypothetical numbers labelled.

## Intuition

Watch a typical agent trace and the first several steps are ceremony: get_account, get_order, check_permissions, load_config — the same calls, in the same order, on nearly every task. If the agent always calls the same tool, the model is not deciding anything; it is paying two legs and a tool schema's worth of tokens to act as a slow, expensive function dispatcher. Hybrid tool calling states the fix plainly: call the tool directly in code, pass the result as context, and let the model do the one thing code cannot — exercise judgment over the assembled facts. The boundary matters just as much: context that genuinely depends on findings (which log file, which of forty documents, which follow-up query) cannot be prefetched, and pretending otherwise trades discovery legs for a bloated, mostly irrelevant prompt paid on every call.

## How it works / Formal framework

- **The classification test.** For each context item ask: is it predictable before the task starts? Is its size bounded, or distillable deterministically to a bounded form? Can ACLs be checked at injection time, under the task's identity? Is there a freshness contract — a TTL or version — the product can honour? Four yeses: prefetch and inject. Any no: keep it model-directed, or use the middle options below.
- **Fetch in parallel, distil before injection.** Deterministic fetches run concurrently in code, so wall-clock cost is the slowest fetch, not the sum of legs. Raw payloads are filtered by deterministic extraction — the fields the model needs, not the 20K-token API response — because injected tokens are paid on the first call and, as part of the transcript, on every subsequent leg.
- **Placement for cache-prefix stability.** Stable injected context goes early in the prompt where prefix caching can reuse it across tasks; volatile per-task data goes late so it does not invalidate the cached prefix. Injection order is a cost decision, not a formatting preference.
- **Middle options when discovery is real but structured.** Composite tools collapse a chatty sequence into one coarse-grained call; parallel batching lets independent calls share a decide leg; programmatic tool calling lets code orchestrate a chain and return only the distilled result to context. These keep model direction where it earns its keep while removing legs that do not.
- **The wrapper audit.** Every model call that only fetches, formats, transforms or validates is a deletion candidate: deterministic code does it faster, cheaper and testably. Reserve model calls for classification, ambiguity resolution and synthesis. Combining independent sub-tasks into one call (the seed's FR+ES example, author-reported) is the same audit applied sideways — with coupled-failure and per-part evaluation costs counted honestly.
- **Measure legs, not vibes.** Instrument steps per task, legs per task, discovery-call rate (share of steps fetching known-in-advance context) and cost per successful task, before and after, behind a labelled quality gate. Over-fetch waste shows up as injected tokens never referenced; under-fetch shows up as surviving discovery loops in traces.

$$ \text{saving per deleted step} \approx 2 \times \text{transcript tokens at that step} \;+\; \text{schema tokens} \qquad \text{inject if} \;\; \text{predictable} \land \text{bounded} \land \text{ACL-checkable} \land \text{fresh-enough} $$

Implementation order matters. Start from traces, not opinions: rank tool steps by frequency across tasks and by legs consumed, and the discovery candidates identify themselves — the same fetch, in the same position, with near-identical parameters, on almost every task. Convert the top few behind a feature flag, keep the tool available as a fallback during the trial, and compare legs per task, cost per successful task and labelled quality between cohorts. Only then remove the schemas from the prompt, because a schema left behind after its tool is deleted is pure token rent. Repeat the audit whenever a new tool is added: every proposed tool should answer, in its design note, why its context cannot be prefetched, composited or fetched programmatically — if the honest answer is "it can", the tool does not ship, and the agent's step graph stays as small as the judgment it actually performs.

## Diagram

```text
                         context inventory
                               |
              +----------------+----------------+
              |                                 |
   known-in-advance                    genuinely discovered
   (predictable, bounded,              (depends on findings)
    ACL-checkable, fresh)                     |
              |                                 v
   parallel code fetch -> distil      model-directed tool call
              |                        [decide leg] -> tool
              v                        [interpret leg] reads result
   inject before call 1                       |
              |                                 v
              +-----------> model judgment <----+
                          (only judgment steps
                           pay model legs)
```

## Worked example

Hypothetical numbers, labelled as such: a claims-triage agent averages 9 tool steps; traces show the first 4 are always get_policy, get_claim, get_customer and get_coverage_rules, each costing two legs at a transcript growing from 3K to 9K tokens, plus four tool schemas resent on every call. The team moves those four fetches into a parallel prefetch stage with ACL checks under the claimant's identity, distils each payload to the fields triage uses, and injects roughly 2.5K tokens before call one; the four schemas leave the tool list. Hypothetical result: legs per task fall from 18 to 10, first-call latency drops because fetches overlap, and cost per successful task falls about 45% with labelled triage accuracy unchanged. The remaining 5 steps stay model-directed because which evidence to pull depends on the claim. Percentages are invented; the classification and leg accounting are the lesson.

## Comparisons & trade-offs

| Approach | Legs per fetch | Wins when | Loses when |
|---|---|---|---|
| Prefetch + inject | 0 | Context predictable, bounded, ACL-checkable | Volatile or mostly-irrelevant context |
| Model-directed tool call | 2 | Path depends on findings | Same fetch every task (ceremony) |
| Composite tool | 2 for a sequence | Fixed multi-fetch pattern | Parameters genuinely vary per task |
| Parallel batching | Shared decide leg | Independent calls | Dependent calls forced into one turn |
| Programmatic tool calling | Chain in code, 1 result | Data-heavy chains, filtering in code | Judgment needed mid-chain |
| Just-in-time retrieval | 2, on demand | Open-ended exploration | Bounded context fetched repeatedly |

## Failure modes & traps

- Prefetching everything "just in case": injected tokens are paid on every leg, so over-fetch can cost more than the discovery steps it deleted.
- Injecting without ACL checks or freshness contracts — a stale balance or another tenant's record is a trust incident, not a saving.
- Distilling away the field the model needed, forcing a discovery loop to re-fetch what injection dropped.
- Placing volatile injected data early and silently destroying prefix-cache reuse across tasks.
- Deleting the tool but keeping its schema in the prompt, paying schema tokens for a call that can no longer happen.
- Compiling away genuinely exploratory steps and discovering the agent can no longer handle the branching cases that justified it.

## Mastery check

- Classify a real trace's first five steps with the four-question test and defend each verdict.
- Compute the leg and schema saving from deleting one discovery step at a stated transcript length.
- Design the injection layout for cache-prefix stability with stable and volatile context separated.
- Name a case where just-in-time retrieval beats prefetch and explain the boundary in cost terms.

## Sources

- Olivier St-Amand, 2026-12-28 — https://lnkd.in/p/dQHnbNnY (85%/145K-to-22K/−80% author-reported, unverified)
- Raj Ramanujam (slug-derived) — https://www.linkedin.com/posts/raj-ramanujam-433953_agenticai-aiagents-llms-activity-7467592923304468480-cg39 (author claims unverified)
- Anthropic, Code execution with MCP — https://www.anthropic.com/engineering/code-execution-with-mcp (vendor-reported example)
- Anthropic, Effective context engineering for AI agents — https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
