# Platform resume role evaluation log

This log captures reusable patterns from platform-engineering postings to guide future selection of skills and phrasing in `platform_sections/`. It contains generalized, anonymized notes only. The generic resume remains the source of truth for candidate experience; postings describe selection priorities, not candidate claims.

## Role comparison

| Theme | Posting A: AI platform for business software | Posting B: AI platform for public media | Resume guidance |
| --- | --- | --- | --- |
| Platform as a product | Shared agent framework, agent creation/release tooling, secure API access, privacy and cost guardrails; other teams build on it. | Ready-to-use runtime, orchestration, harnesses, AI gateway/control plane, governance and self-service enablement across an organization. | Lead with shared capabilities that enable other teams; emphasize internal users, adoption, and reusable tooling only when supported by generalized evidence. |
| Agentic AI | Stateful, long-running agents; tool calls, human approval, identity delegation, MCP, and production evaluations. | Runtime, sandboxing, orchestration, integration, tracing, coding-agent tooling, and centrally governed harnesses. | Both seek agent platform capabilities. The generic profile supports AI customization with agents, MCP, and coding-assistant skills, plus infrastructure and access controls for agentic workloads; do not imply ownership of an agent runtime or framework. |
| AI governance and safety | Privacy-preserving data handling, secure agent access, reliability, and cost guardrails. | Model/tool access controls, guardrails, audit, privacy, quotas, central logging, and usage/cost visibility. | Highlight supported governance themes: asset control, budget and approval processes, documentation, and access controls. Do not imply ownership of AI gateways, privacy filters, model governance, or token/cost metering. |
| Operations and observability | Reliable production agents, evaluations, and observability. | Production operation, service levels, incident response, tracing, logging, metrics, and on-call. | Relevant evidence categories include operating shared services, support/response rotations, monitoring and alerting, Linux operations, disaster recovery, and observability tools. |
| Developer enablement | Agent creation/release tools for technical and non-technical teams; architecture and platform adoption. | Golden paths, documentation, self-service onboarding, and helping teams migrate use cases. | Emphasize documented workflows, training, cross-team leadership, onboarding, APIs, and platform adoption where supported. Internal practitioner-community coordination and generalized AI reference materials are relevant evidence. |
| Technical stack | TypeScript platform; Cloudflare Durable Objects and MCP are useful; LLM APIs and model evaluations are desired. | Python or Go, Kubernetes, cloud, Terraform, CI/CD, GitOps, AI gateways, and model serving. | The generic profile supports Python, JavaScript/TypeScript, cloud, Docker, CI/CD, monitoring, MCP, agents, and coding-assistant skills. It does not substantiate Cloudflare, Kubernetes, Terraform, GitOps, AI gateway/model-serving implementation, LLM API integration, or evaluation work. |
| Team and communication | Small team shaping a young platform; technical and non-technical collaboration; coding-agent fluency. | Hands-on delivery, technical direction, architecture recommendations, reviews, and strong local-language communication. | Cross-team AI adoption, practitioner coordination, training, technical leadership, and Danish fluency are supported. Do not infer daily coding-agent use or specific platform-team practices from tool customization alone. |

## Generalized evidence categories

- Infrastructure engineering includes immutable orchestration for internal and external software-delivery services, access controls for agentic workloads, isolated infrastructure-as-code environments, pipeline modernization, and service upgrades.
- Platform operations include scaling shared internal build services, support processes, response rotations, and production monitoring.
- AI enablement includes coordinating an internal practitioner community, cross-team adoption, training, and reusable AI reference materials that cover tools, prompts, and approved practices.
- The generic skills inventory lists AI customization with agents, MCP, and coding-assistant skills; governance processes covering asset control, budgets, approvals, and documentation; and cross-team stakeholder coordination.
- Other relevant platform evidence categories include Python application delivery, API design/integration, CI/CD, observability tools, Linux operations, disaster recovery, and standardizing service interfaces and tests.

## Reusable phrasing and selection notes

- Prefer evidence-led concepts such as “infrastructure and access controls for agentic workloads,” “AI customization with agents and MCP,” “AI governance,” and “operated shared build services.”
- Present MCP and agent experience at the level supported by the generic resume; do not turn those skills into claims about building MCP servers, agent frameworks, or production harnesses.
- Keep job-specific gaps visible during tailoring: agent runtime, delegated identity, sandboxing, evaluations, observability for AI, and model/API integration require additional evidence before being claimed.
- For future postings, add anonymized role overlaps and differences here, retain prior generalized insights, and update evidence categories only when supported by the generic resume or additional user-provided facts. Do not copy identifying details from either source.
