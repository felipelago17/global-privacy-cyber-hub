# Privacy-enhancing technologies, telemetry and anonymisation: clause module

`Data categories · de-identification · non-re-identification · PET parameters`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Procedure |
| **Applies to** | Cloud, SaaS, analytics and AI suppliers that collect telemetry or use PETs |
| **Status** | Companion to DPA and AI modules |
| **Contract use** | Data-category, telemetry and anonymisation clause |

## What it asks of the contract

- Separate Customer Data, service telemetry or metadata, and de-identified or aggregated data, with different rules for each.
- Set an anonymisation standard that is irreversible in practice, with a covenant not to re-identify.
- List permitted and prohibited internal analytics uses and any use to train models.
- Where federated learning, differential privacy, secure multiparty computation or homomorphic encryption is used, require disclosure of parameters and a re-identification risk statement.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Data categories.** The parties agree that (a) Customer Data is owned by Customer and processed only on its instructions; (b) Service Telemetry is operational data about use of the Services that does not include Customer Data content; and (c) De-identified Data is data derived from (a) or (b) that cannot reasonably be linked to a person or to Customer.
>
> **Permitted use.** Supplier may use Service Telemetry to operate, secure and support the Services and may use De-identified Data only for [stated purposes], and shall not use any of them to train generative models unless Schedule [X] allows it.
>
> **Standard.** Supplier shall de-identify data using [the method in Schedule Y], shall not attempt to re-identify it, shall bind recipients to the same restriction, and shall give Customer the method and its risk assessment on request.
>
> **PET parameters.** Where Supplier uses [federated learning / differential privacy / secure multiparty computation / homomorphic encryption], it shall disclose the privacy parameters and assumptions and shall notify Customer before changing them.

## Stance variants

Tag each alternative by whose side it favours; see [Stance tags](stance-tags.md).

| Stance | Wording or position |
|---|---|
| Customer-protective | No use of derived data beyond service delivery; method and risk assessment disclosed; audit right. |
| Balanced | Aggregated data may be used for product improvement if irreversibly de-identified; method disclosed on request. |
| Vendor-friendly | Supplier owns telemetry and derived data and may use it for any lawful purpose. |

## Tier application

| Tier | Position |
|---|---|
| High | Separate data categories, anonymisation method disclosed, no model-training use, re-identification ban |
| Medium | Categories and purpose limits, non-re-identification covenant |
| Low | Telemetry limited to operations and security |

## Negotiation positions

| Position | Content |
|---|---|
| Preferred | No use of derived data beyond service delivery; method and risk assessment disclosed; audit right. |
| Fallback | Aggregated data may be used for product improvement if irreversibly de-identified; method disclosed on request. |
| Walk-away | Walk-away: supplier claims ownership of data derived from customer content and may reuse it for training with no limits. |

## Watch-outs

- Walk-away: supplier claims ownership of data derived from customer content and may reuse it for training with no limits.
- 'Anonymised' is a legal and technical test, not a label; ask how it is measured.
- Telemetry can contain personal data (identifiers, content snippets); define it narrowly.
- Federated learning and differential privacy reduce risk but do not remove it; do not treat them as exempting data from protection duties.

## Evidence to request

- Description of telemetry fields collected
- De-identification method and re-identification risk assessment
- Model-training and data-use policy
- PET parameter documentation

## Verify before use

- Anonymisation standards differ across GDPR, UAE law and US state law; test against the law that governs the data.
- Check regulator guidance on pseudonymised versus anonymous data before relying on the label.

## Related clause modules

- [ISO/IEC 27701](iso-27701.md)
- [GDPR Article 28 DPA](gdpr-article-28.md)
- [UAE PDPL](uae-pdpl.md)
- [AI sector page](sectors/ai.md)
- [OECD Privacy Guidelines](oecd-privacy-guidelines.md)

## Primary sources

- [GDPR, Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
