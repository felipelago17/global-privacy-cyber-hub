# AdTech, retail and consumer platforms: clauses by sector

`Authorities · publications · clause adjustments · tier defaults · evidence`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Sector breakdown of the clause modules |
| **Publications listed** | 3 |
| **Use** | Choose the base modules from the [index](../README.md), then apply the adjustments below |

## Why this sector differs

Advertising and consumer platforms depend on signals, tags and SDKs that move personal data to many parties. Contracts need to honour consumer opt-out signals, restrict sale and sharing, and govern the code that runs on the customer's site or app.

## Authorities and technical publications

| Authority | Publication | Date and status | Link | Link status |
|---|---|---|---|---|
| California Privacy Protection Agency (US) | Opt-out preference signals (including Global Privacy Control) | Agency overview; amendments proposed Nov 2026; check final text | [source](https://cppa.ca.gov/pdf/oops.pdf) | Seen in search results; confirm at source |
| California Code of Regulations (US) | 11 CCR 7025, Opt-Out Preference Signals | Current regulation text via Cornell LII | [source](https://law.cornell.edu/regulations/california/11-CCR-7025) | Seen in search results; confirm at source |
| European Parliament and Council (EU) | Regulation (EU) 2023/2854 (Data Act), Chapter VI on switching between data processing services | Applies from 12 Sep 2025; commentary reports switching charges barred from 12 Jan 2027 | [source](https://eur-lex.europa.eu/eli/reg/2023/2854/oj) | Seen in search results; confirm at source |

Several of these are guidance or policy rather than binding law. The contract can still cite them as the standard the supplier must meet.

## Adjustments to the clause modules

| Module | Sector adjustment |
|---|---|
| [CCPA and CPRA service-provider terms](../ccpa-cpra-service-provider.md) | Add a duty to process opt-out preference signals such as Global Privacy Control, to propagate them to downstream parties, and to honour them over a conflicting site setting. |
| [Subprocessor flow-down](../subprocessor-flow-down.md) | Name every SDK, pixel and tag provider; require approval before new tags are added and flow down opt-out and purpose limits. |
| [Privacy-enhancing technologies, telemetry and anonymisation](../pets-telemetry-anonymisation.md) | Separate customer content, telemetry and de-identified data; bar re-identification and cross-context behavioural advertising unless the contract allows it. |
| [GDPR Article 28 DPA](../gdpr-article-28.md) | EU: consent strings and CMP signals must be passed on and honoured; cookies and similar technologies follow ePrivacy rules. |
| [Incident notification](../incident-notification.md) | Include tag or SDK compromise and unauthorised data collection as incident types. |
| [Audit and assurance](../audit-assurance.md) | Allow scanning of pages and apps for tags and data flows; get reports of detected trackers. |
| [Liability and insurance](../liability-insurance.md) | Statutory damages and regulator fines can exceed fees; set a separate cap and indemnity for privacy claims. |

## Sector clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Opt-out signals.** Supplier shall detect and process opt-out preference signals, including Global Privacy Control, and consent signals from Customer's consent-management platform, shall treat a signal as a valid request to opt out of sale or sharing, shall pass it to every downstream party, and shall not add or change tags, SDKs or pixels on Customer's properties without Customer's prior written approval.

## Tier defaults

| Tier | Typical supplier | Contract emphasis |
|---|---|---|
| High | Runs ad, analytics or identity code on the customer's properties; handles minors' data or sensitive categories | Signal-honouring duty, tag governance, scanning right, separate liability |
| Medium | Analytics without ad use | Purpose limits, SDK list, opt-out support |
| Low | Offline retail services | Baseline terms |

See [Risk tiering](../risk-tiering.md) for the base method.

## Evidence to request

- List of SDKs, pixels and tags with purposes and data sent
- Description of how opt-out preference signals are received and propagated
- Consent-management configuration
- Results of a site or app scan

Add these to the [Evidence schedule](../evidence-schedule.md).

## Verify before use

- California's rules and amendments on opt-out signals were still moving in late 2026; check the final text and which statute binds businesses and which binds browsers.
- Rules on dark patterns, minors and platform duties under EU platform laws and US state laws were not researched here; add primary sources before use.
- Cookie and consent rules differ by country.
- Confirm each publication's current edition at the authority's site; several were found through search results.

## Related

- [Sector matrix](README.md)
- [Publications register](publications-register.md)
- [Clause index](../README.md)

---

*Drafting aid, not legal advice. Clause language is original and must be adapted and verified for each deal and jurisdiction.*
