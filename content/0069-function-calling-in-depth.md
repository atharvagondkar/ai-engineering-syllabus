---
title: Function calling in depth
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 69
---
# Function calling in depth

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
Function calling is the mechanism by which a model emits structured invocations of developer-defined functions — a function name plus arguments conforming to a declared schema — instead of free text. The runtime executes the function and returns its result to the model, which continues generating. It is the foundational primitive for tool use, structured extraction, and agent actions across modern LLM APIs.

## Intuition
Free-text answers are letters; function calling is a form with fields. The model still decides what to request, but it must fill the form correctly — right function, typed arguments — so software can act without parsing prose and hoping. Reliability comes from constraining the shape of decisions while leaving their content to the model.

## How it works / Formal theory
Developer declares functions with names, descriptions, and JSON Schema parameters. The model, trained for tool use, either responds in text or emits one or more calls; providers increasingly support parallel calls for independent operations. Argument generation benefits from constrained decoding against the schema, giving high syntactic validity, though semantic errors — wrong function, plausible but incorrect values — remain possible and must be validated server-side.

```
turn flow: user -> model -> tool_calls[] -> runtime executes -> tool results -> model -> answer
controls: tool_choice (auto/none/required/specific), max calls, validation, auth, timeouts
measure: selection accuracy, argument accuracy, unnecessary-call rate, recovery from errors
```

Descriptions drive selection: overlapping or vague descriptions cause wrong-function errors that look like model failures but are interface failures. Argument design matters equally — enums, formats, and required-versus-optional fields shape error rates. Streaming partial arguments complicates validation; most systems validate only complete calls before execution.

## Diagram

```text
+------------------------------+
| User turn                    |
+------------------------------+
                |
                v
+------------------------------+
| Model emits tool_calls       |
+------------------------------+
                |
                v
+------------------------------+
| Runtime validates + executes |
+------------------------------+
                |
                v
+------------------------------+
| Tool results to model        |
+------------------------------+
                |
                v
+------------------------------+
| Final answer or next call    |
+------------------------------+
                |
              <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: a travel assistant exposes search_flights, search_hotels, and book_flight. Initially descriptions overlap ("search travel options") and the model calls hotels for flight questions 18% of the time. Sharpened descriptions with explicit boundaries, enum parameters for cabin class, and ISO date formats cut selection errors to 4%. Adding a confirmation step before book_flight, showing exact parameters, prevents the remaining costly errors. Argument validation rejects a past departure date with an actionable message, and the model recovers by asking the user. Interface design, not model size, delivered the gains.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| Function calling | Schema-valid calls, native training | Provider-specific formats |
| Prompted JSON actions | Portable across models | Parse failures, weaker adherence |
| Code execution as tool | Flexible composition | Sandbox/security burden |
| MCP tools | Standardised discovery/transport | Extra protocol layer |
| Direct API by app code | Full control | No model-directed flexibility |

## Failure modes & traps
- Executing calls without server-side validation and authorisation.
- Vague overlapping descriptions causing wrong-tool selection.
- Model hallucinating argument values (IDs, dates) instead of fetching or asking.
- Parallel calls with hidden dependencies executed concurrently.
- Tool results returned in formats the model misreads, causing compounding errors.
- No cap on call loops; model calls tools indefinitely.
- Sensitive actions callable without confirmation because they share a namespace with reads.

## Practical playbook
Design the function catalogue as an API product: distinct names, boundary-stating descriptions, typed parameters with enums and formats, and examples where ambiguity is likely. Evaluate selection and argument accuracy on labelled scenarios, including cases where no call should be made and where clarification is correct; unnecessary-call rate is a first-class metric. Validate every argument server-side, bind execution to user authorisation, and require confirmation for irreversible or financial calls with parameters shown verbatim. Return compact structured results with explicit success/error status and actionable error messages. Cap total calls per task and detect repeated identical calls. Version function definitions and re-run selection evals on changes, because description edits shift behaviour measurably.

Handle provider differences behind an internal abstraction if multi-model support matters, normalising call formats, parallel-call semantics, and error shapes. Log calls and results for trajectory evaluation and audit, redacting secrets. Test adversarially: user input trying to trigger privileged functions, tool results containing injection text, and malformed argument fuzzing. Function calling moves the model from talking to acting; the engineering discipline must move with it.

Operational metrics complete the picture: track per-function call volume, validation failure classes, confirmation acceptance rates, and downstream error rates, reviewing them as product analytics. A function with high validation failures signals description or schema problems; high confirmation rejection signals the model proposes actions users do not want. These signals guide catalogue refinement far better than anecdotal transcript reading, and they catch behaviour shifts after model upgrades before users report them.

## Interview follow-ups
**Q1: Function calling versus prompted JSON?** Native schema-constrained calls with trained selection versus prose parsing; the former is markedly more reliable.
**Q2: Wrong-tool selection — fix order?** Descriptions and boundaries first, then catalogue size/routing, then model choice.
**Q3: Argument hallucination controls?** Validation, enums, fetching IDs via read tools, clarification when values are missing.
**Q4: Parallel calls risks?** Hidden dependencies and partial failure; only parallelise independent calls with idempotent execution.
**Q5: Metrics for tool use quality?** Selection accuracy, argument accuracy, unnecessary-call rate, error recovery, task success.

## Deep dive — derivations, edge cases and decision rules

A function call succeeds only if selection and every argument are simultaneously right, so its reliability is a product:

$$P(\text{correct call}) = P(\text{right function}) \times \prod_i P(\text{argument } i \text{ correct} \mid \text{function}).$$ This decomposition explains the observed error profile of tool use. Syntactic validity — parseable JSON matching the schema — is the easiest factor, because constrained decoding masks the token distribution at each step to continuations consistent with the grammar, making malformed output nearly impossible in strict modes. Semantic correctness enjoys no such guarantee: the grammar permits any enum member, any well-formed date, any string shaped like an ID, including values that are plausible and wrong. Engineering effort should therefore flow to the factors grammar cannot fix: description boundaries for selection, and value grounding for arguments — fetching IDs through read tools, resolving relative dates in code, and clarifying when a required value is genuinely absent from the conversation.

The product form also tells you where marginal effort pays. Improving the weakest factor yields the largest absolute gain, since $\partial P/\partial p_i = P/p_i$ is largest when $p_i$ is smallest. A catalogue with 96% selection accuracy and five arguments at 97% each delivers $0.96 \times 0.97^5 \approx 82.5\%$ correct calls; polishing selection to 99% reaches only about $85\%$, while grounding the single worst argument from 90% to 99% — say, replacing a hallucinated customer ID with a lookup — moves the whole product far more. Catalogue size enters through selection: each added function is another competitor in what is effectively a classification over descriptions, and near-duplicate functions split probability mass between them, which is why routing to a relevant subset of tools per task beats exposing the entire catalogue at once.

**Second worked example (hypothetical).** A booking assistant makes calls with selection accuracy $0.96$ and argument accuracies $(0.99, 0.98, 0.97, 0.90)$ for destination, dates, travellers, and loyalty ID. Joint success is $0.96 \times 0.99 \times 0.98 \times 0.97 \times 0.90 \approx 81.3\%$. Sensitivity: replacing free-text loyalty ID with a `get_loyalty_id` lookup raises that factor to $0.995$, lifting joint success to about $89.9\%$ — an 8.6-point gain from one grounding change. By contrast, adding a confirmation step does not raise $P$ at all; it converts wrong calls into caught wrong calls, which matters when error cost is high but should be accounted separately as loss reduction, not accuracy. Parallel calls multiply risk in the same way: three independent calls at $90\%$ each all succeed only $72.9\%$ of the time, so partial-failure handling — which results to keep, which to retry — must be designed, not improvised. If the three calls are actually dependent (the hotel search needs the flight's arrival time), parallelising them is a correctness bug regardless of the arithmetic.

Edge cases: `tool_choice` set to required forces a call even when the right behaviour is asking a clarifying question, manufacturing argument hallucinations; reserve it for pipelines where a call is definitionally needed. Optional-versus-nullable confusion in strict schemas makes models emit explicit nulls that downstream code mishandles; decide one convention and test it. Relative dates ("next Friday") resolved by the model drift with timezone and locale; pass the current date in context and validate ranges server-side. Streaming partial arguments must never trigger execution before the complete call validates. Identical repeated calls in a loop indicate the model is not consuming results; detect and break with an informative message. Tool results containing instructional text are data, and a result that asks for a privileged follow-up call is an injection attempt until proven otherwise.

Decision rules: evaluate selection, per-argument accuracy, unnecessary-call rate, and clarification appropriateness as separate metrics on labelled scenarios, and fix the smallest factor first. Ground every identifier and date through lookups or code, never model memory. Expose the smallest tool subset that covers the task, with descriptions stating boundaries against their nearest neighbours. Gate irreversible calls behind confirmation showing exact arguments, cap total calls per task, and re-run the selection eval on any description, schema, or model change — these edits shift the product's factors measurably even when they look cosmetic.

### Sources

- OpenAI, "Function calling" guide — https://developers.openai.com/api/docs/guides/function-calling?api-mode=chat&site_locale=en
- Patil et al., "Gorilla: Large Language Model Connected with Massive APIs" — https://arxiv.org/abs/2305.15334

## Cheat sheet
- Declared schemas + trained selection + constrained arguments.
- Descriptions drive selection; state boundaries explicitly.
- Validate server-side; confirm irreversible calls.
- Cap loops; detect repeats; log trajectories.
- Measure selection, arguments, unnecessary calls, recovery.
