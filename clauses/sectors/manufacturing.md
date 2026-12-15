# Manufacturing and industrial OT: clauses by sector

`Authorities · publications · clause adjustments · tier defaults · evidence`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Sector breakdown of the clause modules |
| **Publications listed** | 11 |
| **Use** | Choose the base modules from the [index](../README.md), then apply the adjustments below |

## Why this sector differs

Manufacturers buy and sell industrial automation, embedded software and components. Contracts need to cover product security, supply-chain flow-down for controlled information and, where AI is added to the plant, how models are used in OT. Defence-linked supply chains add US contractual flow-downs.

## Authorities and technical publications

| Authority | Publication | Date and status | Link | Link status |
|---|---|---|---|---|
| ISA / IEC (International) | ISA/IEC 62443 series | Parts 2-4, 3-3, 4-1, 4-2 relevant to suppliers and integrators | [source](https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards) | Seen in search results; confirm at source |
| NIST (US) | SP 800-82 Rev. 3, Guide to Operational Technology (OT) Security | Sep 2023; includes an OT overlay for SP 800-53 Rev. 5 | [source](https://csrc.nist.gov/pubs/sp/800/82/r3/final) | Seen in search results; confirm at source |
| CISA with international partners (US/International) | Secure by Demand: Priority Considerations for Operational Technology Owners and Operators when Selecting Digital Products | 13 Jan 2025 | [source](https://cisa.gov/news-events/alerts/2025/01/13/cisa-and-us-and-international-partners-publish-guidance-priority-considerations-product-selection-ot) | Seen in search results; confirm at source |
| CISA, ASD's ACSC and partners (International) | Principles for the Secure Integration of Artificial Intelligence in Operational Technology | 3 Dec 2025 | [source](https://www.cyber.gov.au/business-government/secure-design/operational-technology-environments/principles-for-the-secure-integration-of-artificial-intelligence-in-operational-technology) | Opened and checked |
| NIST (US) | SP 800-161 Rev. 1 Update 1, Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations | May 2022, includes updates as of 1 Nov 2024 | [source](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) | Opened and checked |
| US Department of Defense (US) | Cybersecurity Maturity Model Certification Program, 32 CFR Part 170 (final rule) | 15 Oct 2024 | [source](https://www.federalregister.gov) | Authority landing page; find the document |
| US Department of Defense (US) | CMMC acquisition rule, 48 CFR (DFARS 252.204-7021 and 252.204-7025) | Final rule published 10 Sep 2025 | [source](https://www.federalregister.gov) | Authority landing page; find the document |
| UNECE WP.29 (International) | UN Regulation No. 155, vehicle cybersecurity and cybersecurity management systems | Primary text and application dates to be confirmed on the UNECE page | [source](https://unece.org/transport/vehicle-regulations) | Seen in search results; confirm at source |
| UK Vehicle Certification Agency (UK) | Cyber Security and Software Updating | Notes that R155 maps closely to ISO 21434 and references its Clause 7 on distributed cybersecurity activities | [source](https://www.vehicle-certification-agency.gov.uk/connected-and-automated-vehicles/cyber-security-and-software-updating/) | Seen in search results; confirm at source |
| European Parliament and Council (EU) | Directive (EU) 2022/2555 (NIS2) | Transposed nationally; Article 21 supply chain and Article 23 reporting | [source](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) | Seen in search results; confirm at source |
| UK NCSC (UK) | Supply chain security guidance (12 principles) | Current guidance collection | [source](https://www.ncsc.gov.uk/collection/supply-chain-security) | Seen in search results; confirm at source |

Several of these are guidance or policy rather than binding law. The contract can still cite them as the standard the supplier must meet.

## Adjustments to the clause modules

| Module | Sector adjustment |
|---|---|
| [IEC 62443](../iec-62443.md) | Require supplier product-development and component conformance claims, and integrator or service-provider conformance for site work. |
| [Subprocessor flow-down](../subprocessor-flow-down.md) | Flow down controlled-information duties to every tier that handles it; for US defence supply chains this includes the contractual security requirements and certification status the prime must confirm. |
| [AI agent controls](../ai-agent-controls.md) | Where AI is added to OT, require human oversight, safe-fail behaviour, no autonomous writes to control systems without approval and logging of model outputs, aligned with the joint AI-in-OT principles. |
| [Cyber Resilience Act](../cyber-resilience-act.md) | For products with digital elements sold into the EU, require the supplier to commit to CRA conformance, vulnerability handling and reporting support. |
| [Incident notification](../incident-notification.md) | Add product-vulnerability notice as well as incident notice, and a clock for exploited vulnerabilities in supplied components. |
| [Export controls and sanctions](../export-controls-sanctions.md) | Classify embedded software and technology, control remote diagnostics and restrict support from sanctioned locations. |
| [Exit and termination](../exit-termination.md) | Secure spare parts, firmware escrow and long-term support commitments. |
| [Liability and insurance](../liability-insurance.md) | Cover product-recall and downtime costs where a supplied component causes the incident. |
| [Evidence schedule](../evidence-schedule.md) | Add component SBOMs, firmware signing evidence and test reports to the schedule. |

## Sector clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Component security.** Supplier shall design, develop and maintain the Products in line with [IEC 62443-4-1] and shall provide a software bill of materials for each release. Supplier shall notify Customer within [48 / 72] hours after becoming aware that a vulnerability in a Product is being actively exploited, and shall provide a fix or compensating control within [30] days for critical vulnerabilities.

## Tier defaults

| Tier | Typical supplier | Contract emphasis |
|---|---|---|
| High | Supplies firmware, controllers or software that run on the production line; handles controlled or export-controlled technical data | Component conformance evidence, vulnerability SLA, flow-down to sub-tiers, SBOM |
| Medium | Maintenance, integration or analytics services with limited access | Access controls, logging, incident notice |
| Low | Commodity parts with no software or data | Baseline terms |

See [Risk tiering](../risk-tiering.md) for the base method.

## Evidence to request

- Product security statement and vulnerability-handling policy
- IEC 62443 conformance evidence for components or processes claimed
- SBOM for software and firmware components
- Sub-tier list showing who handles controlled information
- Where relevant, certification status under the applicable defence-contract security scheme
- Description of any AI features and how they are bounded

Add these to the [Evidence schedule](../evidence-schedule.md).

## Verify before use

- The CMMC rules were reported as finalised in 2024 and 2025; check phase-in dates and which contracts are covered before relying on them.
- Confirm the UNECE R155 text, application dates and the ISO/SAE 21434 mapping from primary sources; only a UK agency page was reviewed.
- The joint AI-in-OT document is guidance, not law; use it to set expectations.
- Confirm each publication's current edition at the authority's site; several were found through search results.

## Related

- [Sector matrix](README.md)
- [Publications register](publications-register.md)
- [Clause index](../README.md)

---

*Drafting aid, not legal advice. Clause language is original and must be adapted and verified for each deal and jurisdiction.*
