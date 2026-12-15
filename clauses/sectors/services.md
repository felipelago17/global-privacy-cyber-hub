# Services (financial, cloud, IT and professional): clauses by sector

`Authorities · publications · clause adjustments · tier defaults · evidence`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Sector breakdown of the clause modules |
| **Publications listed** | 16 |
| **Use** | Choose the base modules from the [index](../README.md), then apply the adjustments below |

## Why this sector differs

Financial institutions face prescriptive third-party rules that fix contract content and reporting; cloud and IT service providers face customer-driven requirements and, in the EU, data-access and switching rules. Professional services firms often hold client data without being treated as ICT providers, so tiering matters.

## Authorities and technical publications

| Authority | Publication | Date and status | Link | Link status |
|---|---|---|---|---|
| European Parliament and Council (EU) | Regulation (EU) 2022/2554 (DORA) | Applies from 17 Jan 2025 | [source](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) | Seen in search results; confirm at source |
| European Commission (EU) | Delegated Regulation (EU) 2025/532, RTS on subcontracting ICT services supporting critical or important functions | Adopted 24 Mar 2025; published in the OJ 2 Jul 2025 | [source](https://eur-lex.europa.eu/eli/reg_del/2025/532/oj) | Seen in search results; confirm at source |
| PCI Security Standards Council (International) | PCI DSS v4.0.1, Requirements 12.8 and 12.9 (third-party service providers) and responsibility matrix | v4.0.1; FAQ points to the matrix template in the Third-Party Security Assurance supplement | [source](https://www.pcisecuritystandards.org/faqs/1576/) | Seen in search results; confirm at source |
| European Parliament and Council (EU) | Regulation (EU) 2023/2854 (Data Act), Chapter VI on switching between data processing services | Applies from 12 Sep 2025; commentary reports switching charges barred from 12 Jan 2027 | [source](https://eur-lex.europa.eu/eli/reg/2023/2854/oj) | Seen in search results; confirm at source |
| New York DFS (US) | 23 NYCRR 500.11, Third-party service provider security policy | In force; part of 23 NYCRR Part 500 | [source](https://www.dfs.ny.gov) | Authority landing page; find the document |
| Central Bank of the UAE (UAE) | Outsourcing Regulation for Banks (Circular 14/2021) and Standards | Effective 31 May 2021 | [source](https://www.centralbank.ae/media/vvcmsuph/2021-05-31-outsourcing-reg-final_1.pdf) | Seen in search results; confirm at source |
| Central Bank of the UAE (as reported by Gulf News) (UAE) | Operational Risk Management Regulation | Reported effective 14 Sep 2026 with a 4-hour reporting requirement; confirm against the CBUAE rulebook | [source](https://gulfnews.com/business/banking/uae-overhauls-bank-risk-rules-4-hour-reporting-cyber-tests-and-tougher-penalties-1.500675080) | Seen in search results; confirm at source |
| UAE Cyber Security Council (UAE) | National Third Party Security Policy | Portal page updated 2 Jul 2026; summary page reviewed, full PDF not reviewed | [source](https://u.ae/en/about-the-uae/strategies-initiatives-and-awards/policies/cyber-activities/National-Third-Party-Security-Policy) | Opened and checked |
| UAE Cyber Security Council (UAE) | National Cloud Security Policy | Portal page updated 18 Jun 2026; linked document labelled V2.0 | [source](https://u.ae/en/about-the-uae/strategies-initiatives-and-awards/policies/cyber-activities/National-Cloud-Security-Policy) | Opened and checked |
| UAE government (TDRA / Cyber Security Council) (UAE) | UAE Information Assurance Regulation | Page names TDRA; other sources describe a v2.1 (2025) issued by the Council; confirm authority and edition | [source](https://u.ae) | Authority landing page; find the document |
| Saudi National Cybersecurity Authority (Saudi Arabia) | Cloud Cybersecurity Controls (CCC-2:2024) | 2024 edition; updated for data localisation | [source](https://nca.gov.sa/en/) | Authority landing page; find the document |
| Saudi National Cybersecurity Authority (Saudi Arabia) | Essential Cybersecurity Controls (ECC-2:2024) | 2024 edition; includes a third-party and cloud computing cybersecurity domain | [source](https://nca.gov.sa/en/) | Authority landing page; find the document |
| European Commission (EU) | Recommendation (EU) 2026/2394 on non-binding model contractual terms on data access and use and standard contractual clauses for cloud computing contracts | 29 Oct 2026; published 6 Nov 2026; under Regulation (EU) 2023/2854 | [source](https://eur-lex.europa.eu/eli/reco/2026/2394) | Opened and checked |
| European Parliament and Council (EU) | Directive (EU) 2022/2555 (NIS2) | Transposed nationally; Article 21 supply chain and Article 23 reporting | [source](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) | Seen in search results; confirm at source |
| NIST (US) | SP 800-161 Rev. 1 Update 1, Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations | May 2022, includes updates as of 1 Nov 2024 | [source](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) | Opened and checked |
| UK NCSC (UK) | Supply chain security guidance (12 principles) | Current guidance collection | [source](https://www.ncsc.gov.uk/collection/supply-chain-security) | Seen in search results; confirm at source |

Several of these are guidance or policy rather than binding law. The contract can still cite them as the standard the supplier must meet.

## Adjustments to the clause modules

| Module | Sector adjustment |
|---|---|
| [DORA ICT third-party terms](../dora-ict-third-party.md) | For EU financial entities, include the mandatory contract elements, register-of-information support, exit plans, audit and access rights and, for critical or important functions, subcontracting terms that follow the delegated RTS. |
| [Operational resilience, business continuity, switching and escrow](../resilience-continuity-escrow.md) | Add binding RTO/RPO, BC/DR testing and participation in threat-led testing where the customer must run it; cloud switching terms follow the Data Act where it applies. |
| [Evidence schedule](../evidence-schedule.md) | Where cardholder data is in scope, add a responsibility matrix naming which PCI DSS requirements each party owns, plus the supplier's attestation of compliance and notice of status changes. |
| [Incident notification](../incident-notification.md) | Set the supplier clock to let a regulated customer meet its own deadlines; a UAE central-bank rule was reported to require four-hour reporting, so confirm and match. |
| [Audit and assurance](../audit-assurance.md) | Give regulator, auditor and customer access and audit rights; accept pooled or certified audits only where they cover the customer's scope. |
| [Subprocessor flow-down](../subprocessor-flow-down.md) | Name material subcontractors and require notice, objection and flow-down; check outsourcing rules on prior regulator non-objection. |
| [Exit and termination](../exit-termination.md) | Require exit assistance, data return in a usable format and, for EU cloud, alignment with data-act switching terms. |
| [Government access requests](../government-access-requests.md) | Address data location, foreign-authority access and notice, including bank-data location rules. |
| [ISO/IEC 27017](../iso-27017.md) | Use for cloud-specific shared-responsibility and tenant-segregation evidence. |
| [SOC 2](../soc-2.md) | Accept SOC 2 Type II with scope and period matched to the service; ask for bridge letters. |
| [UAE PDPL](../uae-pdpl.md) | Cover UAE data law where personal data is in scope, with the free-zone regimes where relevant. |
| [Liability and insurance](../liability-insurance.md) | Align caps with regulatory exposure; regulated customers often need higher or uncapped categories for data and confidentiality. |
| [Negotiation positions and red flags](../negotiation-positions.md) | Regulated buyers: treat mandated terms as non-negotiable and trade commercial terms instead. |

## Sector clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Regulated customer terms.** Supplier acknowledges that Customer is subject to [DORA / the Central Bank of the UAE rules / 23 NYCRR 500] and shall comply with the supplementary terms in Schedule [X]. Supplier shall grant Customer, its auditors and its regulators access to premises, data and personnel relevant to the Services, shall notify Customer within [4 / 24] hours after becoming aware of a Security Incident, and shall not store or process Customer Data outside [jurisdictions] without Customer's prior written consent and any required regulatory approval.

## Tier defaults

| Tier | Typical supplier | Contract emphasis |
|---|---|---|
| High | Critical or important functions, outsourcing of material activities, cloud hosting of regulated data | Full mandatory clauses, regulator access, exit plan, four-hour-class notice where required |
| Medium | Support services with access to confidential or personal data | Standard clock, audit rights, subprocessor control |
| Low | Non-sensitive advisory or low-access services | Baseline terms |

See [Risk tiering](../risk-tiering.md) for the base method.

## Evidence to request

- Latest SOC 2 Type II or ISO/IEC 27001 certificate with scope and statement of applicability
- Cloud shared-responsibility matrix and data-location statement
- Subcontractor register with locations
- Business-continuity and exit-plan test results
- Penetration-test summary and remediation status
- Regulatory approvals or notices already obtained for the outsourcing

Add these to the [Evidence schedule](../evidence-schedule.md).

## Verify before use

- Confirm the UAE operational risk regulation, its effective date and the four-hour reporting detail against the CBUAE rulebook; only press coverage was reviewed.
- Confirm the NYDFS provision text and any later industry guidance at the DFS site.
- Check the UAE third-party and cloud policies in full; only the portal summaries were reviewed.
- The EU model terms recommendation is non-binding; check member-state use and any later implementing acts.
- Confirm each publication's current edition at the authority's site; several were found through search results.

## Related

- [Sector matrix](README.md)
- [Publications register](publications-register.md)
- [Clause index](../README.md)

---

*Drafting aid, not legal advice. Clause language is original and must be adapted and verified for each deal and jurisdiction.*
