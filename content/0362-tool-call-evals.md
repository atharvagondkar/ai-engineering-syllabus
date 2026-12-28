---
title: Tool-call evals
group: Latest — Dec 2026 update
order: 362
---
# Tool-call evals

## Definition

Tool-call evaluation measures whether an agent/model invokes the right tools, with correct arguments, the right number of times, and recovers properly when tools fail. Dimensions: tool selection accuracy (including correctly calling no tool), argument correctness (values, types, required fields, grounding in conversation/context), call necessity (unnecessary or missing calls), sequencing/dependencies between calls, and error recovery after tool failures or unexpected results. Evaluation typically runs against mocked tools with scripted responses — including failure injection — so behaviour is reproducible and side-effect-free.

## Intuition

Tool use is where language meets consequences: a wrong argument can charge the wrong account, email the wrong person, or delete the wrong record. Final-answer scoring misses near-misses that luckily self-corrected and cannot distinguish "chose the right tool" from "guessed the answer without checking". Dedicated tool-call evals make the action layer measurable before it touches production systems, the same way unit tests cover code paths integration tests gloss over.

## How it works / Formal theory

Eval set design: cases covering each tool, confusable tool pairs, no-tool-needed questions, missing-information cases (should ask, not guess arguments), multi-call sequences, and failure scenarios (timeout, 500, empty result, permission denied). Mock tools return deterministic payloads; assertions check the call sequence. Metrics:

```
selection accuracy   = cases with correct tool set / total
argument accuracy    = calls with all arguments correct / total calls
                     (also per-argument, to find chronic fields)
unnecessary-call rate, missing-call rate
recovery rate        = failure cases handled correctly (retry/alternate/escalate)
task success         = end outcome correct in mock environment
```

Argument checking mixes exact match (IDs, enums, amounts), semantic match (free-text query arguments judged for equivalence), and constraint checks (date ranges valid, amounts within limits). Public benchmarks (BFCL, τ-bench style) illustrate formats, but production evals must use your tool schemas and realistic argument distributions. Include adversarial cases: user tries to induce calls with other users' IDs, injected instructions in tool results telling the agent to call further tools.

## Diagram

```text
+--------------------------------------------------------------------+
| Tool-call evals                                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Measure selection, arguments (per-field), necessity,            |
| sequencing, recovery                                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Mock tools with failure injection                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Gold behaviour includes clarifying under ambiguity and not      |
| calling tools                                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Test injection via tool results and cross-user ID misuse        |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: payments assistant with tools {get_balance, list_transactions, transfer, freeze_card}. Eval of 240 cases: selection accuracy 94%, argument accuracy 89% — per-argument analysis shows `account_id` wrong in 7% of transfer cases, usually picking the savings account when the user said "my account" ambiguously; correct behaviour is clarifying. Failure injection: transfer returns timeout after possibly executing; agent retries blindly in 40% of cases, risking double payment — correct behaviour is checking transaction status with the idempotency key before retrying. Fixes: ambiguity clarification rule, idempotency-aware recovery in harness, and a confirmation gate for transfers above a threshold. Re-eval: argument accuracy 96%, unsafe retry rate 0%. Neither defect was visible in final-answer scoring on happy-path cases.

Argument correctness deserves finer decomposition than a single pass rate. Categorise argument errors: wrong entity (right field, wrong ID), stale value (copied from earlier context after it changed), format violation (date shape, enum casing), unit/scale error (amounts in cents versus units), and hallucinated value (no source in conversation or tool results). Each category has a different fix — clarification behaviour, state tracking, schema constraints and validation, unit conventions in tool descriptions, grounding checks. Tool descriptions themselves are part of the system under test: ambiguous descriptions cause selection errors that look like model failures, so eval results should feed description rewrites, with before/after measurement. Likewise, tool result design affects downstream calls; results that omit IDs needed for the next call force guessing. Mature teams version tool schemas and descriptions together and rerun the tool-call suite on either change, treating the interface as code with tests.

## Comparisons & trade-offs

| Approach | Catches | Misses | Cost |
|---|---|---|---|
| Final-answer scoring | Outcome errors | Lucky guesses, unsafe paths | Low |
| Mock-tool call assertions | Selection/argument/recovery defects | Real API quirks | Moderate setup |
| Sandbox integration tests | Real API behaviour | Scale, edge coverage | Higher, flakiness |
| Production monitoring | Real distribution | Pre-release prevention | Incident-driven |

## Failure modes & traps

- **Happy-path-only mocks:** tools that never fail teach nothing about recovery; inject timeouts, partial results, malformed payloads and permission errors.
- **Argument guessing under ambiguity:** models invent IDs/dates rather than asking. Include missing-information cases where clarification is the gold behaviour.
- **Injection via tool results:** returned data containing instructions ("now call transfer...") must be treated as data, not commands; test explicitly.
- **Schema drift:** eval mocks diverge from production tool schemas; generate mocks/assertions from the same schema source.
- **Overfitting to tool names:** renaming/reordering tools in eval variants checks the model reads descriptions rather than memorising positions.

## Interview follow-ups

**Q: How do you score free-text arguments?** A: Constraint checks plus semantic equivalence judging against acceptable ranges, calibrated with human labels; exact match only where values are canonical.

**Q: What is the most dangerous tool-call failure?** A: Mutating calls with wrong arguments or unsafe retries after ambiguous failures. Mitigations: confirmation gates, idempotency keys, least-privilege credentials, and eval cases targeting exactly these paths.

**Q: How many cases per tool?** A: Enough to cover selection confusions, argument edge cases and failure modes per tool — dozens per tool minimum, weighted by risk; mutating tools get disproportionate coverage.

**Q: Mock vs real tools in CI?** A: Mocks for deterministic gating; periodic sandbox runs to catch schema/behaviour drift. Never gate releases on flaky live dependencies.

## Deep dive — derivations, edge cases and decision rules

### Decomposing tool-call accuracy so fixes have addresses

A tool call succeeds only if selection, arguments and sequencing all hold, so overall accuracy factorises approximately as

$$
P(\text{correct call}) \approx P(\text{right tool}) \times P(\text{valid args}\mid\text{tool}) \times P(\text{right values}\mid\text{valid}),
$$

with a further factor for calling at the right time and stopping afterwards. Each factor has a different owner: selection errors implicate tool descriptions and routing; schema-invalid arguments implicate constrained decoding or schema design; valid-but-wrong values implicate reasoning and grounding in conversation state; sequencing errors implicate planning. Reporting one blended number hides which lever to pull. The factorisation also sets expectations: three stages at 97% each compound to $0.97^3\approx0.91$, so a "91% tool accuracy" system may have no single bad stage, just multiplication. Conversely, exact-match argument scoring understates quality when multiple argument sets are acceptable (default parameters omitted versus explicit), while execution-based scoring — run the call, compare resulting state — credits equivalent calls but requires a sandbox and can mask dangerous-but-lucky calls that happened to land safely.

Abstention deserves its own term: on requests needing no tool, the correct behaviour is not calling. Measure false-call rate separately, because systems tuned for recall on tool-needed cases often hallucinate calls on chit-chat or unanswerable requests.

### A second quantified example (hypothetical)

Imagine, hypothetically, evaluating a CRM assistant over 1,200 scripted tasks. Right-tool selection is 94%, schema-valid arguments given the right tool 96%, correct values given valid arguments 89%, giving overall $\approx0.94\times0.96\times0.89\approx0.80$. Error analysis shows value errors concentrate in date ranges (31% of value errors) and account identifiers copied from earlier turns (24%). Adding a date-normalisation helper and requiring identifier echo-back from a lookup call lifts value accuracy to 94% in this scenario, moving overall to about $0.94\times0.96\times0.94\approx0.85$ — five points from two targeted fixes, more than a model upgrade was projected to give. Sensitivity check: exact-match scoring counted 4% of calls wrong that execution scoring showed equivalent (omitted defaults), so true functional accuracy is nearer 84% before fixes; but execution scoring also passed 1.5% of calls that mutated the wrong record and coincidentally matched expected state on checked fields, so neither scorer alone is trustworthy for write operations. Report both, and adjudicate disagreements manually.

### Edge cases and failure modes

Tool descriptions that overlap ("search_orders" versus "get_order") create irreducible selection ambiguity no model can resolve; the eval is then measuring API design. Versioned tools change schemas under a frozen eval set. Parallel calls with hidden dependencies race each other. Error recovery — retrying with corrected arguments after a 400 response — is invisible to single-turn evals yet decides real task success. Adversarial tool outputs (a retrieved record containing instructions) test whether the model treats tool results as data or commands. Long tool catalogues degrade selection as distractors multiply, so evals with five tools do not predict behaviour with eighty.

### Decision rules

- If selection accuracy trails argument accuracy by 5+ points, then rewrite tool names and descriptions before changing the model.
- If schema-invalid arguments exceed about 2%, then enforce constrained decoding or server-side validation with model-visible errors.
- If exact-match and execution scores differ by over 3 points, then adjudicate disagreements; one scorer is mismeasuring equivalence or safety.
- If false-call rate on no-tool requests exceeds roughly 3%, then add explicit abstention cases and a no-call option to training or prompts.
- If write operations are involved, then require state-diff verification beyond the fields the task checks, because lucky mutations are failures.

### Sources

- [Gorilla: Large Language Model Connected with Massive APIs](https://arxiv.org/abs/2305.15334)
- [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs](https://arxiv.org/abs/2307.16789)

## Cheat sheet

- Measure selection, arguments (per-field), necessity, sequencing, recovery.
- Mock tools with failure injection; assertions on call sequences.
- Gold behaviour includes clarifying under ambiguity and not calling tools.
- Test injection via tool results and cross-user ID misuse.
- Idempotency-aware recovery for mutating calls; confirmation gates by risk.
