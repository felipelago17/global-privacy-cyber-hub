# Artificial intelligence: clauses by sector

`Authorities · publications · clause adjustments · tier defaults · evidence`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Sector breakdown of the clause modules |
| **Publications listed** | 9 |
| **Use** | Choose the base modules from the [index](../README.md), then apply the adjustments below |

## Why this sector differs

AI services are treated as High tier by default. The contract has to deal with training and operating data, model providers behind the supplier, model and weight security, evaluation, and incident types that older templates do not have. Public authorities have now published AI security baselines that can anchor the technical schedule.

## Authorities and technical publications

| Authority | Publication | Date and status | Link | Link status |
|---|---|---|---|---|
| Australian Cyber Security Centre (Australia) | Open-weight AI models: Opportunities and cyber security risks | Published about 5 Nov 2026 per page metadata; treats open-weight adoption as a supply-chain problem | [source](https://www.cyber.gov.au) | Seen in search results; confirm at source |
| European Data Protection Board (EU) | Opinion 28/2024 on data protection aspects of AI models | Adopted 17 Dec 2024; models trained on personal data are not always anonymous | [source](https://www.edpb.europa.eu) | Seen in search results; confirm at source |
| UK AI Security Institute and US NIST CAISI (UK/US) | Evaluations of open-weight model capability and cyber risk | 2026 blog and assessments; gap to closed frontier reported at about 4 to 8 months | [source](https://www.aisi.gov.uk) | Seen in search results; confirm at source |
| ETSI (International/EU) | EN 304 223 V2.1.1, Securing Artificial Intelligence: Baseline Cyber Security Requirements for AI Models and Systems | Dec 2025 (published as a European Standard Jan 2026); earlier TS 104 223 V1.1.1 (Apr 2025) | [source](https://www.etsi.org) | Authority landing page; find the document |
| NSA AISC, CISA, FBI and international partners (International) | AI Data Security: Best Practices for Securing Data Used to Train and Operate AI Systems | 22 May 2025 | [source](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-142a) | Seen in search results; confirm at source |
| NIST (US) | AI 600-1, AI Risk Management Framework: Generative AI Profile | 26 Jul 2024; names 12 risks unique to or exacerbated by generative AI | [source](https://www.nist.gov/itl/ai-risk-management-framework) | Seen in search results; confirm at source |
| European Commission (Community of Practice on the Procurement of AI) (EU) | Model Contractual Clauses for AI procurement (MCC-AI High-Risk and MCC-AI Light) | Updated 5 Mar 2025; non-binding working documents for public buyers | [source](https://public-buyers-community.ec.europa.eu) | Authority landing page; find the document |
| UAE Cyber Security Council (UAE) | National Cyber Security Policy for Artificial Intelligence | Portal page updated 2 Jul 2026; linked PDF version 1.1 | [source](https://u.ae) | Authority landing page; find the document |
| CISA, ASD's ACSC and partners (International) | Principles for the Secure Integration of Artificial Intelligence in Operational Technology | 3 Dec 2025 | [source](https://www.cyber.gov.au/business-government/secure-design/operational-technology-environments/principles-for-the-secure-integration-of-artificial-intelligence-in-operational-technology) | Opened and checked |

Several of these are guidance or policy rather than binding law. The contract can still cite them as the standard the supplier must meet.

## Adjustments to the clause modules

| Module | Sector adjustment |
|---|---|
| [Open-weight and third-party model supply chain](../open-weight-model-supply-chain.md) | Where the service builds on a downloadable or third-party model, require disclosure of base models and sources, hash or signature checks, licence-gate notice, backdoor testing and a model-swap right. |
| [ISO/IEC 42001](../iso-42001.md) | Ask for an AI management system or equivalent governance evidence; record scope and exclusions. |
| [OWASP GenAI Top 10](../owasp-genai-top-10.md) | Use as a test-scope checklist for prompt injection, data leakage, excessive agency and supply-chain risks; do not treat it as a certification. |
| [EU AI Act](../eu-ai-act.md) | Allocate provider, deployer and importer roles; the open-source relief for general-purpose models does not extend to those with systemic risk; avoid the phrase high-risk in the contract unless it means the Act's category. |
| [AI agent controls](../ai-agent-controls.md) | Require least privilege, human approval for consequential actions, logging and a kill switch. |
| [Subprocessor flow-down](../subprocessor-flow-down.md) | Name fourth-party model providers and require notice before a model or provider change. |
| [Incident notification](../incident-notification.md) | Add AI incident types: successful prompt injection, data exfiltration through a model, model or weight theft, poisoning and unsafe output that causes harm. |
| [Government access requests](../government-access-requests.md) | Cover regulator and government requests for prompts, outputs and logs. |
| [Export controls and sanctions](../export-controls-sanctions.md) | Address model weights (published-information treatment is a separate test from licensing), compute and remote access, and distillation of controlled models; confirm current rules at the Federal Register, since they changed in 2025 and 2026. |
| [Exit and termination](../exit-termination.md) | Require deletion or return of customer data from prompts, logs, fine-tuning sets and vector stores, with certificates. |
| [Privacy-enhancing technologies, telemetry and anonymisation](../pets-telemetry-anonymisation.md) | A model trained on personal data is not always anonymous in the EU view; require evidence for any anonymity claim and treat fine-tuned model files as derived data. |
| [UAE PDPL](../uae-pdpl.md) | Address automated processing, lawful basis, and data location for personal data used in prompts or tuning. |
| [Liability and insurance](../liability-insurance.md) | Treat hallucination, IP and output harms separately from breach costs; check the supplier's cover for AI claims. |

## Sector clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **AI data use.** Supplier shall not use Customer Data, prompts or outputs to train, fine-tune or improve any model other than for Customer's own instance, and shall delete them from prompts, logs, caches, fine-tuning sets and vector stores within [30] days after termination. Supplier shall give Customer [30] days' notice before changing the underlying model or any model provider, and shall notify Customer within [24 / 48 / 72] hours after becoming aware of any unauthorised access to Customer Data through the AI System, including prompt injection that results in data disclosure.

## Tier defaults

| Tier | Typical supplier | Contract emphasis |
|---|---|---|
| High | All AI services by default; any use of customer data for training, tuning or retrieval; agents with write access | Data-use limits, evaluation evidence, fourth-party disclosure, incident clock, exit deletion |
| Medium | AI features embedded in a product, using no customer data beyond the session | Opt-out of training, logging limits, change notice |
| Low | Internal pilots on public data | Acceptable-use terms |

See [Risk tiering](../risk-tiering.md) for the base method.

## Evidence to request

- Model and system card or equivalent, with intended use and limits
- Security evaluation and red-team summary against a recognised baseline
- List of model providers, hosting locations and data flows
- Training-data and retention statement, including whether customer data is used for training
- Data-protection and security controls for training and operating data
- Governance evidence such as an AI management system certificate

Add these to the [Evidence schedule](../evidence-schedule.md).

## Verify before use

- Several open-weight policy items were known only from press or aggregator reports (bills, a Chinese draft export catalogue, licence thresholds); confirm at the official text before citing.
- ETSI EN 304 223 is a standard to buy from or reference; confirm the edition and any harmonisation status.
- The EU model clauses are non-binding working documents for public buyers; adapt, do not copy.
- The UAE AI policy was reviewed through a summary page; read the full PDF before citing sections.
- NIST is revising the AI RMF; check the current version of AI 600-1 and any new profile before use.
- Confirm each publication's current edition at the authority's site; several were found through search results.

## Related

- [Sector matrix](README.md)
- [Publications register](publications-register.md)
- [Clause index](../README.md)

---

*Drafting aid, not legal advice. Clause language is original and must be adapted and verified for each deal and jurisdiction.*
