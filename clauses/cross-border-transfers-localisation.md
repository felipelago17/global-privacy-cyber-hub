# Cross-border transfers, localisation and government access: clause module

`Transfer mechanisms · TIAs · data residency · law-enforcement requests`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Procedure |
| **Applies to** | Any service moving personal or regulated data across borders |
| **Status** | Companion to the SCC and PDPL modules |
| **Contract use** | Transfer, residency and government-access clause |

## What it asks of the contract

- Incorporate the right transfer instrument (EU and UK standard clauses, framework adherence, national addenda) and a fallback if a framework fails.
- Require information and cooperation for transfer impact assessments, with supplementary measures such as customer-managed keys.
- Commit to named regions for storage, processing and backup, with prior notice and approval before any change.
- Handle government and law-enforcement requests: notice, challenge, transparency, minimum disclosure.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Mechanism.** Where Customer Data is transferred out of [the EEA / UK / UAE], the parties incorporate [the EU SCCs / UK Addendum or IDTA / the applicable national transfer addendum] as set out in Schedule [X]. Where Supplier relies on a framework certification, it shall maintain it and, if it lapses or is invalidated, the SCCs apply automatically.
>
> **Assessment.** Supplier shall give Customer the information reasonably needed to complete a transfer impact assessment and shall implement the supplementary measures in Schedule [Y], including [encryption with Customer-managed keys] for data in transit and at rest.
>
> **Residency.** Supplier shall store, process and back up the Customer Data listed in Schedule [Z] only in [regions]. Supplier shall give [90] days' written notice before any change and shall not change region without Customer's prior written consent.
>
> **Government requests.** Supplier shall notify Customer promptly of any request for Customer Data unless legally prohibited, shall challenge requests it reasonably considers unlawful or overbroad, shall disclose only the minimum legally compelled, and shall publish or give Customer transparency reports on such requests.

## Stance variants

Tag each alternative by whose side it favours; see [Stance tags](stance-tags.md).

| Stance | Wording or position |
|---|---|
| Customer-protective | Customer consent before any region change; automatic SCC fallback; challenge-all-unlawful-requests duty; transparency reports. |
| Balanced | Notice and objection right on region change; SCC fallback; challenge where reasonable grounds exist. |
| Vendor-friendly | Supplier may change region on notice; supplier decides how to respond to requests. |

## Tier application

| Tier | Position |
|---|---|
| High | Named regions, customer-managed keys, TIA support, challenge duty, notice of any region change |
| Medium | Regions listed, SCCs in place, notice of changes, request notice |
| Low | SCCs or equivalent where personal data crosses borders |

## Negotiation positions

| Position | Content |
|---|---|
| Preferred | Customer consent before any region change; automatic SCC fallback; challenge-all-unlawful-requests duty; transparency reports. |
| Fallback | Notice and objection right on region change; SCC fallback; challenge where reasonable grounds exist. |
| Walk-away | Walk-away: supplier will not tell the customer where data is, or refuses all notice of government requests where law allows it. |

## Watch-outs

- Walk-away: supplier will not tell the customer where data is, or refuses all notice of government requests where law allows it.
- Data-residency promises must cover backups, support access and telemetry, not only primary storage.
- Remote support from another country can be a transfer; check follow-the-sun support.
- Regulated banks and health entities may need regulator approval before data leaves the country; see [Services](sectors/services.md).

## Evidence to request

- Data-flow map showing locations, support access and sub-processors
- Transfer-mechanism documentation and framework certification status
- Transparency report on government requests
- Key-management architecture

## Verify before use

- Confirm which transfer instrument currently applies; the legal status of frameworks and adequacy decisions can change.
- Confirm UAE federal, DIFC and ADGM transfer rules for the facts.
- Check sector rules that require local storage.

## Related clause modules

- [EU SCCs and UK IDTA](eu-scc-uk-idta.md)
- [UAE PDPL](uae-pdpl.md)
- [DIFC and ADGM data protection](difc-adgm-data-protection.md)
- [Government access requests](government-access-requests.md)
- [Subprocessor flow-down](subprocessor-flow-down.md)

## Primary sources

- [GDPR, Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [EU Data Act, Chapter VII (international governmental access to non-personal data)](https://eur-lex.europa.eu/eli/reg/2023/2854/oj)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
