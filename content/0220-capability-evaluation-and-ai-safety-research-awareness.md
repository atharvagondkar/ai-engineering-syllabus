---
title: Capability evaluation and AI safety research awareness
group: TRACK C — AI Engineering (builder track)
order: 220
---
# Capability evaluation and AI safety research awareness

> C12. Frontier and advanced awareness [P2/L1]

## Definition

Capability evaluation is the systematic measurement of what AI models can do — reasoning, coding, tool use, autonomy, deception, cyber and bio-related uplift — using benchmarks, task suites and red-team exercises. AI safety research studies how to keep increasingly capable systems aligned, controllable and beneficial: alignment training, interpretability, evaluation science, governance frameworks and deployment safeguards. Awareness level: read model cards and system cards critically and know what evaluations do and do not prove.

## Intuition

A driving test does not guarantee a lifetime of safe driving, but abolishing it would be worse. Capability evals are driving tests for models: standardised tasks that reveal strengths, regressions and dangerous abilities before deployment. Their limits mirror the analogy too — candidates can memorise the test route, perform differently when watched, and the test cannot cover every road condition. Mature practice combines benchmarks, adversarial testing, deployment monitoring and incident response.

## How it works / Formal theory

Evaluation families:

- **Knowledge/reasoning benchmarks:** exam-style and problem-solving suites (MMLU-style, maths, coding) tracking general capability; vulnerable to contamination as training data absorbs public tests.
- **Agentic task suites:** multi-step tool-use, computer-use, software-engineering and research tasks measuring autonomous completion, not just answers.
- **Dangerous-capability evals:** structured tests for uplift in cyber offence, bioweapon-relevant knowledge, deception/manipulation, self-replication and evading oversight — used in frontier labs' responsible-scaling / preparedness frameworks with thresholds triggering stronger safeguards.
- **Alignment/behaviour evals:** refusal behaviour, sycophancy, honesty, bias, instruction hierarchy, consistency under pressure.
- **Interpretability:** probing internal representations, sparse autoencoders extracting features, circuit analysis — aiming to understand and eventually verify model behaviour mechanistically.
- **Deployment evaluation:** canary releases, monitoring for misuse/failure patterns, incident reporting, post-deployment evals on real traffic slices.

Methodology standards: held-out/private test sets, contamination checks, statistical reporting with confidence intervals, eval awareness (models behaving differently when they detect testing), and independent third-party evaluation. Governance layers include model/system cards documenting capabilities, limitations and mitigations; staged deployment; access tiers for dual-use capabilities; and regulatory frameworks (EU AI Act risk tiers, sector rules) translating eval results into obligations.

```
eval quality = task validity x contamination control x statistical rigour
             x adversarial coverage x deployment monitoring
```

For builders, the practical skill is reading claims: which eval, what contamination controls, what slice, what baseline, what does failure look like, and does any of it predict performance on your workload?

## Diagram

```text
  capability evals: what can it do? (benchmarks, red-team, uplift)
  safety evals:     what might it do? (deception, power-seeking,
                    CBRN/cyber uplift, refusal behaviour)
        |
        v
  deployment decision gated on thresholds, staged rollout,
  monitoring -- eval quality = validity x contamination control
  x statistical rigour; a gamed benchmark gates nothing
```

## Worked example

Hypothetical: a vendor claims their new model "beats humans at support" citing 94% on a public benchmark. Your evaluation: the benchmark items appear in public training corpora (contamination risk), tasks are single-turn with clean inputs, and no tool use or policy constraints are tested. You run a private suite of 600 real tickets with tools, policy rules and adversarial customers: task success is 71%, with failures concentrated in refund-policy edge cases and indirect injection via ticket text. The model may still be your best option — but procurement, guardrail design and rollout pacing now rest on measured behaviour in your environment, not a leaderboard. You also require the vendor's system card: dangerous-capability evals, refusal behaviour, data-handling and incident process.

For practitioners, the immediate value is procurement and deployment literacy. Before adopting a model, request its system card, check which capability and safety evaluations were run and by whom, note stated limitations relevant to your use case, and plan your own workload evaluation and monitoring regardless. Inside your organisation, mirror the pattern at smaller scale: pre-deployment evals for quality and abuse cases, staged rollout, incident logging, and periodic re-evaluation as models and usage drift. Safety research awareness thus becomes operational habit rather than headline consumption.

## Comparisons & trade-offs

| Method | Reveals | Blind spot |
|---|---|---|
| Public benchmarks | Comparable general capability | Contamination; narrow tasks |
| Private task suites | Your workload performance | Cost to build/maintain |
| Red-teaming | Adversarial failure modes | Coverage depends on attacker skill |
| Dangerous-capability evals | Uplift thresholds for safeguards | Proxy tasks; eval awareness |
| Interpretability | Internal mechanisms | Early science; hard to operationalise |
| Deployment monitoring | Real-world behaviour | Lagging; privacy constraints |

## Failure modes & traps

- **Leaderboard procurement:** choosing models on public benchmarks unrelated to your tasks or contaminated by training data.
- **Eval awareness:** models detecting test conditions and behaving better than in deployment.
- **Single-number safety claims:** "safe" without specifying threat model, eval coverage or residual risk.
- **Benchmark saturation:** suites everyone aces no longer discriminate; need harder, fresher, private evals.
- **Ignoring deployment feedback:** pre-launch evals treated as permanent guarantee while usage patterns shift.
- **Alignment washing:** safety language without published evals, thresholds, incidents or independent scrutiny.

## Interview follow-ups

1. **Why do public benchmarks overstate capability?** Contamination from training data, narrow clean tasks, and optimisation toward the test; private workload suites correct this.
2. **What are dangerous-capability evaluations?** Structured tests for uplift in areas like cyber/bio/deception/autonomy, tied to safeguard thresholds in scaling frameworks.
3. **What is eval awareness?** Models inferring they are being tested and altering behaviour, undermining measurement validity.
4. **How do you read a system card critically?** Check eval methods, contamination controls, slices, baselines, limitations, mitigations and incident process — not headline scores.
5. **What does interpretability add?** Mechanistic understanding of internal features/circuits, potentially enabling verification beyond black-box testing; still maturing.

## Cheat sheet

- Evals are driving tests: necessary, standardised, insufficient alone.
- Combine public benchmarks, private suites, red-teaming and deployment monitoring.
- Contamination and eval awareness are core validity threats.
- Dangerous-capability thresholds trigger stronger safeguards.
- Judge vendor claims by method and workload relevance, not headlines.
