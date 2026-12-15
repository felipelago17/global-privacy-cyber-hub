# Other sectors (health, transport, defence supply chains): clauses by sector

`Authorities · publications · clause adjustments · tier defaults · evidence`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Sector breakdown of the clause modules |
| **Publications listed** | 11 |
| **Use** | Choose the base modules from the [index](../README.md), then apply the adjustments below |

## Why this sector differs

Some sectors have their own regulators and technical documents: health (devices and provider data), maritime, aviation and vehicles in transport, and defence supply chains. This page lists the main authorities and what each adds to the standard clause modules; further sectors such as telecoms and water can be added in the same format.

## Authorities and technical publications

| Authority | Publication | Date and status | Link | Link status |
|---|---|---|---|---|
| US FDA (US) | Cybersecurity in Medical Devices: Quality Management System Considerations and Content of Premarket Submissions | 3 Feb 2026; supersedes the 27 Jun 2025 version; non-binding guidance | [source](https://www.fda.gov/media/119933/download) | Opened and checked |
| ENISA (EU) | Procurement guidelines for the cybersecurity of hospitals and healthcare providers | 22 Jul 2026; update of the Feb 2020 guidelines | [source](https://www.enisa.europa.eu/publications/procurement-guidelines-for-the-cybersecurity-of-hospitals-and-healthcare-providers) | Seen in search results; confirm at source |
| Department of Health, Abu Dhabi (UAE) | Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS) | Launched Mar 2019; DoH site states V1 was retired and addressed in V2; check the current version | [source](https://www.doh.gov.ae/en/programs-initiatives/Aamen) | Seen in search results; confirm at source |
| IMO (International) | Resolution MSC.428(98) and Guidelines on Maritime Cyber Risk Management (MSC-FAL.1/Circ.3/Rev.4) | Resolution adopted Jun 2017; cyber risk in safety management systems from 1 Jan 2021 | [source](https://www.imo.org) | Authority landing page; find the document |
| IACS (International) | Unified Requirements E26 (cyber resilience of ships) and E27 (cyber resilience of on-board systems and equipment) | Reported to apply to ships contracted for construction on or after 1 Jul 2024; confirm in the IACS text | [source](https://iacs.org.uk) | Authority landing page; find the document |
| EASA (EU) | Part-IS information security (Implementing Regulation (EU) 2023/203 and Delegated Regulation (EU) 2022/1645) and AMC/GM | Delegated Regulation applicable 16 Oct 2025; Implementing Regulation applicable 22 Feb 2026 | [source](https://www.easa.europa.eu/en/node/139273) | Seen in search results; confirm at source |
| UNECE WP.29 (International) | UN Regulation No. 155, vehicle cybersecurity and cybersecurity management systems | Primary text and application dates to be confirmed on the UNECE page | [source](https://unece.org/transport/vehicle-regulations) | Seen in search results; confirm at source |
| UK Vehicle Certification Agency (UK) | Cyber Security and Software Updating | Notes that R155 maps closely to ISO 21434 and references its Clause 7 on distributed cybersecurity activities | [source](https://www.vehicle-certification-agency.gov.uk/connected-and-automated-vehicles/cyber-security-and-software-updating/) | Seen in search results; confirm at source |
| US Department of Defense (US) | Cybersecurity Maturity Model Certification Program, 32 CFR Part 170 (final rule) | 15 Oct 2024 | [source](https://www.federalregister.gov) | Authority landing page; find the document |
| US Department of Defense (US) | CMMC acquisition rule, 48 CFR (DFARS 252.204-7021 and 252.204-7025) | Final rule published 10 Sep 2025 | [source](https://www.federalregister.gov) | Authority landing page; find the document |
| UAE government (TDRA / Cyber Security Council) (UAE) | UAE Information Assurance Regulation | Page names TDRA; other sources describe a v2.1 (2025) issued by the Council; confirm authority and edition | [source](https://u.ae) | Authority landing page; find the document |

Several of these are guidance or policy rather than binding law. The contract can still cite them as the standard the supplier must meet.

## Adjustments to the clause modules

| Module | Sector adjustment |
|---|---|
| [Evidence schedule](../evidence-schedule.md) | Health: add SBOM, threat model and device security architecture for medical devices; transport: add class or type-approval evidence. |
| [Incident notification](../incident-notification.md) | Health and aviation: align the supplier clock with the customer's reporting duties to the sector regulator; maritime: tie notice to the ship's safety management system. |
| [UAE PDPL](../uae-pdpl.md) | Health data: combine the UAE federal and emirate-level health data rules and the Abu Dhabi health security standard where Abu Dhabi data is involved. |
| [Subprocessor flow-down](../subprocessor-flow-down.md) | Aviation: contracting of information-security activities is regulated, so flow down duties and keep oversight records; maritime: equipment suppliers need to support the ship's cyber requirements. |
| [Audit and assurance](../audit-assurance.md) | Allow regulator and approval-body access; accept recognised certificates only for the scope covered. |
| [Exit and termination](../exit-termination.md) | Medical devices and ships have long lifecycles: require support for a stated period and a transition plan. |
| [Liability and insurance](../liability-insurance.md) | Address patient-safety, recall and safety-of-life exposure outside ordinary caps. |
| [Export controls and sanctions](../export-controls-sanctions.md) | Maritime: add sanctions clauses for vessels and cargo; defence: controlled technical data and approved-person rules. |

## Sector clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Sector regulator alignment.** Supplier shall give Customer the information and support Customer reasonably needs to meet its obligations to [the sector regulator], shall notify Customer within [4 / 24 / 48] hours after becoming aware of an incident that may require Customer to report, and shall keep the security documentation for the Products for [period].

## Tier defaults

| Tier | Typical supplier | Contract emphasis |
|---|---|---|
| High | Safety-critical devices, ship and aircraft systems, patient-data processors, defence-controlled information | Sector-regulator alignment, long support period, safety-case evidence |
| Medium | Support services with access to regulated data | Standard clock, audit, flow-down |
| Low | Non-sensitive goods and services | Baseline terms |

See [Risk tiering](../risk-tiering.md) for the base method.

## Evidence to request

- Device security documentation including SBOM (health)
- Sector-specific certificate or approval, such as class or organisation approvals
- Supplier's information-security management certificate and its scope
- Records of oversight of contracted security activities (aviation)
- Statement of how the supplier meets the ship or device cyber requirements

Add these to the [Evidence schedule](../evidence-schedule.md).

## Verify before use

- The FDA premarket guidance replaces earlier versions; confirm the current version and which devices it covers.
- Confirm ADHICS edition and applicability for the entity from the DoH site; sources disagree on versions.
- Aviation Part-IS has different applicability dates for the delegated and implementing regulations; check which applies to the supplier and customer.
- IACS and UNECE texts were not opened as primary sources; read them before citing.
- Confirm each publication's current edition at the authority's site; several were found through search results.

## Related

- [Sector matrix](README.md)
- [Publications register](publications-register.md)
- [Clause index](../README.md)

---

*Drafting aid, not legal advice. Clause language is original and must be adapted and verified for each deal and jurisdiction.*
