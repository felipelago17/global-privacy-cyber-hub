# Software supply chain, SBOM and open-source governance: clause module

`SBOM delivery · vulnerability SLAs · OSS licence control · end-of-life`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Procedure |
| **Applies to** | Software, firmware, SaaS and products with digital elements |
| **Status** | Core for software and connected products |
| **Contract use** | SBOM, patching, OSS and end-of-support clause |

## What it asks of the contract

- Deliver machine-readable SBOMs (for example CycloneDX or SPDX) covering at least top-level dependencies and, where feasible, transitive ones, with versions, supplier data and hashes.
- Set severity-tiered remediation windows, with a short window for actively exploited vulnerabilities.
- Warrant licence compliance and bar unapproved copyleft contamination of deliverables.
- Require notice of end-of-support well before it happens, and a defined support period.
- Flow down the same duties to subcontractors and component suppliers.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **SBOM.** Supplier shall deliver a machine-readable software bill of materials in [CycloneDX / SPDX] with each release and on request, covering at least top-level dependencies and, where feasible, transitive dependencies, with component names, versions, supplier information and integrity hashes, and shall update it within [30] days of any component change.
>
> **Vulnerabilities.** Supplier shall monitor advisories for all listed components and shall remediate or give a compensating control within [7] days for actively exploited or critical vulnerabilities, [30] days for high, and [90] days for medium, measured from Supplier's awareness.
>
> **Open source.** Supplier warrants that Deliverables contain no open-source component under a licence that would require disclosure or licensing of Customer's or Supplier's proprietary code, except as listed in Schedule [X], and shall keep licence-compliance records available on request.
>
> **Support.** Supplier shall support each release with security updates for at least [period] and shall give Customer at least [12] months' notice of end of support.
>
> **Flow-down.** Supplier shall bind its subcontractors and component suppliers to equivalent obligations.

## Stance variants

Tag each alternative by whose side it favours; see [Stance tags](stance-tags.md).

| Stance | Wording or position |
|---|---|
| Customer-protective | SBOM per release incl. transitive dependencies; 7-day window for exploited flaws; defined support period; licence warranty with indemnity. |
| Balanced | SBOM top-level per major release; 14-day window for critical flaws; end-of-support notice; licence warranty. |
| Vendor-friendly | SBOM on reasonable request; best-efforts patching; no fixed support period. |

## Tier application

| Tier | Position |
|---|---|
| High | Machine-readable SBOM per release, short exploited-vulnerability window, escrow-linked support commitments |
| Medium | SBOM on request, standard windows, end-of-support notice |
| Low | Vulnerability notice and licence warranty |

## Negotiation positions

| Position | Content |
|---|---|
| Preferred | SBOM per release incl. transitive dependencies; 7-day window for exploited flaws; defined support period; licence warranty with indemnity. |
| Fallback | SBOM top-level per major release; 14-day window for critical flaws; end-of-support notice; licence warranty. |
| Walk-away | Walk-away: supplier refuses to disclose components at all for a product that handles regulated data or runs in OT. |

## Watch-outs

- Walk-away: supplier refuses to disclose components at all for a product that handles regulated data or runs in OT.
- SBOMs must be protected as sensitive security information; agree confidentiality and sharing limits.
- SLA clocks that run from the customer's report rather than supplier awareness weaken the clause.
- Pair with [Exit and termination](exit-termination.md) so support periods and escrow line up.

## Evidence to request

- Sample SBOM in the agreed format
- Vulnerability-handling policy and disclosure contact
- Open-source policy and licence-scan summary
- Published support or end-of-life policy

## Verify before use

- The EU Cyber Resilience Act sets SBOM and vulnerability-handling duties for products with digital elements; check which obligations apply from 11 December 2027 and which already apply (reporting from 11 September 2026).
- The 2026 CISA minimum elements are guidance; confirm the edition you cite.
- Remediation windows are commercial suggestions, not legal requirements.

## Related clause modules

- [Cyber Resilience Act](cyber-resilience-act.md)
- [Subprocessor flow-down](subprocessor-flow-down.md)
- [Exit and termination](exit-termination.md)
- [Evidence schedule](evidence-schedule.md)
- [Goods and connected products](sectors/goods.md)

## Primary sources

- [EU Cyber Resilience Act, Regulation (EU) 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj)
- [2026 Minimum Elements for an SBOM (CISA and partners)](https://www.ic3.gov/CSA/2026/260729.pdf)
- [NIST SP 800-161 Rev. 1 Update 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
