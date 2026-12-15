# Goods and connected products: clauses by sector

`Authorities · publications · clause adjustments · tier defaults · evidence`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Sector breakdown of the clause modules |
| **Publications listed** | 12 |
| **Use** | Choose the base modules from the [index](../README.md), then apply the adjustments below |

## Why this sector differs

Where the supplier sells a product rather than a service, the contract concerns how the product is built, how vulnerabilities are handled over its life and what the buyer receives: updates, a software bill of materials and notice of exploited flaws. The EU Cyber Resilience Act turns much of this into law, with reporting live since September 2026.

## Authorities and technical publications

| Authority | Publication | Date and status | Link | Link status |
|---|---|---|---|---|
| NIST (US) | Post-Quantum Cryptography project and FIPS 203, 204 and 205 | Principal standards released Aug 2024 | [source](https://csrc.nist.gov/projects/post-quantum-cryptography) | Seen in search results; confirm at source |
| NIST (US) | IR 8547, Transition to Post-Quantum Cryptography Standards | Final reported 27 Oct 2026; deprecation after 2030 and disallowance after 2035 for quantum-vulnerable public-key algorithms | [source](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) | Seen in search results; confirm at source |
| European Parliament and Council (EU) | Regulation (EU) 2024/2847 (Cyber Resilience Act) | In force 10 Dec 2024 | [source](https://eur-lex.europa.eu/eli/reg/2024/2847/oj) | Seen in search results; confirm at source |
| European Commission (EU) | Cyber Resilience Act: reporting obligations | Reporting applies from 11 Sep 2026; main obligations from 11 Dec 2027 | [source](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) | Seen in search results; confirm at source |
| ENISA (EU) | CRA Single Reporting Platform | Live from 11 Sep 2026 | [source](https://www.enisa.europa.eu/cra-srp/) | Seen in search results; confirm at source |
| CISA with NSA, FBI and international partners (International) | 2026 Minimum Elements for a Software Bill of Materials (SBOM) | 29 Jul 2026; updates and replaces the 2021 NTIA minimum elements | [source](https://www.ic3.gov/CSA/2026/260729.pdf) | Opened and checked |
| CISA and FBI (US) | Secure by Demand Guide: How Software Customers Can Drive a Secure Technology Ecosystem | 6 Aug 2024 | [source](https://cisa.gov/news-events/news/cisa-releases-secure-demand-guide) | Seen in search results; confirm at source |
| CISA (ICT SCRM Task Force) (US) | Software Acquisition Guide for Government Enterprise Consumers | 2024 | [source](https://cisa.gov/sag) | Seen in search results; confirm at source |
| ETSI (International/EU) | EN 303 645 V2.1.1, Cyber Security for Consumer Internet of Things: Baseline Requirements | Jun 2020 | [source](https://www.etsi.org/technologies/consumer-iot-security) | Seen in search results; confirm at source |
| UK Government (DSIT) (UK) | Product Security and Telecommunications Infrastructure Act 2022 and Regulations 2023 | Product security regime in force 29 Apr 2024 | [source](https://www.gov.uk/guidance/regulations-consumer-connectable-product-security) | Seen in search results; confirm at source |
| NIST (US) | SP 800-161 Rev. 1 Update 1, Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations | May 2022, includes updates as of 1 Nov 2024 | [source](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) | Opened and checked |
| UK NCSC (UK) | Supply chain security guidance (12 principles) | Current guidance collection | [source](https://www.ncsc.gov.uk/collection/supply-chain-security) | Seen in search results; confirm at source |

Several of these are guidance or policy rather than binding law. The contract can still cite them as the standard the supplier must meet.

## Adjustments to the clause modules

| Module | Sector adjustment |
|---|---|
| [Cyber Resilience Act](../cyber-resilience-act.md) | Require conformance commitments, vulnerability handling, reporting through the EU platform and a support period, with a date when main obligations apply. |
| [Incident notification](../incident-notification.md) | Add a product-vulnerability clock for actively exploited vulnerabilities and a duty to share the fix and advice. |
| [Evidence schedule](../evidence-schedule.md) | Add the SBOM, support-period statement, vulnerability-disclosure contact and secure-development attestation. |
| [Subprocessor flow-down](../subprocessor-flow-down.md) | Flow down to component and open-source suppliers; require SBOM updates when components change. |
| [Audit and assurance](../audit-assurance.md) | Allow review of secure-development evidence and test reports rather than site audits for commodity goods. |
| [Exit and termination](../exit-termination.md) | Require end-of-support notice, spare-parts commitments and security updates for a stated period. |
| [Liability and insurance](../liability-insurance.md) | Address recall, remediation and product-liability exposure; check insurer exclusions for known vulnerabilities. |
| [Export controls and sanctions](../export-controls-sanctions.md) | Classify products, firmware and encryption features; control resale and remote support. |
| [Post-quantum cryptography and crypto-agility](../post-quantum-crypto-agility.md) | Long-lived products need crypto-agility, signed updates and a migration path to post-quantum algorithms. |
| [Risk tiering](../risk-tiering.md) | Tier by how the product connects and what it controls; consumer IoT and industrial controllers differ. |

## Sector clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Product security.** Supplier shall provide security updates for the Products until at least [date], shall publish a contact for vulnerability reports, and shall deliver a software bill of materials with each release that meets [the 2026 minimum elements]. Supplier shall notify Customer within [24 / 48 / 72] hours after becoming aware that a vulnerability in a Product is being actively exploited, shall report it to the competent authority where law requires, and shall give Customer the available fix or mitigation.

## Tier defaults

| Tier | Typical supplier | Contract emphasis |
|---|---|---|
| High | Products with network connectivity that control physical processes or hold sensitive data | Update support period, SBOM, exploited-vulnerability notice, fix SLA, right to test |
| Medium | Connected products with limited data or no safety function | Update commitment, disclosure contact, SBOM on request |
| Low | Non-connected goods | Standard goods terms |

See [Risk tiering](../risk-tiering.md) for the base method.

## Evidence to request

- SBOM in an agreed format, with the 2026 minimum elements as a reference
- Published support period and update policy
- Vulnerability-disclosure policy and security contact
- EU declaration of conformity or equivalent where applicable
- Statement of conformance to the relevant baseline standard for consumer IoT
- Secure-development attestation or equivalent

Add these to the [Evidence schedule](../evidence-schedule.md).

## Verify before use

- The CRA's main obligations apply from 11 December 2027 and reporting from 11 September 2026; confirm any later delegated or implementing acts.
- The 2026 SBOM minimum elements are a joint government document; confirm the final edition and whether any buyer or regulator mandates it.
- The UK product-security regime covers consumer products only; check scope before applying it to business goods.
- Confirm each publication's current edition at the authority's site; several were found through search results.

## Related

- [Sector matrix](README.md)
- [Publications register](publications-register.md)
- [Clause index](../README.md)

---

*Drafting aid, not legal advice. Clause language is original and must be adapted and verified for each deal and jurisdiction.*
