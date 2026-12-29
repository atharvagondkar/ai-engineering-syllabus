---
title: Home
group: Start here
order: 0
---
# AI Engineering Syllabus

AI engineering syllabus: LLMs, RAG, agents, evals, inference, MLOps, cloud deployment and forward-deployed engineering — topic-by-topic lessons.

**543 pages.** Use the sidebar to browse by section, `Ctrl+K` (or `/`) to search everything, and the theme button for light/dark. Select any text for copy / explain actions.

## Featured: How Transformers Work

Start here for the architecture behind every LLM — Q/K/V derivation, scaled dot-product attention, multi-head/GQA, RoPE, SwiGLU, KV cache, worked matrices and PyTorch code: **[How Transformers Work — Complete Deep Dive](0020a-how-transformers-work.html)**

## Sections

- **TRACK B — AI foundations, LLMs, RAG, agents & evals** — 113 pages
- **TRACK C — AI Engineering (builder track)** — 129 pages
- **Latest — Dec 2026 update** — 300 pages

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
