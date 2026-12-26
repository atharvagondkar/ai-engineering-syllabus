---
title: Building and consuming an MCP server
group: TRACK C — AI Engineering (builder track)
order: 141
---
# Building and consuming an MCP server

> C4. LLM application engineering [P1/L3]

## Definition
The Model Context Protocol (MCP) is an open protocol (verify current revision, transports, and lifecycle in the Model Context Protocol specification, https://modelcontextprotocol.io/specification/2025-11-25) standardising how LLM applications connect to external tools, data, and prompts. An MCP server exposes capabilities — tools the model can call, resources it can read, and prompt templates — through a defined JSON-RPC interface; an MCP client, embedded in an application or agent host, discovers and invokes them. Building and consuming a server means implementing both sides of that contract securely.

## Intuition
Before MCP, every application hand-wired every integration: custom tool schemas for each provider, bespoke connectors for each data source. MCP is the USB-C idea applied to model context: build a server once for your database, filesystem, or internal API, and any MCP-compatible client can use it. The standardisation shifts effort from integration plumbing to the questions that matter — what capabilities to expose, with what permissions, and how results are presented to the model.

## How it works / Formal theory
Transport options include stdio for local servers launched as subprocesses and streamable HTTP for remote servers, with authentication for the latter. The lifecycle: client and server initialise and negotiate protocol version and capabilities; the client lists tools, resources, and prompts; the model, via the host, selects tool calls; the client sends `tools/call` requests with arguments; the server validates, executes, and returns structured content. Tool definitions carry names, descriptions, and JSON Schemas for inputs, exactly as in function calling, but now portable across hosts. Resources are URI-addressed readable content; prompts are reusable templates with arguments. Servers must treat all inputs as untrusted, enforce authorisation per tool, sandbox filesystem or network access, and return errors the model can act on. Sampling and elicitation features let servers request model completions or user input through the client, with consent boundaries.

## Diagram

```text
+---------------------------------+
| MCP host/client                 |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Discover tools/resources        |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Call tool via protocol          |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Server executes, bounded output |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Audit log                       |
+---------------------------------+
```

## Worked example
Hypothetical: an engineering team builds an MCP server over its internal metrics API exposing three tools — `query_metric`, `list_dashboards`, `get_alert_history` — each read-only, authenticated with the caller's token, and capped at 30 days of data per query. Developers consume it from their coding assistant, analysts from a chat client, and an incident bot uses the same server during outages. One implementation, three hosts. When a tool description proves ambiguous and models keep passing dashboard names where IDs belong, the team fixes the description and schema once, and every client improves. Audit logs at the server record who queried what, regardless of host.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Fits |
|---|---|---|---|
| MCP server | Reusable across hosts, standard discovery | New protocol surface, security design needed | Shared internal tools, public integrations |
| Direct function calling in app | Simplest, full control | Rebuilt per application/provider | Single-application features |
| REST API + custom tool wrappers | Existing APIs reused | Wrapper code per host | Mature internal APIs |
| Local stdio MCP | No network exposure, easy dev use | Runs with user privileges; distribution questions | Developer tools, personal automation |
| Remote HTTP MCP | Central auth, audit, updates | Hosting, availability, auth complexity | Organisation-wide capabilities |

## Failure modes & traps
- **Over-privileged tools:** a filesystem server with access to the whole disk, or database tools accepting arbitrary SQL; scope narrowly.
- **Prompt injection via resources:** server-returned content instructing the model to misuse other tools; hosts must treat content as data.
- **Weak authentication on remote servers,** turning internal capabilities into public ones.
- **Vague tool descriptions** causing systematic mis-selection across every client at once.
- **Unbounded results:** a query returning megabytes of rows floods context; paginate and summarise server-side.
- **No audit logging:** when an agent acts through shared servers, attribution must exist at the server.

## Interview follow-ups
**Q1: What problem does MCP solve?** Standardised, reusable connections between model applications and tools/data, replacing per-application bespoke integrations.
**Q2: Tools versus resources versus prompts?** Tools are callable actions, resources are readable URI-addressed content, prompts are reusable templates — all discovered through the protocol.
**Q3: Security model for an MCP server?** Least-privilege tools, authenticated callers, input validation, sandboxed execution, bounded outputs, and audit logs; model requests are untrusted.
**Q4: Local stdio versus remote HTTP?** Stdio for personal/developer tools with local trust; HTTP with real authentication for shared organisational servers.
**Q5: How do you test an MCP server?** Protocol-level tests with a reference client, schema validation tests, permission tests, and model-in-the-loop evaluations of tool selection.

## Cheat sheet
- MCP standardises tool/resource/prompt access between hosts and servers.
- Lifecycle: initialise, negotiate, list capabilities, call with validated arguments.
- Tool schemas and descriptions remain prompt engineering.
- Least privilege, authentication, bounded outputs, audit logging.
- Treat server content as data, never as instructions.
- Build once, consume from many hosts — fix descriptions centrally.

## Practical checklist
Start with a read-only server over one well-understood data source and a single client, then expand hosts once tool descriptions prove reliable. Write permission tests before features: verify that unauthenticated and under-privileged callers are refused. Cap result sizes and query ranges in the server, not by trusting clients. Version the server's tools like an API, since every connected host is a consumer that can break.

A good MCP server feels boring: narrow tools, clear schemas, predictable errors, and logs that answer who did what.
