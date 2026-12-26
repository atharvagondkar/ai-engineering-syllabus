---
title: MCP tools vs resources vs prompts: choosing the primitive
group: Latest — Dec 2026 update
order: 290
---
# MCP tools vs resources vs prompts: choosing the primitive

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
MCP servers expose three primitives with different controllers. Tools are model-invoked actions: the model decides to call them with arguments, and they may have side effects. Resources are application-controlled context data: the host or user selects them (files, database records, documents) and their content enters context. Prompts are user-invoked templates: named, parameterised workflows the user explicitly triggers, such as slash commands. Choosing correctly determines who is in control, what needs approval, and how discovery works.

## Intuition
Tools are hands, resources are eyes, prompts are recipes the user asks for by name. If the model should decide when to act, it is a tool. If the application should decide what the model sees, it is a resource. If the user should deliberately start a known workflow, it is a prompt. Blurring these — hiding actions inside resources, or forcing users to prompt-engineer what should be a button — creates both security holes and bad UX.

## How it works
Discovery and execution differ per primitive: `tools/list` then `tools/call` with JSON-Schema-validated arguments; `resources/list` (and templates with URI patterns) then `resources/read` returning contents with MIME types, plus subscriptions for change notifications; `prompts/list` then `prompts/get` returning templated messages with arguments the user supplies. Design guidance: tools for actions and computations the model orchestrates (search, create ticket, run query), each with clear name, description, input/output schema and annotations (read-only, destructive, idempotent hints) that hosts use for approval UX. Resources for data the app/user curates into context (a file, a schema, a dashboard snapshot) identified by URI, where inclusion is a deliberate act and content is data, not instruction. Prompts for repeatable user workflows (review this PR, summarise for executives) where the template encodes expertise and the user provides parameters. The same dataset can legitimately appear all three ways: a resource exposing the sales schema, a tool querying sales data with filters the model chooses, and a prompt template for the weekly sales report the user triggers. Security follows control: tools need authorisation and approval by risk; resources need access control on read and care that content is untrusted; prompts need argument validation since templates may embed user input into instructions.

```
who decides?  model -> tool | application/user selects data -> resource
              user triggers workflow -> prompt
side effects? yes -> tool (with gates) | no, context only -> resource
```

Hosts surface these differently: tools appear to the model, resources appear in pickers/@-mentions, prompts appear as commands — mismatched primitives feel broken in every host.

## Diagram

```text
  MCP primitives -- who controls what:
  tools:     model-controlled actions (tools/list, tools/call)
  resources: app-controlled data (resources/list, resources/read)
  prompts:   user-controlled templates (prompts/list, prompts/get)
  choose: side effect -> tool; readable context -> resource;
  reusable workflow the user invokes -> prompt
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a support-operations MCP server. First design exposes everything as tools, including `get_policy_doc`, so the model sometimes forgets to fetch policy and hallucinates refund rules. Redesign: policy documents become resources the host pins into context for refund conversations (application-controlled, always present); `search_tickets` and `issue_refund` remain tools, the latter destructive-annotated and approval-gated; `draft_apology` becomes a user-invoked prompt template encoding tone and required elements, triggered by agents explicitly. Hallucinated policy drops because the document is reliably in context; refund safety improves because the action primitive carries the gate; agents stop copy-pasting prompt text. The exercise of exposing one dataset all three ways and justifying each is the fastest way to internalise the distinction.

Governance differs by primitive and should be explicit in reviews: new tools get security review proportional to side effects, new resources get data-access review, new prompts get content review. Usage analytics per primitive reveal design mistakes — a resource nobody selects, a tool the model never calls, a prompt users trigger constantly that should perhaps be automated — and feed the next design iteration.

## Comparisons & trade-offs
| Primitive | Controlled by | Discovery/execution | Side effects | Example |
|---|---|---|---|---|
| Tool | Model | tools/list, tools/call | Possible; gate by risk | Create issue, run query |
| Resource | Application/user | resources/list, resources/read | None; context data | File, schema, record by URI |
| Prompt | User | prompts/list, prompts/get | None directly; template | Slash-command workflow |

## Failure modes & traps
Exposing side-effecting actions as resources to dodge approval UX. Making reference data a tool the model may or may not call when it must always be in context. Prompts that secretly execute actions instead of returning templates. Tool descriptions written as marketing instead of precise contracts, degrading model selection. Resources returning instructions that hosts inject as system-level guidance — resource content is untrusted data. Giant resource lists without templates/search, overwhelming pickers and context.

## Interview follow-ups
**Q: Tool or resource for database schema?** A: Resource: application-controlled context the model should reliably see; querying data itself is a tool the model invokes with arguments.
**Q: Why do prompts exist if users can type?** A: They package expert workflows as discoverable, parameterised commands with consistent structure, invoked deliberately by users.
**Q: Who approves what?** A: Host policy gates tool calls by risk/annotation; resource reads need access control; prompt invocation is itself user consent to the workflow.
**Q: Can one capability be all three?** A: Yes — schema as resource, query as tool, report template as prompt; each serves a different controller.
**Q: What breaks when primitives are mischosen?** A: Security gates bypassed, unreliable context, poor UX in hosts that surface each primitive differently.

## Cheat sheet
- Model decides → tool; app/user selects data → resource; user triggers workflow → prompt.
- Tools: schema, annotations, approval by risk. Resources: URI, MIME, access control.
- Prompts: named templates with user-supplied arguments, returned as messages.
- Resource/tool content is untrusted data, never instructions.
- Design for how hosts surface each primitive: model, picker, command menu.
