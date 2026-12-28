---
title: Tool/function calling implementation
group: TRACK C — AI Engineering (builder track)
order: 137
---
# Tool/function calling implementation

> C4. LLM application engineering [P1/L3]

## Definition
Tool or function calling lets a language model request execution of defined functions — searching a database, calling an API, running a calculation — by emitting structured arguments matching a declared schema. The application validates and executes the call, returns the result to the model, and the model continues, possibly calling more tools before answering. The model decides what to call; the application retains authority over whether and how it runs.

## Intuition
A model alone can only produce text; tools connect it to facts and actions. The crucial mental shift is that the model is an untrusted planner proposing calls, while your code is the executor enforcing permissions, validation, and limits. Every tool you expose expands both capability and attack surface, so tool design — names, descriptions, argument schemas, error messages — is product design, not plumbing.

## How it works / Formal theory
Each tool is declared with a name, a description written for the model, and a JSON Schema for parameters. The loop: send messages plus tool definitions; the model responds with text or one or more tool calls; the application validates arguments against the schema and business rules, executes with timeouts and least-privilege credentials, and appends results as tool messages; repeat until the model answers or a step budget is exhausted. Parallel calls handle independent lookups. Error results should be informative and structured so the model can correct itself: “customer_id not found; check format CUST-####” beats a stack trace. Idempotency keys protect mutating tools from duplicate execution on retries. State-changing or irreversible tools require confirmation gates, dry-run modes, or human approval proportional to risk.

## Diagram

```text
+-------------------------+
| User request            |
+-------------------------+
             |
             v
+-------------------------+
| Model tool call JSON    |
+-------------------------+
             |
             v
+-------------------------+
| Validate args + auth    |
+-------------------------+
             |
             v
+-------------------------+
| Execute function        |
+-------------------------+
             |
             v
+-------------------------+
| Result to model, answer |
+-------------------------+
             |
           <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: a support assistant has tools `get_order`, `get_shipment`, and `issue_refund`. A user asks where their parcel is and whether they can get a refund for late delivery. The model calls `get_order` and `get_shipment` in parallel, learns the parcel is two days late, then proposes `issue_refund` for the shipping fee. Because refunds move money, the application requires the amount to be within policy limits and logs the action with the conversation ID; amounts above a threshold route to a human. The final answer cites the tracking status and refund reference. Total: three tool calls, two model turns after the initial, and a full audit trail.

## Comparisons & trade-offs
| Design choice | Strength | Weakness | Guidance |
|---|---|---|---|
| Few broad tools | Simple selection for model | Ambiguous arguments, wide permissions | Start narrow |
| Many specific tools | Precise schemas, least privilege | Selection errors as count grows | Group by domain, describe clearly |
| Read-only tools | Safe, no side effects | Cannot complete tasks alone | Default; add writes deliberately |
| Mutating tools with approval | Real task completion | Latency, UX friction | Gate by risk and amount |
| Parallel calls | Lower latency | Partial failure handling | Independent reads only |
| Model-written code execution | Flexible computation | Sandbox escapes, unpredictability | Isolated sandbox, strict limits |

## Failure modes & traps
- **Executing without validation:** hallucinated IDs or amounts passed straight to APIs; validate schema and business rules server-side.
- **Vague tool descriptions** causing wrong-tool selection; descriptions are prompts and need examples and boundaries.
- **Infinite loops:** the model calls tools forever; enforce step, time, and cost budgets with graceful degradation.
- **Error messages that teach nothing,** producing repeated identical failing calls.
- **Over-privileged credentials:** a tool token that can delete anything will eventually be aimed at anything; scope per tool.
- **Prompt injection through tool results:** retrieved text instructing the model to call harmful tools; treat tool output as data, not instructions, and gate sensitive actions.

## Interview follow-ups
**Q1: Who is responsible for a tool call's safety?** The application. The model proposes; server-side validation, authorisation, and approval gates decide.
**Q2: How do you reduce wrong-tool selection?** Fewer, clearly described tools with distinct names, examples in descriptions, and evaluation of selection accuracy on representative requests.
**Q3: A tool keeps failing. Model behaviour design?** Return structured, corrective errors; cap retries per tool; let the model explain the failure to the user after budget exhaustion.
**Q4: Parallel versus sequential calls?** Parallel for independent reads; sequential when later arguments depend on earlier results or actions mutate state.
**Q5: How do you test tool-using systems?** Mock tools with recorded responses, scenario tests asserting call sequences, and adversarial tests for injection and permission boundaries.

## Deep dive — derivations, edge cases and decision rules

**Mechanism: reliability multiplies across the loop.** A tool-using workflow succeeds only if every step succeeds: the model selects the right tool, generates valid arguments, the tool executes, and the result is interpreted correctly. If step $i$ succeeds with probability $q_i$, end-to-end success over $n$ steps is:

$$P(\text{success}) = \prod_{i=1}^{n} q_i$$

This product is the central design constraint of tool calling. Individually impressive steps compound into mediocre workflows, and the only levers are fewer steps, higher per-step reliability, verification steps that catch and repair errors, or human checkpoints that reset the product. Latency composes differently: sequential calls add, so total time is the sum of model turns and tool executions, while independent parallel calls cost roughly the maximum of the branch times plus one model turn. Token cost also compounds, because tool definitions are resent on every model turn and tool results accumulate in context; a verbose tool result is paid for again on every subsequent turn unless it is summarised or truncated. The application, not the model, owns the loop invariants: step budget, per-tool timeout, argument validation against business rules, authorisation scoped to the user, and idempotency for mutating calls.

**Second worked example (hypothetical).** A five-step workflow — look up account, check eligibility, fetch pricing, create quote, send summary — has per-step model-selection accuracy of 98% and tool execution success of 97%, so $q = 0.98 \times 0.97 = 0.9506$ per step. End-to-end success is $0.9506^5 \approx 0.776$: roughly one workflow in four fails somewhere despite each step looking reliable in isolation. Sensitivity: shortening to three steps raises success to $0.9506^3 \approx 0.859$. Improving selection to 99% and execution to 99.5% gives $q = 0.985$ and $0.985^5 \approx 0.927$ over five steps — better, but still a 7% failure rate that needs a designed recovery path, not an apology string. Token sensitivity: twelve tool definitions averaging 250 tokens add 3,000 input tokens to every model turn; over six turns that is 18,000 tokens of tool-schema overhead per workflow before any user content, which prompt caching or exposing only task-relevant tools can cut sharply.

**Edge cases and failure modes.** Tool results are untrusted input: a web page, ticket, or document returned by a tool can contain instructions aimed at the model, so results must be treated as data, never as commands. A timeout on a mutating tool is ambiguous — the refund may or may not have executed — and blind retry double-pays; idempotency keys and status checks resolve the ambiguity. The model can hallucinate identifiers that pass schema validation but refer to nothing, or to another customer's record if authorisation is checked against the argument rather than the session. Parallel calls that secretly depend on each other, or that mutate shared state, race. Huge tool results — a full table dump — blow the context window and bury the relevant field. Error messages that leak stack traces or internal hostnames teach the model nothing useful and expose internals in logs.

**Decision rules.** Budget steps explicitly, typically 5–10 model turns, and design the exhausted-budget behaviour before launch. Gate mutating tools by blast radius: read-only tools run freely, reversible writes run with logging, irreversible or money-moving actions above a stated threshold require human confirmation. Validate arguments server-side against the authenticated user's permissions, never trusting model-supplied identifiers. Return structured, corrective errors the model can act on, cap retries per tool at two, and truncate or summarise tool results to the fields the next step needs. Expose the smallest tool set that covers the task — selection accuracy falls as similar tools multiply — and evaluate end-to-end task success, not per-call accuracy, since the product rule is what users experience.

### Sources
- [OpenAI function calling guide](https://platform.openai.com/docs/guides/function-calling)
- [Model Context Protocol](https://modelcontextprotocol.io/)

## Cheat sheet
- Model proposes, application validates and executes.
- Tool descriptions and schemas are prompts; write them carefully.
- Structured, corrective error messages enable self-repair.
- Step, time, and cost budgets on every loop.
- Least-privilege credentials per tool; idempotency keys on mutations.
- Approval gates proportional to irreversibility and value.

## Practical checklist
Catalogue tools with owners, permission scopes, and risk tiers before exposing them to a model. Log every proposed call, validation outcome, execution result, and latency, keyed by conversation, so failures can be replayed. Build an evaluation suite of user requests with expected tool sequences, including requests that should trigger no tool at all. Review tool-call logs weekly for selection errors and near-miss arguments; these are the cheapest reliability improvements available.

Start with read-only tools, prove selection accuracy, and only then grant the model the ability to change the world.
