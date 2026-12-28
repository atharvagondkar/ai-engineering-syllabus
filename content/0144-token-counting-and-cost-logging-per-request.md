---
title: Token counting and cost logging per request
group: TRACK C — AI Engineering (builder track)
order: 144
---
# Token counting and cost logging per request

> C4. LLM application engineering [P1/L3]

## Definition
Token counting measures how many tokens a request consumes — input, output, cached, and reasoning tokens where applicable — and cost logging records that usage with model, feature, user or tenant, and price version so spend can be attributed, budgeted, and optimised. It is the metering layer that turns an opaque monthly invoice into per-request, per-feature economics.

## Intuition
Tokens are the currency of LLM systems, and unmetered currency gets spent carelessly. A prompt change adding 2,000 tokens of examples, a retry loop, or a verbose system prompt multiplies silently across traffic. Per-request logging makes cost visible at the granularity decisions are made: which feature, which prompt version, which customer tier, which model route. Without it, cost optimisation is guesswork and budget incidents are surprises.

## How it works / Formal theory
Providers return usage in responses; trust but verify against local tokenisers where available, noting tokenisers differ per model family. Pre-flight counting estimates input tokens before sending, enabling context-budget checks and routing decisions; output tokens are known only after generation, bounded by max-token settings. Cost computation:
```
cost = input_tokens×p_in + cached_tokens×p_cached + output_tokens×p_out
```
with prices versioned by effective date, since providers change pricing and yesterday's logs must remain interpretable. Each log record carries timestamp, request ID, feature, model and prompt versions, token counts by type, latency, outcome, and tenant or user cohort — with prompt content itself logged separately under stricter retention, if at all. Aggregations feed dashboards, budget alerts, anomaly detection on spend rate, and unit economics such as cost per resolved ticket or per active user. Streaming responses need final usage capture, which some providers include only when requested.

## Diagram

```text
+----------------------------------+
| Request                          |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Count input/cached/output tokens |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Apply versioned prices           |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Log cost per request             |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Reconcile with invoice           |
+----------------------------------+
```

## Worked example
Hypothetical: a support assistant's monthly bill jumps from $4,000 to $9,500. Per-request logs attribute the increase: a prompt update added 1,800 tokens of examples to every request (about $2,700 at current volume), a retry bug tripled calls for one integration ($1,900), and genuine traffic growth accounts for the rest. Fixes follow directly: examples move into a cached prefix, the retry bug is patched, and a per-feature budget alert is set at 120% of expected daily spend. Without attribution, the team would have debated model downgrades while the actual causes sat elsewhere.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Notes |
|---|---|---|---|
| Provider usage fields | Authoritative for billing | Arrives after the fact; format varies | Primary source for cost logs |
| Local tokeniser counting | Pre-flight estimates, budget checks | Model-specific; estimates drift | Context management, routing |
| Gateway-level metering | Central, consistent across teams | Gateway must see all traffic | Preferred at organisation scale |
| Per-feature attribution | Decisions at the right granularity | Requires disciplined tagging | Tag every call site |
| Sampling logs | Cheaper storage | Loses per-request forensics | Aggregate counters still exact |
| Cost alerts on rate | Catches runaway loops early | Threshold tuning | Alert on spend velocity, not just totals |

## Failure modes & traps
- **Counting characters or words** as token proxies; ratios vary by language and content type, badly for code and non-English text.
- **Ignoring cached/reasoning token pricing** categories, producing logs that never reconcile with invoices.
- **Untagged call sites:** spend lands in “unknown” and cannot be owned or optimised.
- **Price changes applied retroactively** in dashboards, rewriting history; version prices by date.
- **Logging prompts with cost records** under the same retention, creating privacy exposure; separate content from metering.
- **No reconciliation:** logged totals never compared with provider invoices, so metering bugs persist undetected.

## Interview follow-ups
**Q1: Estimate tokens before sending — how?** Use the model's tokeniser locally where available, or calibrated heuristics with safety margins; verify against provider usage.
**Q2: What fields belong in a cost log record?** Request ID, timestamp, feature, tenant cohort, model/prompt versions, tokens by type, computed cost with price version, latency, outcome.
**Q3: How do you catch a runaway loop?** Spend-rate alerts per feature/key, budget caps at the gateway, and anomaly detection against expected daily patterns.
**Q4: Cost per successful task versus cost per request?** The former is the decision metric; cheap requests that fail and retry or escalate can cost more overall.
**Q5: Reconciling logs with the invoice?** Daily comparison of logged totals by model against provider billing; investigate divergence beyond a small tolerance.

## Deep dive — derivations, edge cases and decision rules

Per-request cost is a sum over token classes because providers price cached input, fresh input, reasoning and visible output differently. Let $n_f,n_c,n_r,n_o$ denote those counts and $p_f,p_c,p_r,p_o$ their prices per token at the price-version effective time. Then:

$$C=n_fp_f+n_cp_c+n_rp_r+n_op_o,\qquad \text{cost per success}=\frac{\sum_i C_i}{\#\text{successful tasks}}$$

The second ratio is the decision metric: a cheaper model that fails, retries or escalates can cost more per resolved task. Attribution needs stable dimensions—feature, tenant cohort, model, prompt version, route and outcome—while avoiding high-cardinality or sensitive fields in the metering table. Pre-flight tokenisation estimates $n_f$ but cannot know $n_o$; budgeting should therefore use a distribution or reserve $n_{o,\max}p_o$ for hard caps and expected output for forecasts. Cached-token accounting is subtle: some providers report cached tokens as a subset of input tokens, others separately, so normalisation must prevent double counting. Reconciliation compares summed logs with invoice totals by model and day; persistent gaps indicate missing call sites, streaming usage not captured, or price-version errors.

**Second worked example (hypothetical).** A feature makes 200,000 requests/month with 3,000 fresh input, 2,000 cached input and 500 output tokens. Hypothetical prices per million are \$3 fresh, \$0.30 cached and \$15 output. Cost per request is $0.003(3)+0.002(0.3)+0.0005(15)=0.009+0.0006+0.0075=\$0.0171$, or \$3,420/month. Sensitivity: if cache hit tokens fall from 2,000 to 500 and fresh input rises to 4,500, cost becomes $0.0135+0.00015+0.0075=\$0.02115$, up 24%. If output doubles to 1,000 tokens, cost rises to \$0.0246, up 44%, showing output control dominates. If a model half the price succeeds on 80% rather than 95% of tasks and failures escalate to the original, expected cost per task is $0.5C+0.2C=0.7C$ before dividing by eventual success, so it may still win economically if latency and user experience tolerate escalation.

Edge cases include tokenisers changing with model versions, multilingual text where character heuristics fail badly, images or audio billed by units other than text tokens, and batch discounts applied asynchronously. Reasoning tokens may be invisible yet billed as output. Aborted streams can incur partial output charges without a final usage object unless the client requests usage in stream options where supported. Free-tier credits, taxes and committed-use discounts make invoice reconciliation differ from list-price logs; store list cost and billed cost separately. Logging user IDs enables abuse investigation but creates privacy and retention obligations, so cohort or hashed identifiers often suffice.

Decision rules: capture provider usage as source of truth and local counts as estimates, labelled as such. Tag every call site; treat untagged spend above 1% as a defect. Alert on spend velocity—for example, projected daily spend above 120% of the trailing seven-day same-weekday baseline—rather than month-end totals. Version prices with effective dates and never restate history silently. Reconcile daily and investigate divergence beyond about 1–2% after credits and taxes are explained. Report cost per successful task beside quality and latency for every model or prompt change; reject optimisations that cut request cost while raising escalation or human-review cost.

Forecasting should separate volume, mix and unit price: traffic growth, a shift toward longer contexts or frontier models, and provider price changes have different owners and remedies. A simple decomposition of monthly change into those three effects prevents every increase being blamed on usage. Unit economics should follow the product's value event, such as a resolved ticket, generated report or active user, and include retries, embeddings, reranking, evaluation and human escalation where they are part of serving cost. Sampling can reduce log storage, but aggregates must remain exact; sample detailed traces while counting every request in counters. Retention should match finance and privacy needs, often keeping aggregated cost for years and request-level records for a shorter window. Dashboards need percentile cost per request as well as mean, because a small tail of huge-context users can dominate spend and may need product limits rather than engineering optimisation. When prices change, annotate dashboards and re-baseline alerts, or the first invoice after a discount expires will look like a runaway bug. Cost reviews work best when each feature owner sees quality, latency and cost together and can choose the trade-off explicitly.

### Sources
- [OpenAI tiktoken repository](https://github.com/openai/tiktoken)
- [Neural Machine Translation of Rare Words with Subword Units](https://arxiv.org/abs/1508.07909)

## Cheat sheet
- Meter input, output, cached, and reasoning tokens separately.
- Tag every call with feature, model, prompt version, and tenant cohort.
- Version prices; never rewrite historical cost.
- Pre-flight token counting for context budgets and routing.
- Alert on spend velocity; cap budgets per key/feature.
- Reconcile logged totals against provider invoices regularly.

## Practical checklist
Add usage logging to the shared model client or gateway so new features inherit metering automatically rather than opting in. Review a weekly cost report sliced by feature and prompt version, and investigate the largest movers. Set budget alerts before launching features with unbounded user input, since prompt length is user-controlled spend. Include cost per successful task in model and prompt evaluation, alongside quality and latency.

Metering is what turns model choice from an opinion into an engineering trade-off with numbers attached.
Review those numbers with the same regularity as quality metrics.
