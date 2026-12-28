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

## Deep dive — derivations, edge cases and decision rules

MCP separates capability discovery from invocation. During initialisation client and server exchange protocol versions and capability flags; only negotiated features may be used. For a tool $t$ with JSON Schema $S_t$, a call is admissible only when arguments $a$ validate against $S_t$, the authenticated principal $u$ holds permission $P(u,t)$, and output size is bounded by $B_t$. Formally, execution is a guarded transition rather than direct function access:

$$\mathrm{call}(u,t,a)=\mathrm{exec}_t(a)\ \text{iff}\ a\models S_t \land P(u,t) \land |\mathrm{out}|\le B_t,\ \text{else error}$$

The guard matters because the model, not a trusted programmer, chooses $t$ and synthesises $a$ from possibly poisoned context. Descriptions therefore affect selection probability, while schemas constrain argument shape; neither provides authorisation. Resources differ: a URI identifies readable state, so freshness, access control and MIME type belong in metadata. Prompts are templates, not privileged instructions, and arguments interpolated into them remain untrusted. For remote HTTP, OAuth-style bearer validation, audience checking and per-tool scopes should occur server-side on every request, never inferred from a client's claimed identity. Stdio removes network exposure but inherits the launching user's filesystem and environment, so its trust boundary is the local account.

**Second worked example (hypothetical).** A metrics server receives 20,000 calls/day. Unbounded `query_metric` returns a median 4,000 tokens and a p95 of 60,000 tokens; assume mean 9,000. Daily tool-output volume is $20{,}000\times9{,}000=180$ million tokens. Capping rows and aggregating server-side to mean 900 tokens reduces this to 18 million, a 90% saving, before model pricing. Sensitivity: if only 30% of calls hit the cap and the rest stay at 4,000, the new mean is $0.3(900)+0.7(4{,}000)=3{,}070$, still a 66% reduction from 9,000. If pagination causes models to make three calls instead of one for 20% of tasks, effective calls rise by 40% on that subset, i.e. 8% overall; volume becomes $18\times1.08=19.44$ million, so the cap still wins. The design target is therefore not minimal output, but bounded output with continuation tokens when completeness matters.

Edge cases include version skew where a host supports tools but not elicitation; tool-list changes mid-session requiring `list_changed` handling; duplicate tool names from multiple servers needing namespacing; cancellation of a long query whose database work continues; and structured output that validates syntactically yet contains instructions. Sampling reverses the usual direction and can leak server data into a model or create cost without user consent. A server returning errors as ordinary text may cause the model to treat failure as evidence, whereas protocol errors and tool errors need distinct handling. Timeouts must propagate so orphaned subprocesses and HTTP requests do not accumulate.

Decision rules: expose read-only tools first; split write tools by reversibility and require confirmation for irreversible actions. Reject any tool accepting raw SQL, shell, arbitrary paths or URLs unless a sandbox and allowlist make its reachable set enumerable. Cap output at, say, 2,000–8,000 tokens by default and paginate beyond that. Add a tool only when its description can state when not to use it; if two tools overlap, merge or rename before adding routing prompts. Choose stdio for single-user local data, HTTP when central audit, revocation or shared state matters. Test negative permissions, schema fuzzing, cancellation and poisoned resource content in CI; a happy-path reference-client demo is insufficient.

Operationally, treat tool definitions as versioned API contracts: renaming a tool, tightening a schema or changing error semantics can break every host simultaneously, so publish changelogs, keep deprecated aliases briefly, and run contract tests against representative clients. Observability should record tool name, caller, latency, result size and error class, but not raw arguments containing secrets or personal data. For consuming servers, the host needs its own policy layer: allowlist servers, pin versions or checksums for local executables, display write actions for approval, and isolate servers so one compromised integration cannot invoke another's tools with elevated context. Capability negotiation also shapes fallback behaviour; if a server lacks structured output, the client may parse text, but that weaker path should be labelled and tested rather than silently assumed equivalent. Finally, measure tool-selection accuracy and argument-error rate per tool after launch. A tool that models choose incorrectly in more than a few percent of eligible tasks needs a sharper description, narrower scope or removal, because additional prompt instructions in every host are a sign the server contract itself is unclear.

### Sources
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification/2025-11-25)
- [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification)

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
