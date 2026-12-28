---
title: Hierarchical multi-agent systems
group: Latest — Dec 2026 update
order: 318
---
# Hierarchical multi-agent systems

## Definition

A hierarchical multi-agent system organises agents as a tree: a root coordinator delegates to mid-level managers, who delegate to leaf workers, with budgets, context and reporting flowing down and up the tree respectively. It is the supervisor pattern applied recursively, intended for task trees too large or too varied for one supervisor to brief and review directly.

## Intuition

Armies and large companies are hierarchies because one commander cannot brief ten thousand people. Each level compresses: orders going down get more specific, reports coming up get more summarised. The same compression is the tax — a leaf worker's crucial caveat can be summarised away by two layers of managers before reaching the root, and a root-level misunderstanding gets faithfully amplified by every layer below.

## How it works / Formal theory

Each node receives an objective, a token/time/money budget, and reporting requirements; it subdivides budget among children, keeping a reserve for its own synthesis. Budget allocation is the control system: a node that overspends starves its siblings, so caps must be enforced by the harness, not requested in prompts. Context flows down as briefs (objective, constraints, relevant extracts) and up as structured reports (findings, evidence, confidence, spend). Depth is usually capped at two or three levels; deeper trees multiply latency — each level adds planning and synthesis turns — and cost, with total tokens often 4–10× a single agent.

```text
budget(node) = reserve_synthesis + Σ budget(child_i), enforced by harness
latency ≈ Σ over levels (plan + synthesis) + max leaf latency (parallel)
report(node) = structured summary + evidence links + spend + open risks
escalation: child exceeding budget/confidence threshold -> parent decides:
            reallocate, descope, or abort subtree with partial report
```

Roll-up reporting discipline decides usefulness: parents must preserve dissent and uncertainty ("two of three regions contradict the trend") rather than averaging everything into false confidence.

## Diagram

```text
+--------------------------------------------------------------------+
| Hierarchical multi-agent systems                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Tree of supervisors; budgets down, structured reports up        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Enforce per-node caps in harness                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Preserve dissent/uncertainty in roll-ups                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Depth <=3; expect 4-10x cost, demand eval justification         |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a due-diligence system for acquiring a company. Root coordinator splits into financial, legal and technical managers; each spawns three to four leaf workers (revenue quality, debt, contracts, IP, infrastructure, security…). Total 14 agents, two levels below root. Budgets: root caps the run at a hypothetical ₹4,000 in model spend; financial subtree gets 40%, legal 35%, technical 25%, each manager reserving 15% for synthesis. Leaves run in parallel; wall-clock 6 minutes versus an estimated 35 serially. The technical manager's report preserves a leaf's warning about an expiring critical licence instead of smoothing it over — that single preserved caveat changes the deal terms, which is the hierarchy working as intended.

Operationally, hierarchy needs the same machinery as any distributed system: node identity, heartbeats, structured logging per node with a shared run ID, and a way to inspect the tree mid-run — which nodes are running, what they have spent, where work is stuck. Without that visibility, a hierarchical run is a black box that occasionally returns an expensive report. Build the tree view and per-node spend dashboard before adding the second level; if you cannot see the flat version clearly, the hierarchy will only hide problems deeper.

## Comparisons & trade-offs

| Structure | Scale handled | Cost multiple | Latency | Main risk |
| --- | --- | --- | --- | --- |
| Single agent | Small tasks | 1× | Lowest | Context overflow |
| Flat supervisor + workers | Medium, parallelisable | 2–5× | Low if parallel | Supervisor overload |
| Two-level hierarchy | Large task trees | 4–10× | Moderate | Summary loss between levels |
| Deep hierarchy (4+ levels) | Very large | 10×+ | High | Dilution, amplified misunderstanding |
| Deterministic workflow tree | Known structure | ~1–2× | Predictable | Rigidity |

## Failure modes & traps

- **Budget leakage:** children overspend and parents discover it at synthesis; enforce caps in the harness per node.
- **Summary smoothing:** each level removes caveats until the root receives confident fiction; require uncertainty and dissent fields in reports.
- **Amplified misbriefing:** a wrong root objective executed efficiently by fourteen agents; validate the top-level decomposition before fan-out.
- **Latency stacking:** serial plan/synthesise at each level; parallelise siblings and keep depth ≤3.
- **Orphaned subtrees:** a manager fails and its workers keep spending; heartbeat and cancellation must propagate down the tree.
- **Hierarchy for its own sake:** two-level structure for a task one supervisor handles; cost without benefit.

## Interview follow-ups

**Q1. When is hierarchy justified over flat supervisor?** When subtasks themselves need decomposition and parallel management — roughly, when one supervisor's briefs and reviews become the bottleneck or context limit. Prove it against the flat version on evals.

**Q2. How do budgets flow?** Root cap subdivided per node with synthesis reserves, enforced by the harness; overspend triggers descope or escalation, not silent overrun.

**Q3. How do you preserve caveats up the tree?** Structured reports with mandatory uncertainty, dissent and evidence fields; parents may summarise but not delete flagged risks.

**Q4. What depth is too much?** Beyond three levels, latency and dilution usually dominate. If you need more, the task probably wants a deterministic workflow with agent leaves.

**Q5. How does failure propagate?** Cancellation and budget exhaustion cascade down; partial reports cascade up with gaps labelled, so the root can decide rather than hang.

## Deep dive — derivations, edge cases and decision rules

Hierarchy is a compression scheme: each manager summarises children so the root sees a tractable picture. Compression loses detail, and errors compound multiplicatively down the tree. If each level transmits a subtask correctly with probability $q$ and the tree has depth $d$, a leaf's work is correctly specified, executed, and reported with probability near $q^{2d}$ once both downward delegation and upward summarisation are counted. Branching factor $b$ controls the other side: total agents grow as $(b^{d+1}-1)/(b-1)$, so shallow-wide trees explode in coordination while deep-narrow trees explode in distortion. The design problem is choosing depth and span so that neither dominates, and giving managers budgets that make the trade-off explicit.

$$P(\text{faithful leaf})\approx q^{2d},\qquad N=\frac{b^{d+1}-1}{b-1},\qquad C_{\text{root}}\approx b\cdot s$$

where $s$ is summary length per child. With $q=0.95$ and $d=3$, faithful transmission is about $0.95^6\approx0.74$ before leaf execution error. That arithmetic argues for verification at merge points, direct leaf-to-root evidence links for high-stakes claims, and keeping depth at two unless the task genuinely decomposes further.

**Second hypothetical (distinct from the due-diligence example above).** A market-entry research system uses a root, three regional managers, and four leaf researchers each — 16 agents. Leaves each spend a hypothetical ₹350, managers ₹500 synthesising, root ₹700. Total is $12\times350+3\times500+700=₹6{,}400$. If leaf reports average 1,200 tokens, each manager reads 4,800 tokens of reports plus instructions, which is manageable; doubling leaves per manager to eight raises manager input to 9,600 tokens and, in this hypothetical, summary omission of caveats rises from 6% to 14%. Sensitivity: adding a fourth management layer to "organise" the eight leaves cuts span but, at $q=0.95$, drops faithful transmission from about 0.81 to 0.74. The cheaper fix is structured leaf reports with mandatory caveat and evidence fields, keeping depth at two.

Edge cases: a manager re-decomposes work its sibling already did because scopes overlap at the boundary; a leaf discovers the root's premise is wrong but has no channel except through the manager who wrote the plan; budgets are allocated equally while one branch contains all the difficulty; a manager smooths disagreement among leaves into false consensus; and failure of one manager orphans its whole subtree while the root waits. Latency also compounds: the critical path is the slowest leaf plus every synthesis layer above it, so mean leaf speed is the wrong planning number.

Decision rules: if depth would exceed two management layers, then require evidence that $q$ per level is at least 0.97 or add merge-point verification. If a manager has more than six direct reports producing prose, then switch leaves to structured reports or split the span. If sibling scopes overlap on more than about 10% of sampled subtasks, then redraw boundaries at the parent before spawning. If one branch consumes over 50% of budget, then reallocate dynamically rather than by initial equal shares. If leaf caveats disappear in summaries above a 5% audit rate, then pass caveats verbatim alongside summaries.

Manager quality is the hidden variable in hierarchical designs. A manager must decompose without overlap, allocate budget by expected difficulty, detect when a leaf is stuck, and merge partial results while preserving disagreement. Those are distinct skills, and a strong leaf model does not automatically possess them. Evaluate managers directly with synthetic subtask sets where coverage, duplication, and caveat preservation can be scored. Also give leaves a structured escalation path for premise errors — a flag the root sees unfiltered — because the most valuable leaf finding is often that the assignment itself is wrong, and that message is the one most likely to be softened in summarisation.

### Sources
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)
- [CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society](https://arxiv.org/abs/2303.17760)

## Cheat sheet

- Tree of supervisors; budgets down, structured reports up.
- Enforce per-node caps in harness; reserve synthesis budget.
- Preserve dissent/uncertainty in roll-ups; never smooth caveats away.
- Depth ≤3; expect 4–10× cost, demand eval justification.
- Validate root decomposition before expensive fan-out.
