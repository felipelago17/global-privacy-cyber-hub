# Post-quantum cryptography and crypto-agility: clause module

`Algorithm agility · PQC migration plan · deprecated primitives`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Standard and procedure |
| **Applies to** | Systems with long data lifetimes, key exchange, signatures, PKI and embedded products |
| **Status** | Emerging; set by tier and data lifetime |
| **Contract use** | Cryptographic agility and migration clause |

## What it asks of the contract

- Require cryptographic agility: the ability to change algorithms without a major redesign.
- Require a phased plan to move key exchange and digital signatures to post-quantum algorithms aligned with the NIST standards.
- Ban deprecated or disallowed primitives and set dates.
- Ask for a cryptographic inventory (a cryptographic bill of materials) for products and services.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Agility.** Supplier shall design and operate the Services so that cryptographic algorithms, key sizes and certificates can be replaced without material re-architecture, and shall maintain an inventory of cryptographic algorithms and libraries in use, available to Customer on request.
>
> **Migration.** Supplier shall deliver a migration plan by [date] and shall implement post-quantum key establishment and digital signatures aligned with [FIPS 203, 204 and 205 / the standards in Schedule X] on or before [dates], using hybrid modes where Customer requires them during transition.
>
> **Prohibited primitives.** Supplier shall not use algorithms or key sizes that the relevant standards body has disallowed, and shall retire those it has deprecated by the dates in Schedule [X].

## Stance variants

Tag each alternative by whose side it favours; see [Stance tags](stance-tags.md).

| Stance | Wording or position |
|---|---|
| Customer-protective | Dated milestones per algorithm class, hybrid support, inventory on request, remedies for missed dates. |
| Balanced | Plan within 12 months, milestones aligned to published standards, inventory on request. |
| Vendor-friendly | Commitment to follow industry practice without dates. |

## Tier application

| Tier | Position |
|---|---|
| High | Dated migration plan, hybrid modes, crypto inventory, long-lived data and signatures first |
| Medium | Agility commitment and inventory |
| Low | No deprecated primitives |

## Negotiation positions

| Position | Content |
|---|---|
| Preferred | Dated milestones per algorithm class, hybrid support, inventory on request, remedies for missed dates. |
| Fallback | Plan within 12 months, milestones aligned to published standards, inventory on request. |
| Walk-away | Walk-away: supplier will protect long-lived confidential data with only quantum-vulnerable key exchange and refuses any plan. |

## Watch-outs

- Walk-away: supplier will protect long-lived confidential data with only quantum-vulnerable key exchange and refuses any plan.
- Harvest-now-decrypt-later risk matters most for data that must stay secret for many years.
- Hardware, firmware and HSM lifecycles can be longer than the migration window; ask for upgrade paths.
- Key sizes and approved algorithms keep changing; cite a schedule that can be updated by notice rather than hard-coding values.

## Evidence to request

- Cryptographic inventory or CBOM
- PQC roadmap and library support
- Firmware and HSM upgrade paths
- FIPS validation status where relevant

## Verify before use

- NIST published its principal PQC standards in August 2024 and, per press and vendor commentary, a final IR 8547 transition report on 27 October 2026 setting deprecation after 2030 and disallowance after 2035 for quantum-vulnerable public-key algorithms; confirm the dates in the NIST text before citing.
- Federal deadlines in the US do not bind private contracts unless incorporated.
- EU and national roadmaps differ; check the customer's regulator.

## Related clause modules

- [NIST CSF 2.0](nist-csf-2-0.md)
- [Evidence schedule](evidence-schedule.md)
- [Exit and termination](exit-termination.md)
- [Goods and connected products](sectors/goods.md)

## Primary sources

- [NIST Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST IR 8547, Transition to Post-Quantum Cryptography Standards](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
