# The "data embassy" model: Estonia's extraterritorial digital sovereignty (Rachovitsa, CLSR 2026)

`analysis` `digital-sovereignty` `data-centres` `international-law` `resilience` `NIS2`

**Status as of 8 Dec 2026.** This page summarises the full text of Mando Rachovitsa, "Designing the technological and legal fabric of digital sovereignty for critical governmental data and essential services extraterritorially: The 'data embassy' model", *Computer Law & Security Review* (2026), DOI 10.1016/j.clsr.2026.106409 (open access). The full article text was supplied by the hub owner and read; the reference list was only skimmed. Not verified: the Estonia–Luxembourg Agreement itself (20 June 2017), the confidential supplementary arrangements, and the Tallinn Manual, state statements and cases the paper cites. Treat all of those as the author's account until checked against the primary texts. Wording below is paraphrased.

## The argument in brief

The paper challenges the assumption that sovereignty over data is only effective when the data sits on the state's own territory. Its case study is Estonia's "data embassy": a government-controlled data centre in Luxembourg that backs up critical governmental datasets and mirrors essential services. The author concludes that digital sovereignty can be exercised extraterritorially if the technology and the legal wrapper are both well designed and the host is a trusted partner.

## Three building blocks

1. **Own infrastructure.** Estonia built a government-operated private cloud (public-private build with domestic and Nordic partners) after concluding in 2014 that a commercial public cloud would not give enough control. The paper cites EU data protection authority and EDPS findings on public-sector use of hyperscaler tools (unclear roles, weak sub-processor visibility, lost controllership) as support for that choice.
2. **KSI blockchain for integrity and mirroring.** A private, permissioned, hash-based ("keyless") system anchors fingerprints of records while the original records stay off-chain. The author notes hashes can still be pseudonymous personal data, so GDPR roles still need mapping (Estonian public bodies as controllers, cloud providers as authorised processors).
3. **Legal status.** A bilateral treaty applies selected parts of diplomatic law to the centre. The paper stresses that calling it an "embassy" does not make it a diplomatic mission; protection exists only between the two states.

## What the Agreement does (as analysed)

| Topic | Paper's reading |
|---|---|
| Premises | Luxembourg must provide fully working premises (hosted in a Tier IV facility); scope depends on confidential arrangements. NIS2 risk-management duties apply to the data centre operators. |
| Inviolability | Premises exempt from search, requisition, attachment, execution. Unlike the Vienna Convention, consent to entry is **presumed in fire or other emergencies**. Whether remote intrusion breaches inviolability is contested; mainstream view says yes. |
| Protection duty | Luxembourg must take "all appropriate steps"; no duty to act pre-emptively until aware of a specific threat. Mandatory traffic monitoring by Luxembourg would itself risk breaching inviolability of premises, archives and communications. |
| Archives | Estonian data **and information systems** on the premises count as archives and are inviolable. The author argues this bars undermining the KSI hashing. Protection applies only to data *at rest on the premises*, leaving a gap for data in transit. |
| Equipment and licences | Treated as Estonian assets with immunity from legal process; the line between "equipment" and archived hardware is unclear. |
| Communications | Same treatment as Luxembourg gives its own missions: no censorship, no interference, Estonia may use any encryption, plus protection from interruption by others. Correspondence, couriers and bags are covered; the paper suggests cyber analogues (email as courier, attachments as bag) with visible marking. |
| Incident reporting | Not in the Agreement. The ICRC–Luxembourg model has notification duties; for Estonia these come only from NIS2 Article 23 (significant incidents, including data centre unavailability beyond one hour, compromised integrity or confidentiality, or compromised physical access). |

## Third states

- Third states are **not bound** by the Agreement or by diplomatic-law inviolability of the premises.
- **Humanitarian law:** the separate facility holding only civilian data is a civilian object, so a missile strike (the paper cites the early-2022 attack on Ukraine's data centre) is arguably unlawful if only civilian data was held. Whether *data* is an "object" is unsettled; the paper maps three state positions and notes the ICRC view that essential civilian data should be protected.
- **Sovereignty:** where a cyber operation causes physical damage or permanent loss of functionality at the centre, Luxembourg has the stronger sovereignty claim and Estonia a weak one. Where an operation interferes with inherently governmental functions (tax, pensions, population registry, elections), Estonia has a strong claim, which the author says offsets the disadvantage. The paper notes Tallinn Manual experts discussed the data embassy specifically.
- Communications sent by genuine diplomatic channels are protected from all states under the Vienna Convention.

## Spread of the model

The paper reports Monaco's 2021 agreement with Luxembourg, an ICRC–Luxembourg agreement (2022) modelled on Estonia's, EU institutions and NATO using Luxembourg facilities, Ukraine's wartime evacuation of government data to European locations, and emerging proposals in Bahrain, Saudi Arabia and India. It criticises host-state-law versions (such as Bahrain's and the Saudi consultation draft) because the host's domestic law and jurisdiction still apply, which undercuts the purpose.

## Why a privacy and cyber hub should care

- **Residency is not control.** The paper separates where data sits from who holds legal and technical control, which is useful when assessing sovereign-cloud and data-localisation claims.
- **Continuity as a control.** Mirroring critical services outside the threat zone is a concrete resilience pattern for government and critical-infrastructure operators.
- **Ambiguity in cyber protection.** Remote cyber operations, data-in-transit, and monitoring duties are exactly where host-state security monitoring and sovereign immunity collide.
- **Data protection still applies.** Even hash-based systems need controller and processor mapping.

## Gaps and cautions

- Single-author academic analysis; legal conclusions on unsettled international law are the author's.
- The Agreement text and confidential annexes were not opened; some reading depends on the paper's quotation of articles.
- The paper does not address GDPR obligations in the Agreement itself, noting it is silent on responsibility for personal data.
- Figures such as the €2.2m budget and the 85/15 funding split come from the paper's secondary citations.
- Drawn from a pasted copy; check the published version for pagination before citing.

Source: Rachovitsa, M. (2026), *Computer Law & Security Review*, https://doi.org/10.1016/j.clsr.2026.106409
