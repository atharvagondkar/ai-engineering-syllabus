---
title: Private connectivity: PrivateLink vs Private Service Connect vs Azure Private Link
group: Latest — Dec 2026 update
order: 414
---
# Private connectivity: PrivateLink vs Private Service Connect vs Azure Private Link

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Private connectivity services expose managed cloud services inside your VPC/VNet via private endpoints, so traffic to model APIs, storage and databases never traverses the public internet: AWS PrivateLink, Google Private Service Connect (PSC) with VPC Service Controls perimeters, and Azure Private Link. They are the network half of data-exfiltration defence; IAM is the other half.

## Intuition

Calling a managed AI API over its public endpoint sends prompts across the internet path and, worse, lets any compromised workload call any public endpoint — including an attacker's. Private endpoints invert this: the service gets a private IP in your network, DNS resolves internally, and public paths can be denied outright.

## How it works / Formal theory

Endpoint types: interface endpoints (ENI/private IP per AZ, AWS/Azure style) for APIs; gateway endpoints (route-table entries, AWS S3/DynamoDB); PSC endpoints/attachments (Google) connecting consumer VPC to producer service. Endpoint policies restrict which resources/principals may use the endpoint (AWS endpoint policies, Azure NSG/private-endpoint policies, Google VPC-SC perimeters defining data boundaries around projects/services with ingress/egress rules).

VPC Service Controls deserve emphasis: perimeters around Google Cloud projects/services block data exfiltration even with valid credentials — API calls from inside cannot copy data to projects outside the perimeter. Equivalent intent on AWS/Azure combines endpoint policies, SCPs/Azure Policy denying public endpoints, and resource policies with network conditions (`aws:SourceVpce`, network rules).

```text
exfiltration_paths = public_endpoints_reachable + cross_account_copies + egress_destinations
private_connectivity_goal: data/model services reachable only via endpoints inside boundary
test: from compromised workload, attempt public API call and external copy -> must fail
```

DNS is the silent dependency: private hosted zones must resolve service names to endpoint IPs in every VPC/account; misresolution silently falls back to public paths if not denied.

## Diagram

```text
+--------------------------------------------------------------------+
| Private connectivity: PrivateLink vs Private Service Connect vs    |
| Azure Private Link                                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Private endpoints put managed services on private IPs           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Endpoint/resource policies scope what the private path may      |
| reach                                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. VPC-SC perimeters block credential-based exfiltration on Google |
| Cloud                                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. DNS correctness decides whether traffic actually uses endpoints |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: agent platform must prove a compromised agent cannot exfiltrate documents. Design: document bucket policy denies access except via specific VPC endpoint; model API via interface endpoint with endpoint policy allowing only the production model; egress proxy allow-lists two SaaS tool domains; DNS private zones for all service endpoints; SCP denies creating public endpoints or disabling flow logs. Red-team test from agent pod: direct internet curl fails (no route/proxy deny), public S3 endpoint call fails (bucket policy source-endpoint condition), copy to external account fails (policy + SCP), DNS tunnelling blocked by resolver policy. Evidence: test script output plus flow logs, repeated in CI on infrastructure changes.

## Comparisons & trade-offs

| Dimension | AWS PrivateLink | Google PSC + VPC-SC | Azure Private Link |
|---|---|---|---|
| Endpoint form | Interface (ENI) / gateway endpoints | PSC endpoints, service attachments | Private endpoints (NIC) |
| Data boundary | Endpoint + resource policies, SCPs | VPC-SC perimeters (strong exfiltration control) | Private endpoint + NSG/policy |
| DNS | Private hosted zones | Private DNS zones / PSC DNS | Private DNS zones |
| Cost drivers | Per-endpoint-hour + data processing, per AZ | Endpoint + data processing | Per-endpoint + data |
| Gotcha | Endpoint sprawl cost across AZs/accounts | Perimeter design complexity, dry-run needed | DNS zone linking across VNets/subscriptions |

## Failure modes & traps

- Private endpoint created but public endpoint still enabled and reachable; both paths must be governed.
- DNS resolving to public IP in some accounts/VPCs, silently bypassing endpoints.
- Endpoint policies wildcarded, allowing any resource through the private path.
- Endpoint cost surprise: per-AZ per-service endpoints across many accounts multiply.
- VPC-SC perimeter enforced without dry-run, breaking legitimate pipelines.
- Private connectivity treated as authorisation: network path does not replace IAM scoping.

## Interview follow-ups

**Q1. Prove agent cannot exfiltrate.** Model answer: private endpoints only, resource policies bound to endpoint, egress allow-list, DNS control, SCP/policy denying public paths, red-team tests from workload.

**Q2. PrivateLink vs VPC peering?** Model answer: PrivateLink exposes a specific service privately without network merging/CIDR overlap; peering joins networks broadly.

**Q3. What does VPC-SC add?** Model answer: data-boundary perimeters blocking exfiltration via APIs even with valid credentials, beyond network routing.

**Q4. DNS failure mode?** Model answer: service name resolves publicly in some VPC, bypassing endpoint; private zones everywhere plus deny-public policies and resolution tests.

**Q5. Cost control?** Model answer: consolidate endpoints, choose AZ footprint deliberately, gateway endpoints where free/cheaper, monitor data-processing charges.

## Deep dive — derivations, edge cases and decision rules

### Derivation: endpoint economics and the exfiltration-path count

Private endpoints convert a security property into a per-unit cost: roughly endpoint-hours times AZs times services, plus per-GB processing. The sprawl term is multiplicative — 20 services across 3 AZs in 10 accounts is 600 endpoints before data charges — which is why centralised endpoint VPCs with sharing patterns exist, trading a network hop for endpoint count. Security value is better modelled as path elimination: enumerate exfiltration paths (public API reachable, cross-account copy allowed, egress to arbitrary internet, DNS tunnelling) and count how many remain open. Each control closes specific paths; a private endpoint alone closes none if the public endpoint stays reachable and credentials remain valid from anywhere. The composition — endpoint plus resource policy conditioned on source endpoint plus denied public path — is what reduces the count to zero.

$$\text{endpoint cost} \approx \text{services}\times\text{AZs}\times\text{accounts}\times\text{hourly} + \text{GB}\times\text{processing}, \qquad \text{risk} \propto \#\{\text{open exfiltration paths}\}$$

Latency and bandwidth also change: interface endpoints add an AZ-local hop that is usually negligible, but cross-AZ endpoint usage (consuming an endpoint in another AZ during failover) adds data-transfer cost and latency exactly when the system is degraded, so per-AZ endpoints are an availability decision disguised as a cost line.

### Second quantified hypothetical

Second quantified hypothetical (distinct from the worked example above): a platform in 8 accounts uses 12 managed services privately across 3 AZs: $8\times12\times3=288$ interface endpoints. At a purely hypothetical \$0.01 per endpoint-hour, that is about \$2.88/hour or \$2,100 monthly before data processing; at 40 TB monthly through endpoints at a hypothetical \$0.01/GB, processing adds about \$400. Centralising endpoints into a shared network account consumed cross-account could cut endpoint count toward 36, saving roughly \$1,800 monthly, at the price of hub dependency and more complex DNS. Sensitivity: if data volume grows tenfold to 400 TB, processing (\$4,000) dominates endpoint-hours and the centralisation saving shrinks proportionally; if accounts grow to 30 with the same services, endpoint-hours triple and centralisation becomes urgent. Which term dominates decides the architecture, and both terms must be estimated before choosing.

### Edge cases and failure signatures

Endpoint policies defaulting to full access, so the private path is private but unrestricted — any principal in the VPC can reach any resource through it. Private DNS zones associated with the hub VPC but not spokes, causing silent public-path fallback in exactly the accounts nobody tested. VPC Service Controls perimeters breaking legitimate cross-project pipelines that were never dry-run, pressuring teams to widen perimeters until they are decorative. Gateway endpoints (route-table based) confused with interface endpoints in security reviews, with different policy and DNS behaviour. Third-party SaaS private connectivity requiring the vendor to publish a service, which smaller vendors may not support, forcing a documented public-path exception.

### Decision rules

- If the public endpoint remains reachable with valid credentials, then private endpoints are a latency feature, not a security control — close or condition the public path.
- If endpoint count (services × AZs × accounts) exceeds a few hundred, then evaluate centralised/shared endpoints before sprawl sets the bill.
- If DNS resolution to private addresses is not tested from every consuming VPC/account, then assume some traffic uses public paths.
- If a perimeter or endpoint policy has never run in dry-run/audit mode against real pipelines, then expect breakage and schedule the widening conversation in advance.
- If red-team tests from a workload cannot demonstrate failed exfiltration attempts, then the design is unproven regardless of endpoint inventory.

Cost governance for endpoints works best as a monthly inventory diff: new endpoints, endpoints with zero traffic, and endpoints in accounts scheduled for closure. Zero-traffic endpoints usually indicate a service that moved or a DNS path that never worked, both worth investigating rather than merely deleting, since the second case means traffic has been taking a public path the design assumed was closed.

### Sources

- [AWS PrivateLink — what is PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [Google Cloud — Private Service Connect](https://cloud.google.com/vpc/docs/private-service-connect)

## Cheat sheet

- Private endpoints put managed services on private IPs; deny public paths too.
- Endpoint/resource policies scope what the private path may reach.
- VPC-SC perimeters block credential-based exfiltration on Google Cloud.
- DNS correctness decides whether traffic actually uses endpoints.
- Network privacy complements, never replaces, IAM least privilege.
- Red-team from compromised workload; automate the tests.

Migration sequencing matters: inventory public-endpoint dependencies first, enable private endpoints and DNS, shift traffic, then deny public paths with policy — in that order, with dry-run/audit modes where available. Reversing the order breaks production in ways that pressure teams into permanent exceptions, which is how private-connectivity programmes quietly fail.


Operational visibility for private connectivity includes endpoint health, DNS resolution monitoring from each VPC/VNet, and flow-log analysis confirming traffic actually traverses private paths. A misrouted public path that still works functionally will never be reported by users; only deliberate monitoring distinguishes intended privacy from accidental exposure.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
