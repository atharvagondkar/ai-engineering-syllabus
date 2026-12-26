---
title: A2A messages, parts and artifacts
group: Latest — Dec 2026 update
order: 303
---
# A2A messages, parts and artifacts

> L10. A2A deep-dive & MCP↔A2A composition (2026)

## Definition
A2A communication is built from messages, parts and artifacts. Messages are conversational turns between client and agent (roles ROLE_USER and ROLE_AGENT in v1.0). Artifacts are the typed outputs a task produces — documents, datasets, structured results. Both are composed of parts: a unified Part type discriminated by member — text, raw bytes, URL reference, or structured data — with mediaType and filename metadata, and extensions can annotate messages and artifacts.

## Intuition
Messages are the conversation; artifacts are the deliverables. A research agent may chat through clarifications (messages) and finally hand over a report PDF and a data table (artifacts). Parts are the envelope contents: a paragraph, a file, a link, a JSON object. Keeping deliverables distinct from chatter lets clients store, version, render and audit outputs without scraping conversation transcripts.

## How it works
Message structure: role, parts array, optional task/context references, metadata and extensions. A client sends a message to start or continue a task; the agent replies with messages (status, questions in input-required) and ultimately artifacts on completion, though artifacts can also stream incrementally as they are produced. Part types: text for natural language; data for structured JSON values (forms, records, chart data); raw for inline bytes (base64) suited to small files; url for referenced files suited to large outputs stored in object storage with signed, expiring links. mediaType declares format (application/pdf, text/csv, image/png) so clients render and validate correctly; filename aids saving. Modality negotiation: Agent Card defaultInputModes/defaultOutputModes plus per-skill modes declare what each side accepts — a client that cannot render video should not receive it; agents should honour requested output modes or error clearly. Artifact identity: artifactId, name, description, parts, and append semantics for streaming chunks of one artifact versus new artifacts. Extensions allow domain metadata (citations, confidence, provenance) without breaking core schema; unknown extensions must be ignorable. Security: validate media types and sizes, scan files, treat artifact content as untrusted, expire URLs, and authorise artifact retrieval per task owner. Size discipline: inline raw parts for small payloads, URLs for large; negotiate limits to avoid memory blowups on either side.

```
Message { role, parts: [Part], taskId?, contextId?, extensions[] }
Part = { text } | { data: {...} } | { raw: base64, mediaType, filename }
     | { url, mediaType, filename }
Artifact { artifactId, name, parts: [Part], extensions[] }  // deliverable, streamable
```

Exercise: exchange a structured-data artifact plus a file artifact between two agents, with mode negotiation and validation.

## Diagram

```text
  A2A messages, parts, artifacts:
  Message {messageId, role: ROLE_USER | ROLE_AGENT, parts[]}
  Part = exactly one of text | raw bytes | url | data (JSON),
         + mediaType
  Artifact {artifactId, parts[]} = the deliverable of a task,
  streamable in chunks (append, lastChunk)
```

> Primary source: Agent2Agent (A2A) Protocol specification v1.0.0 — https://a2a-protocol.org/v1.0.0/specification — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a financial-analysis agent receives a message with a text part ("analyse Q3 variance") and a data part containing account filters. It replies with a message asking which cost centres to include (input-required), receives the answer, then streams an artifact: first a data part with variance table JSON the client renders as an interactive grid, then a URL part pointing to a signed PDF report in object storage, mediaType application/pdf, with an extensions entry carrying citation sources for figures. The client stores artifacts against the task for audit, renders the table natively, and offers the PDF for download — no transcript scraping. A second client that declared text-only output modes receives a text summary artifact instead of PDF, per negotiation.

Client rendering responsibilities should be specified per media type: sandbox HTML, never auto-execute code artifacts, preview documents safely, and warn before downloading executables. Artifact versioning matters when agents revise outputs — keep prior versions addressable for audit and diffing. Accessibility applies to artifacts too: text alternatives for images and structured data alongside visual charts.

## Comparisons & trade-offs
| Element | Purpose | Design notes |
|---|---|---|
| Message | Conversational turn | Role, parts, task/context refs |
| Artifact | Task deliverable | ID, name, streamable/appendable, auditable |
| Text part | Natural language | Default mode, always safe |
| Data part | Structured JSON | Schemas, validation, native rendering |
| Raw part | Small inline files | Base64 overhead; size limits |
| URL part | Large referenced files | Signed expiring links, access control |

## Failure modes & traps
Burying deliverables in message text, forcing clients to parse prose. Inline raw parts for huge files exhausting memory. URL artifacts with permanent public links to sensitive outputs. Ignoring declared input/output modes and sending unrenderable modalities. Missing mediaType/filename, breaking client handling. Extensions required for basic comprehension, breaking interoperability. Unvalidated artifact content executed or rendered unsafely by clients.

## Interview follow-ups
**Q: Message vs artifact?** A: Messages are turns; artifacts are typed deliverables with identity, stored and audited independently of conversation.
**Q: Raw vs URL parts?** A: Raw inline bytes for small payloads; URL references with signed expiring links for large files.
**Q: How does modality negotiation work?** A: Agent Card and skill input/output modes declare accepted media types; agents honour client modes or error explicitly.
**Q: What are extensions for?** A: Domain metadata like citations/confidence without breaking core schema; unknown extensions must be safely ignorable.
**Q: How do you secure artifacts?** A: Owner-scoped retrieval, signed expiring URLs, media-type/size validation, malware scanning, untrusted-content handling.

## Cheat sheet
- Messages = turns (ROLE_USER/ROLE_AGENT); artifacts = deliverables with IDs.
- Unified Part: text, data, raw, url — plus mediaType and filename.
- Negotiate input/output modes via card/skills; honour or error clearly.
- Large outputs by URL with signed expiry; small inline as raw.
- Validate and scan artifact content; scope retrieval to task owner.
