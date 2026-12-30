---
title: 'Company-teardown study method: an applied-AI reading curriculum — extracting mechanism, eval and economics claims and rebuilding a slice'
group: Latest — Dec 2026 update
order: 552
---
# Company-teardown study method: an applied-AI reading curriculum — extracting mechanism, eval and economics claims and rebuilding a slice

> Study method / applied-AI curriculum · AI Engineering

## Definition

The **company-teardown study method** is learning applied AI by dissecting how real companies build, evaluate, deploy, and scale specific systems — extracting the mechanism, the evaluation method, and the unit economics from primary sources, separating verified fact from marketing, and rebuilding a small slice yourself. It is the disciplined version of the circulating "study how these 12 companies do AI" list: Anthropic on context engineering, OpenAI on eval-driven development, Cursor on coding agents, Perplexity on answer engines, Vercel on streaming UI, LangChain on orchestration, ElevenLabs on voice, DeepMind AlphaEvolve on discovery, Stripe on fraud, Hugging Face on open weights, Microsoft on multi-agent frameworks, NVIDIA on inference. The list is a useful map of *where the primary sources are*; it is not a curriculum — it has no sequencing, no prerequisites, and, as checked in Dec 2026, several stale or renamed items. This lesson teaches the method and the corrected reading list, so the map becomes study instead of bookmarking.

> Evidence note: seed list by Simranjeet Singh, 2026-12-29, https://lnkd.in/p/dXXiGcvG. Copy flag: a near-identical 12-item list in the same order was posted earlier by Akshaya Panigrahi, 2026-12-23, https://www.linkedin.com/posts/aiwithakshaya_aiengineering-llm-aiagents-activity-7541491533888540673-AlWr — treat the list as a circulating community list, opinion not curriculum, neither author proven original. Stale/renamed items as of Dec 2026, with reported caveats where primary announcements were not independently verified in the sweep: Microsoft AutoGen (maintenance mode from 2025-10-02, repo reportedly archived/read-only 2026-11-20; successor Microsoft Agent Framework 1.0 GA 2026-04-03), OpenAI hosted Evals platform (reported read-only 2026-10-31, shutdown 2026-11-30; the eval-driven *method* remains current), Cursor reportedly renamed Grok Build 2026-11-30 after SpaceX's Anysphere acquisition, ElevenLabs Conversational AI renamed ElevenAgents during 2026, Hugging Face TGI reportedly archived Mar 2026. Verify names/status in primary sources before teaching them as current. Hypothetical numbers are labelled.

## Intuition

Tutorials teach APIs; teardowns teach judgement. A company engineering post, read properly, shows what broke at scale, what they measured, what they traded away, and what the numbers cost — the exact material interviews and design reviews probe. Read improperly, it is marketing with architecture diagrams: vendor claims absorbed as facts, a 2025 product name taught in 2027, a closed research system mistaken for a tool you can run. The method below is mostly claim hygiene plus one non-negotiable: rebuild a slice. Reading about an evaluator, a citation verifier, or a streaming protocol produces familiarity; building a small version produces the questions that make the next teardown readable at depth.

## How it works / Formal framework

- **Pick the system, not the company.** "Study Stripe" is not a unit of work; "Stripe Radar's real-time scoring and network signals" is. For each list item, name the system, the primary source (engineering blog, paper, docs, repo), and the question you are answering (mechanism? eval? economics? scale limit?). If no primary source exists — Perplexity's internal architecture, AlphaEvolve's runnable system — say so in your notes and downgrade every downstream claim to inference.
- **Extract three layers, separately.** (1) *Mechanism:* components, data flow, where the hard problem sits. (2) *Evaluation:* how they know it works — metrics, datasets, baselines, what would falsify the claim. (3) *Economics:* cost per query/call/transaction, latency budgets, what scales linearly and what does not. Most readers extract only layer 1 and then cannot answer interview follow-ups, which live in layers 2 and 3.
- **Label every claim.** Primary-verified (in the company's own paper/docs/repo), vendor claim (their numbers, their framing), author-inferred (third-party teardown reverse-engineering), or stale/renamed (true once, check date). The seed list itself is the training example: five of twelve items changed name or status by Dec 2026. A teardown note without dates and labels decays into misinformation on a schedule.
- **Rebuild a slice.** Scope: one mechanism, small data, a weekend. Examples mapped to the list: a citation verifier over 50 answers (Perplexity pattern), an evaluator-guided search over a toy optimisation (AlphaEvolve pattern), a streaming chat UI with tool-result components (Vercel pattern), a codebase-context retriever over one repo (Cursor pattern), a voice latency measurement harness (ElevenLabs pattern), a fraud threshold analysis on public data (Stripe pattern). The slice is done when you can state what surprised you — that surprise is the learning.
- **Write the teardown.** One page: system, mechanism diagram, eval method, economics, claims table with labels, what you rebuilt, what you still cannot verify. Writing forces the separation of mechanism from marketing that reading lets slide. Date it; revisit when the product renames or the platform shuts down.
- **Sequence honestly for a beginner.** The seed list assumes foundations it never mentions. A defensible order: Python/APIs/SQL and software engineering basics; LLM fundamentals; retrieval basics before Perplexity; context engineering (Anthropic) and eval-driven development (OpenAI method, own harness — not the shut-down hosted platform); orchestration (LangChain/LangGraph 1.x); then product systems (Cursor-style context, Vercel streaming, ElevenAgents voice); then scale/specialist (Stripe fraud, NVIDIA inference, HF serving); AlphaEvolve and multi-agent frameworks as awareness until the foundations hold. Study the successor, not the corpse: Microsoft Agent Framework, not new AutoGen work; vLLM/SGLang, not TGI.
- **Cadence.** One system per week beats twelve bookmarked lists: read primary source, extract three layers, rebuild slice, write teardown. Twelve weeks covers the list with artefacts to show — which is also the portfolio and interview-prep payoff.

$$ \text{teardown value} = \text{mechanism} + \text{evaluation method} + \text{economics} + \text{rebuilt slice} \qquad \text{minus unlabelled claims} $$

## Diagram

```text
Circulating study list (opinion, copy-flagged, partly stale)
  |
  v
Name the system + primary source + question
  |--- no primary source ---> label everything inference
  v
Extract: mechanism | evaluation | economics   (separately)
  |
  v
Label claims: primary-verified / vendor claim /
              author-inferred / stale-or-renamed (with dates)
  |
  v
Rebuild a slice (one mechanism, small data)
  |
  v
Write 1-page teardown -> date it -> revisit on rename/shutdown
Sequence: foundations -> context+evals -> orchestration ->
product systems -> scale/specialist -> awareness items last
```

## Worked example

Worked example using the seed list itself (facts as checked Dec 2026, reported caveats where noted): a learner takes the twelve items at face value and starts with AutoGen tutorials — the single most stale item, maintenance-mode and reportedly archived, with Microsoft Agent Framework as successor. The method catches this at the labelling step: check status and date before investing hours. Corrected pass: Anthropic's context-engineering post (primary, 2025-09-29) and OpenAI's eval-driven guidance (method current; hosted Evals platform reported shut down 2026-11-30, so build your own harness) come first because everything else uses them. Cursor is studied as a codebase-context system with the reported Grok Build rename noted, not as brand trivia. Perplexity is studied as an answer-pipeline pattern with teardown claims labelled author-inferred, since no primary architecture exists. AlphaEvolve is read as evaluator-design education, not a tool. NVIDIA inference is awareness until serving basics (vLLM/SGLang) are in hand. Twelve weeks, twelve one-page teardowns, six rebuilt slices — versus twelve bookmarks and two dead platforms. That difference is the whole lesson.

## Failure modes

- **Bookmark curriculum:** collecting lists instead of extracting mechanism/eval/economics from primary sources.
- **Marketing absorption:** vendor scale/quality numbers repeated as facts, unlabelled.
- **Studying the corpse:** new work on archived frameworks and shut-down platforms because the list predates the shutdown.
- **Closed-system confusion:** treating AlphaEvolve-class research as a runnable tool.
- **Mechanism-only reading:** architecture memorised, evaluation and economics skipped — exactly where interviews probe.
- **No rebuild:** familiarity mistaken for ability; the first implementation question ends the conversation.
- **Undated notes:** teardown facts decaying silently through renames and deprecations.
- **Beginner sequencing errors:** NVIDIA inference and evolutionary search before Python, APIs, and retrieval basics.

## Decision table

| List item | Study as | Primary source type | Status label (Dec 2026) |
|---|---|---|---|
| Anthropic context engineering | Method: attention budget, just-in-time retrieval, compaction | Anthropic research post 2025-09-29 | Current |
| OpenAI eval-driven development | Method: evals early/often, own harness in CI | OpenAI docs/cookbook, openai/evals repo | Method current; hosted Evals platform reported shut down |
| Cursor coding agents | Codebase-context system: indexing, Tab, fast-apply | Changelog; teardowns author-inferred | Reportedly renamed Grok Build — verify |
| Perplexity | Answer-pipeline pattern | API/embeddings docs only | Internals author-inferred |
| Vercel AI SDK | Streaming-UI protocol pattern | Vercel changelog/blog (7.x) | Current, fast churn — pin versions |
| LangChain orchestration | LangGraph runtime + create_agent layering | LangChain docs (1.0 GA 2025-10-22) | Current |
| ElevenLabs voice | Voice-vendor evaluation | ElevenAgents docs | Renamed from Conversational AI |
| DeepMind AlphaEvolve | Evaluator-design exemplar | Blog + arXiv:2506.13131 white paper | Closed research system, not a tool |
| Stripe fraud | Network-signal fraud product | Stripe engineering + product pages | Current; scale figures vendor claims |
| Hugging Face | Open-weight working surface + diligence | Hub docs | Current; TGI reportedly archived |
| Microsoft AutoGen | History/migration only | Microsoft Agent Framework blogs | Deprecated/archived (reported); study successor |
| NVIDIA inference | Serving stack awareness | NVIDIA Dynamo/NIM docs | Current; GPU-gated, vLLM/SGLang first |

## Sources

- Seed: Simranjeet Singh, 2026-12-29, https://lnkd.in/p/dXXiGcvG — 12-company applied-AI study list; opinion, not curriculum. Copy flag: near-identical earlier list by Akshaya Panigrahi, 2026-12-23, https://www.linkedin.com/posts/aiwithakshaya_aiengineering-llm-aiagents-activity-7541491533888540673-AlWr — circulating community list, neither proven original.
- Primary sources per item: Anthropic, https://www.anthropic.com/research/effective-context-engineering-for-ai-agents (2025-09-29); OpenAI evals repo https://github.com/openai/evals and cookbook https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals ; Cursor changelog https://cursor.com/changelog/page/11 ; Perplexity embeddings docs https://docs.perplexity.ai/docs/embeddings/contextualized-embeddings ; Vercel AI SDK 7 https://vercel.com/changelog/ai-sdk-7 and 7.1 https://vercel.com/blog/ai-sdk-7-1 ; LangGraph 1.0 https://docs.langchain.com/oss/python/releases/langgraph-v1 ; ElevenAgents docs https://elevenlabs.docs.buildwithfern.com/docs/help-center/product/eleven-agents/what-is-eleven-agents ; AlphaEvolve https://arxiv.org/abs/2506.13131 and https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms ; Stripe Radar https://stripe.com/radar and https://stripe.com/br/blog/how-we-built-it-stripe-radar ; Hugging Face Hub docs https://huggingface.co/docs/hub/llms-full/docs.txt ; Microsoft Agent Framework https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-apr-2026/ ; NVIDIA Dynamo https://docs.nvidia.com/dynamo/dev/knowledge-base/modular-components/backends/tensor-rt-llm/overview and NIM https://docs.nvidia.com/nim/large-language-models/2.1.6/reference/api-reference .
- Status/rename dates for AutoGen, OpenAI hosted Evals, Cursor/Grok Build, and TGI rest on multiple consistent Dec-2026 secondary reports whose primary announcement URLs were not verified in the sweep — reported caveats, re-verify before publishing as fact.
