---
title: 'MCP vs CLI tools in practice: tool-surface design, token/schema cost, sandboxing and when to expose a CLI instead of an MCP server'
group: Latest — Dec 2026 update
order: 531
---

# MCP vs CLI tools in practice: tool-surface design, token/schema cost, sandboxing and when to expose a CLI instead of an MCP server

> L9. MCP deep-dive: protocol, transports, auth & security (2026) · Agent Engineer course

## Definition

MCP versus CLI tools in practice is the engineering version of the trade-off: measure the schema-token cost of every MCP tool against a CLI the model already knows, design the tool surface (few, composable, idempotent tools with structured errors), sandbox CLI execution (filesystem/network allowlists, credential scoping, command allowlist versus free bash), and compare auth/audit models — OAuth-scoped MCP versus ambient CLI credentials. The rule: expose MCP when other hosts or teams must discover and govern the capability; wrap a CLI when it is local, mature and sandboxable. Benchmark one capability both ways on tokens, latency and failure modes before generalising.

> Evidence note: Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled.

## Intuition

The naive comparison is protocol elegance; the real comparison is cost per successful task and blast radius per failure. MCP schemas are paid every session in context tokens and attention; a model that knows git pays near zero to use it, but a shell tool's failure mode is 'ran the wrong command with your credentials'. Engineering discipline converts both into numbers: schema tokens per session, tool-error recovery rate, sandbox escape surface, audit completeness. Progressive disclosure and tool search change the token maths; sandboxing quality changes the security maths. Neither label — MCP or CLI — is safe or cheap by itself.

## How it works / Formal framework

- **Measure schema-token cost.** Count tokens for tool names, descriptions and schemas as loaded per session, times sessions, against task context and success rate. Dozens of tools can crowd out the task; tool search/progressive disclosure loads subsets but adds a retrieval failure mode to evaluate.

- **Design the tool surface.** Few, composable, idempotent tools beat many narrow ones. Structured errors the model can recover from (what failed, what to try, what not to retry) beat stack traces and exit codes. Writes carry idempotency keys whichever transport exposes them.

- **Sandbox CLI execution.** Filesystem and network allowlists, scoped short-lived credentials, command allowlist over free bash where feasible, resource limits and cancellation. The sandbox is the security boundary; prompt instructions not to run dangerous commands are not.

- **Auth and audit differences.** MCP: OAuth-scoped, per-tool permissions, consent, server-side audit — a new trusted component to secure. CLI: mature auth inherited, but ambient credentials broaden reach; audit is command logs that must be captured outside the sandbox to be trustworthy.

- **Failure modes, benchmarked.** MCP fails as server downtime, schema drift, scope misconfiguration. CLI fails as version drift, text-parsing brittleness, injection through arguments. Benchmark the same capability both ways: tokens, latency, recovery rate, audit completeness.

- **Graduation path.** Start CLI-internal, wrap as a typed tool when structure is needed, graduate to MCP when cross-host discovery/governance is real. Each step is justified by audience and risk evidence, not fashion.

$$ \text{cost per success} = \frac{\text{schema tokens} + \text{call tokens} + \text{retries}}{\text{tasks clearing quality floor}} $$

## Diagram

```text
Capability -> benchmark both ways
  CLI: sandbox (allowlists, scoped creds) -> mature tool, text out
  MCP: server (typed tools, OAuth scopes, audit) -> schema tokens/session
  decide on tokens/success, blast radius, discovery need
```

## Worked example

Hypothetical worked example (illustrative only). One capability — querying an internal database — is built both ways. As CLI: the model drives a read-only CLI in a sandbox with network allowlist to the replica and a scoped credential; schema cost near zero, but two eval cases fail on text-parsing of wide result sets. As MCP: a typed query tool with row limits and structured errors; parsing failures vanish, but schemas for the full toolset add a measurable per-session token tax, and the server needs its own on-call. Decision: CLI for internal analyst agents, MCP for the customer-facing agent where row-level scoping and audit are contractual. Invented numbers; benchmarking tokens, recovery and blast radius per capability is the method.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|

| MCP server | Typed, scoped, discoverable, auditable | Schema tokens; server ops/security | Cross-host, regulated, customer-facing |

| CLI in sandbox | Zero schema; mature; fast | Broad surface; parsing; ambient creds | Internal, local, sandboxable |

| Typed wrapper over CLI | Structure without a server | Bespoke; no discovery | Single host needing contracts |

| Function tool in-process | Latency/control; typed | No reuse; you own all | One product, tight coupling |

## Failure modes & traps

- Free bash with ambient credentials and no sandbox, justified by 'the model is careful'.

- Loading every MCP schema every session; context crowding measured only when quality drops.

- Stack traces and exit codes as tool errors the model cannot recover from.

- An MCP server with broad scopes recreating the CLI blast radius plus server risk.

- Deciding by protocol fashion instead of a both-ways benchmark.

## Interview follow-ups

**1. How do you cut schema-token cost?**

Fewer composable tools, progressive disclosure/tool search, per-task toolsets; measure tokens per successful task.

**2. What makes CLI execution safe enough?**

Sandbox with filesystem/network allowlists, scoped short-lived credentials, command allowlist, external audit capture.

**3. When does a CLI capability graduate to MCP?**

Cross-host discovery, customer-facing/regulated use, scoped-permission and consent requirements.

**4. MCP or CLI for git?**

Usually CLI in a sandbox internally — model knows it, mature auth; MCP when other hosts need governed repo actions.

**5. How do structured errors change recovery?**

Model can retry correctly or escalate instead of guessing; measure recovery rate in evals both ways.

## Mastery check

- Benchmark one capability MCP-vs-CLI on tokens, latency, recovery, audit.

- Write the sandbox policy and test an escape attempt.

- Redesign a bloated toolset into few composable idempotent tools.

- State graduation triggers from CLI to MCP with evidence thresholds.

## Sources

- Seed post, Hossein Hashemi, 2026-12-28 — https://lnkd.in/p/dBBcBPmF (exact wording unverified in public search; FDE/business-value framing is the poster's, not the course's)

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md
