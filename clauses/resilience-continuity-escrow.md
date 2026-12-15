# Operational resilience, business continuity, switching and escrow: clause module

`RTO/RPO · BC/DR testing · cloud switching and egress · escrow · transition assistance`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Procedure |
| **Applies to** | Cloud, SaaS, outsourcing and critical software supply |
| **Status** | Core for services; DORA and Data Act aware |
| **Contract use** | Resilience targets, switching, escrow and transition clause |

## What it asks of the contract

- Fix binding Recovery Time and Recovery Point Objectives, geo-redundant backups and annual BC/DR exercises, with summary results shared.
- Give non-discriminatory data export in structured, machine-readable formats, documented switching procedures and certified deletion afterwards.
- Align switching charges with statutory rules.
- Set escrow deposit triggers (insolvency, end of support, uncured material breach), verification and a licence on release.
- Require a transition-out period with continued service, knowledge transfer and pre-agreed pricing.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Resilience.** Supplier shall maintain business-continuity and disaster-recovery plans meeting a Recovery Time Objective of [x] hours and Recovery Point Objective of [y] hours for the Services, shall keep backups in at least [two] geographically separate locations, and shall test the plans at least annually and give Customer a summary of results.
>
> **Switching.** On request or termination, Supplier shall export Customer Data in a structured, commonly used, machine-readable format, shall support migration to another provider or on-premises for [transition period] on the terms in this Agreement, shall not impose switching charges beyond those the applicable law permits, and shall delete remaining copies and certify deletion within [30] days after Customer confirms successful migration.
>
> **Escrow.** Supplier shall deposit source code and build and configuration materials with [escrow agent], shall update them with each major release, and shall permit Customer to verify the deposit. On a release event (insolvency, cessation of support, or uncured material breach), Customer receives a licence to use the materials to maintain the Services.
>
> **Transition.** For [6–12] months after termination, Supplier shall continue the Services at the then-current rates, give reasonable knowledge-transfer assistance, and provide transition services at the fixed rates in Schedule [Y].

## Stance variants

Tag each alternative by whose side it favours; see [Stance tags](stance-tags.md).

| Stance | Wording or position |
|---|---|
| Customer-protective | Binding RTO/RPO with credits, test results shared, escrow with verification, 12-month transition at fixed rates, no switching charges. |
| Balanced | Target RTO/RPO, annual test summary on request, escrow for critical software, 6-month transition at pre-agreed rates. |
| Vendor-friendly | Commercially reasonable continuity, no escrow, short transition at then-current rates. |

## Tier application

| Tier | Position |
|---|---|
| High | Binding RTO/RPO, annual tested BC/DR, escrow with verification, long transition period, statutory switching terms |
| Medium | Targets, annual test summary, data export and transition assistance |
| Low | Data return and basic continuity commitment |

## Negotiation positions

| Position | Content |
|---|---|
| Preferred | Binding RTO/RPO with credits, test results shared, escrow with verification, 12-month transition at fixed rates, no switching charges. |
| Fallback | Target RTO/RPO, annual test summary on request, escrow for critical software, 6-month transition at pre-agreed rates. |
| Walk-away | Walk-away: no data export right or no transition period for a service that supports a critical function. |

## Watch-outs

- Walk-away: no data export right or no transition period for a service that supports a critical function.
- Escrow is only useful if the deposit is verified and the release trigger works on insolvency; check local insolvency law on enforceability.
- Backup-retention cycles delay true deletion; align with the deletion clause and any legal hold.
- From 12 January 2027 the EU Data Act is reported to bar switching charges for covered services; check scope before negotiating fees.

## Evidence to request

- BC/DR plan summary and last test report
- Backup locations and retention
- Data-export tool documentation and sample export
- Escrow agreement and last verification report

## Verify before use

- Check which DORA contract elements apply to the customer and cite the delegated acts for subcontracting.
- Confirm Data Act scope (data processing services), switching timelines and the status of the Commission's model terms.
- Confirm escrow and insolvency enforceability in the governing law.

## Related clause modules

- [Exit and termination](exit-termination.md)
- [DORA ICT third-party terms](dora-ict-third-party.md)
- [Subprocessor flow-down](subprocessor-flow-down.md)
- [Liability and insurance](liability-insurance.md)
- [Services sector page](sectors/services.md)

## Primary sources

- [DORA, Regulation (EU) 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)
- [Delegated Regulation (EU) 2025/532 (subcontracting ICT services)](https://eur-lex.europa.eu/eli/reg_del/2025/532/oj)
- [EU Data Act, Regulation (EU) 2023/2854, Chapter VI](https://eur-lex.europa.eu/eli/reg/2023/2854/oj)
- [Recommendation (EU) 2026/2394 (model terms and cloud SCCs)](https://eur-lex.europa.eu/eli/reco/2026/2394)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
