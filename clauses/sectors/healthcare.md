# Healthcare and life sciences: clauses by sector

`Authorities · publications · clause adjustments · tier defaults · evidence`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Sector breakdown of the clause modules |
| **Publications listed** | 7 |
| **Use** | Choose the base modules from the [index](../README.md), then apply the adjustments below |

## Why this sector differs

Health contracts combine patient-data privacy, medical-device security and research-data rules. Business associate terms in the US, health-data governance in the EU and emirate-level standards in Abu Dhabi each add duties that a general DPA does not cover.

## Authorities and technical publications

| Authority | Publication | Date and status | Link | Link status |
|---|---|---|---|---|
| US HHS Office for Civil Rights (US) | Sample Business Associate Agreement Provisions | Published 25 Jan 2013; sample only, not required | [source](https://www.hhs.gov/hipaa/for-professionals/covered-entities/sample-business-associate-agreement-provisions/index.html) | Seen in search results; confirm at source |
| European Parliament and Council (EU) | Regulation (EU) 2025/327 (European Health Data Space) | In force 26 Mar 2025; main application from 26 Mar 2027 with later phases (2029, 2031, 2035) | [source](https://eur-lex.europa.eu/eli/reg/2025/327/oj) | Seen in search results; confirm at source |
| US FDA (US) | Cybersecurity in Medical Devices: Quality Management System Considerations and Content of Premarket Submissions | 3 Feb 2026; supersedes the 27 Jun 2025 version; non-binding guidance | [source](https://www.fda.gov/media/119933/download) | Opened and checked |
| ENISA (EU) | Procurement guidelines for the cybersecurity of hospitals and healthcare providers | 22 Jul 2026; update of the Feb 2020 guidelines | [source](https://www.enisa.europa.eu/publications/procurement-guidelines-for-the-cybersecurity-of-hospitals-and-healthcare-providers) | Seen in search results; confirm at source |
| Department of Health, Abu Dhabi (UAE) | Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS) | Launched Mar 2019; DoH site states V1 was retired and addressed in V2; check the current version | [source](https://www.doh.gov.ae/en/programs-initiatives/Aamen) | Seen in search results; confirm at source |
| European Parliament and Council (EU) | Regulation (EU) 2024/2847 (Cyber Resilience Act) | In force 10 Dec 2024 | [source](https://eur-lex.europa.eu/eli/reg/2024/2847/oj) | Seen in search results; confirm at source |
| UAE government (TDRA / Cyber Security Council) (UAE) | UAE Information Assurance Regulation | Page names TDRA; other sources describe a v2.1 (2025) issued by the Council; confirm authority and edition | [source](https://u.ae) | Authority landing page; find the document |

Several of these are guidance or policy rather than binding law. The contract can still cite them as the standard the supplier must meet.

## Adjustments to the clause modules

| Module | Sector adjustment |
|---|---|
| [GDPR Article 28 DPA](../gdpr-article-28.md) | EU health data is special-category data: add purpose limits, pseudonymisation boundaries and rules for secondary research use; check the EU health data space rules as they phase in. |
| [Subprocessor flow-down](../subprocessor-flow-down.md) | US: the business associate must bind each subcontractor that handles protected health information to the same restrictions; keep a list and flow-down evidence. |
| [Incident notification](../incident-notification.md) | Align notice with the customer's duty to notify regulators and patients; use the shorter clock for patient-safety events and ransomware affecting care. |
| [Software supply chain, SBOM and open-source governance](../software-supply-chain-sbom.md) | Medical devices and connected health products: SBOM, vulnerability disclosure, patch SLAs and a stated support lifecycle. |
| [Cyber Resilience Act](../cyber-resilience-act.md) | Check whether the product is a medical device with its own regime; the CRA excludes some products already regulated elsewhere. |
| [Privacy-enhancing technologies, telemetry and anonymisation](../pets-telemetry-anonymisation.md) | Separate clinical content from telemetry; set a de-identification standard and ban re-identification of patients. |
| [UAE PDPL](../uae-pdpl.md) | Abu Dhabi: layer the Department of Health security standard on top of data-protection law for entities handling health information in the emirate. |
| [Exit and termination](../exit-termination.md) | Long device lifecycles: require support for a stated period, secure data return and end-of-life decommissioning. |
| [Liability and insurance](../liability-insurance.md) | Address patient-safety, regulatory-fine and notification costs; check insurer exclusions for medical-device claims. |

## Sector clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Health data.** Supplier shall use [protected health information / health data] only to provide the Services, shall bind each subcontractor that handles it to the same restrictions, shall not re-identify de-identified data, and shall notify Customer within [24 / 48] hours after becoming aware of any unauthorised use or disclosure. For connected devices, Supplier shall publish a vulnerability-disclosure contact, deliver a software bill of materials with each release and support each model with security updates for at least [period].

## Tier defaults

| Tier | Typical supplier | Contract emphasis |
|---|---|---|
| High | Handles identifiable patient data at scale; supplies or maintains connected medical devices; hosts clinical systems | BAA-type terms, device security evidence, short clock, long support period |
| Medium | Administrative systems with some health data | Standard terms plus health-data restrictions |
| Low | No health data and no device connection | Baseline terms |

See [Risk tiering](../risk-tiering.md) for the base method.

## Evidence to request

- Signed associate or processor agreement and subcontractor list
- Device security documentation, threat model and SBOM
- Vulnerability-disclosure policy and support lifecycle
- De-identification method and statement for research data
- Security certification or audit scope covering the health service

Add these to the [Evidence schedule](../evidence-schedule.md).

## Verify before use

- The HHS sample provisions are a 2013 sample and not required for compliance; adapt to current rules and state law.
- The EU health data space applies in phases from 2027; check the date for each obligation.
- Confirm the FDA guidance edition and the ADHICS version.
- HIPAA, GLBA-style and state health laws were not reviewed in full; add primary sources before use.
- Confirm each publication's current edition at the authority's site; several were found through search results.

## Related

- [Sector matrix](README.md)
- [Publications register](publications-register.md)
- [Clause index](../README.md)

---

*Drafting aid, not legal advice. Clause language is original and must be adapted and verified for each deal and jurisdiction.*
