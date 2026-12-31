---
title: 'Front-door routing vs single-agent skill loading in code: intent router evals, context packaging and dynamic tool subsets'
group: Latest — Dec 2026 update
order: 556
---
# Front-door routing vs single-agent skill loading in code: intent router evals, context packaging and dynamic tool subsets

> Agents / orchestration engineering · AI Engineering

## Definition

When an organisation has dozens of departmental agents, users must guess which one to ask — **agent sprawl** as a user-facing failure. Two implementations cure the guessing. A **front-door router** puts one entry point in front of the fleet: classify intent, route to a team-owned specialist, package context across the handoff, enforce per-specialist permissions. A **single agent with dynamic skill/tool loading** collapses the fleet into one loop: no routing decision, but each turn must select the right subset of skills and tools from a growing catalogue inside a finite context budget. This page compares the two in code — router design and routing evals, context packaging, permission scoping versus dynamic tool subsets, skill-trigger precision/recall, and the failure drills each pattern must survive. Orchestration patterns are in multi-agent orchestration (0233), gateway infrastructure in agent gateway/router (0312), handoff mechanics in swarm and handoff patterns (0314), subagent context isolation in subagents and context isolation (0329), skill mechanics in skills, plugins and hooks (0330), and fleet lifecycle in agent registry and lifecycle plane (0494); this page is the head-to-head implementation comparison.

> Evidence note: triggered by a seed post (Patrick Combe, 2026-12-28, https://lnkd.in/p/dnaCQZHC) whose four patterns were image-only; **patterns 1–2 are not reconstructed here**. Exemplars from primary sources: Vercel's V is an **internal** front door routing to 100+ internal specialists (the open-source framework is eve; V itself is not a product), and Sierra's Pinecone is Sierra's **internal agent, not Pinecone the vector-database company**. Slack's "10 times as many agents as employees" line is a **vendor claim** without denominator or methodology, and the adoption/usage figures for V and Pinecone are vendor/employer-reported, unaudited. Hypothetical numbers below are labelled.

## Intuition

A front-door router is a typed function dispatch: `route(request) -> specialist`, with a confusion matrix you can measure, log and regression-test. Its errors are discrete and attributable — this request went to billing, should have gone to data — which makes them fixable one route at a time. A single agent with loaded skills is a giant `switch` the model evaluates in its head every turn: flexible, context-preserving, and its errors are selection errors buried inside a generation — wrong tool, stale skill, two skills half-applied. Neither is "more agentic". The engineering question is which error surface you would rather instrument: a routing decision you can eval offline, or a selection decision you must eval inside the loop. Permissions sharpen the choice: dispatch lets each specialist hold only its own credentials, while the single loop must prove, per turn, that the loaded subset never exceeds what this user, in this channel, may touch.

## How it works / Formal framework

- **Build the router as a cascade, not a single LLM call.** Deterministic rules first (explicit commands, channel bindings, known entity types), then a small classifier or embedding match over capability descriptions, then an LLM router only for the ambiguous residue. Capability descriptions are the routing surface — treat them as code: versioned, reviewed, with negative examples ("not for refunds; that is billing-support"). Overlapping descriptions are the top cause of misroutes, and no router model fixes two specialists claiming the same job.
- **Confidence thresholds with abstain/clarify/fallback.** A router that must always pick will confidently misroute. Below threshold, ask one clarifying question with the top candidates as options; below a lower threshold, fall back to a generalist or human queue. Log the full candidate distribution, not just the winner, so threshold tuning is data-driven. Clarification rate is a cost to budget, not a failure to hide: a 4% clarify rate that halves misroutes is usually a good trade.
- **Routing evals: confusion matrix and per-route attribution.** Build a labelled routing set from real (redacted) requests, including cross-department and unanswerable cases. Report per-specialist precision/recall, the top confusion pairs, clarify rate, and end-to-end task success *conditioned on route* — a route can be "correct" while the specialist still fails, and conflating the two hides where to invest. Regression-test routing on every capability-description change; descriptions are prompts, and prompt changes are releases.
- **Context packaging on handoff: decide what crosses.** Cross: the user's request verbatim, a structured summary, resolved entities, prior tool results the specialist needs, and a scoped permissions token (who asks, which channel, what audience). Do not cross: raw credentials, unrelated conversation history, other tenants' data, or the router's internal reasoning presented as fact. Package as a typed envelope with a schema version, so specialists can reject malformed handoffs loudly instead of improvising. Cross-department questions need a synthesis step that merges specialist answers with provenance per claim, not a concatenated blob.
- **Per-specialist permission scoping (front door) vs dynamic tool subsets (one agent).** Front door: each specialist runs with its own least-privilege tool set and data access; the router checks who is asking and where the answer will be seen before dispatch, so a specialist never shows someone what they could not look up themselves. One agent: enforce allowed-tools per loaded skill inside the loop, subset the tool catalogue per turn by task classification, and run audience checks on output — because the same loop that read a restricted record may be answering in a public channel. Sierra's account of its internal agent Pinecone (not the vector database) names permissions the hardest problem, with three layers: role capability, fine-grained resource scoping, and audience checks on output, stitched across 100+ integrations. That layering is the price of collapse; budget for it explicitly.
- **Skill loading mechanics and their evals.** Progressive disclosure: skill names/descriptions always in context, full instructions loaded on trigger, referenced files loaded on demand — so token budget scales with triggered skills, not catalogue size. Measure trigger precision/recall on a labelled set (skill should have fired / should not have fired), because both failure directions are silent: a skill that never triggers looks like model weakness, and an over-triggering skill taxes every turn's context. Cap simultaneously loaded skills and tools; selection accuracy degrades as the visible catalogue grows, which is the single-agent analogue of misroute rate.
- **Failure drills before launch.** Confident misroute to a plausible wrong specialist; two specialists with overlapping descriptions ping-ponging a request; a skill that never triggers on its canonical phrasing; permission leak through the front door (right specialist, wrong audience); context package dropping the one entity that mattered; router outage — does the door fail closed, fall back to a directory listing, or bypass to specialists directly? Each drill needs a detection signal in logs, not just a fix.

$$ \text{misroute rate} = \frac{\text{requests routed to a specialist that cannot complete them}}{\text{routed requests}} \qquad \text{route precision}_s = \frac{\text{correct routes to } s}{\text{all routes to } s} $$

$$ \text{skill trigger precision} = \frac{\text{correct triggers}}{\text{all triggers}} \qquad \text{trigger recall} = \frac{\text{correct triggers}}{\text{times the skill should have fired}} \qquad \text{context} = \text{system} + \sum \text{loaded skills} + \text{tools} + \text{history} \le \text{budget} $$

## Diagram

```text
User request -> front-door router -> specialist A | specialist B
Router: rules -> classifier -> LLM residue, clarify below threshold
Handoff envelope: request + summary + entities + scoped permissions
Alternative: one agent -> dynamic skill/tool subset per turn
Eval both: misroute rate vs tool-selection error, cost per resolved task
```

## Worked example

Hypothetical (illustrative numbers only): take the same 30-task eval set — 10 single-department, 10 cross-department, 5 permission-sensitive, 5 unanswerable — and run both patterns. Front door: 26/30 resolved, 2 misroutes (both into an overlapping docs pair), 3 clarifying questions, median 1.8 model calls per task; the 2 misroutes are attributable to one confusion pair, fixed by rewriting two capability descriptions and adding negative examples. One agent with skills: 25/30 resolved, 0 misroutes by construction, but 3 tool-selection errors (wrong skill loaded twice, one skill never triggered on its canonical phrasing), median 2.6 model calls, and 1 near-miss where a restricted record was summarised for a channel audience that should not have seen it — caught only by the output audience check. Reading: success is comparable; the error *shapes* differ. Routing errors concentrate and are cheap to fix per pair; selection errors diffuse across the catalogue and need trigger-eval coverage per skill; the permission near-miss is the deciding datum — with regulated data in scope, per-specialist scoping behind a front door is the safer default, and collapse is reserved for the overlapping docs pair where no permission wall exists. Re-run the same 30 tasks after every description/skill change; the eval set, not the architecture debate, is the asset.

## Failure modes

- **Description overlap treated as a model problem:** upgrading the router model while two specialists claim the same capability in near-identical words.
- **Always-pick routing:** no abstain/clarify path, so ambiguity becomes confident misroutes and fluent wrong answers.
- **Untyped handoff context:** free-text summaries that drop entities, permissions or provenance; specialists improvise and errors cannot be attributed.
- **Permission check only at the door:** routing authorised, but the answer posted to an audience that could not have accessed the underlying data.
- **Catalogue growth without trigger evals:** skills added faster than trigger precision/recall coverage; silent never-fire and always-fire skills accumulate.
- **Context budget by hope:** loaded skills + tools + history exceeding budget mid-task, truncating the instructions that mattered.
- **No router-outage behaviour:** the front door becomes a single point of failure with no directory fallback or direct-to-specialist bypass.
- **Comparing patterns on different evals:** front door measured on routing accuracy, one agent on task success — pick one resolved-task metric for both.

## Decision table

| Situation | Implementation call | Why |
|---|---|---|
| Permission/data-class walls between domains | Front-door router, per-specialist scoping | Least privilege by construction, audience checked at dispatch |
| Mostly cross-department tasks, one trust domain | One agent, dynamic skill/tool subsets | No handoff loss; selection errors are the manageable cost |
| Many teams, independent releases | Front door; descriptions versioned as code | Specialists ship without redeploying a monolith |
| Small catalogue, one team | One agent; skip router infrastructure | Routing layer costs more than selection errors |
| Overlapping duplicates dominate misroutes | Merge duplicates first, either pattern after | Ambiguity is an estate bug, not a routing bug |
| Audit needs per-domain attribution | Front door with per-route evals | Confusion matrix localises failure to a route/owner |

## Sources

- Seed trigger: Patrick Combe, 2026-12-28, https://lnkd.in/p/dnaCQZHC — four patterns in an image; patterns 1–2 image-only, not reconstructed here.
- Primary: Vercel, "Introducing eve" (2026-06-17) — internal front door V routing to 100+ internal specialists in Slack; V is internal, eve is the open-source framework. https://vercel.com/blog/introducing-eve
- Primary (vendor claim): Slack, "Solving the Last-Mile Problem for AI Agents Starts with the Conversation" — "10 times as many agents as employees" vendor claim, front-door and identity-aware security framing, V case study. https://slack.com/blog/ai/the-last-mile
- Primary: Sierra, "Evolving Pinecone: The AI Agent Sierra runs on" (2026-12-03) — Sierra's internal agent Pinecone (not Pinecone the vector database); one general agent, permissions in three layers, skills sprawl inside the monolith. https://sierra.ai/blog/evolving-pinecone-the-ai-agent-sierra-runs-on
- Primary: Sierra, "AI-pilling our company: lessons learned" (2026-07-09) — collapsing role agents into one, MCP Gateway inheriting employee access, policy per tool call, audit trail. https://sierra.ai/blog/ai-pilling-our-company-lessons-learned
- Cross-site companions: product decision, https://atharvagondkar.github.io/ai-pm-syllabus/0525-agent-sprawl-as-a-product-decision-front-door-orchestrator-vs-one-agent-with-loaded-skills.html ; interview questions (practice-style), https://atharvagondkar.github.io/ai-interview-questions/0331-design-the-front-door-for-40-specialist-agents-routing-context-handoff-permissions-vs-one-agent.html and https://atharvagondkar.github.io/ai-interview-questions/0330-your-company-has-40-departmental-agents-and-employees-dont-know-which-to-ask-front-door-or-one-agent.html ; system-design treatment (existing, saturated), https://atharvagondkar.github.io/system-design-syllabus/0343-agent-gateway-router-and-ag-ui-agent-to-frontend-event-streaming.html
- Local cross-links: [Multi-agent orchestration](0233-multi-agent-orchestration.html) · [Agent gateway/router](0312-agent-gateway-router-ag-ui-acp-anp-awareness.html) · [Swarm and handoff patterns](0314-swarm-and-handoff-patterns.html) · [Subagents and context isolation](0329-subagents-and-context-isolation.html) · [Skills, plugins and hooks](0330-skills-plugins-and-hooks-in-harnesses.html) · [Agent registry and lifecycle plane](0494-agent-registry-and-lifecycle-plane-ownership-versioning-canary-rollback-retirement.html)
