---
title: NLP tasks (classification, NER, extraction, summarisation, translation, sentiment)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 23
---
# NLP tasks (classification, NER, extraction, summarisation, translation, sentiment)

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition
Core NLP tasks: classification assigns labels to text (topic, intent, sentiment); named-entity recognition (NER) tags spans (person, organisation, amount, date); extraction pulls structured fields from unstructured text; summarisation condenses documents (extractive selects sentences, abstractive generates new text); translation maps between languages; sentiment analysis estimates polarity/emotion, often aspect-based.

## Intuition
Each task has a distinct output shape and failure cost. Classification errors misroute; NER/extraction errors corrupt downstream structured systems silently; summarisation errors omit or hallucinate; translation errors distort meaning and terminology. Modern practice: encoders fine-tuned for classification/NER at volume, decoder LLMs for extraction/summarisation/translation flexibility, with schema validation and human review where errors are expensive.

## How it works / Formal theory
Classification: encoder + head, cross-entropy, macro-F1 for imbalanced label sets. NER: token classification with BIO tagging (B-PER, I-PER, O), CRF layer for label-sequence consistency, span-level precision/recall/F1 (exact boundary + type). Extraction: span QA, sequence labelling, or LLM with JSON schema + validation/repair; evaluate field-level accuracy and exact-match rate. Summarisation: ROUGE (n-gram overlap) is weak proxy; better: faithfulness checks, QA-based evaluation, human rating; abstractive models risk hallucinated entities/numbers. Translation: BLEU/chrF/COMET metrics; terminology glossaries; domain adaptation. Sentiment: polarity classification, aspect-based sentiment (entity + aspect + polarity triples), sarcasm/negation handling, multilingual/code-mixed text challenges.

```
NER span F1: exact span+type match counts TP; partial overlaps count FP+FN in strict scoring
Extraction quality = field accuracy × schema-valid rate × coverage (non-null where present)
```
Annotation guidelines define boundary cases (is "next Friday" a DATE? include currency symbol in MONEY span?) — guideline quality caps model quality. Active learning and LLM pre-labelling accelerate annotation; inter-rater κ reported per task.

## Diagram

```text
+-----------------------+
| Text input            |
+-----------------------+
            |
            v
+- [Classify / sentiment]
+- [NER spans]
+- [Extract fields]
`- [Summarise / translate]
```

## Worked example
Hypothetical: invoice processing extraction — vendor, invoice number, date, total, tax ID from PDFs (OCR text). Fine-tuned encoder token-classifier: field F1 0.93, 15 ms/doc. LLM schema extraction: field F1 0.95 on varied layouts, 1.8 s/doc, higher cost, occasional format drift fixed by schema validation + retry. Hybrid: encoder for standard layouts (80% volume), LLM fallback when encoder confidence low or layout unseen; human review queue for totals above threshold or field disagreement. Straight-through processing rises 55%→86%, review effort focuses on genuinely ambiguous documents. Metrics reported per field: total-amount accuracy 99.1% matters more than vendor-name exact match.

Annotation economics shape feasibility: classification labels are cheap (seconds each), NER spans slower (minutes per document), summarisation references expensive and subjective. Budget annotation by task, use LLM pre-labelling with human correction where quality allows, and measure agreement before scaling. For sentiment and classification, label taxonomy design — mutually exclusive, exhaustive, decision-relevant categories — prevents the commonest ceiling on quality.

Pipeline composition is common: language identification → classification routing → NER/extraction → summarisation for agent assist. Errors compound across stages, so end-to-end evaluation on the composed system matters alongside per-stage metrics, and confidence scores should propagate so downstream stages know when upstream output is shaky.

Human-in-the-loop design decides realised quality: reviewers correcting extraction fields generate training data, but only if corrections are captured structured and fed back with label-quality checks rather than treated as pure operations cost.

Confidence calibration per task enables routing: low-confidence classifications to human queues, low-confidence extractions to review, low-confidence translations to post-editing. Raw model scores need calibration before thresholds mean anything operationally.

Report coverage alongside accuracy: a system answering only easy cases can look excellent while deflecting the hard majority to humans.

## Comparisons & trade-offs
| Task | Output | Metric | Typical model | Key risk |
|---|---|---|---|---|
| Classification | Label(s) | Macro-F1 | Fine-tuned encoder | Label drift, imbalance |
| NER | Tagged spans | Span F1 | Encoder + CRF | Boundary ambiguity |
| Extraction | Structured fields | Field accuracy | Encoder or LLM+schema | Silent field corruption |
| Summarisation | Condensed text | Faithfulness, human rating | Decoder LLM | Hallucination, omission |
| Translation | Target text | COMET/BLEU + terminology | Enc–dec or LLM | Terminology, register |
| Sentiment | Polarity/aspects | Macro-F1 | Encoder or LLM | Sarcasm, domain shift |

## Failure modes & traps
Evaluating extraction by eyeballing samples instead of field-level metrics; summarisation ROUGE-chasing while hallucinating numbers; sentiment model trained on product reviews applied to support tickets (domain shift); NER guidelines undefined for edge cases capping κ; LLM extraction without schema validation feeding downstream databases; multilingual performance assumed from English metrics; PII in text sent to external APIs without controls. Also classification taxonomies that overlap ("billing" vs "payment failure") guaranteeing annotator disagreement no model can resolve.

## Interview follow-ups
**Q1. Encoder vs LLM for extraction?** Volume/latency/cost vs layout flexibility; hybrid confidence-routed design often best.
**Q2. Evaluate summarisation?** Faithfulness (entity/number checks, entailment), coverage of key points, human rating; ROUGE only as sanity signal.
**Q3. NER boundary disputes?** Tighten guidelines with examples, measure κ, consider relaxed scoring if downstream tolerates partial spans.
**Q4. Aspect-based sentiment why?** Overall polarity hides mixed reviews: "camera great, battery poor" needs per-aspect triples for product action.
**Q5. Translation quality beyond BLEU?** COMET, terminology accuracy, human MQM-style error annotation for high-stakes content.

## Deep dive — derivations, edge cases and decision rules

Each NLP task is a different structured prediction problem, and its metric must match that structure or optimisation will quietly target the wrong thing. Classification optimises cross-entropy over a closed label set; with imbalance, accuracy is dominated by the majority class, so macro-F1, the unweighted mean of per-class $F_1=2PR/(P+R)$, is the honest summary. NER is sequence labelling: with BIO tags, a span is correct only if boundary and type both match, so a prediction that finds "State Bank" inside "State Bank of India" as an organisation scores as both a false positive and a false negative under strict span scoring. A conditional random field layer models tag transitions explicitly,

$$
P(y\mid x)=\frac{\exp\left(\sum_t s_t(y_t)+\sum_t T_{y_{t-1},y_t}\right)}{\sum_{y'}\exp\left(\sum_t s_t(y'_t)+\sum_t T_{y'_{t-1},y'_t}\right)},
$$

which forbids illegal sequences such as I-PER following B-ORG and typically buys a few points of span F1 over independent per-token softmax. Summarisation and translation are generation tasks where reference-based metrics (ROUGE recall of n-grams, BLEU precision with brevity penalty) measure surface overlap, not factuality; a summary can score well while swapping two numbers, because n-gram overlap barely notices.

Extraction sits between labelling and generation, and its evaluation must be field-level: exact-match rate per field, plus a separate rate for records where every required field is correct, since downstream systems usually need the whole record. Sentiment adds compositionality — negation scope ("not remotely impressed"), aspect binding ("battery great, screen awful"), and sarcasm — so document-level polarity is often the wrong unit; aspect-based triples (entity, aspect, polarity) are the evaluable object.

**Second worked example (hypothetical).** An invoice-extraction pipeline processes 50,000 documents monthly with 12 required fields each. Field accuracy of 98% sounds strong, yet if errors were independent the fully-correct record rate would be $0.98^{12}\approx 78.5\%$, leaving about 10,750 records needing review. Raising the five hardest fields (totals, tax IDs, dates) from 95% to 99% while leaving seven fields at 99.5% lifts record perfection to roughly $0.99^5\times0.995^7\approx 91.8\%$, cutting review volume by more than half. Sensitivity check: errors are not independent — a skewed scan corrupts many fields at once — so measured record-level accuracy will usually beat the independence estimate, and triage should route by document-level confidence (scan quality, layout familiarity) rather than field confidence alone. Pricing review at \$1.50 per record, the improvement is worth about \$10,000 monthly, which justifies layout-aware models and validation rules (totals must equal line-item sums) before any larger language model.

Edge cases are where these tasks earn their keep. NER systems trained on news text fail on all-caps bank narrations, code-mixed Hindi--English chat, and names that are also common words. Summarisers omit caveats and negation, turning "trial did not meet its endpoint" into a positive-sounding digest. Translation systems mistranslate regulated terminology and numbers formatted with Indian digit grouping. Sentiment models trained on reviews misread terse support tickets where politeness markers mask anger. In each case the mitigation is task-specific: domain glossaries and constrained decoding for translation, numeric-consistency checks for summarisation, span-level error audits by entity type for NER.

Decision rules: use fine-tuned encoders for high-volume closed-label classification and NER where latency and determinism matter; use decoder LLMs with schema validation for extraction across many document layouts, summarisation, and translation with glossary constraints. Set acceptance thresholds per field or entity type according to downstream cost — a wrong account number is not equivalent to a wrong middle name. Require human review when record-level confidence falls below the threshold at which expected error cost exceeds review cost, and sample-audit auto-accepted output continuously, because silent drift in input layout is the normal failure mode, not a dramatic model collapse.

### Sources
- Hugging Face Transformers documentation, token classification task guide — https://huggingface.co/docs/transformers/tasks/token_classification
- Lin, *ROUGE: A Package for Automatic Evaluation of Summaries* — https://aclanthology.org/W04-1013/

## Cheat sheet
- Output shape drives model + metric: label, span, fields, condensed text, translation.
- NER: BIO tagging, span-level F1, guidelines cap quality.
- Extraction: schema validation + confidence routing + human review for high-value fields.
- Summarisation: faithfulness first; ROUGE is a weak proxy.
- Report metrics per field/segment/language, not only aggregate.
