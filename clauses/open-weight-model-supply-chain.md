# Open-weight and third-party model supply chain: clause module

`Model provenance · licence gates · safe loading · derived data · origin and continuity`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Procedure |
| **Applies to** | Any service or deployment that builds on a downloadable (open-weight) or third-party model |
| **Status** | Emerging; guidance and proposals still moving |
| **Contract use** | Model provenance, licence, handling and continuity clause |

## What it asks of the contract

- Disclose each base model, its developer, version, licence and where the weights came from; open-weight is not the same as open-source under the OSI definition.
- Load weights only from approved sources with hash or signature verification, in a sandbox first, preferring non-executable file formats.
- State licence gates (revenue, user or hosted-service thresholds, naming duties) and give notice before a licence or model change.
- Treat fine-tuned model files as derived data: restrict access, encrypt, and test for training-data disclosure.
- Test for backdoors and safeguard removal, and reassess any model whose built-in safeguards were altered.
- Allow the customer to require a model swap or exit if origin, sanctions, export or procurement rules change, and keep a fallback model.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Model disclosure.** Supplier shall list in Schedule [X] each base model used in the Services, with developer, version, licence, source of the weights and whether training data information is available, and shall give Customer [60] days' notice before adding or replacing a base model.
>
> **Handling.** Supplier shall obtain model files only from sources listed in Schedule [X], shall verify cryptographic hashes or signatures before use, shall first load files in an isolated environment, and shall use non-executable file formats where available.
>
> **Licence.** Supplier warrants that its use of each model complies with the model's licence, including any revenue, user or hosted-service thresholds, and shall notify Customer within [14] days if a threshold, licence term or developer policy changes in a way that affects the Services.
>
> **Derived data.** Supplier shall treat fine-tuned or adapted model files as containing data derived from the training data, shall restrict and log access, encrypt them in transit and at rest, and shall test them for disclosure of training data before deployment and after material changes.
>
> **Assurance and continuity.** Supplier shall test each model for backdoors and for removal of built-in safeguards before deployment and after material change, shall reassess any model whose safeguards were altered, and shall, on Customer's written request after a change in law, sanctions, export-control or procurement rules affecting a model, replace it with an alternative model within [90] days at [no / agreed] cost.

## Stance variants

Tag each alternative by whose side it favours; see [Stance tags](stance-tags.md).

| Stance | Wording or position |
|---|---|
| Customer-protective | Full schedule of models and sources; verification and sandbox duties; model-swap right at supplier's cost; derived-data testing evidence. |
| Balanced | Disclosure and notice of changes; verified sources; swap right on a reasonable timetable with cost shared. |
| Vendor-friendly | General compliance-with-licence warranty; supplier may change models on notice. |

## Tier application

| Tier | Position |
|---|---|
| High | Full disclosure, hash or signature verification, backdoor testing, dated model-swap right, notice of licence changes |
| Medium | Disclosure, verified sources, licence warranty, notice of model change |
| Low | Disclosure of base model and licence |

## Negotiation positions

| Position | Content |
|---|---|
| Preferred | Full schedule of models and sources; verification and sandbox duties; model-swap right at supplier's cost; derived-data testing evidence. |
| Fallback | Disclosure and notice of changes; verified sources; swap right on a reasonable timetable with cost shared. |
| Walk-away | Walk-away: supplier will not say which models or sources it uses for a service that handles regulated or sensitive data. |

## Watch-outs

- Walk-away: supplier will not say which models or sources it uses for a service that handles regulated or sensitive data.
- Open-weight does not mean permissive: licence thresholds and hosted-service conditions can turn a free model into a paid or prohibited one.
- Origin matters for procurement and sanctions: some buyers, and proposed rules in some jurisdictions, restrict models by developer origin; those proposals were not law when this page was written.
- Supply-side risk: a frontier-scale release may arrive late, under conditions, or not as open weights, so keep a fallback model.
- Self-hosted safeguards can be removed; do not rely on developer-added safety features without testing.
- Trace or identification rules for downloads, if adopted, could add data-collection duties; watch for them.

## Evidence to request

- List of base models with licence, version and source
- Hash or signature verification records
- Backdoor and safeguard-removal test results
- Licence-compliance statement for thresholds
- Training-data information available for each model
- Fallback model plan

## Verify before use

- Cite the source documents, not the summaries: several items in this area were known only from press or aggregator reports.
- Confirm any bill, draft rule or threshold at the official text before relying on it; proposals can change or lapse.
- Check the EU AI Act open-source relief separately from the OSI definition; the relief does not extend to general-purpose models with systemic risk.
- Confirm current export-control rules on model weights and remote access at the Federal Register and BIS; rules changed during 2025 and 2026.

## Related clause modules

- [Open-source vs open-weight analysis (cyber, privacy, export controls)](../open-weight/README.md)
- [Software supply chain and SBOM](software-supply-chain-sbom.md)
- [AI agent controls](ai-agent-controls.md)
- [EU AI Act](eu-ai-act.md)
- [Export controls and sanctions](export-controls-sanctions.md)
- [PETs, telemetry and anonymisation](pets-telemetry-anonymisation.md)
- [AI sector page](sectors/ai.md)

## Primary sources

- [Open Source AI Definition 1.0 (OSI)](https://opensource.org/ai/open-source-ai-definition)
- [EU AI Act, Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [Australian Cyber Security Centre guidance on open-weight AI models](https://www.cyber.gov.au)
- [EDPB Opinion 28/2024 on AI models and personal data](https://www.edpb.europa.eu)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
