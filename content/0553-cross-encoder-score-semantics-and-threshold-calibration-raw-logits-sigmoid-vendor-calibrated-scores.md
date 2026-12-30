---
title: 'Cross-encoder score semantics and threshold calibration in code: raw logits vs sigmoid vs vendor-calibrated scores and the empty-on-answerable failure'
group: Latest — Dec 2026 update
order: 553
---
# Cross-encoder score semantics and threshold calibration in code: raw logits vs sigmoid vs vendor-calibrated scores and the empty-on-answerable failure

> Reranking implementation · AI Engineering

## Definition

A **cross-encoder reranker** scores a query–document pair jointly — query and passage concatenated through one transformer — and emits a single scalar. What that scalar *means* depends entirely on the checkpoint and its configured activation, and this is where production RAG systems silently break. For Sentence Transformers MS MARCO cross-encoders and BAAI BGE rerankers, the default output is a **raw, unbounded logit**: it can be negative for irrelevant pairs, and — under distribution shift — negative for the correct, top-ranked document too. Applying a **sigmoid** squashes the logit into $(0,1)$ but changes nothing about ranking or meaning, because the sigmoid is strictly monotonic. Some vendor rerankers return normalised ranking scores in $[0,1]$ with no probability semantics; one vendor (Cohere Rerank 5) now claims **calibrated probabilities**. A fixed threshold written against one of these scales is meaningless against another, and a threshold written against any uncalibrated scale deletes good documents whenever the score distribution shifts. The seed failure: correct document reranked first, fixed threshold filtered it out, context empty, answer gone. Ranking lessons live in [Rerankers: cross-encoders and LLM reranking](0337-rerankers-cross-encoders-and-llm-reranking.html) and refusal policy in [Refusal and fallback design when retrieval returns nothing](0469-refusal-and-fallback-design-when-retrieval-returns-nothing.html); this lesson is score semantics, calibration method, and the two-decision filter design in code.

> Evidence note: triggered by the seed post (Nallakantham Jagadeesh, 2026-12-28, https://lnkd.in/p/dwGYV_x4). Score-semantics facts rest on primary documentation cited below. Vendor calibration figures are vendor claims. Hypothetical numbers are labelled.

## Intuition

Think of the cross-encoder as a thermometer with an unlabelled scale that the manufacturer re-prints per model. Within one query, hotter-versus-colder comparisons are reliable: that is ranking, the thing the model was trained for with pairwise or listwise losses on relevance judgements. Across queries, corpora, checkpoints, or activations, the same reading means different things — a short keyword query and a long natural question produce systematically different score distributions even for equally relevant documents. A threshold is a claim that the scale is absolute. That claim is only earned by calibration on labelled data from your distribution, including judged negatives and no-answer queries. Until then, the safe engineering default is: retain by rank (Top-K), and make the answer/abstain decision as a separate, measured gate.

## How it works / Formal framework

- **Activation is model-config-dependent, not library-universal.** Sentence Transformers documents `activation_fn` as applied on top of the model's logits in `predict()`; if unset, a sigmoid is used when `num_labels=1` — but a checkpoint's own config can override this, and the MS MARCO family is configured for identity activation, returning raw logits. The pretrained-models page is explicit: force `activation_fn=torch.nn.Sigmoid()` for scores in $[0,1]$, otherwise "the raw value can reasonably range between −10 and 10", with the example `cross-encoder/ms-marco-MiniLM-L6-v2` producing sigmoid scores $[0.9998, 0.0131]$ from raw logits around $[8.607, -4.320]$. BAAI's bge-reranker-v2-m3 card shows `compute_score` returning $-5.652$ by default and $0.00350$ with `normalize=True` (sigmoid applied); a second example maps raw $[-8.1875, 5.2617]$ to $[0.000278, 0.99484]$. No probability claim is made for either sigmoid output. Engineering rule: log model id, activation, and threshold version with every score, or the logs are uninterpretable after the next upgrade.
- **Sigmoid facts that prevent the bug.** $\sigma(z) = 1/(1+e^{-z})$, $\sigma(0)=0.5$, and $\sigma$ is strictly increasing, so $\text{rank by } z = \text{rank by } \sigma(z)$ exactly. A raw-logit threshold of $0$ and a sigmoid threshold of $0.5$ are the identical filter. A negative top score therefore means only "below this model's logit-zero point" — a point set by training-data balance, not by your relevance definition. Worked mapping: $\sigma(-0.4)\approx0.401$, $\sigma(-1.8)\approx0.142$, $\sigma(-3.1)\approx0.043$, $\sigma(2.3)\approx0.909$. If your code says `if score > 0.5` on raw logits, you have written a much stricter filter than you think; if it says `if score > 0` on sigmoid outputs, you have written no filter at all. Both bugs exist in public code snippets — scale ambiguity in the wild is the seed bug class.
- **Vendor scales differ and are not portable.** Cohere's best-practices doc (pre-v5 guidance) states scores are normalised to $[0,1]$, query-dependent, and not ratio-meaningful — a 0.91 is not twice as relevant as a 0.45 — and gives a borderline-pair recipe for a reference threshold. Cohere Rerank 5 changes the claim: calibrated probabilities ("0.7 means a 70% chance the document is useful"), vendor-measured ECE ≈ 0.058 on human judgements and ≈ 0.057 on NIST TREC-DL. That is a claim to re-validate in local reliability bins, and a threshold must never be carried across the v4→v5 boundary. Voyage documents a `relevance_score` without specifying normalisation or calibration semantics in primary docs — label unverified, calibrate locally. Jina v1/v2 examples apply sigmoid to pointwise logits; Jina v3 is listwise, so its scores may depend on candidate-set composition, not only the pair. Azure AI Search semantic reranker scores (0–4) are ordinal within a candidate pool, not cardinal across pools. Every one of these is a different unit.
- **Calibration methods, in order of label cost.** (1) *Borderline-pair anchoring* (Cohere recipe): 30–50 representative queries, each paired with a borderline-relevant document; the mean score is a reference threshold. Cheap, rough. (2) *Labelled validation sweep*: judge query–document pairs relevant/not on a golden set that includes no-answer queries and true negatives; sweep the threshold; choose the operating point by cost asymmetry between empty-context false negatives and noisy-context false positives; prefer the precision–recall curve when relevant documents are rare; report precision/recall *at the chosen threshold* plus empty-on-answerable rate and abstention accuracy, not just AUC. (3) *Post-hoc probability calibration*: Platt scaling (logistic regression on the raw score, 2 parameters, viable with a few hundred labels), temperature scaling (1 parameter on logits), or isotonic regression (non-parametric monotonic, needs roughly a thousand-plus samples or it overfits). Fit on held-out data, never on the data you then evaluate on. A calibration study of seven cross-encoder rerankers found post-hoc correction turned a nominal 0.8 cut delivering 36–85% precision across collections into 79–87%, ranking unchanged — and warned that benchmarks without true negatives make calibration evaluation degenerate. Your golden set must contain judged negatives.
- **Dynamic cuts beat fixed cuts when labels are scarce.** Largest-gap (knee/elbow) cut in the sorted scores; relative-to-top rules (keep scores within $\Delta$ of the top-1 logit, or above $\alpha \cdot \sigma(z_1)$ on the sigmoid scale); per-query-type thresholds. These adapt to per-query distribution shift — the exact phenomenon that breaks fixed thresholds — but they can retain pure noise when nothing is relevant, so pair them with the separate abstention gate.
- **Two-decision design in code.** Retention: Top-K by rank, always, for completeness. Answering: a separate gate — calibrated top-1 score, LLM context-sufficiency check, or both — decides answer vs abstain/clarify/escalate. Log both decisions with model id, activation, config version, top-1 score, top1–top2 margin, and retained count. Filter-stage metrics join the retrieval funnel in [Retrieval evals](0355-retrieval-evals-recall-k-mrr-ndcg-context-precision-recall-faithfulness.html): empty-on-answerable rate, abstention precision/recall, and score-percentile drift from the spans in [Retrieval and tool spans](0378-retrieval-and-tool-spans.html).
- **Re-derivation triggers.** Any change to model id, activation, chunker, candidate-pool size, truncation length, quantisation, domain, or query mix invalidates the threshold. Truncation deserves emphasis: a reranker with a 512-token window may never see the answer-bearing tail of a long chunk and demote it below any threshold — a chunking bug wearing a threshold costume.

$$ \sigma(z) = \frac{1}{1+e^{-z}}, \qquad \frac{d\sigma}{dz} = \sigma(z)\bigl(1-\sigma(z)\bigr) > 0 \;\Rightarrow\; \text{ranking invariant} $$

$$ \text{Platt: } P(\text{relevant} \mid z) = \sigma(a z + b) \qquad \text{ECE} = \sum_{m=1}^{M} \frac{|B_m|}{n} \bigl| \text{acc}(B_m) - \text{conf}(B_m) \bigr| $$

$$ \text{empty-on-answerable} = \frac{\#\{\text{answerable queries, zero retained evidence}\}}{\#\{\text{answerable queries}\}} \qquad \text{margin} = z_{(1)} - z_{(2)} $$

## Diagram

```text
Candidates (50-100) from hybrid retrieval
  |
  v
Cross-encoder scores z_i  [log: model id + activation + config version]
  |
  +-- raw logit z        (MS MARCO / BGE default, unbounded, can be < 0)
  +-- sigmoid sigma(z)   (same ranking, scale (0,1), NOT a probability)
  +-- vendor score       (normalised / claimed-calibrated: check version)
  |
  v
GATE 1 retention: Top-K by rank  ----> context for generator
  |
  v
GATE 2 answering: calibrated score / sufficiency check
  |-- pass -> answer with citations
  |-- fail -> abstain / clarify / escalate
  |
  v
Metrics: empty-on-answerable, abstention P/R, top-1 percentile drift
```

## Worked example

Hypothetical worked example (illustrative numbers only): a support query retrieves 50 candidates; the cross-encoder (raw logits) ranks the correct runbook first at $z=-0.4$, then $-1.8$, $-3.1$, $-4.6$, $-5.9$ for ranks 2–5. Sigmoid mapping gives $0.401, 0.142, 0.043, 0.010, 0.003$. Three plausible-looking filters, three different products: raw threshold $z>0$ retains **zero** documents (the seed bug — empty context despite a correct rank-1); sigmoid threshold $\sigma(z)>0.5$ retains zero too, identically; sigmoid threshold $\sigma(z)>0.35$ retains exactly the runbook. Nothing about relevance changed across those lines of code — only units. Now calibration: suppose 600 judged pairs from your golden set, binned by sigmoid score. Bin 0.3–0.4 contains 80 pairs of which 34 are relevant (42.5% observed vs 35% bin centre); bin 0.7–0.8 contains 100 pairs, 61 relevant (61% vs 75% centre). The score is over-confident at the top and under-confident in the middle on your distribution, whatever it did on the training distribution. Platt scaling fit on a held-out half, $P = \sigma(1.6z + 0.9)$ say, maps the runbook's $z=-0.4$ to $\sigma(0.26)\approx0.56$ — a defensible "more likely useful than not" that a 0.5 probability gate retains, while rank-2 at $z=-1.8$ maps to $\sigma(-1.98)\approx0.12$ and is dropped by the gate but still retained in context if K=5 and the sufficiency check wants it. That separation — retention by rank, answering by calibrated probability — is the whole design in one arithmetic pass.

## Failure modes

- **Scale mismatch:** threshold written for sigmoid applied to raw logits (over-strict) or vice versa (no-op filter). The single most common form of this bug.
- **Negative-equals-irrelevant:** treating logit zero as a relevance boundary; it is a training-balance artefact.
- **Threshold portability:** carrying a cut across model versions, activations, vendors, corpora, or candidate-pool sizes.
- **Calibration without negatives:** fitting or validating on answerable-only data; the abstention region is exactly where you have no labels.
- **Truncation demotion:** answer-bearing text beyond the reranker's token window scores low and is filtered; fix chunking/windowing, not the threshold.
- **Listwise score reuse:** applying pointwise-calibrated thresholds to listwise reranker scores that depend on the candidate set.
- **Silent drift:** query-mix or corpus change shifts score percentiles; empty-rate climbs with no alarm because only answer quality is monitored.
- **Hard gate that never triggers in tests:** a confidence gate passing 100% of test queries proves nothing about no-answer behaviour; test the abstention path explicitly.

## Decision table

| Situation | Retention | Answer gate | Calibration needed |
|---|---|---|---|
| No labelled data yet | Top-K by rank | LLM sufficiency check + escalation | Borderline-pair anchor as interim reference |
| Golden set with negatives | Top-K by rank | Calibrated top-1 probability | Platt/temperature on held-out split |
| Vendor calibrated claim | Top-K by rank | Vendor score after local bin validation | Reliability bins on your corpus, per query type |
| Regulated surface | Top-K retained for audit, shown only if gate passes | Fail-closed validated bar | Full sweep, cost-priced operating point |
| Model/activation upgrade | Unchanged (rank-based) | Re-derive before rollout, shadow first | Re-run golden set; compare empty-rate |
| Score distribution shifted | Dynamic gap/relative cut as supplement | Re-calibrate; check query-mix slices | Percentile drift alarms on top-1 and margin |

## Sources

- Seed trigger: Nallakantham Jagadeesh, 2026-12-28, https://lnkd.in/p/dwGYV_x4 — correct document top-ranked, fixed threshold filtered it, negative raw score, fix Top-K plus sufficiency check. Author claims unverified.
- Primary: Sentence Transformers CrossEncoder API and pretrained models — activation configurable, MS MARCO raw logits roughly −10 to 10, sigmoid forcing, ranking unaffected. https://www.sbert.net/docs/package_reference/cross_encoder/model.html and https://www.sbert.net/docs/cross_encoder/pretrained_models.html
- Primary: BAAI bge-reranker-v2-m3 model card — raw score −5.652 default, sigmoid only with `normalize=True`. https://huggingface.co/BAAI/bge-reranker-v2-m3/blob/main/README.md
- Primary: Cohere reranking best practices (normalised, query-dependent scores; borderline-pair threshold recipe) https://docs.cohere.com/docs/reranking-best-practices ; Cohere Rerank 5 calibrated-score claim and vendor-measured ECE https://cohere.com/blog/rerank-5 and https://docs.cohere.com/docs/rerank
- Primary: Voyage reranker docs — `relevance_score` semantics not specified; treat as unverified. https://docs.voyageai.com/docs/reranker
- Primary: Jina reranker v1 model card (sigmoid of pointwise logits) https://huggingface.co/jinaai/jina-reranker-v1-tiny-en/blob/main/README.md ; Jina reranker v3 (listwise, score definition unspecified) https://huggingface.co/jinaai/jina-reranker-v3
- Primary: scikit-learn calibration guide — Platt, isotonic, reliability diagrams. https://scikit-learn.org/1.7/modules/calibration.html
- Creator corroboration, author claims unverified: Pouya Ataei https://www.linkedin.com/posts/pouya-ataei-ph-d-bb1254ba_ive-spent-a-lot-of-time-lately-tweaking-activity-7412399003973074946-62DG ; Md Nafish Badar https://www.linkedin.com/posts/md-nafish-badar-6b506b24a_deeplearning-llmengineering-mlops-activity-7529963688406163457-rj3h ; Tristan Smith (slug-derived name) https://www.linkedin.com/posts/tjlsmith0831_buildinpublic-opensource-python-activity-7488002111474151424-RpqG
- Cross-site companions: product policy in AI PM, https://atharvagondkar.github.io/ai-pm-syllabus/0522-empty-retrieval-as-a-product-failure-separating-context-retention-from-the-answer-decision-empty-on-answerable.html ; architecture in System Design, https://atharvagondkar.github.io/system-design-syllabus/0534-reranker-thresholding-as-versioned-config-score-monitoring-empty-rate-alerting-fail-open-vs-fail-closed.html
