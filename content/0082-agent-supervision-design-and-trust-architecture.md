---
title: Agent supervision design and trust architecture
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 82
---
# Agent supervision design and trust architecture

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition

Agent supervision design is the set of mechanisms by which humans and systems oversee an agent's behaviour: what it may do alone, what needs approval, what is logged, who can stop it, and how trust expands or contracts with evidence. Trust architecture is the same idea at system level — identity, permissions, audit, and accountability arranged so that delegating work to a probabilistic system remains rational. The goal is calibrated trust: neither blanket autonomy nor approval for every keystroke.

## Intuition

You supervise a new hire differently from a veteran, and differently for expenses than for press releases. Agents need the same graduated structure, except the evidence comes from traces and evals rather than reputation. Supervision is also a user-experience problem: an approval prompt that shows a wall of JSON gets rubber-stamped, while one that shows "Send refund of $240 to customer X because Y — approve / edit / reject" gets a real decision. Design the decision, not just the gate.

## How it works / Formal theory

Start by classifying actions on two axes: reversibility and blast radius. Reading data is reversible and narrow; sending an external email is irreversible; deleting records is irreversible and wide. Supervision intensity should scale with the product of the two, discounted by demonstrated reliability for that action class.

```text
supervision(action) = f(reversibility, blast_radius, value_at_stake)
                      / demonstrated_reliability(action class, recent window)
tiers: auto-execute+log | execute+notify | draft+approve | propose-only | forbidden
```

The architecture has five layers. Identity and permissions: the agent acts under its own scoped credentials, never a human's full account, so actions are attributable and revocable. Policy engine: deterministic rules outside the model decide tier per action — amount thresholds, recipient allowlists, data classifications — because the model must not grade its own homework. Approval UX: diffs and consequences presented plainly, with edit-before-approve and timeout defaults that fail safe (no response means no action for irreversible tiers). Audit: immutable log of inputs, tool calls, approvals, and outcomes, sufficient to reconstruct any run. Feedback: approvals, edits, and rejections become labelled data that recalibrates tiers — an action class with 500 clean approvals earns lighter supervision; one incident tightens it.

Trust also needs a lifecycle: shadow mode first (agent proposes, human acts, compare), then supervised execution, then bounded autonomy, with promotion criteria stated in numbers before launch. Demotion must be automatic on incident or drift, not a committee decision weeks later.

## Diagram

```text
+---------------------------------------+
| Action proposed                       |
+---------------------------------------+
                    |
                    v
+---------------------------------------+
| Classify reversibility + blast radius |
+---------------------------------------+
                    |
                    v
+---------------------------------------+
| Supervision tier assigned             |
+---------------------------------------+
                    |
                    v
+---------------------------------------+
| Execute / approve / forbid            |
+---------------------------------------+
                    |
                    v
+---------------------------------------+
| Audit + demote on failure             |
+---------------------------------------+
```

## Worked example

Hypothetical: a support agent that can issue refunds. Tiering: refunds under $25 auto-execute with logging; $25–$200 require approval showing order, reason, and customer history; over $200 are propose-only for a senior agent. In a hypothetical first month, 1,900 auto refunds produce 3 errors (0.16%), all caught in audit sampling; approval-tier median decision time is 40 seconds because the prompt shows consequence, not JSON. After two clean months the auto threshold rises to $50 with the same error budget. When a prompt-injection attempt via a support ticket tries to trigger a $180 refund to a new account, the policy engine blocks on recipient-change rules regardless of the model's reasoning — the fence held because it was not made of language.

## Comparisons & trade-offs

| Supervision mode | Throughput | Human load | Fits |
|---|---|---|---|
| Human does, agent assists | Low | High | Novel, high-stakes, low volume |
| Draft + approve | Medium | Approval per action | External comms, money movement |
| Execute + notify | High | Exception review | Reversible actions, proven reliability |
| Auto + audit sampling | Highest | Periodic review | Low-value, reversible, high volume |
| Forbidden / propose-only | — | Decision only | Irreversible, wide blast radius |

## Failure modes & traps

- Rubber-stamping: approval prompts too frequent or too opaque to evaluate. Reduce volume via tiering; show consequence and diff; measure decision time as a health signal.
- Permission inheritance: agent running as an admin user, so one injection reaches everything. Scoped agent identity, least privilege, short-lived tokens.
- Policy in the prompt: "never refund over $200" as instruction text the model can be talked out of. Enforce in deterministic code around tool calls.
- Audit theatre: logs that record final answers but not tool calls, inputs, or approvals — useless after an incident. Log the trajectory.
- Trust that only ratchets up: autonomy expands after success but never contracts after failure or drift. Automatic demotion triggers.
- Unclear accountability: when the agent errs, nobody owns the outcome. Name an accountable human/team per deployment before launch.

## Interview follow-ups

**Q1. How do you decide what an agent may do unsupervised?** Classify actions by reversibility and blast radius, set tiers, and let demonstrated reliability per action class — measured in shadow and supervised modes — earn promotion against pre-stated thresholds.

**Q2. Why must policy live outside the model?** The model is persuadable by injected content and cannot count or guarantee constraints. Deterministic checks around tool execution hold regardless of reasoning.

**Q3. How do you design an approval prompt people actually read?** Show the concrete consequence, the diff, and the reason; offer approve/edit/reject; keep volume low via tiering; fail safe on timeout.

**Q4. What belongs in the audit log?** Inputs, retrieved context, tool calls with arguments, policy decisions, approvals and by whom, outcomes, model/prompt versions, and cost — enough to replay the run.

**Q5. How does trust change over time?** Promotion on measured reliability, automatic demotion on incidents or drift, periodic re-certification, and expiry of broad mandates.

## Deep dive — derivations, edge cases and decision rules

### Supervision as an expected-loss calculation

For an action class, let $q$ be the probability the agent's proposed action is wrong in a way that matters, $L$ the loss if it executes unreviewed, $c$ the human cost of review (time, delay, attention), and $d$ the probability a reviewer actually catches a wrong action when shown it. Auto-execution has expected loss $qL$; review costs $c+q(1-d)L$. Review is worthwhile exactly when $q d L>c$, which rearranges to a threshold on error probability, $q>c/(dL)$. Three consequences follow. First, supervision should be allocated by value at stake and catchability, not by how impressive the agent feels: a rare but catastrophic irreversible action clears the bar at tiny $q$. Second, improving the approval interface raises $d$ and can justify reviewing more, while a rubber-stamp interface drives $d$ toward zero and makes review pure cost — the gate exists but the supervision does not. Third, as demonstrated reliability improves and $q$ falls, classes should graduate to lighter tiers, and the formula tells you when.

Estimating $q$ honestly requires a prior plus evidence. With a Beta prior $\text{Beta}(\alpha,\beta)$ over the error rate and $e$ errors in $m$ audited actions, the posterior mean is $(\alpha+e)/(\alpha+\beta+m)$. Promotion decisions should use an upper credible bound rather than the mean, because the cost asymmetry means being wrong about $q$ in the optimistic direction is the expensive error.

$$
\text{review if } q\,d\,L>c,\qquad \hat{q}=\frac{\alpha+e}{\alpha+\beta+m}
$$

### Second worked example (hypothetical sensitivity analysis)

Hypothetical: a procurement agent proposes purchase orders. Review takes four minutes of a buyer's time valued at \$6 including delay, and a well-designed approval card (supplier, amount, budget line, diff from the request) gives $d=0.9$. For a \$400 order where a wrong order loses about \$120 in restocking and delay, review pays only if $q>6/(0.9\times120)\approx5.6\%$. For a \$20,000 order with \$6,000 at risk, the threshold collapses to $q>0.11\%$, so essentially every such order should be reviewed until reliability is proven to three decimal places. Sensitivity to interface quality is just as large: if the card degrades to raw JSON and $d$ falls to $0.4$, the \$400 threshold rises to $12.5\%$ — worse presentation does not merely annoy reviewers, it rationally shrinks the set of actions worth reviewing and pushes risk into auto-execution. On the evidence side, suppose 300 audited auto-approved orders produced 2 errors with a $\text{Beta}(1,19)$ prior (mean 5%): the posterior mean is $3/320\approx0.94\%$, but the upper bound remains near 2%, so graduating the class on the mean alone would overstate what 300 samples prove.

### Edge cases and failure analysis

Approval fatigue is a dynamical failure: as volume rises, reviewers speed up, $d$ decays, and the organisation keeps paying $c$ while quietly losing the benefit, so catch rate must be measured — for example with seeded known-bad proposals in audit — rather than assumed. Timeout defaults are a policy decision disguised as plumbing: auto-approving on timeout converts absence into consent for exactly the actions nobody examined, while auto-rejecting can stall time-critical legitimate work; the safe default scales with irreversibility. Separation of duties matters when the agent can influence its own reviewer, for instance by drafting the justification the human reads; the card should surface source data and discrepancies, not only the agent's narrative. Trust also fails across boundaries: reliability demonstrated on domestic refunds says little about cross-border payments, so $q$ must be tracked per action class and segment, and a model or tool change resets the evidence clock for affected classes. Finally, audit logs that record approvals but not the exact proposal shown cannot reconstruct whether the human erred or the interface hid the risk.

### Decision rules and thresholds

Tier actions by reversibility times blast radius, then set each tier's rule from the expected-loss inequality using measured $q$, $d$, and $L$ rather than adjectives. Promote a class only when the upper credible bound on $q$ sits below the tier threshold over a recent window, and demote automatically on a severity-one incident or a drift alarm, without waiting for a committee. Cap approval queue load per reviewer and sample-audit auto-executed actions at a rate that keeps the $q$ estimate fresh; if audit sampling lapses, freeze promotions. Require step-up approval when context changes the risk — new recipient, amount far from the class median, unusual hour — even inside an auto tier. Review the tier table itself quarterly, because $L$ changes as the business grows into the agent's permissions.

### Sources

- NIST, [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — govern, map, measure and manage functions for oversight design.
- NIST, [Generative AI Profile (NIST AI 600-1)](https://doi.org/10.6028/NIST.AI.600-1) — human-AI configuration and incident risks for deployed systems.

## Cheat sheet

- Tier by reversibility × blast radius ÷ demonstrated reliability.
- Modes: assist → draft+approve → execute+notify → auto+audit; propose-only for the dangerous.
- Agent identity: scoped, attributable, revocable; never a human's account.
- Policy engine in code, not prompt text.
- Approval UX shows consequence + diff; timeout fails safe.
- Audit the full trajectory; approvals/edits become calibration data.
- Shadow first; promotion criteria in numbers; demotion automatic.
