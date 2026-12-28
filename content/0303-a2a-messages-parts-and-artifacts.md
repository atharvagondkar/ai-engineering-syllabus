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

## Deep dive — derivations, edge cases and decision rules

### Inline bytes versus URL parts: the break-even

A raw part carries bytes inline, typically base64-encoded in JSON, which inflates payload size by a factor of $4/3$ before JSON escaping and copies at every hop. A URL part instead stores the object once and passes a reference of a few hundred bytes, at the cost of an extra fetch, signed-URL expiry management, and an authorisation check at download time. If an artifact of size $S$ bytes is delivered to $n$ consumers, inline cost scales as $n \cdot \frac{4}{3}S$ in transfer plus $n$ copies in task history storage, while URL cost scales as $S$ stored once plus $n$ fetches of $S$ — the same transfer, but history stays small and consumers can stream or range-request.

$$C_{\text{inline}} \approx n \cdot \tfrac{4}{3}S \;\text{stored in history}, \qquad C_{\text{url}} \approx S \;\text{stored once} + n \;\text{fetches}$$


The real crossover is therefore about history and context: anything that will be re-read when a task resumes, listed, or audited should not be inline, because every `GetTask` then drags the payload along.

Streaming artifacts with append semantics add a second equation. Splitting an artifact of size $S$ into chunks of size $c$ adds per-chunk overhead $o$ (IDs, media type, JSON framing, event envelope), so overhead fraction is $o/(c+o)$; with $o \approx 300$ bytes and $c = 1$ KB, nearly a quarter of the stream is framing, while $c = 64$ KB makes framing negligible but delays first render and increases retransmission cost after a disconnect.

### A second quantified example (hypothetical)

Hypothetical: a satellite-imagery agent returns, per task, a 6 MB GeoTIFF, a 40 KB JSON statistics table, and a 2 KB text summary. Inline, the GeoTIFF becomes 8 MB of base64 in the task record; with 2,000 tasks/day retained for 90 days, history storage holds $8\text{ MB} \times 180{,}000 \approx 1.44$ TB of duplicated imagery, and every task fetch moves 8 MB even for clients that only want the summary. As a URL part with object storage, history per task drops to about 45 KB (8.1 GB over the same window) and imagery is fetched only by the 30% of clients that open it. Sensitivity check: if retention shrinks to 7 days and tasks fall to 100/day, inline history is only 5.6 GB and the simpler inline design is defensible; the decision flips on $n \times \text{retention}$, not on file size alone. If the statistics table grows to 400 KB because it now carries per-pixel histograms, it crosses into URL territory too, despite being "just JSON".

### Failure modes specific to parts and artifacts

Media type lies are common: a part declaring `application/pdf` whose bytes are actually HTML will be rendered by a trusting client in a context where script execution or phishing becomes possible, so clients should sniff or sandbox rather than trust the label. Signed URLs expire mid-workflow — a task paused in input-required for two days may hold artifact links that died after one — so artifacts referenced across pauses need re-signing on fetch, not URLs baked into history. Append semantics invite duplication: a reconnecting client that replays chunks without deduplicating by artifact ID and chunk position renders doubled tables. Data parts carry schema drift risk, where an agent quietly renames a field and downstream renderers show blanks instead of errors; versioning the data schema inside the part metadata turns that into a detectable mismatch.

### Decision rules

- If a part exceeds about 256 KB, or will be re-read on task resume, then send it as a URL part and keep only metadata inline.
- If $o/(c+o) > 0.05$ for your chunking, then increase chunk size unless a human is watching the stream render.
- If the client's declared output modes exclude your richest artifact, then transcode or summarise server-side; never send an unrenderable mode and call the task complete.
- If an artifact URL can outlive its signature, then re-sign on every fetch and store the object key, not the signed URL, in task history.

### Sources

- [A2A Protocol specification](https://a2a-protocol.org/dev/specification/)
- [A2A project repository](https://github.com/a2aproject/A2A)

## Cheat sheet
- Messages = turns (ROLE_USER/ROLE_AGENT); artifacts = deliverables with IDs.
- Unified Part: text, data, raw, url — plus mediaType and filename.
- Negotiate input/output modes via card/skills; honour or error clearly.
- Large outputs by URL with signed expiry; small inline as raw.
- Validate and scan artifact content; scope retrieval to task owner.
