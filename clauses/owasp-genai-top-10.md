# OWASP GenAI Top 10: clause module

`OWASP · LLM applications · agentic risks`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Guidance (community risk list) |
| **Applies to** | Any service with LLM, agent or tool-use capability |
| **Status** | Edition and numbering change between releases; cite risks by name and state the edition |
| **Contract use** | AI control clause set mapped to named risks |

## What it asks of the contract

- Require controls mapped to named risks, with test evidence.
- Treat successful prompt injection as a Security Incident.
- Require human approval, least-privilege tools and output validation in trusted code.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Risk mapping.** Supplier shall maintain controls for each risk in the OWASP GenAI Top 10 for LLM applications [edition: ], namely prompt injection, sensitive information disclosure, supply chain, data and model poisoning, improper output handling, excessive agency, system prompt leakage, vector and embedding weaknesses, misinformation and unbounded consumption, and shall provide a mapping and test evidence annually.
>
> **Injection.** Supplier shall design on the assumption that prompt injection can succeed, and shall limit the impact by least-privilege tools, validation of model outputs in trusted code and human approval for high-impact actions.
>
> **Disclosure.** Supplier shall not place secrets or authorisation logic in system prompts, and shall enforce authorisation outside the model.
>
> **Consumption.** Supplier shall apply rate limits, spend caps and circuit breakers, and bears the cost of resource exhaustion caused by its failure to do so.
>
> **Incident.** A successful prompt injection, data exfiltration through a model or compromise of model components is a Security Incident.

## Tier application

| Tier | Application |
|---|---|
| High | Full mapping, test evidence, red-team summary |
| Medium | Mapping and annual attestation |
| Low | Not applicable |

## Negotiation positions

| Position | Wording or outcome |
|---|---|
| Preferred | Named risks, test evidence, injection as incident |
| Fallback | Mapping with annual assessment summary |
| Walk-away | "Industry standard" AI security with no named controls |

## Evidence to request

- Control-to-risk mapping
- Red-team and injection test summaries
- AI-BOM and model change log

## Verify before use

- Check the edition and risk names; list numbering changes between editions.
- Check whether an agentic list or edition applies to the service.

## Related clause modules

- [AI agent controls procedure](ai-agent-controls.md)
- [ISO/IEC 42001](iso-42001.md)
- [EU AI Act](eu-ai-act.md)

## Primary sources

- [OWASP GenAI Security Project: LLM Top 10](https://genai.owasp.org/llm-top-10/)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
