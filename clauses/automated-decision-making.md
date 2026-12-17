# Automated decision-making and AI agents: clause module

`GDPR Art. 22 · UK GDPR Arts 22A–22D · CCPA ADMT regulations · Korea PIPA Art. 37-2 · Australia APP 1.7–1.9 · EU AI Act`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Procedure drawn from several laws and guidance (EU, UK, US-California, Korea, Australia) |
| **Applies to** | Any service whose automated output, or an AI agent's action, is used to decide something about an individual: credit, housing, education, employment, healthcare, access to a service, account suspension |
| **Status** | In force in part; several dates fall in 2027 and 2028; check each |
| **Contract use** | Decision-scope, human-involvement, explanation, records and rights-request cooperation clause |

## What it asks of the contract

- Identify which supplier outputs feed decisions about people, and classify each decision by tier.
- Define what "human involvement" means, so a reviewer's approval is real: authority to change the outcome, access to relevant information, time, and review before the decision takes effect.
- Make the supplier supply what the customer needs to explain a decision, notify the person and answer rights requests inside the shortest applicable time limit.
- Require decision records and version control for model, prompt and tool configuration.
- For agents, require approval points enforced by the system, a default of refusal when approval fails, and a reconstructable execution trail.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Decision scope.** Schedule [ ] lists each Service output that Customer may use in a decision about an individual, with the decision type, the data used and the effect on the individual. Supplier shall not add a new decision use, and shall not change a model, prompt or tool configuration in a way that changes an output's role in a listed decision, without [30] days' prior written notice.
>
> **Human involvement.** Where a Service is designed for review by a person, Supplier shall provide the interface and information that let the reviewer change the outcome, see the information relied on beyond the output, and take the time needed. Supplier shall record whether the reviewer accepted or departed from the output, and the reason where one is given.
>
> **Explanation.** On Customer's request, Supplier shall within [10] business days provide, for the decision concerned, the main types of personal information used, their influence, the main criteria and the procedure applied, in plain language. Supplier is not required to disclose source code or model weights.
>
> **Records.** Supplier shall keep for [12] months, or longer where law requires, the inputs, outputs, model, prompt and tool-configuration versions, and any human involvement for each decision, in a form that can be produced for a single individual.
>
> **Rights requests.** Supplier shall help Customer respond to access, explanation, objection, opt-out and review requests within the shortest applicable period, and shall confirm receipt of a request from Customer within [2] business days. Where an individual opts out or refuses, Supplier shall be able to stop applying the automated decision or route it to a person.
>
> **Agent controls.** For any agent action that affects an individual, Supplier shall enforce human approval before execution for high-risk, irreversible, unusual or over-limit actions through system-level controls and not prompt instructions, shall default to refusal if the approval mechanism fails, and shall keep a chronological record of data used, tools and third-party services called and content exchanged.
>
> **Oversight effectiveness.** Supplier shall make available, at least [quarterly], measures of reviewer override rates and review times, and shall tell Customer if either suggests rubber-stamping.
>
> **Bias and accuracy.** Supplier shall test for differences in output between groups and for error rates at least [twice a year], and shall share results and remediation plans.

## Stance variants

| Stance | Variation |
|---|---|
| Customer-protective | Full decision schedule; explanation and records on short deadlines; oversight metrics; audit right; supplier bears cost of notices needed by its changes |
| Balanced | Decision schedule and change notice; explanation and records on request; metrics on request; shared cost |
| Vendor-friendly | Customer decides which outputs are used in decisions and bears the risk; supplier supplies logs and general documentation on request |

## Tier application

| Tier | Application |
|---|---|
| High | Full module, including agent controls, oversight metrics and bias testing. Default for decisions with legal or similarly significant effects |
| Medium | Decision scope, explanation and records; basic rights-request help |
| Low | Records and general transparency support only |

Use the hub's [risk tiering](risk-tiering.md). This module's tiers are contract intensity; the four decision tiers in the [analysis](../analyses/automated-decision-making-agentic-ai-eight-jurisdictions-2026.md) are a separate way of classifying each decision.

## Negotiation positions

| Position | Wording or outcome |
|---|---|
| Preferred | Decision schedule, human-involvement standard, short explanation deadline, records, agent approval controls, change notice |
| Fallback | Decision schedule, explanation and records on request, agent logs |
| Walk-away | Supplier will not support explanation or records for a service used in a significant decision about individuals |

## Watch-outs

- **"A person approves" is not an exit.** In the sources discussed, adding a reviewer who lacks authority, information or time, or who almost never overrides, does not take a decision out of scope. Design for safeguards, not for avoiding the rules.
- **Scope words differ.** "Solely", "fully", "replace or substantially replace" and "substantially and directly related" capture different cases. Draft to the broadest.
- **The decision is wider than the final step.** An output that a person strongly relies on, or an earlier screening stage, can be a decision. List outputs, not only final actions.
- **Explanation is not source code.** Most standards ask for the information used, influence, criteria and procedure, not the algorithm.
- **Notices must match practice.** A model or workflow change can make notices wrong; require change notice so the customer updates them first.
- **Time limits conflict.** One month, 30 days, 45 days and 10 business days apply in different places; set contract deadlines to the shortest.
- **Agents.** Enforce approval in the system, not the prompt; indirect prompt injection can route around a prompt rule.
- **Role change.** Configuring a general-purpose model for a use such as recruitment or credit can make a party a provider under the EU AI Act; keep the [EU AI Act](eu-ai-act.md) role table aligned.
- **Vendor as processor.** Treat a supplier of agent or model services as a processor unless you have decided otherwise; see [GDPR Article 28](gdpr-article-28.md).

## Evidence to request

- Decision inventory entry for each listed output and the tier assigned
- Human-involvement design: reviewer authority, information shown, time allowed, override and review-time data
- Sample explanation for each decision type
- Record schema and retention schedule; sample reconstruction for one individual
- DPIA or risk assessment and its refresh history
- Agent approval-point map and a test showing default refusal on mechanism failure
- Bias and accuracy test results

## Verify before use

- Confirm each jurisdiction's scope, thresholds and dates at the primary text. Dates move: the EU AI Act Annex III date changed in 2026, and California's ADMT compliance date is 1 January 2027 in most summaries.
- Check whether the use case falls in a listed decision area (California lists five) or an EU Annex III use.
- Check member-state law for any safeguards on Art. 22(2) exceptions, and the status of UK ministerial regulations.
- Check whether Korea's guide or notice binds and how far Art. 37-2 reaches abroad.
- Take local advice on lawful basis, special-category data and children's data.

## Related clause modules

- [AI agent controls](ai-agent-controls.md)
- [EU AI Act](eu-ai-act.md)
- [GDPR Article 28](gdpr-article-28.md)
- [Evidence schedule](evidence-schedule.md)
- [Audit and assurance](audit-assurance.md)
- [PETs, telemetry and anonymisation](pets-telemetry-anonymisation.md)

## Primary sources

- [GDPR, Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [EU AI Act, Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [UK Information Commissioner's Office: automated decision-making and profiling guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/automated-decision-making/) (final guidance published 9 Dec 2026)
- [California Privacy Protection Agency](https://cppa.ca.gov) (CCPA regulations)
- [Office of the Australian Information Commissioner](https://www.oaic.gov.au) (APP guidelines)
- [Korea Personal Information Protection Commission](https://www.pipc.go.kr/eng/)
- Analysis: [ADM in the age of agentic AI, eight jurisdictions](../analyses/automated-decision-making-agentic-ai-eight-jurisdictions-2026.md)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
