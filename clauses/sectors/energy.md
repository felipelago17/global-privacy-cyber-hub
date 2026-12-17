# Energy (oil and gas, electricity, pipelines): clauses by sector

`Authorities · publications · clause adjustments · tier defaults · evidence`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Sector breakdown of the clause modules |
| **Publications listed** | 17 |
| **Use** | Choose the base modules from the [index](../README.md), then apply the adjustments below |

## Why this sector differs

Energy suppliers touch operational technology (OT), safety systems and cross-border grids, so the contract has to cover patching windows, remote access, vendor maintenance and incident reporting to sector regulators as well as to the customer. Regulators in this sector have written procurement-language and supply-chain documents that buyers can cite directly.

## Authorities and technical publications

| Authority | Publication | Date and status | Link | Link status |
|---|---|---|---|---|
| European Commission, DG Energy (contractor Guidehouse Germany) (EU) | Preparative study for a delegated act or policy initiatives on gas, hydrogen and oil cybersecurity (ENER B4 2024 143) | Dec 2026; abstract-level content only, full report not read; hydrogen findings tentative | [source](https://op.europa.eu/en/publication-detail/-/publication/7552e958-edfe-11f1-a9c0-01aa75ed71a1) | Seen in search results; confirm at source |
| European Parliament and Council (EU) | Directive (EU) 2022/2557 (CER) on the resilience of critical entities | Member States to identify critical entities by 17 Jul 2026 (per secondary sources); covers measures such as background checks | [source](https://eur-lex.europa.eu/eli/dir/2022/2557/oj) | Seen in search results; confirm at source |
| European Commission (EU) | Guidelines on the application of Article 13(5) of the CER Directive (C/2026/3712) | 13 Jul 2026; non-binding | [source](https://eur-lex.europa.eu/eli/C/2026/3712/oj/eng) | Seen in search results; confirm at source |
| US DOE (CESER) with Energy Sector Control Systems Working Group (US) | Cybersecurity Procurement Language for Energy Delivery Systems | Apr 2014; non-binding; builds on the 2009 control-systems procurement language | [source](https://www.energy.gov/ceser/articles/cybersecurity-procurement-language-energy-delivery-april-2014) | Seen in search results; confirm at source |
| NERC (US) | CIP-013 Cyber Security: Supply Chain Risk Management | CIP-013-2 text; a CIP-013-3 revision was in development (final draft Apr 2024); check the enforceable version | [source](https://www.nerc.com) | Authority landing page; find the document |
| NERC (RSTC) (US) | Security Guideline for the Electricity Sector: Vendor Risk Management Lifecycle | Approved by the Critical Infrastructure Protection Committee 17 Sep 2019 | [source](https://www.nerc.com/comm/RSTC_Reliability_Guidelines/Security_Guideline-Vendor_Risk_Management_Lifecycle.pdf) | Seen in search results; confirm at source |
| NIST (US) | SP 800-82 Rev. 3, Guide to Operational Technology (OT) Security | Sep 2023; includes an OT overlay for SP 800-53 Rev. 5 | [source](https://csrc.nist.gov/pubs/sp/800/82/r3/final) | Seen in search results; confirm at source |
| TSA (US DHS) (US) | Security Directive Pipeline-2021-02E, Pipeline Cybersecurity Mitigation Actions, Contingency Planning, and Testing | 26 Jul 2024 (continuation of the 2021-02 series); later iterations issued, so check the current directive | [source](https://www.tsa.gov) | Authority landing page; find the document |
| European Commission (EU) | Delegated Regulation (EU) 2024/1366, network code on cybersecurity for cross-border electricity flows | In force 13 Jun 2024; corrigendum May 2026 | [source](https://eur-lex.europa.eu/eli/reg_del/2024/1366/oj) | Seen in search results; confirm at source |
| European Commission (NIS Cooperation Group) (EU) | Recommendations for mitigating cybersecurity risks in the telecommunications and electricity sectors | 24 Jul 2024 | [source](https://digital-strategy.ec.europa.eu) | Authority landing page; find the document |
| ENISA (EU) | Good Practices for Supply Chain Cybersecurity | 13 Jun 2023 | [source](https://www.enisa.europa.eu/publications/good-practices-for-supply-chain-cybersecurity) | Seen in search results; confirm at source |
| Ofgem (UK) | Supply Chain Security Guidance for Downstream Gas and Electricity | 24 Nov 2026 | [source](https://www.ofgem.gov.uk/guidance/supply-chain-security-guidance) | Seen in search results; confirm at source |
| European Parliament and Council (EU) | Directive (EU) 2022/2555 (NIS2) | Transposed nationally; Article 21 supply chain and Article 23 reporting | [source](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) | Seen in search results; confirm at source |
| CISA with international partners (US/International) | Secure by Demand: Priority Considerations for Operational Technology Owners and Operators when Selecting Digital Products | 13 Jan 2025 | [source](https://cisa.gov/news-events/alerts/2025/01/13/cisa-and-us-and-international-partners-publish-guidance-priority-considerations-product-selection-ot) | Seen in search results; confirm at source |
| ISA / IEC (International) | ISA/IEC 62443 series | Parts 2-4, 3-3, 4-1, 4-2 relevant to suppliers and integrators | [source](https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards) | Seen in search results; confirm at source |
| UAE Cyber Security Council (UAE) | Critical Information Infrastructure Protection Policy | Issued 17 Sep 2025 (per UAE legislation portal) | [source](https://u.ae) | Authority landing page; find the document |
| Saudi National Cybersecurity Authority (Saudi Arabia) | Essential Cybersecurity Controls (ECC-2:2024) | 2024 edition; includes a third-party and cloud computing cybersecurity domain | [source](https://nca.gov.sa/en/) | Authority landing page; find the document |

Several of these are guidance or policy rather than binding law. The contract can still cite them as the standard the supplier must meet.

## Adjustments to the clause modules

| Module | Sector adjustment |
|---|---|
| [Risk tiering](../risk-tiering.md) | Treat any supplier with remote access to, or software running in, OT or safety systems as High tier by default. |
| [Incident notification](../incident-notification.md) | Add a shorter clock for OT events and any event that could affect safe or reliable operation; require notice in time for the customer to meet its own sector-regulator deadlines (for example under NIS2 or national pipeline and grid rules). |
| [IEC 62443](../iec-62443.md) | Reference the 62443 security levels for components and service providers; require the supplier to declare which parts it conforms to and to give the evidence. |
| [Subprocessor flow-down](../subprocessor-flow-down.md) | Flow down remote-access, vendor-maintenance and patch-qualification duties to field-service subcontractors and equipment sub-suppliers. |
| [Audit and assurance](../audit-assurance.md) | Include the right to review OT-specific controls such as remote-access paths, jump hosts and update-signing, and to take part in supplier tests that the customer must run for its own regulator. |
| [Ransomware and extortion](../ransomware-extortion.md) | Add safe-state and manual-operation expectations, offline backups of configuration and logic, and a bar on the supplier negotiating or paying without consent. |
| [Exit and termination](../exit-termination.md) | Require return of engineering files, source or escrow for control logic where lifecycle is long, and support for a period after end of sale. |
| [Liability and insurance](../liability-insurance.md) | Expect operational and safety consequences, so address business-interruption cover, caps for OT incidents and carve-outs separately from data-breach caps. |
| [NIS2 supply-chain terms](../nis2-supply-chain.md) | Map the supplier into the customer's Article 21 supply-chain measures and keep records that support entity-level reporting. |
| [Evidence schedule](../evidence-schedule.md) | Add personnel-security evidence: vetting and background checks for staff with site or OT access, and provenance of grid and plant components; for EU critical entities this ties to resilience-directive measures. |
| [Export controls and sanctions](../export-controls-sanctions.md) | Check firmware, engineering workstations and remote-support tools for export classification, and restrict support access by location. |

## Sector clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Operational technology access.** Supplier shall access Customer's operational technology only through the access path Customer approves, with multi-factor authentication and session logging, and shall not retain standing access. Supplier shall notify Customer within [4 / 12 / 24] hours after becoming aware of any event that affects, or could reasonably affect, the safe or reliable operation of Customer's operational technology, and shall provide patches for critical vulnerabilities in supplied components within [30] days or an agreed compensating control.

## Tier defaults

| Tier | Typical supplier | Contract emphasis |
|---|---|---|
| High | Remote access to OT, safety or SCADA systems; control-system software or firmware; vendor with administrative access | Notice in hours; patch SLA for critical OT vulnerabilities; named security contact on site; right to test |
| Medium | Engineering, monitoring or analytics services that read OT data but cannot write to it | Standard notice clock; read-only access rules; segmentation evidence |
| Low | Corporate services with no OT or sensitive data | Baseline security terms |

See [Risk tiering](../risk-tiering.md) for the base method.

## Evidence to request

- Declared conformance to relevant IEC 62443 parts or an equivalent, with the assessor's report
- Remote-access architecture and a list of accounts with OT reach
- Secure development and vulnerability-handling policy for products and firmware
- Patch-qualification process and typical lead time for critical OT patches
- Software bill of materials for control software where available
- Offline-backup and recovery test result for configuration and logic

Add these to the [Evidence schedule](../evidence-schedule.md).

## Verify before use

- Confirm the current enforceable version of NERC CIP-013 and any CIP-013-3 outcome before citing it.
- Confirm the current iteration of the TSA pipeline directive; the series has been reissued several times.
- Confirm national transposition of NIS2 and the electricity network code for the jurisdiction in play.
- Confirm the Ofgem guidance scope and status; it is recent and sector-specific to the UK.
- The UAE and Saudi items are policy and control documents: check applicability to the entity and any sector regulator's overlay.
- Confirm each publication's current edition at the authority's site; several were found through search results.

## Related

- [Sector matrix](README.md)
- [Publications register](publications-register.md)
- [Clause index](../README.md)

---

*Drafting aid, not legal advice. Clause language is original and must be adapted and verified for each deal and jurisdiction.*
