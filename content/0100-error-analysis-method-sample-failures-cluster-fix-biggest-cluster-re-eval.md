---
title: Error analysis method (sample failures, cluster, fix biggest cluster, re-eval)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 100
---
# Error analysis method (sample failures, cluster, fix biggest cluster, re-eval)

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Error analysis is the systematic method for improving an AI system from its failures: sample failing cases from evals or production, label and cluster them by root cause, quantify each cluster's frequency and severity, fix the largest or riskiest cluster first, then re-evaluate to confirm improvement without regressions. It replaces intuition-driven tinkering — prompt tweaks based on whichever failure was seen last — with a prioritised, measurable improvement loop.

## Intuition

A quality score of 84% tells you nothing about what to do Monday morning. Sixteen failures in a hundred, clustered, might say: seven are retrieval misses on a specific document type, four are format violations, three are tone, two are policy edge cases. Now the roadmap writes itself, and expected gain is arithmetic: fixing retrieval perfectly buys at most seven points. Error analysis is Pareto thinking applied to model behaviour, and it routinely reveals that the fix is data, retrieval, or product design — not a bigger model.

## How it works / Formal theory

The loop has five steps. Sample: draw failures from eval runs and production signals, stratified so rare-but-severe categories are represented; 50–200 cases per cycle is a practical range for manual review. Label: assign each failure a taxonomy category and root cause, reading full traces — input, retrieved context, tool calls, output — because the surface symptom often misleads. Cluster and quantify: count by category, weight by severity and segment value, and estimate fixability.

```text
priority(cluster) ≈ frequency × severity × fixability / fix_cost
expected_gain     = cluster_share_of_failures × realistic_fix_rate
after fix: re-run full eval suite (not only the cluster) to check for regressions,
           add cluster cases to regression suite, watch online signal
```

Fix: choose the intervention matched to root cause — chunking/retrieval changes for retrieval misses, prompt or schema constraints for format, content updates for stale facts, routing or refusal design for policy edges, model change only when capability is truly the binding constraint. Re-eval: measure the targeted cluster, the overall suite, and guardrail slices; a fix that trades one cluster for another is not progress. Then repeat: the next cluster becomes the target, and the taxonomy itself gets refined as new failure shapes appear.

Tooling accelerates labelling: judge pre-labels with human verification, embedding-based clustering of failures to suggest groups, and trace viewers that put context beside output. The human judgement being bought is root-cause attribution; automate everything around it.

## Diagram

```text
+------------------------+
| Sample failures        |
+------------------------+
             |
             v
+------------------------+
| Cluster by cause       |
+------------------------+
             |
             v
+------------------------+
| Fix biggest cluster    |
+------------------------+
             |
             v
+------------------------+
| Re-run full eval suite |
+------------------------+
             |
             v
+------------------------+
| Add regression cases   |
+------------------------+
             |
           <-- repeat until stop condition / budget
```

## Worked example

Hypothetical: a legal-document QA assistant at 82% eval pass. Reviewing 120 failures: 38 retrieval misses (clauses in scanned exhibits, OCR-poor), 27 answers correct but missing required citation format, 21 over-hedging refusals on answerable questions, 18 reasoning errors on multi-clause interactions, 16 miscellaneous. Priority by frequency × fixability: citation format is a prompt/schema fix worth up to 27/120 of failures; OCR retrieval is larger but costlier. The team ships the format fix first (hypothetical pass 82% → 88%, no slice regressions), then an OCR pipeline improvement (→ 91%), while reasoning errors get a model-routing experiment. Each step was chosen by arithmetic, verified by re-eval, and locked in as regression cases.

## Comparisons & trade-offs

| Improvement approach | Guidance source | Strength | Weakness |
|---|---|---|---|
| Error analysis loop | Clustered, quantified failures | Prioritised, measurable | Labelling effort per cycle |
| Prompt tinkering | Last-seen failure, intuition | Fast to start | Whack-a-mole, regressions |
| Model upgrade | Vendor benchmarks | Broad capability gains | Cost; may not fix your clusters |
| More data / fine-tuning | Assumed data gap | Durable for style/format | Slow; wrong if cause is retrieval |
| User-feedback chasing | Loudest complaints | Real pain signal | Vocal-minority bias, unquantified |

## Failure modes & traps

- Labelling symptoms, not causes: "wrong answer" clusters mixing retrieval, reasoning, and stale data; no single fix follows. Read traces.
- Fixing the interesting cluster: the rare, fascinating failure instead of the frequent, boring one. Priority is arithmetic.
- Re-evaluating only the fixed cluster: regressions elsewhere go unseen. Full suite plus guardrail slices every cycle.
- Sample bias: failures only from thumbs-down or only from evals; each source skews. Stratify across sources and segments.
- Severity blindness: frequency-only ranking burying rare S1 harms. Weight by severity explicitly.
- No regression lock-in: fixed clusters return after the next prompt change because cases were never added to the suite.

## Interview follow-ups

**Q1. Walk through your error analysis process.** Sample failures stratified by source/severity, label root cause from traces, cluster and quantify, prioritise by frequency × severity × fixability, fix, re-eval full suite, add regression cases, repeat.

**Q2. How many failures do you review per cycle?** Enough for stable cluster proportions — typically 50–200 — with severity oversampling so rare harms are visible.

**Q3. How do you decide fix order?** Expected gain arithmetic: cluster share times realistic fix rate, weighted by severity and divided by cost; boring frequent beats rare interesting, unless severity dominates.

**Q4. A fix improves its cluster but overall score is flat. What happened?** Likely traded failures between clusters or regressed a slice; full-suite and slice re-eval exists precisely to catch this.

**Q5. When is a model upgrade the right fix?** When root-cause labelling shows capability-bound reasoning failures dominating, after retrieval, prompt, and data causes are excluded by evidence.

## Cheat sheet

- Sample → label root cause from traces → cluster → quantify → fix biggest → re-eval everything.
- Priority ≈ frequency × severity × fixability / cost.
- Expected gain = cluster share × realistic fix rate; do the arithmetic first.
- Match intervention to cause: retrieval, prompt, content, routing, model last.
- Lock fixes in as regression cases; watch the online signal move.
- Refine the taxonomy as new failure shapes emerge.
