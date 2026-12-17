# AI agent controls: clause module

`Identity · logs · approval gates · kill switch · connectors`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Procedure |
| **Applies to** | Services where an AI System takes actions through tools, connectors or other agents |
| **Status** | Emerging practice; map to the OWASP GenAI risks and the customer's own risk tiering |
| **Contract use** | Agent identity, action logging and human-approval clause |

## What it asks of the contract

- Give each agent a distinct identity with least-privilege credentials.
- Log every action and tool call, retain the logs and give the customer access.
- Require human approval for irreversible or high-impact actions.
- Provide a customer-operated kill switch and approval for new tools, connectors and MCP servers.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Identity.** Each agent shall have a unique identity and credentials limited to the tools and data in the capability list in Schedule [ ]. Shared credentials are not permitted.
>
> **Logging.** Supplier shall log prompts, tool calls, results and actions for each agent, retain them for [12] months and make them available to Customer on request and after any Security Incident.
>
> **Approval.** Actions in the categories listed in Schedule [ ] (for example payments, deletion, external communications, changes to production systems) require approval by a named human before execution.
>
> **Kill switch.** Customer may suspend any agent at any time, and Supplier shall make suspension effective within [5] minutes.
>
> **Tools and connectors.** Supplier shall not add or change a tool, connector or MCP server with access to Customer Data or systems without Customer's prior written approval.
>
> **Untrusted content.** Supplier shall treat external content (web pages, emails, documents) as data and not as instructions, and shall test this control with the injection scenarios in Schedule [ ].

## Tier application

| Tier | Application |
|---|---|
| High | Full clause; annual agent security assessment |
| Medium | Core clause where agents exist |
| Low | Not applicable |

## Negotiation positions

| Position | Wording or outcome |
|---|---|
| Preferred | Identity, logs, approvals, kill switch, connector approval |
| Fallback | Logs and approvals for defined actions; kill switch on request |
| Walk-away | Autonomous actions with no logs or approval |

## Evidence to request

- Capability list per agent
- Sample action logs
- Injection test results
- Kill-switch test record

## Verify before use

- Agent risk controls are an emerging area; check the current OWASP agentic guidance and regulator statements.
- Confirm that logs do not themselves create privacy or privilege issues.

## Related clause modules

- [Automated decision-making and AI agents](automated-decision-making.md)
- [OWASP GenAI Top 10](owasp-genai-top-10.md)
- [ISO/IEC 42001](iso-42001.md)
- [EU AI Act](eu-ai-act.md)

## Primary sources

- [OWASP GenAI Security Project](https://genai.owasp.org/llm-top-10/)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
