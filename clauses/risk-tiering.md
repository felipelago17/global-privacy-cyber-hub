# Risk tiering: clause module

`High, Medium, Low · sets which clause modules apply`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Procedure |
| **Applies to** | Every vendor, supplier, cloud, JV and AI engagement before drafting |
| **Status** | Internal procedure; adjust thresholds to the customer's risk appetite |
| **Contract use** | Tier definition and tier-by-clause matrix |

## What it asks of the contract

- Classify before drafting; record the tier and the reasons.
- Move up a tier on any of: critical infrastructure or OT access, large-scale or sensitive personal data, AI that can act, access to model weights or training data, cross-border transfers.
- Re-tier on material change (new data, new region, new AI feature).

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Tier.** The Parties agree that the Services are classified as [High / Medium / Low] risk for the purposes of Schedule [ ] (Security and Privacy Requirements). Customer may re-classify the Services on [30] days' notice if the data, systems, locations or AI capabilities in scope change materially, and Supplier shall comply with the requirements of the new tier within [90] days.
>
> **Automatic High tier.** Services that include an AI System able to take actions through tools or agents, or that give Supplier access to operational technology, model weights or training data, are High tier.

## Tier application

| Tier | Application |
|---|---|
| High | Full suite: independent audit, 24-hour notice, insurance floor, AI and export-control modules |
| Medium | Core security, DPA, 48-hour notice, basic AI no-training |
| Low | Short security representations, 72-hour notice |

## Negotiation positions

| Position | Wording or outcome |
|---|---|
| Preferred | Customer-controlled tiering with re-tier right |
| Fallback | Tier agreed at signing, re-tier by mutual consent |
| Walk-away | Vendor-assigned tier with no change right |

## Evidence to request

- Tiering record with reasons
- Data and system inventory for the engagement

## Verify before use

- Avoid calling an AI service "high-risk" in contract text; that term has a defined meaning in the EU AI Act. Use "High tier" instead.
- Set notice hours and patch SLAs against the customer's own regulatory deadlines.

## Related clause modules

- [Clauses by sector](sectors/README.md) (sector tier defaults)
- [Incident notification procedure](incident-notification.md)
- [Audit and assurance procedure](audit-assurance.md)

## Primary sources

- [NIST Cybersecurity Framework (supply-chain risk management)](https://www.nist.gov/cyberframework)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
