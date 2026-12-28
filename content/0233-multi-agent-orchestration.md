---
title: Multi-agent orchestration
group: Latest — Dec 2026 update
order: 233
---
# Multi-agent orchestration

> L1. Agent runtime & harness engineering (2026)

## Definition

Multi-agent orchestration coordinates several model-driven workers — subagents, specialists, critics — under some control structure: an orchestrator that decomposes and delegates, a handoff chain where control passes between specialists, or a debate/voting panel. Each worker typically has its own context window, system prompt, and tool subset. The point is context isolation and parallelism, not anthropomorphism: separate windows mean one worker's 80k tokens of search results do not pollute another's reasoning.

## Intuition

A single agent doing research, analysis, and writing in one window ends up with a transcript where raw web pages crowd out the actual argument. Splitting the work gives each stage a clean desk: researchers return distilled findings, the writer sees only findings and outline. The price is coordination: every handoff loses nuance, every extra agent multiplies token spend, and someone — orchestrator or human — must reconcile contradictory outputs. Multi-agent is a context-management and parallelism technique with a coordination tax, and the tax is often larger than the benefit for small tasks.

## How it works / Formal theory

Patterns: (1) Orchestrator–workers: a lead model plans, spawns workers with scoped briefs, synthesises results. Anthropic's research system uses this shape and reported large quality gains over single-agent at roughly 15× token cost. (2) Handoffs (OpenAI Swarm/Agents SDK style): agents transfer control to each other with shared history; good for triage → specialist flows. (3) Critic/reviewer: a second agent checks the first's output against a rubric; works when checking is easier than generating. (4) Speculative execution: run two approaches in parallel, keep the first that verifies. (5) Debate: agents argue opposing positions before a judge decides; expensive, helps mainly on judgement calls with no ground truth.

Coordination cost arithmetic: if each of n workers returns a summary the orchestrator must read, synthesis input grows linearly in n, and total tokens ≈ sum of worker contexts + orchestrator context. The dependency wall is the hard limit: if step B needs step A's exact output, parallelism buys nothing and adds handoff loss. Amdahl's law applies — with 60% of work parallelisable across 4 workers, speedup caps at 1 / (0.4 + 0.6/4) ≈ 1.8×, while token cost roughly quadruples on the parallel portion.

```
brief(worker) = {goal, scope boundaries, output format, token budget, tools}
result(worker) = {findings[], citations[], confidence, open_questions[]}
orchestrator: decompose -> spawn parallel -> synthesise -> verify coverage
```

Brief quality decides outcomes. A worker told "research competitors" returns an essay; a worker told "for each of these 5 competitors, return pricing tiers and one differentiator, table format, cite sources, max 600 words" returns something synthesisable. Output contracts matter as much as tool contracts.

## Diagram

```text
  multi-agent patterns:
  orchestrator-workers:  [lead] -> [w1][w2][w3] -> merge
  pipeline:              [research] -> [draft] -> [critique] -> out
  debate:                [agent A] <--> [agent B] -> [judge]
  cost warning: every extra agent = extra context, tokens, failure
  modes; add agents only when parallelism/specialisation pays
```

## Worked example

Hypothetical: a due-diligence memo on a target company. Single agent: 25 searches, window fills with filings, final memo misses the debt maturity detail buried at token 90k. Multi-agent: orchestrator decomposes into financials, market, legal/regulatory, and product workers, each with scoped tools and a 700-word findings contract. Workers run in parallel: wall-clock 6 minutes instead of 18. Token spend: workers 4 × 45k = 180k, synthesis 30k, total 210k vs single-agent 110k — about 1.9× cost for 3× speed and cleaner synthesis context. A critic agent then checks every numeric claim in the draft against worker citations; it catches 2 unsupported figures, which are removed. Net: costlier, faster, and — because the critic had citations to check against — more trustworthy.

## Comparisons & trade-offs

| Pattern | Strength | Cost profile | Failure signature |
|---|---|---|---|
| Single agent + tools | Coherent, cheapest, debuggable | 1× tokens | Context rot on long tasks |
| Orchestrator–workers | Parallel, context isolation | 2–15× tokens | Bad decomposition, duplicated work |
| Handoff chain | Specialist prompts/tools per stage | ~1.2×, sequential | Context loss at each transfer |
| Critic/reviewer | Catches checkable errors | +30–100% | Critic rubber-stamps or nitpicks |
| Voting/debate panel | Judgement reliability | k× tokens | Correlated opinions, judge bias |
| Speculative parallel | Latency on uncertain paths | 2×, half discarded | Verification step is the bottleneck |

## Failure modes & traps

- Multi-agent as theatre: five agents with overlapping briefs producing five versions of the same summary. If you cannot state each worker's disjoint scope, use one agent.
- Telephone-game handoffs: summaries of summaries, with caveats and numbers degrading each hop. Pass structured findings with citations, not prose.
- Orchestrator bottleneck: workers finish, but synthesis over 4 × 3,000-word returns exceeds the orchestrator's effective attention. Cap return size in the brief.
- Shared mutable state: workers writing to the same files/database without isolation. Give each worker its own workspace; merge deliberately.
- Runaway spawning: workers spawn workers, cost explodes. Cap depth (usually 1–2) and total agents per run, with a global token budget.
- No verification of synthesis: orchestrator invents connective claims none of the workers made. Critic checks draft claims against worker outputs.

## Interview follow-ups

**Q1. When does multi-agent beat a single agent with a bigger window?** When sub-tasks are independent (parallelism), when raw intermediate material would pollute synthesis (isolation), or when stages need different tools/permissions. Not when the task is sequential and small.

**Q2. How do you budget a multi-agent run?** Per-worker token caps in the brief, a global run budget enforced by the harness, max spawn depth, and cost-per-successful-task tracked in evals — multi-agent must justify its multiplier.

**Q3. Handoffs vs orchestrator–workers?** Handoffs suit sequential specialisation (triage → billing → technical) with shared history; orchestrator–workers suit parallel decomposition with isolated contexts and a synthesis step.

**Q4. How do you stop workers duplicating each other?** Disjoint scopes in briefs, explicit "do not cover X, another worker owns it", and an orchestrator coverage check before synthesis.

**Q5. Does a critic agent actually help?** When it checks against external evidence — citations, tests, rubrics with concrete criteria. A critic grading prose quality with the same model mostly adds cost and sycophancy.

## Deep dive — derivations, edge cases and decision rules

Multi-agent design is justified only when parallelism or context isolation buys more than coordination destroys. Suppose a task decomposes into $k$ subtasks with worker times $t_i$, an orchestrator spends $t_o$ planning and synthesising, and communication adds overhead proportional to returned material. Idealised wall-clock is

$$T_{\text{multi}} \approx t_o + \max_i t_i + t_{\text{synth}}, \qquad C_{\text{multi}} \approx C_o + \sum_i C_i + C_{\text{synth}}$$

so latency follows the slowest worker while cost follows the sum. That asymmetry is the whole trade. Breadth-first research, independent document review and parallel hypothesis testing fit because subtasks genuinely separate. Tightly coupled design work fits poorly because each worker needs the others' evolving decisions, and the orchestrator becomes a lossy message bus. Context isolation is the second benefit: workers burn tokens exploring dead ends that never pollute the synthesis context, provided their returns are compressed findings with evidence rather than raw transcripts.

Decomposition quality caps everything downstream. Overlapping briefs duplicate spend and create contradictory returns that synthesis must adjudicate without ground truth. Gaps leave the final answer confidently incomplete. A critic helps only when checking is cheaper or more reliable than generating, as with numeric claims against citations, code against tests, or drafts against a rubric. Voting helps when errors are independent; agents sharing a model, prompt and retrieved sources often err together, so unanimity can signal correlation rather than truth.

Imagine a hypothetical market-entry analysis split into five workers, each taking 7 to 13 minutes and spending $\$1.90$ in model costs, with orchestration and synthesis adding 4 minutes and $\$1.40$. Wall-clock lands near $4+13=17$ minutes if synthesis is included in the four, while total spend is $5(1.90)+1.40=\$10.90$. A single agent might take 44 minutes and cost $\$4.60$. Sensitivity check: if one worker stalls to 26 minutes awaiting slow sources, multi-agent latency rises to about 30 minutes and the speed advantage halves, while cost stays fixed. If worker briefs overlap by 30%, effective unique coverage resembles three and a half workers, yet the invoice still charges for five. Timeouts, partial-return contracts and deduplication of sources therefore matter as much as the headline architecture.

Failure signatures are distinctive. Orchestrators spawn workers for trivial queries because delegation looks diligent. Workers optimise their local brief and contradict global constraints nobody repeated. Handoffs summarise away caveats, so uncertainty evaporates at each hop. Shared files or databases invite write conflicts. A charismatic synthesiser invents connective claims no worker supported. Costs explode through recursive spawning when workers delegate without depth or budget caps inherited from the parent.

Decide with explicit thresholds. If subtasks cannot be stated as disjoint briefs with separate evidence sources, then use a single agent with tools. If expected token cost exceeds three times the single-agent baseline, then require a named latency or quality benefit measured on representative tasks. If worker returns exceed roughly 1,000 words each, then tighten the findings contract before adding workers. If one worker's timeout would block synthesis, then define partial-result handling and a deadline after which its absence is disclosed. If a critic cannot point to checkable evidence for its objections, then treat its verdict as another opinion, not verification, and do not let it gate delivery.

### Sources
- Anthropic, How We Built Our Multi-Agent Research System: https://www.anthropic.com/engineering/multi-agent-research-system
- Wu et al., AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation: https://arxiv.org/abs/2308.08155

## Cheat sheet

- Value = context isolation + parallelism; tax = coordination + token multiplier (2–15×).
- Amdahl: speedup capped by the sequential fraction; dependency walls kill parallelism.
- Briefs need scope, output contract, token budget, and explicit exclusions.
- Cap spawn depth and global budget in the harness, not the prompt.
- Synthesis must be verified against worker findings, citations intact.
