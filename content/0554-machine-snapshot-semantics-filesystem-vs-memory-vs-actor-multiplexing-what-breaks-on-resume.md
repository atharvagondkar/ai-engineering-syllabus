---
title: 'Machine snapshot semantics: filesystem vs memory vs actor multiplexing — what each preserves, what breaks on resume, and the restore arithmetic'
group: Latest — Dec 2026 update
order: 554
---
# Machine snapshot semantics: filesystem vs memory vs actor multiplexing — what each preserves, what breaks on resume, and the restore arithmetic

> Agent runtime implementation · AI Engineering

## Definition

A **machine snapshot** captures some layer of a running sandbox so it can be resumed later, possibly on a different host. Three primitives are routinely conflated. A **filesystem snapshot** saves files (a writable overlay or volume image); resume boots a fresh machine with those files — processes, memory, and connections start over. A **memory snapshot** additionally saves RAM and process state (registers, open file descriptors, in-flight computation); resume continues processes mid-execution, but external network connections still drop. **Actor multiplexing** is a scheduling layer on top of memory+filesystem snapshots: many stateful **actors** are suspended to storage while idle and restored onto a small shared pool of warm **workers** on demand, with routing, per-actor identity, and egress credential injection handled by the platform — Agent Substrate (Google-origin, CNCF Sandbox, Apache-2.0) is the reference design. All three differ from **logical checkpointing** (serialising application state, e.g. a framework checkpointer), which survives anything but only preserves what you explicitly wrote down. This lesson is the semantics: what each layer preserves and loses, the density/restore/storage arithmetic, and the resume failure modes — sockets, secrets, clock, RNG, version skew — that decide which primitive to ship.

> Evidence note: triggered by the seed post (Shubham Saboo, 2026-12-29, https://lnkd.in/p/dnzJcezb) and its demo repo (100 Antigravity SDK agents on 20 workers, 110/110 turns, 10 designed cross-worker handoffs). Semantics and limits below rest on primary vendor/runtime documentation (Substrate, gVisor, E2B, Daytona, Modal, Fly), not on LinkedIn posts. Vendor latency/density figures are labelled vendor claims; hypothetical numbers are labelled.

## Intuition

Filesystem snapshot is moving house with your furniture but no memory of what you were doing. Memory snapshot is being frozen mid-sentence and thawed in another room: you remember the sentence, but the phone call you were on has hung up, the wall clock is wrong, and anyone who photocopied you now shares your secrets. Actor multiplexing is a hotel running that freeze/thaw as a service for thousands of guests with twenty rooms. The engineering content is entirely in the thaw: what must be re-established (connections, credentials, identity, time, randomness), what silently duplicates (seeds, tokens, cached state), and how long thawing actually takes as a function of how much of you there is to thaw.

## How it works / Formal framework

- **What a snapshot contains, by layer.** Substrate's documented layers: memory, root-filesystem changes, and durable directories; resume fidelity depends on matching hardware/runtime/container, otherwise a lower layer is restored. gVisor `runsc` checkpoint/restore saves processes, files, sockets, and memory to files, restores on the same or a different machine, supports background/lazy restore, and checks CPU-feature compatibility; its filesystem checkpoint is the lower-fidelity variant. Firecracker snapshots split into a vmstate file (vCPU/device state) plus a guest-memory file, with disk files the operator's responsibility and lazy mmap restore. CRIU checkpoints Linux process trees (memory, registers, FDs, namespaces); the filesystem must match at restore, established TCP needs explicit support and a cooperating peer, and GPU state needs vendor plugins.
- **Density arithmetic.** With $N$ actors, active fraction $a$, headroom $h$: workers $W \ge N a h$, oversubscription $N/W$. Little's law sizes the active set from turn telemetry: $L = \lambda T$ for turn arrival rate $\lambda$ and mean worker-holding time $T$. Per-node density is bounded by memory: resident actors per node $\le$ usable RAM / per-actor resident set — which is why idle actors hoard RAM, not CPU, and why snapshotting idle memory (not just stopping processes) is the density mechanism.
- **Restore arithmetic.** $t_{\text{restore}} \ge S_{\text{eff}} / B_{\text{restore}} + t_{\text{schedule}} + t_{\text{runtime}}$, where $S_{\text{eff}}$ is bytes that must actually move before the actor can run. Lazy/background restore (gVisor, Firecracker mmap) cuts time-to-first-instruction by faulting pages in on demand, at the cost of a long tail if the working set is touched immediately. Cached snapshots (Substrate documents sub-second restore, faster when cached) beat the cold-storage bound only on cache hits — measure restore latency by snapshot size and cache state, p50/p95/p99, never as a single vendor number.
- **Storage arithmetic.** Suspended storage $= N \cdot S_{\text{eff}}$ with $S_{\text{eff}}$ after compression/dedup and delta layering; cost $= N \cdot S_{\text{eff}} \cdot p_{\text{GB-month}}$ plus write/read request and egress charges on every suspend/resume cycle. Churn matters: an actor suspending/resuming every turn rewrites dirty pages each cycle, so write amplification $\approx$ dirty bytes per turn $\times$ turns — delta snapshots and copy-on-write overlays exist precisely to keep this sublinear in workspace size.
- **What breaks on resume — the checklist.** (1) *Connections:* open TCP/DB/MCP sessions do not survive Substrate suspend or E2B pause; in-flight requests bypassing the frontend fail and must be resent — clients need idempotent retry and reconnect-on-wake. (2) *Secrets in the image:* memory snapshots contain credentials, tokens, and keys in RAM; snapshot storage becomes a secrets store needing encryption, access control, retention, and deletion. Substrate's answer is keeping keys out of the sandbox entirely (egress gateway injects credentials; per-actor SPIFFE identity). (3) *Clone identity:* forking/restoring copies RNG state, machine IDs, cached tokens, and seeds — actors created from the same template/Tag start from the same snapshot, so unique IDs/seeds/credentials must be generated after start. (4) *Clock and timers:* wall clock jumps; background jobs/timers freeze during suspend; leases and TTLs computed pre-suspend may be stale on wake — fence with epochs/leases, not timestamps alone. (5) *Version skew:* snapshot vs current image/prompt/tool versions; restoring an old memory image into a new runtime can fail or silently run old code — Substrate carries runtime-compatibility info and falls back to rootfs restore. (6) *Durability of suspend itself:* async suspend can lose state if the node dies before upload completes; only the most recent snapshot is kept per actor (Tags save separate copies); external volume contents are not in the snapshot.
- **Idle detection and lifecycle are application code.** Substrate never suspends automatically; the app decides idleness and calls suspend. Request parking holds a wake request while workers are full and returns HTTP 503 past a configurable limit — backpressure semantics your client must handle. E2B pause can likewise be refused (503) while a prior snapshot finishes.
- **Honesty labels for the seed claims.** The 100/20 demo is documented and row-checked, but synthetic, recorded, kind-on-one-VM, capacity-only. "Millions" is Google's design claim plus a separate vendor RL-sandbox benchmark (burst vs durable runs), not a demo result. "100% open source" is false end-to-end: runtime/demo Apache-2.0, Gemini Helium proprietary and billable, recorded run on Google Cloud. "Works with Codex and Claude Code" is a runtime-compatibility property; the fleet demo tested Antigravity SDK + Helium (or scripted mode) — Codex/Claude Code untested in that demo.

$$ W \ge N \cdot a \cdot h \qquad L = \lambda T \qquad \text{oversubscription} = \frac{N}{W} $$

$$ t_{\text{restore}} \ge \frac{S_{\text{eff}}}{B_{\text{restore}}} + t_{\text{schedule}} \qquad \text{storage cost} = N \cdot S_{\text{eff}} \cdot p_{\text{GB-month}} $$

## Diagram

```text
Actor turn ends -> app decides idle -> SUSPEND
   snapshot layers: [memory image][rootfs delta][durable dirs]
   worker freed; connections dropped; timers frozen
                        |
                        v
              snapshot storage (encrypted, versioned)
                        |
   next turn -> router parks request -> pick warm worker
                        |
                        v
   RESTORE: lazy page-in, rebind identity/egress, reconnect DB/MCP,
            reseed RNG/IDs if cloned, revalidate leases/clock
                        |
                        v
              actor continues on a possibly different worker
```

## Worked example

Documented demo (not hypothetical): 100 synthetic Antigravity SDK agents, 20 workers ($5{:}1$ oversubscription, 80% fewer slots), 110/110 turns, 10/10 returning agents resumed on a different worker and passed a row-level CSV check (original batch ID recovered from conversation, updated file reopened, daily totals verified) — strong evidence the handoff preserves files + conversation, no evidence about latency, cost, or scale beyond 100.

Hypothetical sizing (illustrative only): $N = 100{,}000$ sessions, active 3 min/hour ($a = 0.05$), $\lambda = 100{,}000/3600 \approx 27.8$ turns/s, $T = 180$s, so $L = \lambda T \approx 5{,}000$ mean actives; headroom $h = 1.5$ gives $W = 7{,}500$ workers ($\approx 13{:}1$ oversubscription). Snapshot storage at $S_{\text{eff}} = 0.5$ GB effective per actor is $50$ TB; at an illustrative $\$0.02$/GB-month, $\$1{,}000$/month. Restore floor for a cold 0.5 GB snapshot at 1 GB/s is $\ge 0.5$s plus scheduling — so a sub-500ms resume claim (vendor claim) necessarily implies cache hits, deltas, or lazy restore with a small initial working set; a 4 GB workspace restored cold at the same bandwidth is $\ge 4$s, which is a different product experience and must be bucketed separately in SLOs. Write churn: if each turn dirties 50 MB and sessions average 24 turns/day, snapshot write volume is $100{,}000 \times 24 \times 50\text{ MB} = 120$ TB/day — the argument for delta/copy-on-write snapshots over full-image rewrites.

## Failure modes

- **Primitive confusion:** shipping a filesystem checkpoint (Fly-style) while promising process continuation; services restart fresh and in-flight work is lost.
- **Class blindness:** assuming pause/resume exists on every sandbox class — Daytona memory persistence is VM-class only, GPU sandboxes ephemeral; Modal memory snapshots are alpha, expire, terminate the sandbox, no GPUs.
- **Connection amnesia:** DB/MCP/TCP sessions assumed live after wake; first tool call after resume fails or, worse, writes through a half-open connection.
- **Secrets at rest:** memory images in object storage containing live tokens, with no encryption/retention/deletion policy.
- **Clone collisions:** forked actors sharing RNG seeds, IDs, or cached credentials; duplicate side effects from two copies of one actor (fence with leases/epochs).
- **Async-suspend loss:** node dies before snapshot upload completes; actor resumes from an older snapshot or not at all, with no signal to the user.
- **Restore tail:** lazy page-in makes p50 look great while p99 actors fault in gigabytes over a slow link.
- **Version-skew restore:** old snapshot, new image/tools; silent old-code execution or hard restore failure with no fallback path.

## Decision table

| Primitive | Preserves | Loses / must re-establish | Documented vendor limits |
|---|---|---|---|
| Filesystem snapshot | Files, installed packages, workspace | Processes, memory, connections; services restart | Fly Sprites: overlay only, restore destructive; Modal FS snapshot TTL defaults |
| Memory snapshot | Files + RAM + processes | External connections; clock continuity; clone identity | E2B: pause refused (503) mid-snapshot; Daytona: VM class only; Modal: alpha, 7-day expiry, terminates sandbox, no GPU |
| Actor multiplexing | Memory + files + identity/egress policy, many actors per pool | Connections; external volumes; auto-idle (app decides) | Substrate: parking → 503; latest snapshot only (Tags for copies); self-hosted on Kubernetes/GKE |
| Logical checkpoint | Serialised app state, conversation, plan | In-flight tool/process state, machine state | Schema/version ownership; replay cost; exactly-once still your problem |

## Sources

- Seed trigger: Shubham Saboo, 2026-12-29, https://lnkd.in/p/dnzJcezb ; demo repo https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_ai_agents/multi_agent_apps/agent_substrate_fleet (recorded run, synthetic data, capacity only; scripted default, Helium billable; Google-engineer collaboration author-asserted, uncorroborated).
- Primary: Agent Substrate repo — actor/worker multiplexing, gVisor/Cloud Hypervisor, SPIFFE identity, egress credential injection, framework-agnostic (Claude Code/Codex/Antigravity listed), vendor claims <500ms resume, >500 activations/sec, 10x–30x oversubscription. https://github.com/agent-substrate/substrate
- Primary: GKE docs — snapshot layers, no auto-suspend, connections not preserved, external volumes excluded, parking → 503, Tags. https://cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate and https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning/agent-workloads
- Primary: gVisor checkpoint/restore — processes/files/sockets/memory, cross-machine restore, lazy restore, CPU compatibility, fscheckpoint lower fidelity. https://gvisor.dev/docs/user_guide/checkpoint_restore/
- Primary (vendor limits): E2B https://docs.e2b.dev/sandbox/persistence and https://docs.e2b.dev/sandbox/filesystem-only-snapshots ; Daytona https://www.daytona.io/docs/en/persistence/ ; Modal https://modal.com/docs/guide/sandbox-snapshots ; Fly https://docs.fly.io/sprites/concepts/checkpoints
- Primary: Antigravity SDK (alpha, Apache-2.0, bundled runtime binary) https://www.agy.dev/docs/sdk/overview ; Gemini Helium (GA 2026-12-18, proprietary, per-token pricing) https://docs.cloud.google.com/gemini/platform/models/gemini/helium
- Cross-site companions: product economics in AI PM, https://atharvagondkar.github.io/ai-pm-syllabus/0523-idle-agent-multiplexing-economics-oversubscription-wake-latency-and-claim-diligence.html ; substrate design in System Design, https://atharvagondkar.github.io/system-design-syllabus/0535-design-the-agent-sandbox-substrate-snapshot-hibernate-multiplex-100k-idle-sessions-aws-gcp-azure.html
