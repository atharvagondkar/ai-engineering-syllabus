---
title: Home
group: Start here
order: 0
---
# AI Engineering Syllabus

AI engineering syllabus: LLMs, RAG, agents, evals, inference, MLOps, cloud deployment and forward-deployed engineering — topic-by-topic lessons.

**557 pages.** Use the sidebar to browse by section, `Ctrl+K` (or `/`) to search everything, and the theme button for light/dark. Select any text for copy / explain actions.

## Featured: How Transformers Work

Start here for the architecture behind every LLM — Q/K/V derivation, scaled dot-product attention, multi-head/GQA, RoPE, SwiGLU, KV cache, worked matrices and PyTorch code: **[How Transformers Work — Complete Deep Dive](0020a-how-transformers-work.html)**

## Sections

- **TRACK B — AI foundations, LLMs, RAG, agents & evals** — 113 pages
- **TRACK C — AI Engineering (builder track)** — 129 pages
- **Latest — Dec 2026 update** — 312 pages

## How to use this

1. Read in sidebar order for a structured pass, or search for a topic before an interview.
2. For each page: definition and intuition first, then theory/equations, worked example, diagram, failure modes and follow-ups.
3. Cases and questions: attempt before reading the worked solution sections.

## Sourcing and honesty

- Hypothetical numbers are labelled as teaching data.
- Interview questions are tagged reported vs practice-style; practice items carry no company attribution and nothing here is leaked.
- Lesson and case pages are topic-specific study material with definitions, worked examples/calculations, diagrams, comparisons, traps and follow-up answers. Current vendor/protocol claims cite primary sources where included; re-verify fast-changing names, limits and pricing before relying on them.

<!-- creators-directory-link -->
## LinkedIn creators directory

Creators worth following for interview prep and study, with profile and representative-post links: [LinkedIn creators directory](creators-directory.html)

## New — harness anatomy + AI-engineering videos (Dec 2026)

- [Guides vs sensors x computational vs inferential: outer-harness control taxonomy and steering loop](0502-guides-vs-sensors-x-computational-vs-inferential-outer-harness-control-taxonomy-and-steeri.html)
- [Harness evaluation beyond pass rate: transferability, maintainability, recovery, context efficiency, governance](0503-harness-evaluation-beyond-pass-rate-transferability-maintainability-recovery-context-effic.html)
- [12-Factor Agents: own prompts/context/control-flow/state, micro-agents, agent as stateless reducer](0504-12-factor-agents-own-prompts-context-control-flow-state-micro-agents-agent-as-stateless-re.html)
- [Software factory engineering: forward/back pressure, expected-pain planning, SlopCodeBench and anti-slop gates](0505-software-factory-engineering-forward-back-pressure-expected-pain-planning-slopcodebench-an.html)
- [Encoder guardrail sidecars: fine-tuning ModernBERT-class classifiers for injection/RAG/MCP checkpoints](0506-encoder-guardrail-sidecars-fine-tuning-modernbert-class-classifiers-for-injection-rag-mcp.html)
- [GEPA reflective optimization: trace reflection, Pareto candidate pools, Optimize Anything for prompts/skills/harnesses](0507-gepa-reflective-optimization-trace-reflection-pareto-candidate-pools-optimize-anything-for.html)

Creators from these sweeps are in the [creators directory](creators-directory.html).
<!-- seed10-11-bumped -->

## New — agent harness components (Dec 2026)

- [Policy placement: trusted policy outside the workspace, repo config that can only tighten](0508-policy-placement-trusted-policy-outside-the-workspace-repo-config-that-can-only-tighten.html)
- [Sandbox, approval and permission compared: Claude Code, Codex and OpenCode control models](0509-sandbox-approval-and-permission-compared-claude-code-codex-and-opencode-control-models.html)
- [Single-request trace: context assembly, permission gate, tool execution and verification end to end](0510-single-request-trace-context-assembly-permission-gate-tool-execution-and-verification-end.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- harness-components-bumped -->

## New — incident / RCA agents (Dec 2026)

- [Typed telemetry tools for incident agents: bounded queries, output caps and cost per investigation](0511-typed-telemetry-tools-for-incident-agents-bounded-queries-output-caps-and-cost-per-investi.html)
- [Caller, proxy, callee: viewpoint-aware evidence, pod/node breakdowns and absolute-scale impact](0512-caller-proxy-callee-viewpoint-aware-evidence-pod-node-breakdowns-and-absolute-scale-impact.html)
- [Downvote-driven shadow replay and incident-memory poisoning: evaluating agents when nobody labels](0513-downvote-driven-shadow-replay-and-incident-memory-poisoning-evaluating-agents-when-nobody.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- incident-agent-bumped -->

## New — RAG context assembly (Dec 2026)

- [RAG context assembly & chunk-drop observability: packing policy, drop-by-rank reason codes, assembly manifest](0514-rag-context-assembly-chunk-drop-observability-packing-policy-drop-by-rank-reason-codes-ass.html)
- [Tokenizer-accurate rendered-prompt counting and wire-payload canary tests: separators, metadata, truncation eating the question](0515-tokenizer-accurate-rendered-prompt-counting-and-wire-payload-canary-tests-separators-metad.html)
- [Multi-turn RAG eval protocol: realistic-history replay, turn-depth slices, post-assembly in-prompt recall vs recall@k](0516-multi-turn-rag-eval-protocol-realistic-history-replay-turn-depth-slices-post-assembly-in-p.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- rag-context-assembly-bumped -->

<!-- ai-analytics-sweep-bumped -->

<!-- agent-whole-system-bumped -->

## New — agent whole-system (Dec 2026)

- [Instruction-file hierarchy and trust: AGENTS.md, CLAUDE.md and GEMINI.md precedence, @import cost, auto-memory and untrusted repos](0520-instruction-file-hierarchy-and-trust-agents-md-claude-md-and-gemini-md-precedence-import-c.html)
- [Model swap inside a fixed harness: what breaks, what silently degrades, and the swap regression protocol](0521-model-swap-inside-a-fixed-harness-what-breaks-what-silently-degrades-and-the-swap-regressi.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-whole-system-bumped -->

## New — MCP 2027 (Dec 2026)

- [MCP Events delivery semantics: at-least-once delivery, dedupe, ordering, replay and backpressure](0522-mcp-events-delivery-semantics-at-least-once-delivery-dedupe-ordering-replay-and-backpressu.html)
- [Tool-result caching in MCP clients and gateways: ETags vs TTL, invalidation and stale-action risk](0523-tool-result-caching-in-mcp-clients-and-gateways-etags-vs-ttl-invalidation-and-stale-action.html)
- [Always-on and multiplayer agent session engineering: leases, shared state, per-user authorisation](0524-always-on-and-multiplayer-agent-session-engineering-leases-shared-state-per-user-authorisa.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- mcp-2027-bumped -->

## New — ontology pillars (Dec 2026)

- [Ontology engineering in code: OWL vs SHACL vs SKOS division of labour, TBox/ABox, open- vs closed-world, cardinality shapes and CI validation gates](0525-ontology-engineering-in-code-owl-vs-shacl-vs-skos-division-of-labour-tbox-abox-open-vs-clo.html)
- [Instances and mappings: mapping CRM/ERP/documents onto the ontology — virtual vs materialised, unmapped-column detection, mapping drift and lineage](0526-instances-and-mappings-mapping-crm-erp-documents-onto-the-ontology-virtual-vs-materialised.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- ontology-pillars-bumped -->

## New — RAG latency (Dec 2026)

- [Adaptive rerank and retrieval depth: cascade, skip-when-confident, early-exit reranking and depth–quality–latency curves](0527-adaptive-rerank-and-retrieval-depth-cascade-skip-when-confident-early-exit-reranking-and-d.html)
- [Speculative and prefetched retrieval: draft-scope search, confidence validation and prefetch during generation](0528-speculative-and-prefetched-retrieval-draft-scope-search-confidence-validation-and-prefetch.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- rag-latency-bumped -->

## New — Agent Engineer course (Dec 2026)

- [Google ADK hands-on: LlmAgent and sub-agent trees, sessions and state scopes (app/user/session/temp), tools and callbacks, built-in eval, deploying to Agent Runtime](0529-google-adk-hands-on-llmagent-and-sub-agent-trees-sessions-and-state-scopes-app-user-sessio.html)
- [Fundamentals over frameworks: build the agent loop from scratch (no framework), then map the same primitives onto ADK, LangGraph, OpenAI Agents SDK and Microsoft Agent Framework](0530-fundamentals-over-frameworks-build-the-agent-loop-from-scratch-no-framework-then-map-the-s.html)
- [MCP vs CLI tools in practice: tool-surface design, token/schema cost, sandboxing and when to expose a CLI instead of an MCP server](0531-mcp-vs-cli-tools-in-practice-tool-surface-design-token-schema-cost-sandboxing-and-when-to.html)
- [FDE business-value delivery for engineers: baselining the customer's current process, outcome instrumentation, value reporting and the renewal/expansion evidence pack](0532-fde-business-value-delivery-for-engineers-baselining-the-customer-s-current-process-outcom.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-engineer-course-bumped -->

## New — agent token cost / step economics (Dec 2026)

- [Eliminating discovery tool calls: deterministic upfront context injection vs model-directed fetching](0533-eliminating-discovery-tool-calls-deterministic-upfront-context-injection-vs-model-directed.html)
- [Flat retries and two-call tool steps: retry from structured state, not transcript replay](0534-flat-retries-and-two-call-tool-steps-retry-from-structured-state-not-transcript-replay.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-token-cost-bumped -->

## New — Advanced RAG hybrid search (Dec 2026)

- [Diversity-aware candidate selection before reranking: near-duplicate clustering, MMR, and per-document/per-source caps](0535-diversity-aware-candidate-selection-before-reranking-near-duplicate-clustering-mmr-and-per-document-per-source.html)
- [Token-aware, section-structured chunking in code: header inheritance, table/row units, and per-section token budgets](0536-token-aware-section-structured-chunking-in-code-header-inheritance-table-row-units-and-per-section-token-budge.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- advanced-rag-hybrid-bumped -->

## New — Claude Code guidance: approval fatigue, instruction hygiene, verification loops (Dec 2026)

- [Instruction-file content hygiene: only non-inferable rules, emphasis inflation, and auditing CLAUDE.md/AGENTS.md like code](0537-instruction-file-content-hygiene-only-non-inferable-rules-emphasis-inflation-and-auditing-claude-md-agents-md.html)
- [Verification-loop anti-gaming: locked tests, stop hooks and fresh-context review for coding agents](0538-verification-loop-anti-gaming-locked-tests-stop-hooks-and-fresh-context-review-for-coding-agents.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- claude-code-guidance-bumped -->

## New — AI feature marble run (Dec 2026)

- [Simplest-system ladder in code: rules → ML → LLM → RAG → tools → workflow → agent, and the evidence that earns each rung](0539-simplest-system-ladder-in-code-rules-ml-llm-rag-tools-workflow-agent-and-the-evidence-that-earns-each-rung.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- ai-feature-marble-run-bumped -->

## New — Agent test cassettes: record/replay (Dec 2026)

- [Record/replay cassettes for agent tests: VCR-style gateway interception, strict-miss failures and offline deterministic CI](0540-record-replay-cassettes-for-agent-tests-vcr-style-gateway-interception-strict-miss-failures-and-offline-determ.html)
- [Canonical request identity for test cassettes: SHA256 keying, match policy, redaction and the cache-on-miss trap](0541-canonical-request-identity-for-test-cassettes-sha256-keying-match-policy-redaction-and-the-cache-on-miss-trap.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-test-cassettes-bumped -->

## New — Sub-agent modes: mode selection and shared-task-list coordination (Dec 2026)

- [Agent Teams coordination mechanics: shared task lists, claim leases and teammate messaging vs hub-spoke and blackboard](0542-agent-teams-coordination-mechanics-shared-task-lists-claim-leases-and-teammate-messaging-vs-hub-spoke-and-blac.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- subagent-modes-bumped -->

## New — LangChain vs LangGraph post-1.0 layering (Dec 2026)

- [LangChain 1.x layering in code: LangGraph runtime, create_agent plus middleware framework, Deep Agents harness, LangSmith platform — and what happened to chains and LCEL](0543-langchain-1-x-layering-in-code-langgraph-runtime-create-agent-plus-middleware-framework-deep-agents-harness-la.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- langchain-vs-langgraph-bumped -->

## New — RAG chunking experiments: equal-budget benchmarks and semantic fragmentation guardrails (Dec 2026)

- [Chunking benchmark comparability: token-level IoU, equal context budgets, document-type matrix and a reproducibility manifest](0544-chunking-benchmark-comparability-token-level-iou-equal-context-budgets-document-type-matrix-and-a-reproducibil.html)
- [Semantic chunking breakpoint mechanics: similarity thresholds, fragmentation guardrails and when structure-aware splitting wins](0545-semantic-chunking-breakpoint-mechanics-similarity-thresholds-fragmentation-guardrails-and-when-structure-aware.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- rag-chunking-experiment-bumped -->

## New — Applied-AI study list: codebase context, answer pipeline, Vercel AI SDK, ElevenAgents, AlphaEvolve, Hugging Face, teardown method (Dec 2026)

- [Cursor-style codebase context: repo indexing, Tab next-edit prediction, fast-apply and retrieval quality for code](0546-cursor-style-codebase-context-repo-indexing-tab-next-edit-prediction-fast-apply-and-retrieval-quality-for-code.html)
- [Perplexity-style answer pipeline: web search, source ranking, grounded synthesis and citation verification in code](0547-perplexity-style-answer-pipeline-web-search-source-ranking-grounded-synthesis-and-citation-verification-in-cod.html)
- [Vercel AI SDK pattern: streaming AI UI in TypeScript — provider abstraction, streamText/useChat protocol, tool-result UI and cost guardrails](0548-vercel-ai-sdk-pattern-streaming-ai-ui-in-typescript-provider-abstraction-streamtext-usechat-protocol-tool-resul.html)
- [ElevenLabs ElevenAgents voice-vendor teardown: TTS latency/quality evaluation, cloning consent, dubbing and build-vs-buy maths](0549-elevenlabs-elevenagents-voice-vendor-teardown-tts-latency-quality-evaluation-cloning-consent-dubbing-and-build.html)
- [AlphaEvolve and FunSearch: evaluator-guided evolutionary program search — propose-evaluate-select, program databases and verifier design](0550-alphaevolve-and-funsearch-evaluator-guided-evolutionary-program-search-propose-evaluate-select-program-databas.html)
- [Hugging Face working surface: Hub, transformers and datasets — licence and model-card diligence, fine-tune and serving paths](0551-hugging-face-working-surface-hub-transformers-and-datasets-licence-and-model-card-diligence-fine-tune-and-se.html)
- [Company-teardown study method: an applied-AI reading curriculum — extracting mechanism, eval and economics claims and rebuilding a slice](0552-company-teardown-study-method-an-applied-ai-reading-curriculum-extracting-mechanism-eval-and-economics-claims.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- applied-ai-study-list-bumped -->

## New — Reranker threshold: cross-encoder score semantics and calibration (Dec 2026)

- [Cross-encoder score semantics and threshold calibration in code: raw logits vs sigmoid vs vendor-calibrated scores and the empty-on-answerable failure](0553-cross-encoder-score-semantics-and-threshold-calibration-raw-logits-sigmoid-vendor-calibrated-scores.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- reranker-threshold-bumped -->

## New — Agent substrate: machine snapshot semantics (Dec 2026)

- [Machine snapshot semantics: filesystem vs memory vs actor multiplexing — what each preserves, what breaks on resume, and the restore arithmetic](0554-machine-snapshot-semantics-filesystem-vs-memory-vs-actor-multiplexing-what-breaks-on-resume.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-substrate-bumped -->

## New — Embedding migration: dual-write/backfill/alias-swap runbook (Dec 2026)

- [Embedding migration runbook in code: dual-write, backfill, reconciliation, alias swap and rollback](0555-embedding-migration-runbook-in-code-dual-write-backfill-reconciliation-alias-swap-and-rollback.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- embedding-migration-bumped -->

## New — Grading methods: 0 new pages, saturated - judge calibration pages cross-linked (Dec 2026)

Grading-methods sweep (2026-12-30, seed Anurag Karuparti): 0 new pages/questions — saturated. Exact/deterministic-first grading, judge-bias catalogue, pairwise order-swap with flip-rate reporting, trajectory grading and human-gold kappa calibration are already taught on the existing pages below; page count unchanged.

- [Judge calibration science: Cohen's kappa, TPR/TNR and disagreement analysis](0472-judge-calibration-science-cohens-kappa-tpr-tnr-and-disagreement-analysis.html)
- [Pairwise versus pointwise judging: swap consistency, both-bad and rater drift](0473-pairwise-versus-pointwise-judging-swap-consistency-both-bad-and-rater-drift.html)
- [Agent evaluation: outcome state, trajectory grading and pass@k versus pass^k](0476-agent-evaluation-outcome-state-trajectory-grading-and-passk-versus-passk.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- grading-methods-bumped -->

## New — Agent sprawl: front-door routing vs single-agent skill loading in code (Dec 2026)

Agent-sprawl sweep (2026-12-30, seed Patrick Combe): intent-router evals, context packaging and dynamic tool subsets, head to head. Patterns 1–2 of the seed image are not reconstructed; Vercel's V is internal and Sierra's Pinecone is its internal agent, not the vector database.

- [Front-door routing vs single-agent skill loading in code: intent router evals, context packaging and dynamic tool subsets](0556-front-door-routing-vs-single-agent-skill-loading-in-code-intent-router-evals-context-packaging.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-sprawl-bumped -->

## New — Admission waist: code cheap, proof expensive (Dec 2026)

- [Building the admission gate in code: evidence bundles, signed approval attestations and no-review merge tiers for agent pull requests](0557-building-the-admission-gate-in-code-evidence-bundles-signed-approval-attestations-and-no-review-merge-tiers.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- admission-waist-bumped -->

## New — AWS AI stack: service boundaries, composition and migration in code (Dec 2026)

AWS AI stack sweep (2026-12-30, seed Alok Sharan): within-AWS selection only — Bedrock vs SageMaker AI vs AgentCore vs AWS Quick vs Kiro by layer and user, composition, cost meters and migration paths. Bedrock-vs-AgentCore basics stay in 0425; closed-to-new-customer pieces (Agents Classic, Model Monitor, Q Business, Q Developer IDE) are flagged, not taught as defaults.

- [AWS AI service selection in code: Bedrock, SageMaker, AgentCore, Quick and Kiro — boundaries, composition and migration paths](0558-aws-ai-service-selection-in-code-bedrock-sagemaker-agentcore-quick-and-kiro-boundaries-composition.html)
<!-- aws-ai-stack-bumped -->

## New — Microsoft Foundry: control plane in code (Dec 2026)

Microsoft Foundry sweep (2026-12-31, seed Anurag Karuparti): within-Microsoft wiring only — Foundry IQ indexed vs remote sources, Toolboxes behind one versioned MCP endpoint, model-router curated pool (not the 11k catalogue), Entra Agent ID zero-permission RBAC, guardrail intervention points with preview scope, and OTel/App Insights Insights vs trace-eval vs Optimizer with human promotion. Foundry basics stay in 0427; "every request passes guardrails" and 11k-model universals are corrected, not taught.

- [Microsoft Foundry control plane in code: Foundry IQ indexed vs remote sources, Toolboxes MCP endpoint and versioning, model-router pool, Entra Agent ID zero-permission RBAC, guardrail intervention points and OTel Insights vs trace-eval vs Optimizer](0559-microsoft-foundry-control-plane-in-code-foundry-iq-toolboxes-model-router-entra-agent-id.html)
<!-- microsoft-foundry-bumped -->

## New — Agent-framework landscape by category (Dec 2026)

Agent-frameworks sweep (2026-12-31, seed Raju K): one taxonomy/decision page sorting provider SDKs, cloud frameworks, LangGraph, TypeScript stack, typed/role-based Python, RAG pipelines, DSPy, Letta and Smolagents into layers — choose by stack, problem shape and debug/maintain surface. Category errors, lock-in corrections, licence flags and the archived-AutoGen warning are taught explicitly; selection method itself stays in 0530.

- [The agent-framework landscape by category — choose by stack, problem shape, and what you can debug and maintain](0560-agent-framework-landscape-by-category-provider-sdks-cloud-frameworks-graph-state-typescript-typed-python.html)
<!-- agent-frameworks-bumped -->

## New — LoRA variant family: LoRA+, QLoRA, LoRA-FA, VeRA, Delta-LoRA, DoRA, LoRA-XS, TinyLoRA (Dec 2026)

TinyLoRA sweep (2026-12-31, seed Lan Chu): one comparison page for the variant family — what each freezes, shares or reparameterises, whole-model Qwen3-1.7B counts (LoRA 17,432,576; VeRA 576,576; TinyLoRA 13 tied), what each actually saves, failure modes and PEFT config sketches. The 13-parameter result is taught with its exact scope: GRPO/verifiable-reward elicitation (GSM8K 76% to 91%, full FT ~95%; SFT 83%), not generic fine-tuning. LoRA/QLoRA basics stay in 0164/0268.

- [The LoRA variant family compared: LoRA+, QLoRA, LoRA-FA, VeRA, Delta-LoRA, DoRA, LoRA-XS and TinyLoRA — what each freezes, shares or reparameterises, whole-model parameter counts, what it actually saves, and when it fails](0561-lora-variant-family-compared-lora-plus-qlora-lora-fa-vera-delta-lora-dora-lora-xs-tinylora.html)
<!-- tinylora-bumped -->

## New — FDE coding bar + shipped-portfolio ladder (Dec 2026)

- [The FDE SWE coding bar I: timed coding and DSA patterns under interview rules — complexity, edge cases, communication and AI-tool boundaries](0562-fde-timed-coding-dsa-bar.html)
- [The FDE SWE coding bar II: live debugging and refactoring an unfamiliar legacy codebase — reproduce, bisect, fix minimally, prove no regression](0563-fde-live-debugging-unfamiliar-codebase.html)
- [The FDE SWE coding bar III: concurrency, races and idempotency as a coding drill — locks, queues, exactly-once illusions and tenant-safe parallelism](0564-fde-concurrency-idempotency-coding-drill.html)
- [The FDE SWE coding bar IV: code review, OOP/design patterns and API design as a whiteboard drill — interfaces customers can live with](0565-fde-code-review-oop-api-design-drill.html)
- [The FDE shipped-portfolio ladder: six build-and-ship projects as hiring proof — sequence, acceptance criteria and evidence pack](0566-fde-portfolio-ladder-index.html)
- [FDE portfolio project 1: customer workflow copilot with an eval gate — discovery to prototype on real-shaped data](0567-fde-project-1-workflow-copilot-eval-gate.html)
- [FDE portfolio project 2: enterprise integration — an MCP server over a legacy API with auth, idempotent tools and audit](0568-fde-project-2-mcp-legacy-integration.html)
- [FDE portfolio project 3: production RAG on messy documents — ACLs, citations, golden-set evals and cost per answer](0569-fde-project-3-production-rag-acl-evals.html)
- [FDE portfolio project 4: agent workflow with sub-agents, skills, human approval, tracing and a cost ceiling](0570-fde-project-4-agent-workflow-approval-tracing.html)
- [FDE portfolio project 5: deploy inside customer constraints — VPC/air-gapped shape, IaC, security-review pack and runbook](0571-fde-project-5-customer-vpc-deployment.html)
- [FDE portfolio project 6: adoption and handover capstone — pilot metrics, training, playbook and field-to-product feedback](0572-fde-project-6-adoption-handover-capstone.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- fde-instagram-bumped -->

## New — Attention-based passage prioritisation in long documents (Dec 2026)

RAG patterns sweep (2026-12-31, seed Palanisamy Ramasamy): the long-document mechanism behind the 'attention-based' label — cross-encoder/ColBERT weighting, budgeted diverse selection, ordering vs lost-in-the-middle, compression, and when to fix chunking first. Honesty: no canonical 'attention-based RAG' method; AttentionRAG is narrow context pruning; seed list is a recycled template ending in a LuMay AI promotion.

- [Attention-based passage prioritisation in long documents: cross-encoder and ColBERT weighting, context ordering and compression — and when to fix chunking first](0573-attention-based-passage-prioritisation-in-long-documents-cross-encoder-colbert-ordering-compression.html)
<!-- rag-patterns-bumped -->

## New — Blind discrimination evals for generated text (Jan 2027)

AI voice blind-test sweep (2027-01-01, seed Veer Adyani): authorship blind tests done rigorously — base rates, false positives, rater independence, holdout leakage, detector/stylometry limits. Honesty: seed 3/12 is chance-compatible (p~0.146), false positives unreported, self-rated, no no-guide control.

- [Blind discrimination evals for generated text: holdout authors, base rates, false positives, rater independence and stylometry limits](0574-blind-discrimination-evals-generated-text-holdout-base-rates-false-positives-rater-independence.html)
<!-- ai-voice-blind-test-bumped -->
