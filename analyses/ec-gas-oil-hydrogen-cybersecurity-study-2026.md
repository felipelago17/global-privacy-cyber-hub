# European Commission study on cybersecurity in the gas, oil and hydrogen sectors (Dec 2026)

`EU · Energy · Gas · Oil · Hydrogen · OT/ICS · NIS2 · IEC 62443 · ISO/IEC 27019 · Delegated act`

Status as of 17 Dec 2026.

## Source

- **Title:** Preparative study for the development of a delegated act/policy initiatives on gas, hydrogen and oil cybersecurity (ENER B4 2024 143), final report
- **Issuer:** Directorate-General for Energy (DG ENER), European Commission, with Guidehouse Germany GmbH as contractor
- **Dates:** announced by DG Energy on 16 December 2026; the Publications Office catalogue entries carry a release date of 2 December 2026. Both are stated here because the sources differ.
- **Length:** reported as 88 pages
- **News item:** [DG Energy, 16 Dec 2026](https://energy.ec.europa.eu/news/commission-publishes-new-study-cybersecurity-gas-oil-and-hydrogen-sectors-2026-12-16_en)
- **Catalogue entries:** [final report](https://op.europa.eu/en/publication-detail/-/publication/7552e958-edfe-11f1-a9c0-01aa75ed71a1); [abstract and summary](https://op.europa.eu/en/publication-detail/-/publication/990c6b59-edfe-11f1-a9c0-01aa75ed71a1)
- **Topic page:** [Critical infrastructure and cybersecurity (DG Energy)](https://energy.ec.europa.eu/topics/energy-security/critical-infrastructure-and-cybersecurity_en)

**What was read.** The news item and the two catalogue abstracts. The catalogue pages had no working PDF link when checked, so the full report was not read. Everything below is the abstract-level content and needs checking against the report.

## What the study did

It supports a possible delegated act or policy initiative on cybersecurity for the gas, hydrogen and oil sub-sectors, which are the energy sub-sectors without a dedicated cybersecurity instrument comparable to the electricity network code. The method, as summarised in the abstract:

- mapped legislation and practice in 27 EU Member States and 3 EFTA countries;
- interviewed and surveyed stakeholders;
- modelled systems and data flows using the Purdue Enterprise Reference Architecture (PERA);
- ran a risk assessment informed by ISO/IEC 27019 and the NIST Risk Management Framework.

## Findings (abstract level)

| Topic | What the abstract says |
|---|---|
| Threat landscape | Broadly common across the three sub-sectors and changing fast |
| Posture | Uneven between Member States and between operators |
| Legal baseline | NIS2 implementation is incomplete |
| Architecture | IT/OT separation is inconsistent |
| Exposure points | Concentrated at remote access gateways, engineering workstations, human-machine interfaces, historians and industrial DMZs |
| Threat scenarios | Six priority scenarios, all with a predominant IT-to-OT attack pathway and potential safety, environmental and supply-continuity consequences |
| Hydrogen | Treat findings cautiously: stakeholder input was limited |

## Recommendations (abstract level)

**For policy**
- An EU-accepted OT security baseline.
- More regulatory coherence between NIS2 and IEC 62443.
- Stronger Member State coordination and progress monitoring.

**For operators**
- Asset and data-flow mapping.
- Brokered remote access.
- Identity controls.
- Governance of historians and industrial DMZs.
- Tested recovery.

## Context: the energy security package of 2 December 2026

On 2 December 2026 the Commission proposed a revised energy security framework: a regulation on strengthening energy security in the electricity and gas sectors (COM(2026) 1150) and a separate proposal on liquid-fuels security of supply. The DG Energy news item links the study to that work. Council documents for the package also refer to changing the Network Code on Cybersecurity for electricity and to giving the Agency for the Cooperation of Energy Regulators a governance role for that code. That is an electricity item, not a gas or oil one; read the proposal text for how, if at all, it touches the sectors this study covers.

- [Commission press release, 2 Dec 2026](https://commission.europa.eu/news-and-media/news/future-proofing-europes-energy-system-2026-12-02_en)
- [Proposal COM(2026) 1150 (Council document ST 16792/26)](https://data.consilium.europa.eu/doc/document/ST-16792-2026-INIT/en/pdf)

## Why it matters for contracts

Operators and suppliers in gas, oil and hydrogen can expect the baseline to emerge from NIS2 implementation and IEC 62443, so supplier terms that already reflect those standards are the safe direction.

| Study theme | Clause module |
|---|---|
| Remote access gateways, brokered access, identity | [NIS2 supply chain](../clauses/nis2-supply-chain.md), [IEC 62443](../clauses/iec-62443.md) |
| OT security baseline and zones | [IEC 62443](../clauses/iec-62443.md) |
| Supply-chain and NIS2 alignment | [NIS2 supply chain](../clauses/nis2-supply-chain.md) |
| Tested recovery, continuity | [Resilience, continuity and escrow](../clauses/resilience-continuity-escrow.md) |
| Incident notice | [Incident notification](../clauses/incident-notification.md) |
| Sector adjustments | [Energy sector page](../clauses/sectors/energy.md) |

Related analyses: [ENISA State of Cybersecurity in the Union 2026](enisa-state-of-cybersecurity-union-2026.md) and [PwC on securing OT](pwc-ot-geopolitical-ai-risk-2026.md).

## Verify before use

- Read the full report; this page rests on abstracts and a news item.
- Check the publication date: the catalogue says 2 December 2026, the news item is dated 16 December 2026.
- Confirm whether a delegated act is planned and under which legal basis; the news item and abstracts name none.
- Treat the hydrogen findings as tentative, as the abstract itself advises.

Reference material, not legal advice.
