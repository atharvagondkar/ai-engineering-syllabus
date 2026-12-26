---
title: Cloud networking for AI: VPC/VNet, subnets, NAT, firewalls
group: Latest — Dec 2026 update
order: 413
---
# Cloud networking for AI: VPC/VNet, subnets, NAT, firewalls

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Cloud networking for AI designs VPC/VNet topology — subnets, route tables, NAT, firewalls/security groups, DNS, load balancers and API gateways — so model, data and tool tiers are private by default, egress is controlled, and only intended entry points are public. AWS VPC, Google VPC and Azure VNet implement the same ideas with different scoping (regional vs global VPC, subnet models, firewall constructs).

## Intuition

An AI service is a data-concentration machine: prompts, documents, embeddings and tool credentials flow through it. Network design decides what a compromised agent or stolen credential can reach. Private subnets and egress allow-lists are containment; public endpoints everywhere are an invitation.

## How it works / Formal theory

Tiered subnets: public (load balancers only), private app (inference/agent services), private data (databases, vector stores, object-storage endpoints), each across availability zones. Security groups (AWS, stateful, instance-level), Google firewall rules (network-level, tag/service-account targets) and Azure NSGs/ASGs filter traffic; default deny inbound, explicit allows between tiers. Egress via NAT gateways with firewall/allow-list proxies for tool/API access — agents calling arbitrary internet URLs is an exfiltration channel, so destinations are allow-listed per workload. Private DNS zones resolve internal services; split-horizon prevents internal names leaking. API gateway/WAF fronts public APIs with auth, rate limiting and request validation; internal services use private load balancers.

```text
reachable(compromised_agent) = subnets routable x security-group allows x egress destinations
design goal: data tier reachable only from app tier; internet egress only allow-listed FQDNs
CIDR plan: size subnets for node/pod IP demand (K8s IP exhaustion is a classic outage)
```

GPU inference specifics: high-bandwidth intra-cluster networking for tensor/expert parallelism (placement groups, RDMA fabrics) separate from service networking; model-weight downloads and dataset ingestion need planned egress/ingress bandwidth without exposing data tier.

## Diagram

```text
+--------------------------------------------------------------------+
| Cloud networking for AI: VPC/VNet, subnets, NAT, firewalls         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Public only at edge; app/data tiers private across AZs          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Default-deny filtering; tier-to-tier allows explicit            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Egress allow-list by FQDN for agent/tool traffic                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Private endpoints + private DNS for data/model services         |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical private RAG service: public ALB+WAF → API gateway (auth, quotas) → agent service in private app subnets (3 AZs) → vector DB and document bucket via private endpoints in data subnets; model API reached via private endpoint; tool egress through NAT + FQDN allow-list proxy (CRM, ticketing domains only); no inbound internet to app/data tiers; DNS private zones for internal services; flow logs to security account. Compromised agent pod can reach vector DB (needed) but cannot exfiltrate to attacker URL (egress proxy denies), cannot reach other tenants' data services (security groups + IAM), and cannot be reached directly from internet. Each control is testable with reachability analyser / firewall rule tests in CI.

## Comparisons & trade-offs

| Dimension | AWS VPC | Google VPC | Azure VNet |
|---|---|---|---|
| Scope | Regional VPC, AZ subnets | Global VPC, regional subnets | Regional VNet, AZ-aware subnets |
| Firewall | Security groups + NACLs | Firewall rules, hierarchical policies | NSGs + ASGs, Azure Firewall |
| Egress control | NAT + Network Firewall / proxy | Cloud NAT + firewall / Secure Web Proxy | NAT gateway + Azure Firewall |
| Private service access | PrivateLink endpoints | Private Service Connect, VPC-SC | Private Link endpoints |
| Hub-spoke | Transit Gateway | Shared VPC / NCC | Virtual WAN / hub VNet peering |
| Load balancing | ALB/NLB | Cloud Load Balancing (global) | App Gateway / Front Door / LB |

## Failure modes & traps

- Data tier in public subnet or security group `0.0.0.0/0` from debugging, never reverted.
- Unrestricted egress: agent/tool compromise becomes exfiltration; NAT without FQDN filtering is not control.
- CIDR exhaustion: Kubernetes pods consume IPs; undersized subnets block scaling during launch.
- Single-AZ NAT/load balancer as hidden availability bottleneck.
- DNS exfiltration and rebinding ignored while HTTP egress is filtered.
- Flat network: dev, prod and data tiers mutually reachable; segmentation only on diagrams.
- Flow logs disabled, making network forensics impossible after incident.

## Interview follow-ups

**Q1. Design network for private RAG.** Model answer: public edge only at ALB/WAF/gateway, private app/data subnets across AZs, private endpoints to data/model, allow-listed egress proxy, private DNS, flow logs.

**Q2. Why control egress for agents?** Model answer: agents read untrusted content and hold data access; unrestricted egress completes exfiltration. Allow-list destinations per workload.

**Q3. Security groups vs NACLs/firewall rules?** Model answer: stateful instance-level groups for tier-to-tier allows; stateless NACLs/firewall policies for subnet/network guardrails; default deny both.

**Q4. Kubernetes IP planning?** Model answer: size subnets for nodes+pods at peak scale plus growth; consider overlay/CNI choices and secondary ranges before launch.

**Q5. Prove segmentation?** Model answer: reachability analysis, automated rule tests in CI, flow-log review, penetration test from compromised-pod assumption.

## Cheat sheet

- Public only at edge; app/data tiers private across AZs.
- Default-deny filtering; tier-to-tier allows explicit.
- Egress allow-list by FQDN for agent/tool traffic.
- Private endpoints + private DNS for data/model services.
- Plan CIDRs for pod/IP growth; avoid single-AZ NAT.
- Flow logs to security account; test reachability in CI.

Network changes deserve the same change discipline as code: infrastructure-as-code, peer review for security-group and route changes, and automated detection of drift from declared topology. Most cloud network exposures are not design failures but drift — a temporary debugging rule that became permanent. Continuous configuration auditing against the intended design catches drift while it is still a finding, not a breach.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
