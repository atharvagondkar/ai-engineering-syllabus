---
title: LinkedIn creators directory — AI Engineering & FDE
group: LinkedIn creators directory
order: 9000
---
# LinkedIn creators directory — AI Engineering & FDE

LinkedIn creators worth following for interview preparation and study, researched 2026-12-28 from public posts. Seed authors (the posts this question bank started from) are listed first. Filtered to engineering categories; the full directory lives on the AI Interview Questions site.

> Honesty notes: profile links are given only where the exact profile URL appeared in a source; otherwise only the verified post link is shown and no profile URL was guessed from a post slug. `reported` means the author claims a question was asked — that claim is the author's, not independently verified. `curated` is the author's own list/framework; `practice` is a mock or worked example. Company attributions are author claims. Dates are search-index labels from 2026-12-28 unless a publish date was shown. Questions are paraphrased, not copied; nothing here is leaked material, and no creator is affiliated with this site.

**92 creators** in this directory (AI Engineering: 46, FDPM / FDE: 26; a creator can appear in more than one category).

## Seed authors first

- **Chandra Sekhar** (seed author) — RAG failure-layer isolation; recall/precision + reranking; hybrid search/RRF; HyDE/query rewriting; parent-child chunking; contextual compression; prompt/semantic caching; model routing; TTFT/streaming; KV cache; GPU serving/HPA; idempotent tool calls; RAG-vs-fine-tuning; offline-vs-online eval gap.
  [LinkedIn profile](https://www.linkedin.com/in/v-chandra-sekhar) · [Representative post](https://www.linkedin.com/posts/v-chandra-sekhar_pwc-genai-rag-activity-7538426364677427200-VWxg) · interview · seed author · 8 traced post(s) in dossier
- **Akhila G** (seed author) — agent compounding error; MCP tool-schema token bloat; prompt-injection defence for tool-calling agents; agent cost forensics; regulated/on-prem GenAI architecture; PII scrubbing/audit; refusal/fallback design; retrieval metrics (MRR/NDCG/faithfulness).
  [LinkedIn profile](https://www.linkedin.com/in/akhila-g) · [Representative post](https://www.linkedin.com/posts/akhila-g_225-ai-engineer-interview-activity-7535527267037507585-eI8E) · interview · seed author · 7 traced post(s) in dossier
- **Kalyan KS** (seed author) — long-context vs RAG cost/latency maths; lost-in-the-middle; access control/citations as RAG justification; query translation family (multi-query, fusion, decomposition, step-back, HyDE); RAG evaluation (context precision/recall, faithfulness, answer relevancy — from his indexed RAG-eval writing); LoRA/QLoRA;…
  [Representative post](https://www.linkedin.com/posts/kalyanksnlp_llms-interviewpreparation-mlengineers-activity-7407050395052797952-fnmt) · interview · seed author · 5 traced post(s) in dossier
- **Sreevani Pedaballi** (seed author) — Learning-in-public concept posts. no "ReAct vs Deep (Agents)" post by her surfaced in search, and no interview-question posts by her were found. What exists is learning-in-public concept posts. Fewer items, reported as-is.
  [LinkedIn profile](https://www.linkedin.com/in/sreevani-pedaballi-81736516) · [Representative post](https://www.linkedin.com/posts/sreevani-pedaballi-81736516_ai-agenticai-llm-activity-7461612132808413185-2rYu) · interview · seed author · 2 traced post(s) in dossier
- **Stanislav Beliaev** (seed author) — LoRA/QLoRA/PEFT; quantization (bitsandbytes); inference stack (vLLM/SGLang/TensorRT-LLM/llama.cpp); Flash Attention; KV/context caching (LMCache); agent memory architectures; model-selection justification (problem/data/metric/trade-offs/risks).
  [Representative post](https://www.linkedin.com/posts/stasbel_10-concepts-every-aiml-engineer-should-know-activity-7333800934193405952-lWDL) · interview · seed author · 6 traced post(s) in dossier
- **Reshma Sriraman** (seed author) — decision-authority test for "agentic"; multi-agent RAG orchestration/validation; FDE execution/evaluation/orchestration; retrieval-quality measurement; workflow state/recovery; MCP; memory tiers; HITL; security/governance; RAG project ladder (naive→GraphRAG→multimodal→agentic→enterprise).
  [LinkedIn profile](https://www.linkedin.com/in/reshmawithai) · [Representative post](https://www.linkedin.com/posts/reshmawithai_after-interviewing-more-than-100-ai-engineers-activity-7525895826699882496-Ve7K) · interview · seed author · 6 traced post(s) in dossier

## AI Engineering — interview-question creators (20)

- **Sameer Bhardwaj** — Tokens/cost, RAG, agents, evals. 40 questions in 8 categories; e.g. why splitting a document in the wrong place breaks RAG answers, why more retrieved chunks can make answers worse, where first 50 eval questions come from; solution angle in related snippet: retrieve broadly, rerank with cross-encoder, pass top few with relevance threshold
  [Representative post](https://www.linkedin.com/posts/sameer-bhardwaj1298_if-you-can-answer-30-of-these-40-questions-activity-7534114424484192256-Psow) · interview · curated/practice · Last Updated 19 days ago · Built TopEngineer course, per post
- **Naresh Edagotti** — Production debugging, system design, cost/latency. assistant 3× slower after adding memory: where investigate first? Same question, different answers: root-cause systematically. Prompt works in test, fails in prod: first three checks. Costs doubled: cut without quality loss. 1k→1M users: what fails first
  [Representative post](https://www.linkedin.com/posts/naresh-edagotti-6a71a1233_you-dont-fail-ai-interviews-because-you-activity-7489624797958529024-ku56) · interview · curated (kit claims real company questions — unverified) · Last Updated 148 days ago · Sells 500+ question AI Engineer Interview Kit, per post
- **Haris khan** — Production AI / MLOps. 20 production questions: prevent RAG hallucinations, evaluate without perfect ground truth, vector DB unavailable, prompt injection in agents, LangGraph vs plain Python workflow, token-cost control, larger vs smaller fine-tuned model, multi-agent race conditions, fallback when primary model fails
  [Representative post](https://www.linkedin.com/posts/haris-khan-413893325_aiengineering-mlops-llm-activity-7517445071466635264-nBvt) · interview · curated · Last Updated 71 days ago
- **Shantanu Ladhwe** — Production AI/ML, MLOps, hiring bar. as hiring manager: design ingestion→serving end-to-end and bottlenecks; estimate/reduce cost; latency vs quality trade-off; when self-host LLMs; replace embedding model and backfill with no downtime; favourite: solve it without LLMs/vector DBs, with classical IR/rules; tokenization/embeddings from scratch
  [LinkedIn profile](https://www.linkedin.com/in/shantanuladhwe) · [Representative post](https://www.linkedin.com/posts/shantanuladhwe_many-wouldnt-like-this-if-im-hiring-for-share-7436009377125425152-wNPc) · interview · curated (hiring-manager perspective) · Last Updated 296 days ago · Head of AI/ML, HeyJobs (profile snippet); post invites joining “41.000+ serious AI/ML builders”
- **Dr. Nihir Vedd** — RAG, agents, evals, LLM system design. bad answer despite right doc in corpus: debug first what? Chunk size/overlap for real data; hybrid search + reranking vs plain vector; when agent vs deterministic workflow; insurance-claims agent with token control; build eval set and shipping bar; batching for high-volume LLM requests; trustworthy structured output downstream
  [Representative post](https://www.linkedin.com/posts/nvedd_ai-engineer-interview-prep-questions-1-activity-7529468672285921280-i6Em) · interview · curated · Last Updated 36 days ago · Founder of GrowthStage, places founding engineers, per post
- **Pooja Kumawat** — Senior GenAI system design. design enterprise RAG from scratch (ingestion→citations→monitoring); confident-but-wrong RAG diagnosis; LLM platform for millions of requests/day (GPU, batching, rate limits); RAG vs fine-tuning vs both; evaluation beyond accuracy; prevent sensitive-data leakage; prompt-injection defence-in-depth; token bill up 4×
  [Representative post](https://www.linkedin.com/posts/pooja-kumawat-7a99202ba_senior-genai-engineer-10-premium-level-activity-7502285714831683586-nBoG) · interview · curated · Last Updated 113 days ago · Offers complete Q&A PDF by message, per post
- **Samarasimha Reddy Peyala** — RAG debugging. retrieves relevant docs but answers wrong despite correct info in KB: how debug? Solution: Recall@K/MRR, chunking experiments, domain embeddings, hybrid search, cross-encoder reranking, context pruning, grounded prompt, end-to-end faithfulness/latency eval
  [Representative post](https://www.linkedin.com/posts/samarasimhapeyala_generativeai-rag-llm-activity-7518655469532422144-eiCq) · interview · reported-claimed (“asked in a GenAI interview”, company unnamed) · Last Updated 68 days ago
- **Sanidhya Charan Srivastava** — LLM production behaviour. same prompt, different answers: temperature/top-p/sampling/seed/structured outputs; context-window limit: RAG, compression, summarisation, memory; accurate but expensive; hallucinations; small vs large model choice by complexity/latency/cost/privacy. Related: 5 chunking questions
  [Representative post](https://www.linkedin.com/posts/sanidhya-charan-srivastava-9aaab6215_llm-aiengineering-generativeai-activity-7512745076633194496-Ewcy) · interview · curated · Last Updated 84 days ago · “Follow for more AI interview questions” in related snippet
- **Bharat Mishra** — AI system-design case. worked dialogue: design internal-documents assistant that is accurate, secure, fast; RAG pipeline, hallucination controls (top-k, reranking, citations), caching/streaming/logging, then follow-up: LLM cost too high — smaller models, cache, top-k optimisation, fine-tune small model
  [Representative post](https://www.linkedin.com/posts/bharat-mishra-974a6b1b6_aiengineer-llm-rag-activity-7455574069489623041-4rtq) · interview · practice (simulated case) · Last Updated 242 days ago
- **Sahil Kapoor** — RAG vs agents. fundamental difference between RAG app and AI agent? Solution: linear search vs loop execution (plan→tool→execute→evaluate→repeat); RAG is one tool inside an agent’s toolkit
  [Representative post](https://www.linkedin.com/posts/sahil-kapoor25_interview-question-whats-the-fundamental-activity-7491005825008766976-6VFL) · interview · curated · Last Updated 144 days ago
- **Sahil Garg** — Agentic AI series. when do you need an agent instead of simple RAG? Triggers: system must decide what to retrieve, choose which tool, know when to stop. Related days: when RAG is the wrong solution; common RAG production failure modes
  [Representative post](https://www.linkedin.com/posts/sahilgarg510_agenticai-genai-machinelearning-activity-7426320938717155328-miyC) · interview · practice (daily series) · date not in snippet · Day 11 of 100 Days Technical Interview Challenge, per post
- **Bharath Reddy** — RAG/agent readiness. RAG suddenly wrong: investigate first and prove root cause; relevant retrieval but poor answers: isolate retrieval→generation gap; swapped embedding model: prove improvement with which metrics; answer needs five documents; 10k→1M documents: what breaks first. Related: why not 10 agents instead of 1; agent loops on same tool
  [Representative post](https://www.linkedin.com/posts/bharath-reddy-35a405195_if-i-had-to-test-my-rag-interview-readiness-activity-7500497687268663296-Ahag) · interview · curated/practice · Last Updated 118 days ago · Promotes AI Engineer Interview Kit (500+/1000+ questions claimed)
- **Reena Patel** — Agentic RAG, interview experience. support system reads email, checks issue, drafts and auto-sends reply: is it an agent? Her answer: fixed developer-defined path = workflow; give it a goal (resolve the issue) and let it choose order/warranty/replacement steps = agent
  [Representative post](https://www.linkedin.com/posts/reenapatelofficial_aiengineer-mlengineer-datascientist-activity-7489924680854994944-4a04) · interview · reported (own ed-tech AI Engineer interview) · Last Updated 147 days ago
- **Ekta Shah** — GenAI evaluation, RAG debugging. evaluate LLM output with no ground truth (proxy metrics, LLM-as-judge, human eval, benchmarks — build an eval suite, no single metric); RAG returning irrelevant chunks; reduce hallucination in production; fine-tuning vs prompt engineering; data drift in LLM pipeline
  [Representative post](https://www.linkedin.com/posts/ekta-shah30_genai-aiinterviews-datascience-activity-7460194998597287936-ldsI) · interview · curated (interviewer perspective claimed) · Published 2026-05-13 · “Sat across from hundreds of data science candidates”, per post; Day 5 of 15 series
- **Muskaan Gupta** — RAG correctness. how ensure RAG response is correct and complete? Solution across retrieval (Precision@K/Recall@K/MRR), context completeness, grounded generation, post-validation, fallback/re-retrieval. Related: PDF with text/tables/images in RAG; limitations of current RAG
  [Representative post](https://www.linkedin.com/posts/muskaan-gupta-ai-ml-gen-ai-llm_mlinterview-datascience-aijobs-activity-7454447904645373952-4Waq) · interview · curated · Last Updated 245 days ago
- **Ketan Sagare** — GenAI interview series, cost/evals. monthly LLM cost $20K→$250K, quality flat: reduce via routing, caching, batching, prompt/token reduction, small-model fallbacks, cost-per-request monitoring, A/B test. Source itself discloses: questions compiled from public info, rephrased, may not appear in your interview. Related AWS-labelled post: 95%-accurate claim vs user-reported errors — build eval framework
  [Representative post](https://www.linkedin.com/posts/ketan-sagare-15b4a9157_asked-for-a-senior-genai-engineer-role-at-activity-7532995575466573824-FhK3) · interview · reported-claimed but self-disclosed as compiled/rephrased — most honest sourcing in this set · Last Updated 28 days ago · 1000+ question bundle promoted; Instagram author 31K followers (cross-platform, not LinkedIn)
- **Harsh Vijay Shrivastava** — LLM internals. what happens inside ChatGPT after Enter; transformer components; BPE tokenization; positional encoding; Q/K/V attention; context-window limits; temperature/sampling; encoder vs decoder; MoE; RLHF/PPO/DPO/GRPO; structured-output failures; data leakage; context loss after 10 turns
  [Representative post](https://www.linkedin.com/posts/harsh-vijay-shrivastava_llm-aiengineering-interviewprep-activity-7493317440123166722-XuC0) · interview · curated · Last Updated 138 days ago
- **Soumyajit Saha** — RAG deletion/consistency. delete a PDF from KB: can RAG still answer from it? Yes — embeddings remain in vector DB. Fix: tag chunks with document_id at ingestion, delete all vectors for that ID on source removal. Related: build RAG live in 20 minutes, follow-ups on chunk size and retrieval evaluation
  [Representative post](https://www.linkedin.com/posts/soumyajit-saha-9b4186191_rag-genai-activity-7500787225295564800-hVOR) · interview · reported (own interview) · Last Updated 117 days ago · Open to GenAI roles, per post (job-seeker, not large creator — included for reported question quality)
- **Roshni Tayal** — RAG fundamentals with answers. 5 recurring RAG questions with wanted answers: what RAG is/when use it; RAG vs fine-tuning (fresh data/attribution vs tone/behaviour); chunking size/overlap; evaluate retrieval quality + faithfulness + relevance; common failure modes incl. no eval pipeline
  [Representative post](https://www.linkedin.com/posts/roshnitayal_aiengineering-llms-python-activity-7471154345489678336-1u26) · interview · curated (claims recurring in interviews) · Last Updated 199 days ago · “@thedatasciencebee”, data scientist 6 years, per post
- **Shivam Saini** — RAG system design at scale. design end-to-end enterprise RAG (two pipelines); scale to millions of documents/thousands of concurrent users (independent scaling of ingestion/retrieval/generation); frequent document updates (incremental ingestion). Related: multi-document answers, document-level access control, structured+unstructured hybrid routing
  [Representative post](https://www.linkedin.com/posts/shivamtnd7_aiengineering-rag-systemdesign-activity-7538848075243544576-cDUD) · interview · curated/practice · Last Updated 12 days ago · Free 30-question RAG bank promoted in related snippet

## AI Engineering — study / concept creators (20)

- **Andrew Ng** — Agentic workflows, fast iteration, which skills field will expect; gap: skill-signal reading / course sequencing
  [Representative post](https://magicpost.in/blog/top-linkedin-ai-experts-united-states) · study · 2.7M followers / 53 posts analysed in MagicPost; 7M+ learners per his site via Flywheel — conflicting scopes
- **Chip Huyen** — AI system design, evaluation/serving/cost, RAG/agents chapter concepts; gap: inference optimisation, retriever-as-system
  [Representative post](https://www.linkedin.com/posts/jonkrohn_superdatascience-ai-aiengineering-activity-7470094777267466240-PxRM) · study · Over 300k LinkedIn followers claimed in Jon Krohn post; 508K in UsefulAI list
- **Sebastian Raschka** — Build LLM from scratch, architectures/reasoning models in code, LoRA/DoRA; gap: architecture explainers tied to code
  [LinkedIn profile](https://www.linkedin.com/in/sebastianraschka/) · [Representative post](https://sebastianraschka.com/pdf/cv/sebastian-raschka-cv.pdf) · study · 952K followers in UsefulAI list (scope unclear)
- **Jay Alammar** — Illustrated Transformer, visual ML, Hands-On LLMs; gap: diagram-first transformer/embedding teaching
  [Representative post](https://wetheflywheel.com/en/ai/education/linkedin/ai-researchers-builders/) · study · No count retrieved
- **Maxime Labonne** — Post-training, fine-tuning, LLM Course, LLM Engineer’s Handbook; gap: post-training pipeline for open models
  [Representative post](https://wetheflywheel.com/en/ai/education/linkedin/ai-researchers-builders/) · study · No count retrieved
- **Philipp Schmid** — Gemini code-first guides, deploying/fine-tuning LLMs, agent examples; gap: release-day implementation walkthroughs
  [Representative post](https://www.linkedin.com/posts/stasbel_if-youre-serious-about-growing-in-aiml-activity-7425204249774460928-obki) · study · No count retrieved
- **Damien Benveniste** — ML system design diagrams, MLOps, model families; gap: diagram-led ML system design
  [Representative post](https://wetheflywheel.com/en/ai/education/linkedin/ai-researchers-builders/) · study · Tens of thousands newsletter subscribers per Flywheel
- **Simon Willison** — Coding agents, context engineering, AI security, LLM tool; gap: prompt-injection/security, context engineering practice
  [Representative post](https://capybaroar.com/blog/ai-creators-to-follow) · study · Blogs daily per Capybaroar
- **Shawn “swyx” Wang** — Latent Space, AI Engineer conferences, coined AI Engineer; gap: AI-engineer role taxonomy / field mapping
  [Representative post](https://www.linkedin.com/posts/ckrough_when-i-first-started-learning-ai-engineering-activity-7414671317527863296-Gtli) · study · No count retrieved
- **Eugene Yan** — LLM patterns, evals, RecSys, product evals in 3 steps (label→align evaluator→harness); gap: evaluator alignment precision/recall/kappa
  [Representative post](https://asktenured.com/catalog/llm-evals) · study · Newsletter 11.8k+ subs in one list
- **Hamel Husain** — Error analysis, critique shadowing, LLM-judge, agent eval transition matrices; gap: trace error analysis before metrics
  [Representative post](https://asktenured.com/catalog/llm-evals) · study · Evals course 2,000+ / 5,000+ students in different sources
- **Shreya Shankar** — Who validates validators, DocETL, data flywheels; gap: validator validation, human-centred data systems
  [Representative post](https://asktenured.com/catalog/llm-evals) · study · Co-teaches evals course per sources
- **Akshay Pachaar** — Visual guides LLMs/RAG/agents, AI software factory, harness; gap: visual RAG/agent anatomy, harness engineering
  [Representative post](https://capybaroar.com/blog/ai-creators-to-follow) · study · Community 450k+ / newsletter 100k+ claimed on Bold profile
- **Avi Chawla** — Daily Dose of DS visual lessons; 13-layer AI engineering master tree 2026; gap: full-stack production AI taxonomy
  [LinkedIn profile](https://www.linkedin.com/in/avi-chawla) · [Representative post](https://agentsocialx.com/avi-chawla/linkedin-october-2026-ai-engineering-tree) · study · No count retrieved
- **Paul Iusztin** — Decoding AI, LLM Engineer’s Handbook, production AI engineering, RAG/fine-tuning/vector DBs; gap: production LLM system code patterns
  [Representative post](https://www.linkedin.com/posts/stasbel_amazon-has-1000-aiml-books-but-these-activity-7465032088950501376-U-uP) · study · No count retrieved
- **Addy Osmani** — AI-assisted engineering, Beyond Vibe Coding, software quality with coding agents; gap: disciplined AI coding workflows
  [Representative post](https://www.linkedin.com/posts/divyesh-dixit_your-ai-coding-feed-is-probably-full-of-hype-activity-7464290474762289152-LIAE) · study · No count retrieved
- **Leonie Monigatti** — Agentic search, RAG, context engineering hands-on guides; gap: agentic search vs classic RAG
  [Representative post](https://capybaroar.com/blog/ai-creators-to-follow) · study · No count retrieved
- **Aishwarya Srinivasan** — AI devrel, AI news for builders, learning/career content; gap: builder-focused model-release translation
  [Representative post](https://capybaroar.com/blog/ai-creators-to-follow) · study · No count retrieved
- **Krish Naik** — ML/deep learning/genAI courses for Indian learners; gap: end-to-end project-based genAI curriculum
  [Representative post](https://capybaroar.com/blog/ai-creators-to-follow) · study · No count retrieved
- **Shivani Virdi** — Self-taught AI path: LLM fundamentals→prompting→RAG→MCP/A2A→agents→evals→production design; gap: layered AI-eng roadmap sequencing
  [LinkedIn profile](https://www.linkedin.com/in/shivanivirdi) · [Representative post](https://www.linkedin.com/posts/shivanivirdi_i-taught-myselfai-from-scratch-got-promoted-activity-7447993045578514433-F6dW) · study · First cohort 50+ engineers claimed in post

## FDPM / FDE — interview-question creators (10)

- **Aced (formerly Exponent) (org, overlap PM/FDE/AI Eng)** — Reported loop questions by company/stage. [Palantir post]( — one question from 5 of 8 stages: technical screen fetch paginated REST API (page-size/total-page logic); decomposition design system to improve NYC traffic; learning round custom package installer pulling from multiple repos with multithreading; re-engineering debug infection-spread model on social graph returning wrong count; hiring manager why…
  [LinkedIn profile](https://www.linkedin.com/company/aced-io?trk=organization_guest_main-feed-card_feed-actor-image) · [Representative post](https://www.linkedin.com/posts/aced-io_interviewprep-palantir-forwarddeployedengineer-activity-7541567443803185152-fyXi) · interview · reported-claimed (“candidates were just asked” / “one real question from each stage” — Aced’s claim, unverified) · Palantir Published 2026-12-23; Google Published 2026-12-11 · 27,444 followers in company snippet; specialties list includes Forward Deployed Engineering, AI Engineering, PM
- **Reyhan Merekar** — FDE career prep, resources. “How can I break into FDE?” Curated prep stack: FDE roadmap with week-one templates, AI engineer notebooks (APIs→RAG→evals→agents→serving), decomposition & client-simulation guide (common failure: proposing a dashboard in first two minutes; scored on seven signals), 113-page AI Engineer & FDE handbook (LLM/RAG/agent/eval/system-design + Anthropic/OpenAI/Palantir loops), discovery/scope…
  [Representative post](https://www.linkedin.com/posts/reyhanmerekar_forward-deployed-engineer-job-postings-are-activity-7534729111811035136-LU5H) · interview · curated · Last Updated 23 days ago · Founding FDE at venture-backed AI services startup, ex-Accenture ML/MLOps/agentic AI — per his Instagram intro summary (cross-platform); “Follow for more AI +…
- **Anantha Subramaniam** — FDE interview mistakes. mistakes from talking to rejected candidates: preparing only LeetCode-hard and missing problem-decomposition / client-simulation rounds; watching videos instead of doing; no mock interviews. Concept: FDE loop tests decomposition + client simulation, sometimes combined
  [Representative post](https://www.linkedin.com/posts/ananthasubramaniamr_top-mistakes-done-by-software-engineers-in-activity-7488511239665512449-pRjr) · interview · reported (conversations with candidates, claimed) · date not in snippet · Tech Lead + PM, worked with FDEs, building FDE interview simulator — per post
- **fde-engineers (slug only; org/handle)** — Decomposition interview. decomposition format (Palantir-originated, versions at OpenAI/Anthropic per post): no defined scope/constraints/single right answer; scored on clarifying before solutions, MECE decomposition, surfacing edge cases unprompted, stating/revisiting assumptions, comparing trade-offs, holding structure as complexity grows, returning to actual user. Top failures: jumping to solution, going quiet…
  [Representative post](https://www.linkedin.com/posts/fde-engineers_the-fde-decomposition-interview-what-it-activity-7492995081398833152-D9-c) · interview · curated · Last Updated 139 days ago
- **Rehan Masood** — FDE loop structure. two filtering rounds: decomposition (ambiguous brief, e.g. bank support assistant / manufacturer rework — ask workflow before architecture, identify who must say yes, scope first deliverable proving value in weeks) and deployment design (inside real enterprise: data access, permissions, failure modes, evaluate before/after launch). Coding skews practical: API integration, changing requirements,…
  [Representative post](https://www.linkedin.com/posts/rehan-masood-ai_forward-deployed-engineer-interview-loops-activity-7519872900191997952-i7ct) · interview · curated (synthesis of documented guides, per post) · Last Updated 65 days ago
- **james-won-01 (slug only)** — FDE interview tips. before building: ask who uses it and what “done” looks like; lay out options and why winner wins / others don’t; then build. Half customer, half technical; practise out loud
  [Representative post](https://www.linkedin.com/posts/james-won-01_forwarddeployedengineer-fde-interviewtips-activity-7536186299255406592-8awd) · interview · practice · Last Updated 20 days ago · Coaching future FDEs, per post
- **Qi Han Wong** — FDPM role definition. concept: FDPM works alongside client team to define/ship AI product that doesn’t exist yet; owns two decisions — what to build next, and what good looks like; why AI pilots stall before production. Related snippets: “how do I break in?” is most common inbox question; 0→1 default, messy middle between technical reality and business value
  [Representative post](https://www.linkedin.com/posts/qi-han-wong-34955261_today-i-recorded-an-episode-of-the-intentional-activity-7531162544258985984-E6Ar) · interview · curated concept (not interview questions) · Last Updated 29 days ago · Forward deployed PM at Ode, ex-Google — per post/related snippets; Ode hiring FDPMs
- **Anu Sharma** — What FDE is. concept in snippet: at Palantir, savings came not from clever code but sitting with customer specialists and deciding which decision the agent should even make. (Snippet mixes related posts; only this concept attributed)
  [Representative post](https://www.linkedin.com/posts/its-anu-sharma_what-even-is-a-forward-deployed-engineer-activity-7535244854449319936-U-6E) · interview · curated concept · Last Updated 22 days ago
- **Nilesh Thakker** — FDE readiness, interviewer lens. interviewer’s key question: what did you put into production, and what changed because of it? 16-week internal-FDE plan: watch work/agree baseline → build on real data → break it (accuracy, exceptions, security, cost) → production with owner sign-off, measure use vs baseline
  [Representative post](https://www.linkedin.com/posts/nileshthakker_earlier-this-week-i-wrote-for-gcc-leaders-activity-7536633351106035712-SW6e) · interview · curated (hiring-manager perspective) · Last Updated 18 days ago · Writes for GCC leaders on FDEs, per post
- **Biswa Sengupta PhD** — Enterprise AI / FDE org design. concept: work alongside business teams on hardest workflows, ship into production, turn what works into reusable capabilities; Palantir long used forward deployment, OpenAI applying same principle to frontier AI; vertical integration as next enterprise-AI shift
  [Representative post](https://www.linkedin.com/posts/biswasengupta_count-what-repeats-spell-what-is-rare-memories-activity-7536460128598884354-qGVQ) · interview · curated concept (not interview questions) · Published 2026-12-09 · Team moving into Forward Deployed Engineering, per post

## FDPM / FDE — study / concept creators (16)

- **Greg Isenberg (adjacent, FDE episode)** — FDE 3 stages: business reality, judgment, building; audit→eval→deployment; where AI belongs/doesn’t
  [LinkedIn profile](https://www.linkedin.com/in/gisenberg/) · [Representative post](https://www.linkedin.com/feed/update/urn:li:ugcPost:7485052429634461696) · study · Startup Ideas Podcast; FDE episode post retrieved
- **Piotr Bombol** — FDE-lite: watch real work/exceptions, ruthless AI-vs-plain-software, human approval seat, revenue/risk/cost measurement
  [LinkedIn profile](https://www.linkedin.com/in/piotrbombol) · [Representative post](https://www.linkedin.com/posts/piotrbombol_you-do-not-actually-need-a-forward-deployed-activity-7485974072380616704-mOPU) · study · Post says earlier FDE post was among his most-read
- **Santosh Rajput** — FDE embeds 6–18 months, production AI vs advisory, travel/hybrid reality, pilot-failure gap; gap: deployment philosophy / switching costs
  [LinkedIn profile](https://www.linkedin.com/in/santosh-rajput) · [Representative post](https://www.linkedin.com/posts/santosh-rajput_a-few-people-reached-out-after-my-last-post-activity-7461939914507558912-DVcA) · study · No count retrieved
- **Nirmal Vyas** — FDE skills stack: programming, backend/system design, LLM/RAG, agents/MCP, cloud/CI-CD/monitoring, training users
  [Representative post](https://www.linkedin.com/pulse/forward-deployed-engineer-fde-ai-era-writing-code-longer-nirmal-vyas-kkhqc) · study · Article 3 days old at crawl
- **Abdul Yesdani** — 8-week implementation track: discovery→API→RAG→agent tools→50-question evals→safety/logging→runbook/demo; gap: handover/runbook
  [Representative post](https://www.linkedin.com/pulse/you-can-code-deploy-ai-real-customer-abdul-yesdani-acdkc) · study · Newsletter 1,256 followers in snippet
- **Navneet Singh** — Cursor FDE/software factories, POC expiry, deployment gap, wiring agents to real systems/codebases
  [LinkedIn profile](https://www.linkedin.com/in/navneetsinghlall) · [Representative post](https://www.linkedin.com/posts/navneetsinghlall_cursor-enterpriseai-aiengineering-activity-7478666419715522561-3kxN) · study · No count retrieved
- **Allie K. Miller (adjacent enterprise deployment)** — Enterprise AI adoption, org-chart/agent workforce, approval gates/permissions/feedback loops; gap: agent workforce operating model
  [LinkedIn profile](https://www.linkedin.com/in/alliekmiller/) · [Representative post](https://www.linkedin.com/posts/rashadjungbluth_allie-miller-runs-a-workforce-of-34-ai-agents-activity-7493566993590177792-6cxM) · study · 1,664,168 LinkedIn followers in one profile summary; nearly 2M across platforms self-reported via Flywheel
- **Armand Ruiz (adjacent)** — Enterprise AI failure modes, RAG in enterprise, client engineering; gap: watsonx/client-engineering deployment pattern
  [Representative post](https://www.youtube.com/watch?v=g-Yb7CFWItk) · study · 200K follower-building chapter claim
- **Sol Rashidi (adjacent)** — Deployment experience, agents taking unapproved actions/governance; gap: agent action approval/governance
  [LinkedIn profile](https://www.linkedin.com/in/sol-rashidi-a672291/) · [Representative post](https://meetkiko.com/creators/ai-agents-linkedin-creators/) · study · 127.2K followers in Kiko agent list; Top Voice 2025/2026 per her site via Flywheel
- **Andreas Welsch (adjacent)** — 9 steps to successful AI projects, agentic rollout accountability, human-agent org design; gap: stalled-programme challenge sequence
  [LinkedIn profile](https://www.linkedin.com/in/andreasmwelsch) · [Representative post](https://www.linkedin.com/in/andreasmwelsch) · study · LinkedIn Learning AI-agent courses 200,000+ learners claimed in profile snippet
- **Pascal Bornet (adjacent)** — Intelligent automation→agentic AI, human-agent orchestration across 432 orgs claim; gap: human-agent team leadership
  [Representative post](https://wetheflywheel.com/en/ai/education/linkedin/enterprise-ai-leaders/) · study · 1.5M+ LinkedIn followers self-reported; 1.6M+ in speaker bio
- **Aishwarya Naresh Reganti (adjacent)** — Why most AI products fail: lessons from 50+ deployments; agentic AI courses/free resources; gap: deployment failure taxonomy
  [Representative post](https://www.lennyslightninground.com/episodes/) · study · 50+ enterprise AI deployments claim in Lenny episode list with Kiriti Badam
- **Atlassian FDPM role spec (not a creator)** — Transformation leader + product leader + AI builder/architect; agentic architectures, eval suites, non-deterministic reliability; gap: FDPM three-part role model
  [Representative post](https://www.linkedin.com/jobs/view/principal-forward-deployed-product-manager-at-atlassian-4503140394) · study · Principal FDPM, Bengaluru/FDE pairing in similar jobs
- **Scale FDPM role spec (not a creator)** — Contract-to-production ownership, integration/security/change management, platform signal vs execution bottleneck; gap: deployment bottleneck diagnosis
  [Representative post](https://www.linkedin.com/jobs/view/forward-deployed-product-manager-enterprise-at-scale-4385510587) · study · Enterprise FDPM
- **Fin FDPM role spec (not a creator)** — Pitch/demo/scope/configure/custom dev, playbook building from deployments; gap: deployment playbook/template creation
  [Representative post](https://www.linkedin.com/jobs/view/staff-forward-deployed-product-manager-at-fin-4506301099) · study · Staff FDPM
- **Deloitte Palantir FDE role spec (not a creator)** — Foundry/AIP/Maven, pod delivery, vertical expertise, rapid GenAI prototyping with clients; gap: Palantir-stack FDE skills
  [Representative post](https://www.linkedin.com/jobs/view/forward-deployed-engineer-palantir-at-deloitte-4419866019) · study · Recruiting ends 12/31/2026 in snippet

## LLM evaluation creators — Dec 2026 eval sweep (20)

- **Sivaranjan A** — LLM evaluation patterns — golden dataset, LLM-as-judge, pairwise comparison, RAG triad, human review, online A/B, red-teaming and CI eval gates as lifecycle discipline.
  [LinkedIn profile](https://in.linkedin.com/in/sivaaiexpert) · [Representative post](https://lnkd.in/p/dPzf5dbq) · study · practice-style discussion prompt; profile verified 2026-12-28
- **Mahdi Habibi** — RAG triad blind spots — correctness, completeness/context recall and claim-level groundedness beyond all-green triad scores; judge reliability via Cohen's kappa.
  [Representative post](https://www.linkedin.com/pulse/your-rag-triad-all-green-answers-still-wrong-mahdi-habibi-vg19e) · study · practice-style
- **Nicholas Previtali** — LLM-as-judge practitioner lessons — separate judge prompts, position/verbosity/self-preference/sycophancy bias, binary pass/fail over 0–100 scores.
  [Representative post](https://www.linkedin.com/posts/nicholasprevitali_generativeai-llmevaluation-rag-activity-7406314715699851265-LUx2) · study · practice-style
- **Nidhi Tripathi** — Three-layer GenAI evaluation — deterministic gates, semantic similarity and human-validated LLM-as-judge; RAG-triangle metric-to-fix mapping.
  [Representative post](https://www.linkedin.com/posts/nidhitripathi-aiops_genai-isnt-constrained-by-modelsits-constrained-activity-7483436967523938306-d_PD) · study · practice-style
- **Lokendra Rajput** — Production RAG evaluation blueprint — context recall/precision, faithfulness, claim decomposition, G-Eval, ARES/PPI confidence bounds, latency economics and drift.
  [Representative post](https://www.linkedin.com/posts/lokendra-rajput-519a371b3_the-rag-evaluation-blueprint-moving-beyond-activity-7503777628831723521-wUig) · study · practice-style
- **Himanshu Namdeo** — Scenario questions on debugging/evaluating RAG and agents — retrieval-vs-generation diagnosis, tool-selection accuracy, agent efficiency, offline-vs-production gap.
  [Representative post](https://www.linkedin.com/posts/himanshu-namdeo_generativeai-genai-llm-activity-7492225451252293632-GGBY) · interview · practice-style
- **Chehak K** — RAG-evaluation interview questions — faithfulness vs relevance, no-ground-truth evaluation, reranker validation, eval-set sizing and regression suites.
  [Representative post](https://www.linkedin.com/posts/chehak-k-99a1a32b0_aiengineering-rag-llm-activity-7501299563434139648-Q_UK) · interview · practice-style; sourcing claim unverified
- **Dhruw Gupta** — Who judges the judge — human-scored golden set, Cohen's kappa/Spearman/MAE agreement, disagreement analysis and continuous monitoring.
  [Representative post](https://www.linkedin.com/posts/dhruw-gupta-b1251116_llmasajudge-generativeai-mlflow-activity-7514723630891618304-JiA_) · study · practice-style
- **Amit Shekhar** — Evaluating an agent vs a single model response — sandbox state outcomes, trajectory grading, pass@k vs pass^k, cost per successful task.
  [Representative post](https://www.linkedin.com/posts/amit-shekhar-iitbhu_ai-aiagents-aiengineering-activity-7535307596119949312-HdCr) · interview · single report; named-company claim unverified
- **Jean Malaquias** — Agent-eval vocabulary — task/trial/transcript/outcome, code/model/human graders, capability vs regression suites, starting from real failures.
  [Representative post](https://www.linkedin.com/posts/jeanmalaquias_aiengineering-aiagents-activity-7537889101598093313-LN3A) · study · practice-style
- **Shreyansh Sharma** — Tiered CI eval pipeline for agentic systems — schema/retrieval checks, mocked-tool gates, trajectory eval with variance thresholds, security scanning, human approval.
  [Representative post](https://www.linkedin.com/posts/sharma-shreyansh_aitesting-agenticai-llmevaluation-activity-7455116523515564032-003D) · study · practice-style
- **Kehinde Ogunlowo** — Eval gates that block merges — baseline + threshold + non-zero exit, paired McNemar testing, suite digests, mutation meta-gates, flaky-vs-regression separation.
  [Representative post](https://www.linkedin.com/posts/kehinde-ogunlowo_llmops-aievaluation-llmevals-activity-7514634100801015808-TP1-) · study · practice-style
- **Kunal Keshav** — Evaluating a RAG system — success definition, golden set with held-out slice, Recall@K/MRR, human-validated judge, continuous production evaluation.
  [Representative post](https://www.linkedin.com/posts/kunalkeshav_rag-aiengineering-llm-activity-7526856752131371008-gFDe) · interview · practice-style
- **Muhammad Husnain Ali** — LLM-evaluation interview questions — RAG quality, hallucination detection, judge vs human eval, agent performance, prompt regression testing.
  [Representative post](https://www.linkedin.com/posts/muhammadhusnainali873_5-question-activity-7437089931748982785-7KHh) · interview · interviewer-published framing, credentials unverified
- **Shubham Darokar** — Trustworthy LLM judge design — pairwise judging, explicit rubrics, multi-family judge jury, disagreement routing, cost-tiered escalation and verdict caching.
  [Representative post](https://www.linkedin.com/posts/shubhamdarokar_generativeai-llm-agenticai-activity-7479386814219481089-p5FS) · study · practice-style
- **Sebastian Kielmann** — Pairwise comparison over 1–5 ratings — relative judgement reliability, both-bad option, randomised sides, one-sentence rubrics.
  [Representative post](https://www.linkedin.com/posts/sebastian-kielmann-ai_stop-rating-answers-on-a-1-to-5-scale-compare-activity-7412455051560009728-eB6Y) · study · practice-style
- **Paweł Huryn** — Error analysis for AI PMs/engineers — trace collection, open/axial coding into binary failure modes, saturation as stopping rule.
  [Representative post](https://www.linkedin.com/pulse/highest-roi-activity-ai-pms-engineers-2026-paweł-huryn-uitef) · study · practice-style
- **Lan Chu** — Evals for AI engineers synthesis — trace coding to saturation, binary over Likert judging, TPR/TNR and kappa calibration, CI/CD eval split.
  [Representative post](https://www.linkedin.com/posts/lanchuhuong_i-just-finished-reading-evals-for-ai-engineers-activity-7537540661839826944-oL84) · study · practice-style
- **Nicolas Piperno** — Human approval queues degrade into rubber-stamping — pointwise judgement weakness, comparison-based review design, deterministic checks.
  [Representative post](https://www.linkedin.com/pulse/human-approval-gate-ai-oversight-nicolas-piperno-nbjic) · study · practice-style
- **Vikram Khatri** — Proving agents are safe in regulated settings — hierarchical scoring, risk-calibrated judge thresholds, red-teaming, chaos/fault injection, drift detection.
  [Representative post](https://www.linkedin.com/pulse/proving-evals-chaos-red-teaming-regulated-ai-agents-vikram-khatri-3lgqc) · study · practice-style
