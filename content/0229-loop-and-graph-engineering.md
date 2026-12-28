---
title: Loop and graph engineering
group: Latest — Dec 2026 update
order: 229
---
# Loop and graph engineering

> L1. Agent runtime & harness engineering (2026)

## Definition

Loop and graph engineering is designing the control flow around a language model as an explicit state machine or directed graph: nodes do work (an LLM call, a tool call, a deterministic function, a human approval), edges decide what runs next based on state, and cycles are permitted only where iteration is genuinely needed. It contrasts with a single free-form agent loop in which the model itself picks every next step from an unstructured history. Anthropic's workflow taxonomy names the recurring shapes: prompt chaining, routing, parallelisation (sectioning and voting), orchestrator–workers, and evaluator–optimiser.

## Intuition

A model is good at judging content and bad at bookkeeping. If the sequence "extract → validate → if invalid, repair at most twice → publish" lives only in a system prompt, the model may skip validation when the output looks plausible. If that sequence is code, skipping is impossible. Graphs move sequencing, branching, retry limits, and parallelism into deterministic code, and leave only the genuinely judgement-shaped decisions — classify this ticket, draft this reply, is this answer grounded — to the model. You pay for that control with rigidity: every path you did not draw is a path the system cannot take.

## How it works / Formal theory

State is a typed object threaded through nodes; each node returns a partial update that a reducer merges. In LangGraph terms, channels have reducers (append for message lists, overwrite for scalars), conditional edges are pure functions of state, and `Send` fans out parallel workers that join at a reducer. The core design questions are: what is in state, which transitions are code and which are model decisions, and where cycles terminate.

```
state = {input, draft, verdict, attempts, cost_usd}
node generate:  draft = llm(prompt(state.input, state.verdict))
node evaluate:  verdict = judge(state.draft)        # {pass: bool, reasons[]}
edge: if verdict.pass or attempts >= 3 -> END
      else -> generate, attempts += 1
```

Termination must be provable, not hoped for. Every cycle needs a monotonic counter, a budget, or a shrinking measure:

```
attempts_{t+1} = attempts_t + 1,  stop when attempts = N_max
cost_{t+1}     = cost_t + tokens_t * price,  stop when cost > B
```

Parallelisation changes latency arithmetic. Sequential nodes sum; parallel branches take the max plus join overhead. If five independent document summaries take 4 s each, chaining costs ~20 s, fan-out costs ~4–5 s, at identical token spend. Voting is the other parallel shape: run the same judgement k times and take a majority, which converts per-call accuracy p into majority accuracy only when errors are reasonably independent — three calls to the same model at temperature 0 are one opinion repeated.

Routing deserves a cheap first stage: a small classifier or rules send easy cases down a short path and reserve the expensive graph for hard ones. Evaluator–optimiser loops work when the evaluator has a checkable criterion (tests pass, schema validates, citation exists); they degenerate into mutual flattery when the evaluator is the same model grading its own prose with no external signal.

## Diagram

```text
  loop engineering:    while not done: act -> observe -> decide
                       (caps, loop detection, exit verifier)
  graph engineering:   nodes = steps, edges = conditional routes,
                       state threaded + checkpointed per node
  choose graph when: branching, approvals, resume, audit matter;
  choose loop when: path is genuinely open-ended and short
```

## Worked example

Hypothetical: a support-reply drafter. Routing sends 60% of tickets (password, billing status) to a template-plus-retrieval path at $0.004 and 1.2 s. The other 40% enter an evaluator–optimiser graph: draft ($0.03), judge against policy checklist ($0.01), repair if failed. Measured pass rate on first draft is 75%, on second 90% cumulative, so expected LLM calls per hard ticket = 1 draft + 1 judge + 0.25 × (1 repair + 1 judge) ≈ 2.5 calls, expected cost ≈ $0.04 + 0.25 × $0.04 = $0.05. Blended cost = 0.6 × 0.004 + 0.4 × 0.05 ≈ $0.022 per ticket, versus $0.05 if everything took the hard path — routing, not model choice, halved unit cost. Cap attempts at 3; tickets still failing go to a human queue with the judge's reasons attached.

## Comparisons & trade-offs

| Shape | Use when | Cost/latency profile | Main risk |
|---|---|---|---|
| Prompt chaining | Fixed decomposition, each step checkable | Sum of steps | Error compounds silently between steps |
| Routing | Input classes differ in difficulty | Cheap path dominates volume | Misroute sends hard case down weak path |
| Parallel sectioning | Independent sub-tasks | Max branch, not sum | Join/reducer bugs, partial failures |
| Voting | One judgement, need reliability | k× cost, same latency | Correlated errors give false confidence |
| Orchestrator–workers | Sub-tasks unknown until runtime | Variable, hard to budget | Orchestrator plans badly, workers duplicate |
| Evaluator–optimiser | Checkable quality criterion exists | 2–3× single call | Loop churn without real improvement |
| Free-form agent loop | Open-ended exploration | Unbounded without caps | Non-termination, unauditable paths |

## Failure modes & traps

- Drawing a graph so detailed it encodes yesterday's process; every product change becomes a graph refactor. Keep nodes coarse and put variation in prompts and tools.
- State bloat: appending full tool outputs to state until every node pays to re-read megabytes. Store references and summaries; fetch detail on demand.
- Conditional edges that call an LLM but are treated as deterministic in tests — flaky routing, unreproducible bugs. Log the routing decision and its inputs.
- Parallel branches writing the same state key with overwrite semantics: last writer wins, nondeterministically. Use append reducers or distinct keys.
- Evaluator loops with no attempt cap, or a cap so high that a pathological input burns the daily budget in one request.
- Assuming graph = safe: a node with a destructive tool inside a well-drawn graph is still destructive. Permission checks belong in the tool, not the topology.

## Interview follow-ups

**Q1. When do you choose a graph over a single agent loop?** When the sequence, branching, or approval points are known in advance and must hold every time — regulated steps, retries with caps, parallel fan-out. Choose the free loop when the path genuinely cannot be enumerated, and then bound it with step and cost budgets.

**Q2. How do you stop an evaluator–optimiser loop from spinning?** Three independent stops: max attempts (typically 2–3), a cost ceiling per request, and a no-progress check — if the judge's failure reasons repeat verbatim, exit to a human instead of re-drafting.

**Q3. Voting with 5 samples barely helped. Why?** Errors were correlated: same model, same prompt, low temperature. Diversify the prompt framing or model, or spend the budget on a verifier with external signal (tests, retrieval check) instead.

**Q4. Where does state live across a human approval that takes two days?** In a checkpoint store keyed by thread/run id, not in process memory. The graph suspends at the approval node and resumes from persisted state; that is durable execution, and the graph design must make nodes idempotent for safe resume.

**Q5. How do you test a graph?** Unit-test deterministic nodes and edge functions; replay recorded state snapshots through model nodes with a stubbed LLM; then run end-to-end evals on a golden set measuring task success and cost per success, per path taken.

## Deep dive — derivations, edge cases and decision rules

Graph engineering is the discipline of deciding which transitions deserve code and which deserve judgement. Represent a workflow as nodes transforming typed state, with conditional edges choosing successors. For an evaluator-optimiser cycle, let $q$ be the probability that a draft passes evaluation on any given attempt, assumed roughly constant, and cap attempts at $k$. Expected attempts until acceptance or exhaustion follow a truncated geometric series:

$$E[A] = \sum_{j=0}^{k-1} (1-q)^j = \frac{1-(1-q)^k}{q}, \qquad P(\text{accept}) = 1-(1-q)^k$$

The derivation exposes a common design error: adding attempts feels like buying quality, yet marginal acceptance $(1-q)^{k-1}q$ decays geometrically while each attempt costs a full generation plus evaluation. When $q$ is low because the generator lacks needed information, looping mainly manufactures variations of the same deficiency. The correct repair is then retrieval, decomposition or human input upstream, not a larger $k$. Conversely, when failures are local and checkable, such as formatting, citation presence or arithmetic, a second attempt often captures most available gain.

Reducers deserve equal attention. Parallel branches returning partial updates must merge deterministically; append reducers preserve every branch's evidence, overwrite reducers invite race-dependent state, and numeric reducers need explicit semantics for sums, maxima or last-write-wins. A graph whose join silently discards a branch can pass unit tests while failing under production timing. Likewise, routing edges should be pure functions of recorded state where possible. If an edge calls a model, log its input, output and rationale category, otherwise replaying a failed run cannot reproduce the path taken.

Consider a hypothetical contract-redline assistant. A first draft satisfies the clause checklist with probability $q=0.55$, each draft costs $\$0.11$, each evaluation costs $\$0.025$, and at most three attempts are allowed. Expected attempts equal $1+0.45+0.2025=1.6525$, expected model cost is about $1.6525 \times \$0.135 \approx \$0.22$, and acceptance reaches $1-0.45^3 \approx 90.9\%$. Sensitivity check: if better clause retrieval raises $q$ to $0.75$, expected attempts fall to $1.3125$, cost drops to roughly $\$0.18$, and acceptance climbs to $98.4\%$. If instead the cap rises from three to five attempts at the original $q$, acceptance reaches $98.2\%$ but expected attempts grow to about $1.83$ and the extra drafts are precisely the hardest cases, where evaluator false-accepts also concentrate. Improving first-draft inputs dominates brute-force looping on both cost and trust.

Failure modes often hide in graph topology. A cycle without a monotonic progress variable can revisit equivalent states under different wording. Fan-out without a join contract produces synthesis over incomplete evidence when one branch times out. Shared mutable state lets parallel workers overwrite each other's findings. A router trained on yesterday's ticket mix misroutes a new product launch. Evaluators that reward verbosity push generators toward longer, worse drafts across iterations, a Goodhart effect visible only when human quality is sampled alongside judge scores.

Apply concrete topology rules. If a transition can be expressed as a deterministic predicate over state, then implement it in code and reserve model calls for genuinely semantic choices. If first-pass acceptance $q$ sits below $0.4$ on representative tasks, then fix inputs or decomposition before permitting more than two attempts. If parallel branches write the same key, then require an append or explicitly commutative reducer and a test with shuffled completion order. If a branch can time out, then define whether synthesis proceeds degraded, retries or escalates; never let absence masquerade as an empty finding. If judge scores rise across iterations while sampled human ratings stay flat for two evaluation cycles, then freeze the loop and recalibrate the evaluator.

### Sources
- LangGraph documentation: https://langchain-ai.github.io/langgraph/
- Anthropic, Building Effective Agents: https://www.anthropic.com/engineering/building-effective-agents

## Cheat sheet

- Anthropic shapes: chaining, routing, parallelisation (sectioning/voting), orchestrator–workers, evaluator–optimiser.
- Every cycle: attempt cap + cost cap + no-progress exit.
- Parallel latency ≈ max branch; sequential = sum. Voting helps only with decorrelated errors.
- State: typed, reducer-merged, references not blobs. Routing decisions are logged data.
- Model decides content; code decides sequence, limits, and permissions.
