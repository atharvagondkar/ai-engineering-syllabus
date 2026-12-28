---
title: Function calling mechanics
group: Latest — Dec 2026 update
order: 244
---
# Function calling mechanics

> L2. Protocols: MCP, A2A, AG-UI (2026)

## Definition

Function calling (tool use) is the mechanism by which a model, given tool definitions in the request, emits a structured call — tool name plus JSON arguments — instead of or alongside text; the application executes it and returns the result as a tool message, and the model continues. Under the hood, providers implement it through special tokens and constrained/structured generation so the emitted arguments parse as JSON matching the declared schema. The model never executes anything; it proposes, your code disposes.

## Intuition

Think of the model as a very articulate colleague who can only act by filling in forms. Function calling is the form system: you supply blank forms (schemas), the model fills one in when it judges action is needed, your system checks and processes it, and hands back the outcome. Everything interesting — validation, authorisation, retries, parallelism — happens on your side of the form slot. Teams that treat the filled form as trusted input learn otherwise.

## How it works / Formal theory

Request carries tool definitions (name, description, JSON Schema parameters). The model responds with zero or more tool calls, each with an id; the app executes them and appends tool-result messages keyed by id; the loop repeats until the model answers with plain text or a stop condition fires. `tool_choice` controls forcing: auto (model decides), required/any (must call something), a named tool (must call that one), none. Parallel tool calls let one turn emit several independent calls — execute concurrently, return all results; dependent calls must wait for prior results, which the model handles across turns if descriptions make dependencies clear.

Structured outputs are the sibling mechanism: constrain the model's entire response to a JSON Schema (strict mode) for extraction/classification tasks. Constrained decoding enforces schema validity during generation by masking tokens that would break the grammar — guaranteeing parseable JSON, though not semantically correct values. Validation is still yours: schema-valid `amount: -500` or `customer_id: "cus_999999"` (nonexistent) passes grammar and fails reality.

```python
while steps < MAX_STEPS:
    resp = model(messages, tools=TOOLS, tool_choice="auto")
    if not resp.tool_calls: return resp.text
    for call in resp.tool_calls:            # parallel-safe subset
        args = validate(call.arguments, SCHEMA[call.name])   # never trust raw
        result = execute(call.name, args)    # auth, idempotency, timeouts here
        messages.append(tool_result(call.id, result))
    steps += 1
```

Streaming complicates parsing: argument JSON arrives in fragments; UIs render partial args, but execution waits for the complete call. Token economics: tool definitions consume input tokens every request (20 tools ≈ 2,000–4,000 tokens), which is why tool-set scoping and prompt caching of the definitions block matter at scale. Fine-tuned/open models vary in tool-call reliability; grammar-constrained serving (e.g. JSON-schema-guided decoding in vLLM/SGLang) closes much of the gap.

## Diagram

```text
  function calling mechanics:
  [tools: name+description+JSON schema] --> model
  model --> {tool: "issue_refund", args: {...}}  (structured)
  harness validates args --> executes --> result as tool message
  model continues with result in context; loop until final answer
  model never executes: it only emits a request your code honours
```

## Worked example

Hypothetical: "What's the weather in Pune and Mumbai, and book a cab if either is raining?" Turn 1: model emits two parallel `get_weather` calls (Pune, Mumbai) — independent, executed concurrently, 300 ms total instead of 600. Results: Pune clear, Mumbai rain. Turn 2: model calls `book_cab(city="Mumbai", ...)`; the app validates arguments, checks the user's booking permission and spend limit, requires confirmation because booking is a write, executes with an idempotency key, returns booking id. Turn 3: model summarises. Failure variant: model hallucinates `city="Bombay"` — schema enum of serviceable cities rejects it, error result tells the model the valid set, it retries with "Mumbai". The enum converted a silent wrong booking into a self-correcting loop.

## Comparisons & trade-offs

| Mechanism | Output guarantee | Use for | Watch out |
|---|---|---|---|
| Function calling (auto) | Structured calls when model chooses | Agents, tool use | May answer without calling when it should |
| tool_choice = required/named | A call definitely happens | Routing, extraction steps | Forces calls even when inappropriate |
| Structured outputs (strict schema) | Whole response matches schema | Extraction, classification | Valid shape, wrong values still possible |
| JSON mode (legacy) | Parseable JSON only | Simple structured replies | No schema adherence |
| Prompt-only "reply in JSON" | None | Prototypes | Parse failures, markdown fences |
| Constrained decoding (self-hosted) | Grammar-valid generation | Open models, strict formats | Grammar authoring, slight latency cost |

## Failure modes & traps

- Executing arguments without validation/authorisation because "the schema guarantees it" — schema guarantees shape, not permission or truth.
- Parallel calls with hidden dependencies: model emits `create_order` and `pay_order` together, payment references an order id that does not exist yet. Descriptions and result design must make sequencing obvious.
- Tool results that are huge or unstructured; the model drowns. Cap, summarise, return ids plus key fields.
- Infinite call loops: model keeps calling search with tweaked queries. Step caps and no-progress detection in the harness.
- Mismatched tool-result ids or missing results for some parallel calls — providers reject the next request; always answer every call id, even with an error.
- Assuming identical behaviour across providers/models: argument strictness, parallel-call habits, and error recovery differ; eval per model.

## Interview follow-ups

**Q1. Does function calling guarantee valid arguments?** With strict schema modes, shape and types are enforced during generation; semantic validity (exists, permitted, sensible) is your validation layer's job.

**Q2. When do you force tool_choice?** Deterministic pipeline steps — classification, extraction, routing — where a call must happen. Leave auto for open-ended agent turns where answering directly is legitimate.

**Q3. How do parallel tool calls help and hurt?** Help: independent calls share one round-trip, cutting latency. Hurt: hidden dependencies and partial failures; execute with per-call error results and let the model reconcile.

**Q4. Structured outputs vs function calling?** Structured outputs constrain the final answer's shape; function calling requests actions mid-reasoning. Extraction tasks usually want the former; agents want the latter; they compose.

**Q5. Model keeps calling tools instead of answering. Fixes?** Step/cost caps, clearer tool descriptions on when not to call, result design that signals completeness, and a forced final-answer turn (tool_choice=none) after budget exhaustion.

## Deep dive — derivations, edge cases and decision rules

Constrained decoding deserves a precise mental model, because it explains both the guarantee and its limits. At each generation step the model produces a probability distribution over the vocabulary. A schema-aware decoder maintains a parser state for the JSON being emitted — inside a string, expecting a key, expecting a number, and so on — and masks out every token that would make the partial output unextendable into a schema-valid document. The surviving distribution is renormalised, so probability mass that would have gone to invalid tokens is redistributed among valid ones. Two consequences follow. First, syntactic validity becomes a property of the sampler, not a hope about the model. Second, masking can distort choices: if the model's preferred value is schema-invalid, mass flows to the nearest valid alternative, which may be semantically arbitrary — an enum forces a choice among listed cities even when the correct answer is none of them. Strict mode therefore converts parse failures into value errors, which are quieter and must be caught by validation and evals rather than by a JSON parser.

For independent calls with latencies $L_1, \dots, L_m$ and one model turn costing $M$, the contrast is

$$T_{sequential} = mM + \sum_{i=1}^{m} L_i, \qquad T_{parallel} = M + \max_i L_i$$

which is the whole economic case for batching independent calls into a single turn.

Latency arithmetic shows where parallel calls pay. Suppose a support agent must check order status, shipment tracking, and refund eligibility, each tool taking about 450 ms, with model turns costing 900 ms. Sequentially that is three model turns and three tool waits: $3 \times (900 + 450) \approx 4.05$ seconds before the final answer turn. If the three calls are independent and emitted in one turn, the cost is one model turn plus the slowest tool: $900 + 450 = 1.35$ seconds, plus the answer turn either way. Sensitivity: let one tool degrade to 2.5 seconds at p95 while the others stay at 450 ms. Parallel latency becomes $900 + 2{,}500 = 3.4$ seconds — still better than sequential, but now the tail tool dominates, and a per-tool timeout with a partial-results answer (status and eligibility now, tracking pending) beats waiting. The general rule is that parallel fan-out converts sum-of-latencies into max-of-latencies, which helps until variance, not mean, becomes the binding constraint.

Failure modes concentrate at the harness boundary. Answering only some parallel call ids — because one tool threw and the code skipped its result — makes the next provider request invalid, so every call id needs a result, even if that result is a structured error. Tool results containing instructions from untrusted data can steer the next call; the harness, not the model, must enforce authorisation on each proposed call. Streaming argument fragments tempt UIs to execute early on partial JSON; execution waits for the complete call, always. `tool_choice` forcing has a shadow side: forcing a named tool on an input where the tool is inappropriate manufactures confident garbage, so forced calls belong in pipelines where the step is genuinely unconditional. Retries of non-idempotent tools after ambiguous timeouts double-execute; the call may have succeeded server-side while the response was lost. Finally, tool definitions are re-sent every request, so a bloated catalogue is a per-call tax that prompt caching only partly refunds.

Decision rules: if calls are independent and read-only, then emit them in parallel and bound each with its own timeout. If a call's arguments depend on another's result, then sequence them across turns and say so in descriptions so the model does not batch them. If output is a final structured answer rather than an action, then prefer strict structured outputs over a dummy function. If a tool writes or spends, then validate arguments, check permissions, and require idempotency keys in the harness no matter how strict the schema is. If the catalogue exceeds roughly 20 tools, then scope subsets per task or route, because definition tokens and selection confusion both grow. If a forced call could be inappropriate for some inputs, then use auto with a strong description and measure the no-call rate instead.

### Sources

- OpenAI function calling guide: https://platform.openai.com/docs/guides/function-calling
- JSON Schema specification: https://json-schema.org/specification

## Cheat sheet

- Model proposes calls; your code validates, authorises, executes, returns results by id.
- tool_choice: auto / required / named / none. Parallel calls only for independent work.
- Strict schemas guarantee shape, never truth or permission.
- Answer every tool-call id, including failures, with actionable error results.
- Tool definitions cost input tokens per request: scope sets, cache the block.
