---
title: AI for science/code/security
group: TRACK C — AI Engineering (builder track)
order: 217
---
# AI for science/code/security

> C12. Frontier and advanced awareness [P2/L1]

## Definition

AI for science/code/security covers three frontier application areas where models do expert work with verifiable outputs: scientific discovery (protein structure, materials, drug candidates, mathematics), software engineering (code generation, review, migration, debugging), and cybersecurity (vulnerability discovery, detection, incident response — and dual-use offence). The common thread is a verification loop: experiments, tests or exploits can check the model's proposals, turning generation into search.

## Intuition

These domains share a superpower other AI applications lack: cheap, objective feedback. A proposed molecule can be simulated or synthesised; code can be compiled and tested; a suspected vulnerability can be proven with an exploit in a sandbox. That feedback converts an LLM from an oracle that must be right first time into a hypothesis generator inside a generate-and-test loop — which is where the dramatic results come from.

## How it works / Formal theory

- **Science:** structure-prediction models (AlphaFold-class) solved protein folding to experimental accuracy for many cases; generative models propose molecules/materials screened by simulation and lab automation; LLM agents assist literature synthesis, hypothesis generation and experiment design. Bottlenecks shift to experimental validation throughput, data quality and reproducibility.
- **Code:** models generate, complete, review, explain and migrate code; agentic systems plan multi-file changes, run tests, read failures and iterate. Verification via compilers, unit/integration tests, type checkers and static analysis makes agentic coding loops practical. Metrics: task pass rate on held-out issues, acceptance rate of suggestions, defect escape rate, review time saved — not lines generated.
- **Security (defence):** models triage alerts, summarise incidents, hunt for vulnerabilities in code, generate detection rules and patches, and assist reverse engineering. Verification: proof-of-concept in sandboxes, regression tests, detection efficacy on labelled corpora.
- **Security (offence/dual-use):** the same capabilities lower the cost of phishing, malware variants and exploit development. Governance includes capability evaluations, access controls, abuse monitoring and coordinated disclosure norms.

The engineering pattern across all three: constrain generation with domain tools (simulators, test runners, sandboxes), score candidates with objective functions, keep humans accountable for consequential decisions, and measure end outcomes (validated discoveries, merged-and-stable code, vulnerabilities fixed) rather than model outputs.

```
loop: propose candidates -> verify with tool/experiment/test
      -> rank by objective score -> feed results back -> iterate
```

## Diagram

```text
  AI proposes: hypothesis / code / vulnerability
        |
        v
  [verification: experiment, test suite, reproduction] <-- gate
        |
        v
  claim / merge / disclosure only after independent check
  domains: science (replication), code (tests+review),
  security (responsible disclosure, dual-use controls)
```

## Worked example

Hypothetical: a security team uses an LLM agent to audit a payments codebase for injection flaws. The agent reads code, hypothesises vulnerable paths, writes proof-of-concept inputs, and runs them against a sandboxed staging instance. Of 40 hypotheses, 6 reproduce as real vulnerabilities with working PoCs, 22 are false positives refuted by execution, 12 need human judgement. Engineers fix the 6, add regression tests from the PoCs, and total audit time drops from three weeks to four days. The decisive feature is not the model's code reading — static analysers already flag patterns — but the verification loop that separates exploitable flaws from noise. The same loop in code generation (generate patch → run test suite → iterate on failures) and in materials discovery (propose compound → simulate properties → rank) explains the pattern's power.

Talent and workflow implications follow. Experts shift from producing first drafts to specifying problems, designing verification and auditing outputs — skills that raise the value of domain judgement. Organisations that redesign workflows around generate-and-verify loops capture gains; those that bolt chatbots onto unchanged processes mostly capture cost. For engineers, building the verification infrastructure — test suites, simulators, sandboxes, evaluation harnesses — is increasingly the high-leverage work, because it determines how much autonomy can be safely granted to models in each domain.

## Comparisons & trade-offs

| Domain | Verification signal | Main bottleneck | Key risk |
|---|---|---|---|
| Science | Simulation, lab experiments | Validation throughput, data | Irreproducible or overclaimed findings |
| Code | Tests, compilers, type checks | Specification ambiguity, legacy context | Plausible but wrong changes at scale |
| Security defence | PoC execution, detection metrics | Alert volume, false positives | Automation bias in triage |
| Security offence | Exploit success | Access to capable models | Dual-use misuse |
| General chat | Human judgement | No objective check | Confident error |

## Failure modes & traps

- **Verification theatre:** tests/simulations too weak to catch real failures, giving false confidence in generated output.
- **Benchmark contamination:** models memorising public benchmarks (code tasks, known vulnerabilities) inflating capability estimates.
- **Plausible-code risk:** generated code that passes shallow tests but introduces security flaws or subtle logic errors; review and deeper tests required.
- **Dual-use blindness:** deploying security-capable agents without access control, logging and abuse monitoring.
- **Overclaiming science:** model-proposed findings announced without experimental validation or replication.
- **Skill atrophy:** teams losing the ability to audit what agents produce in code/security/science workflows.

## Interview follow-ups

1. **Why do science/code/security benefit disproportionately?** Objective verification loops — experiments, tests, PoCs — let generation iterate against ground truth.
2. **How do you evaluate a coding agent?** Held-out task pass rate, defect escape rate, acceptance/revert rates and time saved on real repositories, not demo tasks.
3. **How should AI vulnerability findings be handled?** Require reproducible PoC in a sandbox, severity triage by humans, regression tests with fixes, coordinated disclosure where relevant.
4. **Dual-use controls for security-capable models?** Capability evals, access tiers, abuse monitoring, logging, and refusal policies for clearly malicious use.
5. **What limits AI-for-science impact?** Experimental validation throughput, data quality/reproducibility, and integration with lab workflows.

## Cheat sheet

- Generate-and-verify loops are the engine: experiments, tests, PoCs.
- Measure end outcomes: validated findings, stable merged code, fixed vulns.
- Weak verification creates false confidence; invest in tests/simulators/sandboxes.
- Security capability is dual-use: evals, access control, monitoring.
- Humans remain accountable for consequential decisions.
