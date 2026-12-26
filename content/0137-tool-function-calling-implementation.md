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
