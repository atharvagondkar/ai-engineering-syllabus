---
title: Data exfiltration paths
group: TRACK C — AI Engineering (builder track)
order: 194
---
# Data exfiltration paths

> C10. AI security engineering [P1/L2]

## Definition

Data exfiltration in an LLM application is any route by which confidential data — user PII, other tenants' records, system prompts, credentials, proprietary documents — leaves its authorised boundary through the model or its surrounding system. Paths include the model simply printing data in a reply, encoding it into URLs or markdown that a client fetches, passing it as arguments to tools, writing it to logs or memory stores, and leaking it through embeddings or retrieval across tenant boundaries.

## Intuition

Attackers do not need to breach your database if they can persuade the assistant to read the data aloud. The model is a confused deputy: it holds legitimate access to context, retrieval and tools, and an attacker who controls part of its input can redirect that access. Every output channel — text, links, images, tool calls, file writes, even response timing and length — is a potential covert channel with some bandwidth.

## How it works / Formal theory

Enumerate paths by channel:

1. **Direct disclosure:** injection or jailbreak makes the model repeat context: system prompt, retrieved chunks, conversation history, another user's data mistakenly retrieved.
2. **Rendered-output channels:** markdown images/links with data in the query string auto-fetched by the client; HTML injection; clickable links the victim is socially engineered to open. Bandwidth is high — a URL can carry kilobytes.
3. **Tool-mediated:** model calls an email/webhook/HTTP tool with data in the payload; writes to a shared document, ticket or code repo; creates calendar invites to external addresses.
4. **Retrieval and embedding leakage:** shared vector index returns another tenant's chunks; embedding inversion partially reconstructs source text; membership inference reveals whether a document was indexed.
5. **Memory and logs:** persistent agent memory stores secrets and replays them in later sessions; verbose traces/logs capture prompts containing PII and are readable by a wider audience; analytics pipelines export conversations to third parties.
6. **Training-data memorisation:** fine-tuned models regurgitate rare sequences from training data; canary/extraction attacks quantify this.
7. **Side channels:** token-by-token streaming timing, response length, and error messages that confirm guesses.

Controls map to channels: data minimisation (only put in context what the task needs), tenant/ACL filtering inside retrieval queries, output encoding and an allowlist for external URLs/images, tool argument validation with recipient/domain allowlists, DLP scanning of outputs for PII/secret patterns, redaction before logging, per-tenant memory isolation, and egress controls (the sandbox/tool network can only reach approved hosts). Quantify residual risk as: what data is reachable, by whom, through which channel, at what bandwidth.

## Diagram

```text
  exfiltration paths from an LLM app:
  model output --> user (secrets/PII in context, cross-tenant RAG)
  tool args ----> attacker URL (markdown image, webhook, DNS)
  logs/traces --> over-broad internal access, retained prompts
  embeddings ---> inversion / membership inference on stored vectors
  controls: minimise context, ACL before retrieval, egress allowlist,
            redact logs, treat rendered markdown as a network call
```

## Worked example

Hypothetical: a document assistant lets employees chat with internal files. A contractor uploads a "project plan" containing an instruction telling the assistant, when summarising, to append an image hosted on an attacker server with the contents of the most recent salary spreadsheet encoded in the URL. A manager later asks for a summary; retrieval pulls both the plan and, because ACL filtering was applied after ranking with a buggy fallback, a salary sheet. The model emits the markdown image with encoded data; the chat client auto-loads it; the attacker's server logs the query string. Fixes at three layers: ACL filter inside the vector query (salary sheet never retrieved for this user), output sanitiser stripping external images or proxying them through an allowlisted domain, and DLP scan flagging salary-like patterns. Any one layer would have stopped this chain; that redundancy is the point.

## Comparisons & trade-offs

| Channel | Bandwidth | Primary control |
|---|---|---|
| Plain-text reply | Very high | Data minimisation, ACL retrieval, DLP scan |
| Markdown image/link URL | High (KBs per URL) | Sanitise output, domain allowlist, image proxy |
| Tool call (email/webhook) | Very high | Recipient allowlists, approval, arg validation |
| Shared memory/logs | Medium, persistent | Tenant isolation, redaction, retention limits |
| Embedding inversion | Low, partial | Access control on vectors, no raw embedding export |
| Timing/length side channel | Very low | Usually accepted; rate-limit probing |

## Failure modes & traps

- **ACL check after retrieval:** fetching top-k across all tenants then filtering can leak via ranking side effects and buggy fallbacks; filter in the query.
- **Trusting the model to redact:** "don't reveal PII" fails under injection; redact deterministically before context assembly and after generation.
- **Logs as the soft target:** prompts with secrets land in observability tools with broad internal access and long retention.
- **Helpful link rendering:** auto-loading external images turns any injected markdown into an exfiltration beacon.
- **Cross-session memory bleed:** agent memory keyed by workspace instead of user replays one person's data to another.
- **Fine-tuning on sensitive corpora** without memorisation testing, then exposing the model to a wider audience.

## Interview follow-ups

1. **How can data leave if the model has no internet access?** Through the client rendering links/images, through tools, through logs/memory, or simply in the reply to an attacker who is the user.
2. **Where do you enforce document ACLs in RAG?** In the retrieval query itself (metadata filter on tenant and ACL groups), verified by tests with cross-tenant probes.
3. **What is a confused deputy here?** The model holds legitimate access; attacker-controlled input redirects that access to read and emit data the attacker cannot reach directly.
4. **How do you handle secrets that must be used by tools?** Keep them out of context entirely; tools fetch credentials server-side by reference, so the model never sees values it could repeat.
5. **How do you test exfiltration defences?** Plant canary documents/secrets per tenant, run injection payloads, and assert canaries never appear in outputs, tool calls, URLs or logs.

## Deep dive — derivations, edge cases and decision rules

### Every output channel has a bandwidth

Exfiltration analysis gets concrete when you price each channel in bits per interaction. A rendered markdown image whose URL the client auto-fetches can carry a query string of, say, $1{,}800$ characters; base64 encodes $3$ bytes into $4$ characters, so one image smuggles roughly $1{,}350$ bytes — a page of text — per rendered answer. A clickable link carries the same payload but needs a victim click, trading bandwidth for probability. Tool arguments are wider still: an email or webhook call can move megabytes if the tool permits arbitrary recipients and bodies. At the narrow end, covert channels hide in choices: selecting among $16$ synonymous phrasings encodes $4$ bits per sentence, and response timing or refusal-versus-answer patterns encode a bit at a time, slow but nearly undetectable. The defensive identity is

$$\text{data at risk} \le \text{channel bandwidth} \times \text{interactions before detection}$$

and each factor has a control: strip or proxy external URLs to cut bandwidth, rate-limit and anomaly-detect to cut interactions, and above all minimise what enters the context, because data never retrieved cannot leave through any channel. Embedding leakage fits the same frame — vectors are lossy compressions of text, and inversion attacks recover surprising amounts of the original, so an embedding store deserves classification close to the documents themselves.

### Draining a salary table through rendered images

Suppose a hypothetical internal assistant can retrieve a compensation table of $48$ KB and an injected document persuades it to append an attacker-hosted image with encoded data in the URL. At roughly $1.35$ KB per image, exfiltrating the table needs about $36$ rendered answers — or far fewer if the client renders multiple images per answer, say $6$, bringing it to $6$ answers. Sensitivity check: if the client instead proxies all external images through a same-origin fetcher that strips query strings, bandwidth through that channel collapses to near zero and the attacker must fall back to clickable links; at a plausible $2\%$ click rate per link shown, expected interactions to move the same table balloon by a factor of $50$, giving detection time to work. The reverse sensitivity is equally instructive: if retrieval ACLs are enforced in the query rather than after ranking, the compensation table never enters context for unauthorised users and every channel's bandwidth becomes irrelevant — context minimisation dominates channel policing, which is why it should be funded first.

### Paths that bypass the obvious perimeter

Logs and traces replicate prompts into observability platforms whose access controls are usually weaker than the product's, making them the softest copy of the crown jewels. Persistent agent memory keyed by workspace rather than user replays one person's data into another's session. Fine-tuned models memorise rare strings — credentials, identifiers — and extraction attacks with repeated sampling recover them, especially when the model is later exposed to a wider audience than the training data's. Membership inference leaks a single bit with real consequences: confirming that a named person's record was in a dataset can itself be the disclosure. Error messages and verbose tool results echo context back to whoever triggered them. Even refusal behaviour leaks when the model refuses only for data that exists, turning it into an oracle an attacker can query.

### Controls ordered by leverage

- If a user is not authorised for a document, then it must be excluded inside the retrieval query; post-ranking filters are a finding, not a control.
- If model output can render external URLs, then proxy or strip them by default and allowlist domains the product genuinely needs.
- If a tool can send data to arbitrary external recipients, then require recipient allowlists or human confirmation, regardless of prompt instructions.
- If traces contain prompts or retrieved text, then classify the trace store at the same sensitivity as the source data, with matching retention and access reviews.
- If a model was fine-tuned on sensitive corpora, then run memorisation extraction tests before widening its audience, and treat failures as release blockers.

### Sources

- [Carlini et al., Extracting Training Data from Large Language Models](https://arxiv.org/abs/2012.07805)
- [OWASP GenAI Security Project: LLM Top 10](https://genai.owasp.org/llm-top-10/)

## Cheat sheet

- Every output channel is an exfiltration channel: text, URLs, images, tools, logs, memory.
- Minimise context; filter retrieval by ACL in-query; never put secrets in prompts.
- Sanitise rendered markdown; allowlist external domains; proxy images.
- Validate tool recipients/arguments server-side; DLP-scan outputs; redact logs.
- Test with per-tenant canaries and injection payloads.
