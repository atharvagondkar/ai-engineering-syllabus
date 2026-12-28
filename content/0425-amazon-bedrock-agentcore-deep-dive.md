---
title: Amazon Bedrock + AgentCore deep-dive
group: Latest — Dec 2026 update
order: 425
---
# Amazon Bedrock + AgentCore deep-dive

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Amazon Bedrock is AWS's managed model service: a catalogue of foundation models (Anthropic Claude, Amazon Nova, Meta Llama, Mistral and others) behind one API, with provisioned throughput, guardrails, knowledge bases, and fine-tuning options. Amazon Bedrock AgentCore is the companion agent platform: managed infrastructure for running agents in production, comprising Harness (a managed agent loop you define and invoke), Runtime (serverless execution for your own agent code), Memory (short- and long-term agent memory), Gateway (turning APIs and Lambda functions into MCP tools), Identity (agent authentication to downstream services), Policy (Cedar-based guardrails on tool use), Observability, Evaluations, and built-in Browser and Code Interpreter tools. Bedrock answers "which model, called how"; AgentCore answers "where does my agent loop run, with what memory, tools, identity, and controls".

## Intuition

Building an agent demo takes an afternoon; running one for a year means session isolation, scaling long-running tool calls, remembering users across sessions, proving which tool was called under whose authority, and evaluating quality continuously. AgentCore is AWS productising that undifferentiated layer. The mental model is a managed operating system for agents: your framework code (LangGraph, Strands, CrewAI, custom) runs in Runtime, reaches tools through Gateway, authenticates as itself via Identity, and is fenced by Policy — while Bedrock supplies the model calls underneath.

## How it works / Formal theory

AgentCore Runtime executes agent code in isolated microVM-style sessions, supporting long-running asynchronous work beyond typical function timeouts, with sessions that persist state across invocations. Memory provides short-term conversational context and long-term extracted facts/preferences with namespaced storage per user/agent. Gateway converts OpenAPI specs and Lambda functions into MCP-compatible tools with semantic tool selection, so agents discover tools rather than hard-coding hundreds of schemas into context. Identity issues and manages credentials for agents to call downstream services (OAuth flows, API keys in a vault), separating the agent's identity from the end user's. Policy uses Cedar, AWS's authorisation language, to express deterministic rules — for example "refund tool allowed only under $500 and only for the order owner" — evaluated outside the model, so prompt injection cannot talk its way past them. Observability emits OpenTelemetry traces of model/tool steps; Evaluations scores agent behaviour with built-in and custom evaluators, online on sampled traffic or offline on datasets. A2A (Agent-to-Agent) and MCP protocol support let AgentCore agents interoperate with external agents and tool servers.

```text
agent request -> Runtime session (isolated, stateful)
  loop: model call (Bedrock) -> tool intent
        -> Policy check (Cedar): allow / deny / require approval
        -> Gateway -> MCP tool -> Lambda / API (Identity credentials)
        -> observation -> Memory update -> next step
  trace (OTel) + evaluation score emitted per session
cost = model tokens + Runtime consumption + Gateway/tool calls + Memory storage/ops
```

Design decisions that matter: session granularity (per user, per task), memory retention and consent, which tools need Policy gates versus free use, and evaluation thresholds that block promotion of a new agent version.

## Diagram

```text
+--------------------------------------------------------------------+
| Amazon Bedrock + AgentCore deep-dive                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Bedrock = models; AgentCore = agent runtime (Runtime, Memory,   |
| Gateway, Identity, Policy, Observability,...                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Gateway: APIs/Lambda -> MCP tools with semantic selection       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Identity separates agent credentials from user credentials      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Memory: short-term session context + long-term extracted facts  |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a returns-processing agent for a retailer. The agent runs on AgentCore Runtime; Gateway exposes order lookup (REST API), refund issuance (Lambda), and carrier label creation as MCP tools. Policy rules in Cedar allow refunds up to a hypothetical $200 autonomously, require human approval above that, and forbid refunding an order whose owner differs from the authenticated user. Memory stores each customer's preferred refund method across sessions. Identity gives the agent its own credentials to the order system, scoped read-only except the refund endpoint. Evaluations run on 5% of live sessions plus a 300-case golden set in CI; a prompt change that drops task success from 91% to 87% on the golden set blocks deployment. In this hypothetical, median resolution time falls from 9 minutes (human queue) to 70 seconds, with 18% of cases escalated by policy or low confidence — the escalation path, not the happy path, is what makes the system deployable.

## Comparisons & trade-offs

| Dimension | Bedrock + AgentCore | Self-built on EKS/Lambda | Other clouds' agent platforms |
|---|---|---|---|
| Model access | Bedrock catalogue, one API, provisioned throughput | Any endpoint you wire up | Gemini/Foundry catalogues respectively |
| Agent runtime | Managed sessions, long-running | You build isolation, scaling, state | Agent Runtime (Google), hosted agents (Microsoft) |
| Tools | Gateway to MCP, semantic selection | Hand-rolled tool registry | MCP/A2A support varies |
| Guardrails | Cedar Policy outside the model | Custom middleware | Platform policy engines |
| Lock-in | AWS identity, memory, policy formats | Lowest | Equivalent lock-in to that cloud |
| Best when | AWS estate, need production controls fast | Unique runtime needs, multi-cloud | Estate already on that cloud |

## Failure modes & traps

- **Policy as prompt text**: telling the model "never refund over $200" is advisory; Cedar rules evaluated outside the model are enforcement. Confusing the two is the classic breach.
- **Memory without consent/retention**: long-term memory storing sensitive facts indefinitely creates privacy and deletion obligations.
- **Tool sprawl in context**: exposing 200 tools degrades selection accuracy; Gateway semantic search and per-task tool subsets help.
- **Identity conflation**: agent acting with the end user's full credentials, or all agents sharing one powerful identity.
- **No evaluation gate**: agent version promoted on demo feel; regressions reach customers before dashboards notice.
- **Session cost blindness**: long-running sessions and memory operations billed per use; idle sessions and verbose traces add up.

## Interview follow-ups

**Q1. Bedrock versus AgentCore — what does each do?** Bedrock is model access and model-level features (guardrails, knowledge bases, provisioned throughput). AgentCore is the agent runtime layer: execution, memory, tools via Gateway, identity, policy, observability, evaluations.

**Q2. Why put policy in Cedar instead of the system prompt?** Deterministic enforcement outside the model cannot be prompt-injected; it is auditable, versioned, and testable like code.

**Q3. How does Gateway help tool use at scale?** It converts APIs/Lambda into MCP tools and offers semantic tool selection, so the agent retrieves relevant tools instead of carrying every schema in context.

**Q4. How do you evaluate an AgentCore agent before launch?** Golden dataset offline in CI with task-success and tool-correctness scores, shadow/online evaluation on sampled traffic, and promotion gates tied to thresholds.

**Q5. What are the lock-in and exit considerations?** Agent code and MCP tools are portable; Memory contents, Cedar policies, and Identity wiring are AWS-specific. Keep prompts, evals, and tool contracts in your repo as the portable assets.

## Deep dive — derivations, edge cases and decision rules

### Session cost and tool-call budget, derived

On AgentCore, the unit of isolation is the session (Runtime microVM), and the unit of cost is active session time plus model tokens plus tool invocations. A session making $m$ model calls with input/output tokens $(x_i,y_i)$ and $t$ tool calls costs the sum of token charges, runtime duration (including idle waiting on tools or humans, depending on billing of active versus idle time), memory operations and gateway requests. The design lever is context growth: if each turn appends $s$ tokens of history and the full history is resent, input tokens over $m$ turns grow quadratically, $\sum_{i=1}^{m} i s \approx s m^2/2$, so summarisation or Memory-based recall that caps resent context at $S_{cap}$ converts quadratic cost into linear.

$$C_{session}=\sum_{i=1}^{m}(p_{in}x_i+p_{out}y_i)+p_{rt}T_{active}+t\,p_{gw},\qquad x_i\approx \min(i s,\,S_{cap})$$

Policy evaluation (Cedar via Policy) and evaluations add a second budget: sampling fraction $f$ of sessions for online evaluation costs $f$ times judge-model spend, and its detection power for a regression of size $\delta$ in success rate scales with $\sqrt{fN}$ sessions — halving $f$ does not halve protection, it multiplies the standard error by $\sqrt{2}$.

### Second hypothetical (distinct from the worked example)

Hypothetical: a procurement agent runs 20,000 sessions/day, averaging $m=14$ model calls, 6k input and 400 output tokens per call uncapped. Input volume is $20{,}000\times14\times6{,}000=1.68$B tokens/day; capping resent context with Memory summaries at an effective 3k input tokens halves that to 0.84B, dwarfing runtime and gateway charges at any plausible token price. Sensitivity: if sessions lengthen to $m=30$ (multi-day approvals), uncapped quadratic growth makes input tokens per session roughly $4.6\times$ the $m=14$ case while capped growth is only $2.1\times$ — context discipline matters more as agents get more autonomous. If instead tool latency dominates and sessions idle-wait on enterprise APIs, runtime duration and timeout configuration become the cost and reliability lever, and asynchronous invocation with callbacks beats holding sessions open.

### Edge cases and failure modes

Identity is the sharp edge: the Runtime execution role is reachable by code in the session, so an over-broad role turns prompt injection into AWS API access; scope it to the minimum and let Identity's token vault broker third-party OAuth so refresh tokens never enter context. Gateway targets aggregate many tools behind one endpoint — a single gateway role shared across sensitive and benign targets caps nothing, so split gateways by sensitivity and put Cedar policy in front of consequential tools. Memory extraction can persist facts the user never consented to retain, and long-term records may not expire by default; set retention, namespace by actor, and provide deletion. Session isolation cuts both ways: state kept only in the microVM dies with it, so anything needed after resume belongs in Memory or your own store. Finally, Harness (managed loop) versus Runtime (bring your own code) is a control trade-off — verify current component names, regions and limits in the docs before committing, as this surface changes quickly.

### Decision rules

- If $m$ routinely exceeds ~10 turns, then cap resent context via summarisation/Memory and measure token cost per resolved session, not per call.
- If a tool can move money, delete data or message customers, then gate it with policy (Cedar) plus human approval above a stated threshold; prompt instructions alone are not a control.
- If evaluation sampling $fN$ gives a standard error larger than the regression you must catch, then raise $f$ or run a fixed golden set in CI before deploy.
- If the agent needs custom orchestration, protocols or dependencies, then choose Runtime; if a managed loop with declared tools suffices, then Harness reduces code you operate.

### Sources

- [AWS — Amazon Bedrock AgentCore overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [AWS — Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)

## Cheat sheet

- Bedrock = models; AgentCore = agent runtime (Runtime, Memory, Gateway, Identity, Policy, Observability, Evaluations, Browser, Code Interpreter).
- Gateway: APIs/Lambda → MCP tools with semantic selection. Policy: Cedar rules enforced outside the model.
- Identity separates agent credentials from user credentials; scope both minimally.
- Memory: short-term session context + long-term extracted facts; set retention and consent.
- MCP for tools, A2A for agent-to-agent interoperability.
- Gate deployments on evaluation scores, not demos; trace everything with OpenTelemetry.

## Primary sources & fact-check

Fact-check (2026-12-26): AWS now also lists a managed Harness (managed agent loop) alongside Runtime/Memory/Gateway/Identity; Runtime is the bring-your-own-code path, Harness is the define-and-invoke path. Verify region/service availability before committing a design.

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
