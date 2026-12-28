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

## Deep dive — derivations, edge cases and decision rules

Error analysis is estimation under a sampling budget, and its arithmetic should be explicit. If $n$ failures are reviewed and cluster $c$ contains $n_c$ of them, the cluster share $\hat p_c=n_c/n$ has standard error $\sqrt{\hat p_c(1-\hat p_c)/n}$; with $n=120$ and $\hat p_c=0.32$, that is about 4.3 points, so the cluster's true share plausibly ranges 24–40% and rankings between similarly sized clusters are genuinely uncertain. Expected gain from fixing cluster $c$ with realistic fix rate $f_c$ (the fraction of cluster cases the intervention actually resolves) on a system with overall failure rate $F$ is

$$\Delta \approx F\,\hat p_c\, f_c,$$

which caps ambition honestly: at $F=18\%$, a cluster holding 32% of failures fixed at $f_c=0.7$ buys about 4 points of pass rate, not 32. Priority extends this by severity $s_c$ and cost: $\text{priority}_c \propto \hat p_c s_c f_c / \text{cost}_c$, and the ranking's sensitivity to $s_c$ is the point — severity weights are policy choices that should be argued explicitly, because a rare cluster with $s_c$ twenty times a cosmetic cluster correctly outranks a frequent one. Saturation has a statistical signature borrowed from species estimation: when newly reviewed failures keep landing in existing clusters and singleton clusters (seen once) become rare, the taxonomy is near complete for that sample source; a high singleton rate means more sampling will keep revealing new failure shapes, and fixing "the biggest cluster" is premature.

**Hypothetical sensitivity analysis.** Reviewing 120 failures gives clusters of 38 retrieval misses, 27 citation-format violations, 21 over-hedging refusals, 18 reasoning errors, and 16 miscellaneous. Citation format is a prompt/schema fix with $f\approx0.9$ and low cost: expected gain $0.18\times(27/120)\times0.9\approx 3.6$ points. Retrieval is larger but the OCR fix has $f\approx0.5$ and ten times the cost: expected gain $0.18\times(38/120)\times0.5\approx 2.9$ points at far higher cost, so format first is correct despite ranking second by frequency. Now vary severity: if 4 of the 18 reasoning errors are wrong legal conclusions that users acted on, assigning them severity weight 10 makes that sub-cluster's priority exceed both larger clusters, and the right move is a targeted guardrail — routing multi-clause questions to a stronger model or mandatory citation check — before either broad fix. Finally vary $n$: at $n=40$ reviewed failures, the 38-vs-27 distinction would be well inside noise and sequencing by observed counts would be superstition; the sample must be large enough that cluster-share intervals separate the contenders, or the team should fix by fixability and severity rather than pretend precision.

Edge cases: sampling only from thumbs-down or only from eval failures biases cluster shares toward vocal users or synthetic cases; stratify across production signals, eval suites, and random traffic audits, and keep shares computed per source before pooling. Labelling the first visible symptom instead of the upstream cause — "wrong amount" instead of "retrieved superseded policy" — creates clusters no single fix addresses; label from full traces and record the earliest point where the trajectory went wrong. Fixes interact: a prompt change that cures over-hedging can create policy violations, so re-eval must cover the full suite and guardrail slices, and cluster-level improvement with flat overall score means failures migrated, not vanished. Taxonomies decay as the system improves; merge clusters that no longer discriminate decisions and split clusters whose fixes diverge.

Decision rules: review 50–200 failures per cycle, stratified by source and severity, continuing until singleton rate falls and top-cluster intervals separate; rank by $\hat p_c s_c f_c/\text{cost}_c$ with severity weights stated in the open, and sanity-check the winner's expected gain $\Delta$ before committing engineering time; lock every fixed cluster into the regression suite with its reviewed cases; re-run the full suite plus slice guardrails after each fix and require the targeted cluster to shrink without another growing equivalently; repeat the cycle on a fixed cadence, because the cluster ranking after each fix is the roadmap for the next.

### Sources

- Husain, *A Field Guide to Rapidly Improving AI Products* — https://hamel.dev/blog/posts/field-guide/
- Chung et al., *Slice Finder: Automated Data Slicing for Model Validation* — https://arxiv.org/abs/1810.09976

## Cheat sheet

- Sample → label root cause from traces → cluster → quantify → fix biggest → re-eval everything.
- Priority ≈ frequency × severity × fixability / cost.
- Expected gain = cluster share × realistic fix rate; do the arithmetic first.
- Match intervention to cause: retrieval, prompt, content, routing, model last.
- Lock fixes in as regression cases; watch the online signal move.
- Refine the taxonomy as new failure shapes emerge.
