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
