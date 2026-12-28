---
title: Harness engineering
group: Latest — Dec 2026 update
order: 228
---
# Harness engineering

> L1. Agent runtime & harness engineering (2026)

## Definition

Harness engineering is designing everything around the model that turns raw capability into reliable task completion: context assembly, tool definitions and execution, memory, guardrails, evaluation, observability, retries, budgets and human handoffs. If the model is the engine and the agent loop is the drivetrain, the harness is the whole vehicle plus the road system — the discipline that emerged as teams learned identical models perform wildly differently inside different scaffolding.

## Intuition

Benchmarks increasingly measure model-plus-harness, not model alone: the same weights score far apart depending on tools, prompts, context management and verification wrapped around them. That is liberating for builders — you cannot train a frontier model, but you can out-engineer competitors' harnesses. It also explains demo-to-production gaps: demos have thin harnesses; production demands thick ones.

## How it works / Formal theory

Harness components and their design questions:

1. **Context engineering:** what enters the window, in what order and format; system prompt design; retrieval and memory injection; compression/summarisation policies; marking untrusted content; cache-friendly prefix structure.
2. **Tool layer:** tool selection and description quality (descriptions are prompts), schema strictness, error message design (errors the model can act on), result truncation/summarisation, parallel vs sequential calls.
3. **Control flow:** loop structure, planning vs reactive, sub-agent delegation, deterministic workflow nodes where predictability matters, termination and escalation rules.
4. **Verification:** output validators, self-check steps, test execution, citation checking, judge models — catching errors before users or side effects.
5. **Guardrails and permissions:** scoped credentials, argument validation, approval gates, sandboxing, rate/step/cost budgets.
6. **Memory:** episodic/semantic stores, curation, expiry, per-user isolation, skill packaging and loading.
7. **Observability and evaluation:** per-step traces, cost/latency accounting, task suites with regression gates, failure taxonomy feeding harness improvements.
8. **Model routing:** matching model/effort to step difficulty — cheap models for routine steps, frontier reasoning for hard ones.

The improvement loop is empirical: instrument, collect failures, classify by harness component (context? tool description? verification gap?), fix the component, re-run the suite. Prompt tweaks are one tool among many; often the fix is a better tool error message, a state summary, or a verification step. Harness changes are versioned and evaluated like code, because they are code — behaviour-defining code.

```
performance = model_capability x harness_quality
harness_quality = context x tools x control x verification
                x guardrails x memory x observability
# multiplicative: a zero anywhere caps the whole system
```

## Diagram

```text
  harness = everything around the model:
  +-------------------------------------------------------------+
  | context assembly | tool registry | sandbox | state/store  |
  | policy/approvals | caps+timeouts | tracing | eval hooks   |
  +---------------------------+-------------------------------+
                              v
                           [ model ]
  same model, better harness = better agent; most failures live here
```

## Worked example

Hypothetical: two teams build coding agents on the same model. Team A's harness: raw file contents dumped into context, generic shell tool, no test execution, errors returned as stack traces. Task pass rate on an internal suite: 41%. Team B's harness: repo map and relevant-file retrieval for context, narrow tools (search, view, edit with diff validation), automatic test runs after edits with summarised failures, step/cost budgets, and a verification pass before declaring done. Pass rate: 73%, at lower median cost because fewer wasted steps. Neither team changed the model. When the next model release arrives, both improve — but B's harness advantage persists, because context, tools and verification compound with capability rather than being replaced by it. This is why harness engineering became a named discipline.

## Comparisons & trade-offs

| Investment | Payoff | Risk |
|---|---|---|
| Better context engineering | Fewer misses, less confusion | Retrieval/compression complexity |
| Narrow, well-described tools | Fewer invalid calls, safer | More tools to build/maintain |
| Verification steps | Errors caught pre-delivery | Latency/cost per task |
| Deterministic workflow nodes | Predictability, audit | Less adaptivity |
| Rich memory/skills | Compounding expertise | Pollution, leakage, staleness |
| Model upgrade alone | Broad capability lift | Recurring cost; harness gaps remain |

## Failure modes & traps

- **Model-blaming:** attributing harness failures (bad context, vague tools, no verification) to model quality and waiting for the next release.
- **Prompt-only fixes:** endlessly editing instructions when the fault is tool design, state management or missing validation.
- **Unversioned harness changes:** behaviour shifts with no eval gate or rollback; treat harness as code.
- **Over-harnessing:** scaffolding so rigid the agent cannot adapt; deterministic where it matters, flexible where it helps.
- **No failure taxonomy:** collecting anecdotes instead of classifying failures by component to target fixes.
- **Ignoring cost/latency:** verification and retries that double cost per task without measured quality gain.

## Interview follow-ups

1. **What is harness engineering?** Designing context, tools, control flow, verification, guardrails, memory and observability around a model to convert capability into reliable completion.
2. **Why do identical models perform differently across products?** Harness quality multiplies capability: context, tool design and verification determine how much capability reaches the task.
3. **How do you improve an agent systematically?** Instrument traces, classify failures by harness component, fix components, gate changes on regression suites.
4. **Where do prompts fit?** One component of context engineering; often tool descriptions, error messages and state summaries matter more.
5. **How do you version a harness?** As code: versioned prompts/tools/config, eval-gated releases, rollback, changelog tied to measured effects.

## Deep dive — derivations, edge cases and decision rules

Harness quality can be decomposed multiplicatively. For a task requiring context selection, tool use, execution and verification, approximate end-to-end success as

$$P(\text{success}) \approx P(\text{relevant context}) \times P(\text{valid action}\mid\text{context}) \times P(\text{effect verified})$$

with the caveat that the terms are correlated through task difficulty. The product form explains a familiar disappointment: improving the middle term with a stronger model yields little when relevant files are missing 30% of the time or when nobody checks whether the claimed effect occurred. It also explains why verification sometimes lowers measured success initially. A checker that rejects false completions converts invisible failures into visible retries; pass rate on first attempt falls, while trustworthy completion rises. Evaluating a harness therefore needs at least two numbers, raw completion and verified completion, plus cost per verified success rather than cost per attempt.

Mechanistically, each harness component controls a different conditional probability. Retrieval and repo maps govern the first term. Tool schemas, descriptions and error messages govern the second, because the model can only choose among actions as presented. Sandboxes, timeouts and permission policy determine whether a valid-looking action is safe to execute. Tests, validators and independent judges govern the third. Observability does not directly raise any term, yet it determines whether failures can be attributed to a term at all; without traces, teams tune prompts superstitiously. Versioning the whole bundle matters because a retrieval tweak, a renamed tool and a model upgrade shipped together make regression attribution impossible.

Imagine a hypothetical claims-processing agent evaluated on 500 tasks. Relevant policy clauses reach context in 88% of cases, valid tool sequences occur in 82% of those, and verification catches or confirms completion in 90%, giving $0.88 \times 0.82 \times 0.90 \approx 65\%$ verified success. Sensitivity check: raising valid-action rate from 82% to 92% through narrower tools lifts the product to about 73%, an eight-point gain. Raising context recall from 88% to 96% instead yields roughly 71%. Raising verification from 90% to 98% yields about 71% as well, but with a different risk profile because fewer bad outputs escape. If two improvements interact negatively, say richer context confuses tool choice and drops validity to 78%, the combined product can fall despite each change looking sensible in isolation, which is why harness changes need factorial or at least sequential ablation testing.

Edge cases cluster around measurement and control. A verifier sharing the generator's prompt and blind spots produces correlated approval, not independence. Retrieval optimised for recall floods context with near-duplicates and depresses action validity. Strict schemas reject legitimate values the designers forgot, pushing the model into workarounds. Generous retries hide flaky tools while multiplying side effects. Human approval becomes theatre when reviewers see summaries instead of exact arguments. Benchmarks leak into prompts through repeated tuning, so internal pass rates climb while fresh tasks stagnate.

Adopt thresholds that force attribution before escalation. If verified success trails claimed success by more than five percentage points, then invest in checkers and state inspection before buying a larger model. If invalid tool calls exceed 3% of attempts, then simplify schemas, add enums or split overloaded tools. If median context contains under 20% tokens that traces show were actually used, then tighten retrieval rather than expanding the window. If a harness change improves pass rate but raises cost per verified success by over 25%, then require a named quality or risk justification. If failures cannot be classified into context, action, execution or verification buckets for at least 90% of sampled traces, then fix instrumentation first; optimisation without attribution is guesswork dressed as iteration.

### Sources
- Anthropic, Building Effective Agents: https://www.anthropic.com/engineering/building-effective-agents
- Jimenez et al., SWE-bench: Can Language Models Resolve Real-World GitHub Issues?: https://arxiv.org/abs/2310.06770

## Cheat sheet

- Harness = context + tools + control + verification + guardrails + memory + observability.
- Performance is multiplicative: a zero in any component caps the system.
- Improve empirically: trace, classify failures by component, fix, re-evaluate.
- Tool descriptions and error messages are prompts — design them.
- Version the harness like code; gate changes on task suites.
