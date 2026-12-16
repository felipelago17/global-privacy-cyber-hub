# Public sector, defence and GovTech: clauses by sector

`Authorities · publications · clause adjustments · tier defaults · evidence`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Sector breakdown of the clause modules |
| **Publications listed** | 10 |
| **Use** | Choose the base modules from the [index](../README.md), then apply the adjustments below |

## Why this sector differs

Government and defence buyers set contract terms by rule. Controlled information, cleared personnel, sovereign hosting and flow-down clauses are fixed by regulation, so the negotiation is about scope and evidence rather than the principle.

## Authorities and technical publications

| Authority | Publication | Date and status | Link | Link status |
|---|---|---|---|---|
| US House Homeland Security Committee and Select Committee on the CCP (US) | Joint investigative report on PRC open-weight AI models | 20 Nov 2026 per press; recommends keeping PRC models out of federal work and high-risk infrastructure; recommendations, not law | [source](https://homeland.house.gov) | Seen in search results; confirm at source |
| US Department of Defense (US) | DFARS 252.204-7012, Safeguarding Covered Defense Information and Cyber Incident Reporting | Report within 72 hours of discovery; external cloud providers must meet FedRAMP Moderate equivalent | [source](https://www.ecfr.gov/current/title-48/chapter-2/subchapter-H/part-252/subpart-252.2/section-252.204-7012) | Seen in search results; confirm at source |
| US Department of Defense (US) | Cybersecurity Maturity Model Certification Program, 32 CFR Part 170 (final rule) | 15 Oct 2024 | [source](https://www.federalregister.gov) | Authority landing page; find the document |
| US Department of Defense (US) | CMMC acquisition rule, 48 CFR (DFARS 252.204-7021 and 252.204-7025) | Final rule published 10 Sep 2025 | [source](https://www.federalregister.gov) | Authority landing page; find the document |
| European Parliament and Council (EU) | Directive (EU) 2022/2555 (NIS2) | Transposed nationally; Article 21 supply chain and Article 23 reporting | [source](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) | Seen in search results; confirm at source |
| European Parliament and Council (EU) | Directive (EU) 2022/2557 (CER) on the resilience of critical entities | Member States to identify critical entities by 17 Jul 2026 (per secondary sources); covers measures such as background checks | [source](https://eur-lex.europa.eu/eli/dir/2022/2557/oj) | Seen in search results; confirm at source |
| UAE government (TDRA / Cyber Security Council) (UAE) | UAE Information Assurance Regulation | Page names TDRA; other sources describe a v2.1 (2025) issued by the Council; confirm authority and edition | [source](https://u.ae) | Authority landing page; find the document |
| UAE Cyber Security Council (UAE) | National Cloud Security Policy | Portal page updated 18 Jun 2026; linked document labelled V2.0 | [source](https://u.ae/en/about-the-uae/strategies-initiatives-and-awards/policies/cyber-activities/National-Cloud-Security-Policy) | Opened and checked |
| UAE Cyber Security Council (UAE) | National Third Party Security Policy | Portal page updated 2 Jul 2026; summary page reviewed, full PDF not reviewed | [source](https://u.ae/en/about-the-uae/strategies-initiatives-and-awards/policies/cyber-activities/National-Third-Party-Security-Policy) | Opened and checked |
| UK NCSC (UK) | Supply chain security guidance (12 principles) | Current guidance collection | [source](https://www.ncsc.gov.uk/collection/supply-chain-security) | Seen in search results; confirm at source |

Several of these are guidance or policy rather than binding law. The contract can still cite them as the standard the supplier must meet.

## Adjustments to the clause modules

| Module | Sector adjustment |
|---|---|
| [Subprocessor flow-down](../subprocessor-flow-down.md) | Flow down incident-reporting, media-preservation and controlled-information duties to every tier; bar sub-processors from restricted or foreign-adversary jurisdictions where the buyer requires it. |
| [Incident notification](../incident-notification.md) | US defence: report within 72 hours of discovery and preserve images for forensic access; EU and UAE public bodies may set their own clocks. |
| [Cross-border transfers, localisation and government access](../cross-border-transfers-localisation.md) | Sovereign hosting: data stays in named jurisdictions, access limited to approved personnel, with no remote administrator access from outside. |
| [Government access requests](../government-access-requests.md) | Customer government terms may override supplier notice duties; keep the clause but reflect the buyer's rules. |
| [Audit and assurance](../audit-assurance.md) | Allow government access to premises and records; accept accredited assessment reports for the scope covered. |
| [Open-weight and third-party model supply chain](../open-weight-model-supply-chain.md) | Buyers may restrict models by developer origin in sensitive settings; proposals to this effect in the US were not law when written. Require model disclosure and a swap right. |
| [Evidence schedule](../evidence-schedule.md) | Add personnel-security evidence: clearances, citizenship or vetting rules, and background checks for administrators. |
| [Export controls and sanctions](../export-controls-sanctions.md) | Controlled technical data and approved-person rules; screen sub-tiers. |
| [Liability and insurance](../liability-insurance.md) | Government terms may cap or fix liability; review insurance minimums and indemnity limits. |

## Sector clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Government flow-down.** Supplier shall comply with the security and incident-reporting clauses in Schedule [X], shall report any cyber incident affecting covered information within [72] hours of discovery, shall preserve images and logs for [90] days for government forensic access, and shall flow down these obligations to every subcontractor that handles covered information. Supplier shall not use sub-processors established in or controlled from [restricted jurisdictions].

## Tier defaults

| Tier | Typical supplier | Contract emphasis |
|---|---|---|
| High | Handles controlled or classified-adjacent information; hosts government workloads | Full flow-down, cleared personnel, sovereign hosting, 72-hour-class clock |
| Medium | Supports government systems without controlled data | Standard flow-down, audit access |
| Low | Commodity goods | Baseline terms |

See [Risk tiering](../risk-tiering.md) for the base method.

## Evidence to request

- Certification or assessment status required by the buyer's scheme
- List of personnel with access and their vetting status
- Sub-tier list showing locations and ownership
- Hosting authorisation or equivalent for cloud services

Add these to the [Evidence schedule](../evidence-schedule.md).

## Verify before use

- CMMC final rules and phase-in dates must be confirmed; the status of FedRAMP authorisations and equivalence was not researched here.
- DFARS 252.204-7012 text changes; use the current eCFR version.
- Citizenship and vetting rules vary by country and by law; check discrimination and employment limits before putting them in a contract.
- UAE policies were reviewed only through portal summaries.
- Confirm each publication's current edition at the authority's site; several were found through search results.

## Related

- [Sector matrix](README.md)
- [Publications register](publications-register.md)
- [Clause index](../README.md)

---

*Drafting aid, not legal advice. Clause language is original and must be adapted and verified for each deal and jurisdiction.*
