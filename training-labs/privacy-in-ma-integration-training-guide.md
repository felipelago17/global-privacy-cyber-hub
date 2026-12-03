# Privacy, cyber and AI risk in M&A integration: a training guide

`Training guide · M&A integration · Privacy + cybersecurity + data protection + AI · GDPR and UK GDPR · NIST CSF 2.0 · ISO 27001/27701/42001 · Author-supplied core, hub-extended · Training material, not legal advice`

Dated 3 Dec 2026. Author: Felipe Villasuso Lago. This page condenses the author's 18-page guide into the hub's format. It works through a generic, illustrative scenario and is anonymised: it names no companies, deals, vendors or real matters, and the scenario is a composite, not a description of any real transaction. Treat every conclusion as a hypothesis to test against actual contracts and facts. The guide's own verification notes are kept in sections 5, 13, 17 and 27: several items there were **not** verified against primary text, and they stay flagged. I have not independently checked the legal citations, figures or dates in this page. **Structure (updated 3 Dec 2026).** Part A (sections 1 to 17) is the author's privacy core. Part B (sections 18 to 26) is a hub extension added at the author's request: a security and AI framework spine, a deal-stage playbook, data protection techniques, non-human identities and secrets, shadow AI, cyber posture and disclosure, graded findings, two further composite scenarios and an expanded drafting checklist. Part B rests on public sources I searched on 3 Dec 2026 (listed in section 27); most were secondary or only partly readable, and what I did not verify is flagged there. Related hub pages: [GDPR Article 3(2) for UAE organisations](../analyses/gdpr-article-3-2-uae-organisations-gowling-wlg-2026.md), [CJEU C-414/24 on parallel remedies](../analyses/cjeu-c-414-24-parallel-gdpr-remedies-2026.md) and the [breach liability regimes comparison](../resources/frameworks/breach-liability-regimes-uae-difc-adgm-india.md).

## 1. An illustrative scenario and the issue map

A multinational group is bringing a newly acquired business (the "legacy entities") onto shared systems under a temporary Day One data arrangement. The group operates in many jurisdictions with different data laws, and at least one entity is subject to the GDPR.

Working assumptions: the deal has signed or is about to, and some Day One arrangements exist while others do not; "IGSA" means an intragroup data transfer agreement; a seller-side DPA exists and is being reused; every conclusion is a hypothesis.

| Typical point | Legal question | Section |
|---|---|---|
| Data exchange between group entities; GDPR applies to one | Which entity is caught, what obligations travel with the data | 2, 5 |
| Two entities as joint controllers, agreement not in place | Art. 26 arrangement, liability, cost of operating without one | 6 |
| Temporary controller-to-controller solution of 1 to 2 years | Role design, TSA terms, sunset and exit | 4 |
| Day One DPA but "no processor"; staff given access to a shared document site | Who is controller or processor; does access alone create a processor | 3, 10 |
| Seller DPA reused rather than reinvented | What can be reused and what a seller template does not cover | 4, 12 |
| Legacy data and other parties' data | Diligence, notices, retention, successor exposure | 4 |
| Intragroup transfer agreement left out of Day One scope as too complex | Which transfer mechanism covers the gap, who carries the risk | 5 |
| Local counsel needed because the solution is temporary | Local-law sign-off for a temporary fix | 14 |
| Occupational health and safety and medical data in a separate contract | Art. 9 special category data, occupational health | 7 |
| Cloud provider as sub-processor, its DPA incorporated by reference | Art. 28 chains, EDPB Opinion 22/2024, tenant design | 8, 10 |
| Data subject rights management | Who answers requests when roles are split | 9 |
| Many jurisdictions and laws; one SCC-based arrangement | Whether one SCC-based arrangement can cover all laws | 2, 5, 14 |
| Machine identities, API keys and secrets inherited with the target | Orphaned or over-privileged non-human identities, rotation and revocation | 21 |
| Unapproved AI tools and AI-enabled modules at the target | Shadow AI, data flows to AI providers, training-data rights | 22 |
| Data room and clean-team handling of personal data | Masking, pseudonymisation, true redaction, purpose limits | 20 |
| Breach history, disclosure and ransomware pressure during the deal | Cyber diligence, SEC and EU incident duties, deal terms | 23 |
| Integration, IT security, temporary access | Art. 32, standards, breach notification, cyber diligence | 10 |
| IP ownership | Who owns data, content and derived outputs | 11 |

**Five questions to ask first.** Which entity decides purposes and means for each flow? Which law applies to each flow, and where is the data physically and logically accessible from? What transfer tool covers each cross-border path on Day One? Who holds the contract with each sub-processor, including the platform vendor? Who can be sued, fined or ordered to delete if the temporary arrangement runs past its end date?

## 2. Reach of the GDPR and UK GDPR; the many-jurisdictions problem

- **Rule.** Art. 3(1): processing in the context of an EU establishment. Art. 3(2): targeting (offering goods or services to people in the EU, or monitoring behaviour). Art. 3(3): places where Member State law applies by public international law. EDPB Guidelines 3/2018 are the working text; the UK GDPR mirrors the structure.
- **In a group.** If only one entity is caught, the GDPR attaches to that entity's processing, not the whole group. Every flow from the caught entity to a non-EEA group entity needs a Chapter V analysis. Where the importer's own processing is directly subject to the GDPR under Art. 3, the EU SCCs are the wrong tool (their recital 7); this is the Art. 3 and Chapter V interplay (EDPB Guidelines 05/2021). A non-EU entity that only receives data does not become a controller for everything it does.
- **Method for many laws.** Build a flow map and run four tests per flow: (1) which entity is controller or processor and where is it established; (2) which laws apply by establishment, targeting or residence, noting that some reach foreign entities, such as Saudi Arabia's PDPL (King & Spalding, Nov 2025); (3) is there a localisation, security-assessment or filing rule (for example China and Saudi Arabia); (4) what does the inter-entity contract say on governing law and liability. Then set one group baseline at the strictest workable standard, usually the GDPR, and add local overlays only where a law demands more. One SCC arrangement can carry the baseline but cannot satisfy a local filing or assessment rule by itself.
- **Exam angle.** Explain in two minutes why an EU parent and a non-EU subsidiary can be in different regimes for different flows inside one group. **Check yourself:** a non-EU affiliate receives EU employee data and also collects local customers' data; which GDPR provisions apply to each?

## 3. Roles: controller, joint controller, processor, "no processor"

- Art. 4(7) controller (purposes and means); Art. 4(8) processor (on the controller's behalf). EDPB Guidelines 07/2020: roles follow facts, not labels. A contract saying "processor" does not make an entity one, and a missing contract does not stop an entity being one.
- **Joint controllers.** Wirtschaftsakademie (C-210/16): a fan-page operator and Facebook. Jehovan todistajat (C-25/17): a religious community and its members, without access to the data. Fashion ID (C-40/17): a site embedding a plug-in, jointly controlling only collection and transmission. Joint responsibility is not equal responsibility.
- **"Day One DPA but no processor".** Employees of entity A given access to B's data on a shared document site: an employee is part of their own employer (EDPB 05/2021 examples), but if A's staff process B's data on B's instructions, A acts as B's processor whatever the paper says. If both decide why the data is used, they are joint controllers. A hosting vendor is at least a processor or sub-processor.
- **Practical rule.** One box per entity, one arrow per flow, each labelled with who decides purposes and means and who acts on whose instructions. "Both" or "unclear" signals a joint-controller or mislabelled-processor problem. **Check yourself:** entity A's HR team gets read access to B's document site for a transitional payroll task; on what facts is A a processor, a joint controller or a separate controller?

## 4. Temporary and Day One arrangements for legacy entities

A TSA or Day One arrangement keeps data flowing, often for one to two years, until systems, contracts and entities are consolidated. Design questions, in order:

1. **Roles.** Pick one structure per flow. A temporary controller-to-controller model works only if each side decides its own purposes; a service arrangement is usually processor-based.
2. **Lawful basis and purpose.** New use must be compatible (Art. 6(4)); employees and customers may need fresh notices (Arts. 13 and 14). In the UK, the Data (Use and Access) Act makes intragroup transmission for internal administration more likely to count as a legitimate interest, but not deemed (Osborne Clarke summary).
3. **Transfers.** Every cross-border step needs a Chapter V tool from Day One; "temporary" is not an exception.
4. **Sunset and exit.** End date, migration plan, deletion or return duties, escalation if the date slips.
5. **Reuse of seller paper.** Check what it omits: the buyer's sub-processors, new transfer routes, new purposes, and change-of-control or assignment clauses.

**Pre-closing limits.** Parties must stay independent competitors; sharing competitively sensitive data beyond diligence needs risks gun-jumping. The usual fix is a clean team and redacted or aggregated data; verify per jurisdiction. **Successor exposure.** The ICO's Marriott/Starwood fine (GBP 18.4m, 2020) is the standard example of a buyer answering for insufficient diligence of an acquired system. Diligence should cover breach history, data maps, vendor contracts, cross-border flows and open complaints. **Exam angle:** draft a three-line summary of a Day One arrangement (who is controller, what the transfer tool is, when it ends). **Check yourself:** the arrangement is due to end in 12 months but migration is late; what risks accrue if nothing is signed to extend it?

## 5. Intragroup transfer agreements and the transfer toolbox

- **Is it a transfer?** EDPB Guidelines 05/2021 set three cumulative criteria: the exporter is subject to the GDPR for the processing; it discloses or makes the data available to an importer; the importer is in a third country. Access within the same controller (an employee travelling) is not a transfer. Transfers between two group companies are, because each is a separate party.
- **IGSA.** The group's own contract binding all entities to common terms. It is the vehicle for a Chapter V tool, not a tool itself; its content is usually the EU SCCs (Decision 2021/914) or BCR commitments, plus local addenda.

| Tool | Use when | Watch for |
|---|---|---|
| Adequacy (Art. 45) | Destination has an adequacy decision | Scope limits, such as the EU-US DPF covering only certified US recipients |
| SCCs (Art. 46(2)(c)) | Importer outside the EEA and not itself caught by Art. 3 | Transfer impact assessment (Schrems II); recital 7 limit |
| BCRs (Art. 47) | Large group, many flows, long horizon | Regulator approval takes time; not a Day One answer |
| Certification (Art. 46(2)(f)) | Importer holds an approved scheme | New and thin; see verification note |
| Derogations (Art. 49) | Exceptional, occasional transfers | Not for systematic intragroup flows |

- **Why "too complicated, out of scope" is a risk.** Leaving the IGSA out does not remove the transfers; it leaves them without a tool. The exporting entity carries the exposure in law, and the group in fine calculation, since fines use the turnover of the whole undertaking (Deutsche Wohnen, C-807/21).
- **Other regimes.** UK: IDTA or the UK Addendum, and a "data protection test" asking whether protection is "not materially lower" under the Data (Use and Access) Act. China's PIPL routes exporters to a security assessment, standard contract filing or certification depending on volume and sensitivity. Saudi Arabia's Transfer Regulation (1 Sept 2024) has its own standard clauses and binding common rules (Baker McKenzie; PwC). Treat each as a separate overlay.
- **EU-US framework.** The General Court upheld the DPF on 3 Sept 2025 (T-553/23). Latombe appealed on 31 Oct 2025 (C-703/25 P, OJ C/2025/6610). **The appeal's outcome was not confirmed; check the Curia register.**
- **Verification notes.** A secondary source reports EDPB Opinions 14/2026 and 15/2026 approving the Europrivacy certification as an Art. 46(2)(f) tool (InfoLawGroup, June 2026); this was **not verified** on the EDPB site, and the EDPB's SCC page checked listed no "Statement 3/2026". Read primary texts before relying on either. **Check yourself:** draw the transfer map for an EU entity sending HR data to a non-EU affiliate that passes it to a shared-service centre in another third country; which tool applies to each hop?

## 6. Joint controllership when the Art. 26 arrangement is not yet in place

Art. 26 requires a transparent arrangement on who does what, especially on rights and transparency, with its essence available to data subjects, who can act against each controller. Joint controllership can arise with minimal decision-making and without data access, per operation, and with unequal responsibility. Missing paper does not suspend the status. Risks: a standalone Art. 26(1) breach; gaps in transparency and in who answers requests; unclear liability allocation, since data subjects can pursue either entity; weak evidence for accountability (Art. 5(2)). **Interim measures:** sign a short-form arrangement first, naming a contact point, splitting notice and rights-request duties, agreeing a breach-notification chain with timings, and recording each entity's lawful basis. A signed one-page arrangement beats a perfect draft. **Exam angle:** why "no agreement, so not joint controllers" is wrong, and why "same group, so joint controllers" is also wrong. **Check yourself:** two entities use the same HR platform, each setting its own retention but both deciding the shared analytics purposes; for which operations are they joint controllers?

## 7. Special category data: occupational health and safety and medical records

Art. 9(1) prohibits processing health data unless an Art. 9(2) condition applies in addition to an Art. 6 basis; the CJEU confirmed the two-step test in Krankenversicherung Nordrhein (C-667/21, 21 Dec 2023). Art. 9(2)(h) covers occupational medicine and working capacity assessment, but only by or under a professional bound by secrecy (Art. 9(3)). In C-667/21 the Court held a medical service could rely on 9(2)(h) even for its own employee's data and that Art. 9(3) does not itself require blocking colleagues' access, though general security duties apply (Hunton; Heuking). Art. 9(2)(b) (employment and social-security law) is the other common route. A separate contract allows stricter access, narrower purpose, shorter retention and a dedicated security schedule; pair it with a DPIA. Medical files are the data most likely to leak through a broad migration to shared platforms: segment them on Day One, restrict to named clinical or occupational-health roles, log access, and do not move them to shared services until the separate contract and Art. 9 basis are confirmed. **Exam angle:** name the two steps for processing a fitness-for-work report and the case confirming them. **Check yourself:** a buyer's HR team asks for sickness-absence reasons during integration; which Art. 9 route, if any, supports it?

## 8. Cloud providers, sub-processors and incorporated DPAs

- **Art. 28 chain.** A sub-processor needs the controller's authorisation and the same obligations flowed down; the processor remains liable. EDPB Opinion 22/2024: the controller should be able to obtain the identity and role of every processor and sub-processor in the chain.
- **The provider's paper.** Large cloud and collaboration providers usually incorporate a standard data protection addendum into their licensing terms and state that its terms mirror Art. 28 commitments. Incorporation by reference is normal. The lawyer's job is to confirm whose contract it is: if the legacy entity's tenant sits under the seller's licence, the buyer has no direct addendum with the provider until tenants merge or licences transfer.
- **Data location.** Regional data-location commitments rarely cover everything. Provider documentation typically still describes flows outside the region (operational needs, remote access, customer-initiated flows). Remote access from outside the region can be a transfer, so a Chapter V tool may still be needed; read the provider's own documentation, not marketing claims.
- **Regulatory scrutiny.** Supervisors have examined public bodies' use of cloud productivity suites and required changes. The guide did not fetch any such decision, so treat this as a pointer, not a finding.
- **Access design.** The tenant configuration, not the contract, decides who can read what; cross-tenant access and guest accounts can create unpapered processor and transfer relationships. **Check yourself:** entity A gives B's staff guest access to a document site in A's EU-hosted cloud tenant; list every controller, processor and sub-processor now involved, and the transfer, if any.

## 9. Data subject rights across entities and jurisdictions

Arts. 12 to 22 give access, rectification, erasure, restriction, portability and objection; the response deadline is one month, extendable in complex cases; against joint controllers the individual may act against any (Art. 26(3)). In an integration a request may reach any entity, and the clock runs while entities argue. Design: one intake point and a back-up per entity; agree in the Art. 26 or DPA terms who searches which systems, decides on exemptions and replies; set an internal deadline well inside the statutory one; keep a register by jurisdiction since deadlines, fees and erasure rights differ; check that legacy data can actually be searched, which it often cannot before migration. Pseudonymised data is still personal data (EDPB Guidelines 01/2025, adopted 16 to 17 Jan 2025), so a pseudonym-only search tool may still be needed. **Check yourself:** a former legacy-entity employee asks the buyer for access; the data sits partly with the seller and partly in the shared tenant; who must answer, and by when?

## 10. IT security in integration

Art. 32 requires measures appropriate to the risk; Art. 33 notice to the authority within 72 hours where feasible; Art. 34 notice to individuals. Frameworks to know: ISO/IEC 27001 and 27701 (a 2025 revision exists, to be confirmed); NIST CSF 2.0 (understand current-state identity controls before combining environments); NIST SP 800-207 and practice guide SP 1800-35 (June 2025) on zero trust; NIS2 for essential and important entities. Combining identity stores creates temporary exceptions, overlapping permissions and incomplete segmentation, so treat integration as a control-risk period: separate inherited tenants, limit cross-tenant trust, require approval for each temporary exception, keep logs.

**Lawyer's checklist:** (1) cyber diligence before signing: incident history, pen-test results, vendor list; (2) a Day One access matrix by role with justification; (3) segment special category data; (4) a joint breach playbook: who detects, decides, notifies, with times; (5) an evidence trail for Arts. 5(2) and 32; (6) revoke temporary access on the sunset date and prove it. **Exam angle:** why a legacy-entity breach found after closing can hit the buyer, and when the 72-hour clock starts. **Check yourself:** inherited permissions give several hundred buyer-side staff access to payroll files; is that a breach, a risk or both, and who must act?

*Part B extends this section: see sections 21 (identities and secrets), 23 (cyber posture and integration sequencing) and 26 (security covenants).*

## 11. IP ownership and data rights

The GDPR creates no data ownership right; it gives people rights of control and imposes duties on controllers and processors (Cambridge and BEUC studies cited). In contracts say "controller" and "licence to process", not "owner of the personal data". Around the data sit separate rights: the sui generis database right; copyright in original selection or arrangement, documents and software; trade secrets under Directive (EU) 2016/943 (the group must take reasonable protective steps); and contract, often the main tool for allocating rights in data, outputs and derived data. The EU Data Act (applicable from 12 Sept 2025) sets access and sharing rights for connected-product and related-service data and limits unfair data-contract terms, without displacing the GDPR. Decide who owns or licenses: legacy historic data, new data on shared systems, models or analytics trained on both, and derived or aggregated data; add licence-backs so the legacy entity can run its business and the buyer can use the data lawfully after transition. A licence cannot override data subject rights. **Check yourself:** a shared analytics model is trained on both entities' customer data; who may use it after the TSA ends, and what happens on an erasure request?

## 12. Contract drafting checklist for data integration

A checklist, not clause text: parties and roles per flow; scope and purposes with a separate schedule for special category data; instructions (Art. 28(3)) and purpose limits; sub-processors (authorisation, list, notice, flow-down, objection, platform vendors); transfers (a tool for each path, local overlays, a fallback if a tool fails, such as an invalidated framework); security schedule (measures, access matrix, logging, audit); breach (inter-entity notice shorter than 72 hours); data subject rights routing; term and sunset (end date, extension, migration milestones, deletion or return with certificate); seller reuse (check assignment and change-of-control clauses); warranties and indemnities (compliance, no known breach, data-map accuracy, caps, carve-outs, fine allocation where lawful); liability and governing law (data subjects and regulators are not bound by the contract's allocation). **Check yourself:** redraft "Party B shall process personal data only as necessary for the Services" so it works for both a processor and a joint-controller scenario.

*Part B adds cyber, AI and disclosure clauses: see section 26.*

## 13. Enforcement and case law

| Matter | Why it matters |
|---|---|
| Wirtschaftsakademie, Jehovan todistajat, Fashion ID | Broad joint controllership; per-operation, unequal responsibility |
| Krankenversicherung Nordrhein (C-667/21, 2023) | Art. 6 plus Art. 9 two-step; occupational health route |
| Deutsche Wohnen (C-807/21) and Nacionalinis (C-683/21) | Fines need fault; calculated on group undertaking turnover |
| Schrems II (C-311/18) and Latombe (T-553/23; appeal C-703/25 P) | Transfers need real protection; DPF survived first challenge, appeal pending as far as confirmed |
| Marriott/Starwood, ICO, GBP 18.4m (2020) | Inherited breach liability; diligence failures |
| TikTok, EUR 530m (2025) | Transfers to a third country and the adequacy of safeguards in practice |

The guide's later verification update confirms: TikTok (Irish DPC, 2 May 2025, EUR 530m: EUR 45m Art. 13(1)(f), EUR 485m Art. 46(1)); Marriott reduced from GBP 99.2m with no finding on the pre-GDPR diligence period; Deutsche Wohnen and Nacionalinis (5 Dec 2023) on intent or negligence and group turnover; EDPB Opinion 22/2024 (7 Oct 2024). **Still unverified:** Latombe appeal outcome; Meta (EUR 1.2bn, 2023) and Uber (EUR 290m, 2024) figures. **Pattern:** regulators repeatedly punish missing transfer tools, weak security after a change of ownership, and unclear roles that leave data subjects without an answer.

## 14. Local counsel and a jurisdiction matrix

Local law applies on Day One whatever the arrangement's length. Local counsel confirms that the law applies to the flow, that the group template meets local formalities, and whether a filing, approval or localisation rule bites; "temporary" can lower the cost of compliance but not remove it. Instruct before Day One where the entity has employees or customers, health or special category data moves, data leaves the country, or a regulator filing or consent is possible. Leads to verify, not conclusions:

*Illustrative jurisdictions and leads to verify, not conclusions; an example set, not the jurisdictions of any real deal.*

| Jurisdiction | Question for local counsel | Lead from the author's research |
|---|---|---|
| Saudi Arabia | Does the PDPL reach the flow; which transfer route | PDPL fully enforceable from 14 Sept 2024; Transfer Regulation of 1 Sept 2024 with standard clauses; draft amendments published Oct 2026 |
| China | Which PIPL export route; localisation | Security assessment, standard contract or certification by volume and sensitivity |
| UAE | Mainland PDPL versus ADGM and DIFC; transfer route | Executive regulations status to confirm |
| UK | UK GDPR and the 2025 Act changes | Intragroup transmission and the "not materially lower" test |

Give local counsel the flow map and closed questions: does this law apply, what is required on Day One, what happens if we are late.

## 15. Study plan

- **Week 1, scope and roles:** GDPR Arts. 3, 4, 26, 28; EDPB 3/2018, 05/2021, 07/2020; the three joint-controller cases.
- **Week 2, transfers:** Chapter V, Decision 2021/914, Schrems II, the DPF challenge; then the UK and other local overlays.
- **Week 3, M&A and security:** diligence, TSAs, gun-jumping, Marriott; Art. 32, ISO 27001 and 27701, NIST CSF 2.0, SP 800-207, NIS2.
- **Week 4, IP, drafting, drills:** Data Act, database and trade-secret rights; redraft a Day One DPA and an Art. 26 arrangement.
- **Week 5, Part B (cyber, data protection, AI):** NIST CSF 2.0 and the crosswalk in section 18; the deal-stage playbook (19); masking and redaction drills (20); a non-human identity inventory exercise (21); an AI inventory request list (22); grade a set of findings and propose deal responses (24).
- **Certifications:** IAPP CIPP/E (law) first, then CIPM and CIPT; check the current syllabus on the IAPP site.
- **Weekly drills:** draw a flow map for a fresh scenario and label roles; write a one-page "can we go live on Day One?" note; read one regulator decision and summarise it in five lines.
- **Exam-style questions:** (1) why remote access by an employee from abroad is not a transfer but sharing with another group company is; (2) when group companies are joint controllers and what their arrangement must contain; (3) why the EU SCCs can be the wrong tool for an importer caught by Art. 3(2); (4) the two steps to process employee health data and the confirming case; (5) who bears the fine when a group has no transfer tool and how the maximum is measured.

## 16. Playbook tools: diagnostic matrix and schematics

**Role diagnostic matrix** (per processing activity, never per company):

| Question | Yes means | No means |
|---|---|---|
| Does the entity decide why the data is processed? | Controller candidate | Go to next row |
| Does it decide essential means (which data, who has access, how long)? | Controller, or joint controller if purposes are shared | Non-essential means only, such as software choice, can sit with a processor |
| Does it act only on another entity's documented instructions? | Processor; Art. 28 contract needed | Not a processor |
| Do two entities jointly determine purposes and means, even by converging decisions? | Joint controllers; Art. 26 arrangement needed | Separate controllers; data-sharing terms needed |

**Schematics to redraw from memory:** (1) GDPR baseline everywhere with local overlays (for example UK, PIPL, Saudi PDPL, UAE); (2) no processor and remote access: an employee of the same entity accessing from abroad is not a transfer, a separate entity usually is; (3) transfer or not: exporter subject to the GDPR, importer a separate controller or processor, data made available, all three met; (4) Day One master schematic: legacy systems stay with the seller, the TSA makes the seller a processor for the buyer, the IGSA covers intragroup flows, each leg with its own role and tool; (5) DSAR routing: one intake point, a map of the controller for each system, one-month clock from receipt; (6) 72-hour breach timeline: awareness, processor notice to controller without undue delay, authority notice within 72 hours, individual notice if high risk; (7) enforcement heatmap (section 13).

## 17. Further reading

IAPP: data privacy and security issues in M&A (Parts one and two); the privacy in M&A playbook; controllers, processors and sub-processors in chains on EDPB Opinion 22/2024; the General Court's dismissal of the Latombe challenge. OECD: commonalities in cross-border transfer approaches (Trade Policy Paper 248, 2021); the Declaration on Government Access to Personal Data (14 Dec 2022; not legally binding); Privacy Guidelines review C(2021)42. OneTrust DataGuidance transfer, residency and retention charts (subscription). Lexology Getting The Deal Through, Private M&A, Davis Polk data privacy chapter; LexisNexis on the GDPR's impact on M&A and an EU generative-AI M&A diligence checklist (subscription). ICO on due diligence when sharing data after M&A; Taylor Wessing on transfers in M&A; Freshfields on data separation; Gleiss Lutz on data assets; Bird & Bird on post-completion integration; Morgan Lewis (June 2026) on five legal requirements. **Gap:** International Data Privacy Law and Computer Law & Security Review were not covered.

## 18. A combined spine: privacy, security, data protection and AI

Part A treats one integration scenario through privacy law. Deals fail or lose value on security and AI findings too, so the extension uses one risk-based spine and maps privacy law onto it.

- **Spine.** NIST Cybersecurity Framework 2.0 and its six functions (Govern, Identify, Protect, Detect, Respond, Recover) are a practical way to organise cyber diligence. A Big Four practice describes using the CSF for an inside-out assessment of a target's baseline processes and controls, paired with an outside-in threat assessment that looks for exposures the target may not know about (Deloitte).
- **Overlays.** ISO/IEC 27001 (information security management), ISO/IEC 27701 (privacy information management; the October 2025 edition is a stand-alone standard and no longer needs ISO 27001 in place, per DNV and BSI), ISO/IEC 42001 and the NIST AI Risk Management Framework (AI governance), and the OECD Privacy Guidelines (security safeguards and accountability principles; the 2013 revision added privacy management programmes and breach notice to authorities).
- **Threat and regulatory inputs.** The FBI's 2021 Private Industry Notification on ransomware and M&A; ENISA's NIS Investments 2025 report; NIS2 and the EU Cyber Resilience Act for EU-facing targets; SEC cyber disclosure rules for US-listed parties; the Berkeley CLTC "Moving Left and Right" model framework, which looks at cyber before, during and after a deal.

| CSF 2.0 function | Deal question | Privacy and ISO hook | Where the answer lands |
|---|---|---|---|
| Govern | Who owns cyber, privacy and AI risk at the target and after Day One; is there board oversight | GDPR accountability (Art. 5(2)); ISO 27701 and 42001 governance clauses; OECD accountability | Reps on governance; integration steering group; risk register owners |
| Identify | What data, systems, vendors, identities and AI tools exist, including undocumented ones | Records of processing, data maps, DPIA triggers; AI inventory | Disclosure schedules; price adjustment for unknowns |
| Protect | Access control, encryption, masking, segmentation, secrets management | Art. 32; data minimisation; pseudonymisation | Security covenants; Day One access matrix |
| Detect | Logging, monitoring, EDR, coverage of integration points | Art. 33 awareness trigger | Monitoring covenant; joint detection runbook |
| Respond | Incident plans, who notifies whom and by when | Arts. 33 and 34; SEC and NIS2 timelines where they apply | Joint breach playbook; notice clauses shorter than the statutory clock |
| Recover | Backups, restore tests, continuity | Availability under Art. 32 | Recovery evidence as a closing deliverable for critical systems |

*The ISO and NIST mappings above are my own crosswalk for training, not an official one.*

**Check yourself:** take one finding (for example "no MFA on remote access to the legacy HR system") and say which function it sits in, which privacy provision it engages, and which deal term would carry it.

## 19. Deal-stage playbook

Diligence is itself processing of personal data, and integration creates new processing; both need a lawful basis, security and accountability from the first day of data exchange. A privacy lawyer writing on M&A makes the same point: data protection issues arise from the act of performing diligence (Kirkland, 2016).

| Stage | Privacy actions | Security and AI actions | Deal levers |
|---|---|---|---|
| Pre-signing diligence | Role map; notices and lawful bases; transfer mechanisms; pending complaints; staged data-room access | Evidence-based cyber review (not only policies); incident history; vendor list; AI and secrets inventory requests | Price, escrow, specific indemnities, conditions, walk-away |
| Signing to closing | Interim DPAs and clean-team rules; no gun-jumping data sharing; ROPA gaps | Remediation covenants; credential hygiene before connection; breach-notice protocol between parties | Interim covenants; bring-down of reps; remediation milestones with dates and owners |
| Day 1 and first 100 days | Art. 26 and 28 papers live; transfer tools in place; notices; DPIAs for new processing; DSAR routing | Isolate before connecting (no broad trusts on Day 1); controlled access paths; rotate inherited credentials; monitor integration points | Integration steering group; risk register with owners; extension of TSA only against milestones |
| Steady state | Unified policies; deletion of what the purpose no longer needs; retire temporary arrangements on the sunset date | Continuous monitoring; audit of inherited identities and AI tools; metrics to the board | Post-close audit rights; claims window management |

Seller side: a transaction-readiness review before launch (public exposure, leaked credentials, data room hygiene) makes the sale cleaner and shows the buyer evidence rather than promises.

## 20. Data protection techniques in diligence and integration

- **Share less.** Prefer aggregates, samples and summaries of personal data; hold the identifiable layer back until it is needed for a stated purpose, and give it only to a clean team bound by purpose limits.
- **Pseudonymisation is not anonymisation.** Data that can be attributed to a person with additional information is still personal data (GDPR Art. 4(5)); treat pseudonymised data-room extracts as personal data with a lower risk, not as out of scope. Tokenisation and masking are in the same family.
- **Redaction must be real.** Practitioner guidance stresses that true redaction removes the information permanently and goes deeper than a black box: hidden layers, metadata and copy-paste text must be stripped (Intralinks). Test a redacted file by copying and searching its text.
- **Data room controls.** Tiered folders by sensitivity, named users, access logs, view-only and watermarking for sensitive tiers, and a record of what each side saw. Review anything given to a regulator, such as a competition authority, for personal data first (IAPP).
- **Segregate after closing.** Keep inherited systems and databases separate until a risk assessment and, where required, a DPIA are complete; migrate only what has a purpose and a lawful basis.
- **End of purpose.** Agree retention and erasure rules for diligence material, with certificates of deletion from advisers and bidders who did not buy.
- **Tools.** Commercial privacy platforms offer classification, discovery of over-permissioned files, de-identification and redaction (OneTrust product pages). I did not test any tool; treat vendor pages as descriptions of features, not evidence of performance.

**Check yourself:** a bidder asks for the full employee list with salaries and health-absence data in week one; propose a three-tier release plan and say what each tier contains.

## 21. Identity, secrets, API keys and non-human identities

Section 10 covers people's access. Machines also hold access: service accounts, API keys, tokens, OAuth grants, certificates, CI/CD secrets and, increasingly, AI agent credentials. They often outlive the people and projects that created them.

- **Why it matters in a deal.** Practitioner sources describe inherited non-human identities as a main post-close exposure because owners leave, secrets sit in code repositories and tools, and nobody inventories them (NHI Management Group; Oasis Security). One analysis argues that diligence reviews documents, while the real question is what access exists in production, so compare documented access with live entitlements (NHI Management Group). Figures such as "46% of organisations had a non-human identity breach" and "25 to 50 times more machine than human identities" come from vendor-linked material; do not cite them as independent statistics.
- **What to ask for.** An inventory of service accounts, workload identities, API keys, OAuth apps and CI/CD secrets, each with an owner, scope, creation date, last use and rotation date; evidence of secret scanning in repositories; a list of third-party integrations holding tokens; the plan to revoke or rotate on Day One.
- **Controls to map.** NIST CSF 2.0 identity and access outcomes; NIST SP 800-53 authenticator management (IA-5) and least privilege (AC-6), as cited by NHI Management Group; the OWASP Non-Human Identity Top 10 for typical failure modes (secondary source).
- **Integration rules.** Do not merge identity stores or create broad cross-domain trusts on Day 1. Rotate credentials that cross the deal boundary, remove orphaned accounts, require owner approval for each temporary exception, and log use. Treat an exposed secret found in diligence as inherited risk with a rotation owner, not a cleanup for later.
- **Link to AI agents.** Agent tokens are non-human identities with decision-making attached. See the hub's [AI agent identity attacks case study](../case-studies/ai-agent-identity-attacks-entra-artex-2026.md) and [AI agents risk tiering](../ai-agents/risk-tiering.md).

**Check yourself:** diligence finds an API key for a production data store in a public repository's history. List the immediate actions, who owns each, and which deal term allocates the cost and any resulting liability.

## 22. Shadow AI and AI governance

Shadow AI means AI tools and features used outside formal approval: staff using personal accounts with external chatbots, AI modules switched on inside existing SaaS, code assistants, and purchases buried in expenses. Law-firm and consulting commentary says conventional diligence rarely catches them because it reviews approved systems and contracts (Centric Consulting; Cliffe Dekker Hofmeyr; DLA Piper describes AI as a "risk amplifier").

- **Risks.** Personal or confidential data sent to AI providers without a lawful basis, retention or no-training terms; leakage of trade secrets and client data; unclear IP ownership of outputs; unverified outputs entering products (hallucination risk); undocumented model and data dependencies; weak human oversight.
- **For AI-centred targets the main risk is the asset.** One Bloomberg Law analysis says the deal risk is less likely to be fines than that the key asset becomes unusable because data origin, licensing or governance cannot withstand scrutiny, so money-based protections may not be enough.
- **Diligence is a governance test.** Another firm frames it as testing whether the seller has the governance structure to understand its own AI risk, not only listing systems (Akerman).
- **Requests.** AI system and vendor inventory (including embedded AI features); acceptable-use policy and training; vendor terms on retention, training and sub-processors; data provenance and lawful basis for any training or fine-tuning data; prompt and output logging; human review points; red-team or evaluation results; incident history; model and dataset licences.
- **Frameworks.** ISO/IEC 42001 (AI management system) and the NIST AI RMF with its Govern, Map, Measure and Manage functions give a checklist structure. For EU-facing deals check which AI rules apply to the target's uses; I have not verified current obligations for this page.
- **Red flags.** No inventory; employees using free consumer tools with customer data; ungoverned API calls to external models; personal data in training pipelines with no documented basis; the seller cannot explain where model outputs go.
- **Hub links.** [AI agents risk literature](../ai-agents/risk-literature.md) and [regulatory map](../ai-agents/regulatory-map.md).

**Check yourself:** the target says it has "no AI". Name four places you would look to test that, and the clause that gives you comfort if you are wrong.

## 23. Cyber posture, breach history and disclosure

- **Breach history and inherited exposure.** In the Marriott and Starwood matter, the attackers had been in Starwood's systems from 2014; Marriott bought Starwood in 2016, found the breach in 2018, and the UK ICO fined it GBP 18.4 million in 2020 (reduced from an intended GBP 99.2 million), counting only the period after 25 May 2018 (Herbert Smith Freehills Kramer; Orrick). Marriott said it could do only limited diligence, and the regulator indicated that diligence at acquisition would not remove the duty to comply on a continuing basis (Mayer Brown). Lesson: diligence is necessary but does not end the buyer's own security duty after closing.
- **Threats peak around deals.** The FBI assessed in 2021 that ransomware actors very likely use significant financial events such as mergers and acquisitions to target and pressure victims, including threats to leak non-public deal information (FBI PIN, 2021; CISA alert). Integration also puts two security teams that have never worked together on shared incidents (NACD/Internet Security Alliance, 2026).
- **Posture questions.** Breach and incident history and how it was disclosed; vulnerability and patch management (ENISA's NIS Investments 2025 report treats slow patching as a continuing problem); MFA coverage; segmentation; endpoint detection; logging; backups and restore tests; third-party risk (treat the target as a supplier: NIST SP 800-161 is the supply-chain risk reference, which I have not read for this page); incident response maturity; security staff retention.
- **Disclosure duties.** For SEC registrants, Form 8-K Item 1.05 requires disclosure of a material cybersecurity incident within four business days of determining materiality, and Regulation S-K Item 106 requires annual disclosure of cyber risk management and governance (Cooley; BDO). Consider how an acquired company's incident feeds the acquirer's materiality analysis. For EU-facing targets, check NIS2 incident reporting and, for products with digital elements, the Cyber Resilience Act; commentary says product-security obligations are often missed in early-stage deal diligence (Eversheds Sutherland).
- **Integration sequencing.** Assess before you connect. Isolate networks until a baseline is met; use controlled paths such as an identity provider or zero-trust access; monitor integration points; track remediation to closure. ISACA commentary adds that security governance should sit under one authority after the deal. The isolation and controlled-path points come from the author's review note and common integration practice, not from a source I opened.
- **Other regulators.** Some regulators expect an organisation to assess the security posture of anyone it shares personal data with in a transaction (for example Australia's cyber agency guidance on mergers and acquisitions).

**Exam angle:** why a breach that began before closing can still lead to a buyer's regulatory penalty, and what the buyer can and cannot recover by contract. **Check yourself:** a target discloses a ransomware incident two weeks before signing; list what you would ask for and what you would change in the deal terms.

## 24. Grading findings and deal responses

Grade each finding, tie it to a typical response, and attach an estimated remediation cost, timeline and owner so it feeds a post-close risk register. The grades and responses below are a training scheme, not a market standard.

| Grade | Examples | Typical deal response | Remediation evidence |
|---|---|---|---|
| Critical | Active or undisclosed breach; exposed production secrets; no lawful basis for core data use; special category data in an open data store | Condition to signing or closing; price reduction or escrow; specific indemnity; walk-away right | Independent verification before connection |
| High | No MFA on remote access; unmanaged non-human identities; no transfer mechanism for key flows; shadow AI processing personal data | Remediation covenant with dates; special indemnity; holdback; closing deliverable | Evidence at bring-down; re-test |
| Medium | Incomplete data maps; stale vendor DPAs; weak logging | Post-closing covenant; integration plan item; warranty with disclosure | Status in the first-100-days report |
| Low | Policy gaps; training records | Note in the integration plan | Closed by steady-state review |

Each finding should carry: description and source (document or test), affected data and laws, grade, response, cost range, date, owner, and status.

## 25. Two further composite scenarios

Both are generic composites, not real matters.

**Scenario B: an AI and SaaS target.** A software company sells analytics to many enterprise customers, processes customer data as a processor, and uses several third-party AI models through APIs. Engineers use code assistants; support staff paste tickets into external chatbots. Questions: (1) which customer contracts permit the use of AI sub-processors and model training; (2) where are API keys stored and who can see them; (3) is the AI inventory complete; (4) what happens to customer data in prompts and logs; (5) which warranties and indemnities cover model provenance. Sections: 3, 8, 21, 22, 26.

**Scenario C: a regulated-sector target with breach history.** A health-services provider with a breach four years ago, a regulator inquiry closed with undertakings, patient data in legacy systems, and sector security rules. Questions: (1) are the undertakings still being met; (2) what does the breach file show about root cause and fixes; (3) which data may move to shared services on Day 1 and which must stay segregated; (4) how are notices and rights handled across entities; (5) what is the incident-response plan between the two security teams. Sections: 7, 10, 19, 23, 24.

For each, redraw the flow map, grade five findings using section 24, and write a one-page "can we connect on Day 1?" note.

## 26. Expanded drafting checklist: cyber, AI and data protection

A checklist, not clause text. It extends section 12.

- **Cyber representations.** No undisclosed security incidents in a defined period; compliance with applicable security laws and contractual security obligations; maintained written security programme; vulnerability management; no known unremediated critical vulnerabilities; incident response and backup testing; third-party security due diligence on key vendors.
- **Data protection representations.** Compliance with privacy laws and notices; accurate data map; lawful basis and transfer tools for key flows; no pending complaints or investigations; processor contracts in place; data subject requests handled on time.
- **AI warranties.** Complete AI inventory; use of AI complies with law and with provider terms; no personal or confidential data used for training or sent to AI providers without a lawful and contractual basis; training and input data rights documented; human oversight on high-impact uses; no unresolved AI-related incidents or claims.
- **Identity and secrets covenants.** Inventory of non-human identities delivered before closing; rotation of inherited secrets and revocation of orphaned access by an agreed date; no cross-domain trusts until the baseline is met; evidence delivered to the buyer.
- **Interim covenants.** No new high-risk processing or AI deployment without consent; notify the buyer of incidents within a short period; preserve logs; maintain security staffing and tooling.
- **Day 1 security covenants.** Isolation by default, a named access path, monitoring of integration points, a joint incident runbook and a named owner.
- **Remedies.** Specific indemnities for known issues (breach, regulatory, AI provenance); escrow or holdback; caps and survival periods that reflect how long breaches and regulatory claims can surface; check how warranty and indemnity insurance treats known or disclosed issues, because policies commonly exclude them.
- **Evidence and audit.** Right to verify remediation, access to security reports and test results, and a record for Arts. 5(2) and 32.
- **Tie to cost.** Each covenant should have an owner, a date and an estimated cost in the risk register (section 24).

## 27. Sources and verification notes

**Primary and near-primary:** EDPB Guidelines 05/2021; Latombe appeal C-703/25 P (OJ C/2025/6610); the EDPB guidelines list incl. Guidelines 01/2025; CURIA press release on Fashion ID; Bundesarbeitsgericht, 20 June 2024, following C-667/21; provider documentation on data-location and GDPR commitments (to be read for the specific provider); NIST SP 1800-35. **Secondary:** Osborne Clarke (Data (Use and Access) Act); InfoLawGroup (Europrivacy); Hunton (C-667/21); Arthur Cox (joint controllers); Baker McKenzie and King & Spalding (Saudi transfers); Clyde & Co (Saudi draft amendments, Oct 2026); Cambridge Core chapter on data ownership; BEUC study on data access and control.

**Not yet verified against primary text (the author's list):** the Europrivacy opinions (14/2026, 15/2026); the outcome of C-703/25 P; any supervisory decisions on cloud productivity suites; ISO/IEC 27701:2025 details; local-law specifics for each overlay jurisdiction; TikTok, Meta and Uber fine details; Deutsche Wohnen and Nacionalinis wording; the Marriott figure. Verify each before it goes into advice or an exam answer.

**Part B sources (searched 3 Dec 2026; most were search excerpts or partial pages, not full texts):**
- *Standards and agencies:* NIST CSF 2.0; ISO/IEC 27701:2025 (DNV and BSI pages, not the standard); OECD Privacy Guidelines as revised in 2013 and the 2021 review note C(2021)42; FBI Private Industry Notification of Nov 2021 and the CISA alert; ENISA NIS Investments 2025 report (front matter and contents only); Australian Cyber Security Centre guidance on mergers and acquisitions.
- *Journals and practitioner pieces:* Khan, Journal of Data Protection & Privacy 7(1) (2024) 80 to 97 (abstract only); Patil and Ramani, ISACA Journal 2025 vol. 3 (partial text); Berkeley CLTC, "Moving Left and Right" (excerpts); NACD and Internet Security Alliance (Apr 2026); Kirkland (Dec 2016, World Data Protection Report).
- *Law-firm and consulting commentary:* Hunton; Gibson Dunn; Morgan Lewis (Jun 2026); Taft; Freshfields; Taylor Wessing; Eversheds Sutherland (NIS2 and CRA); Cooley and BDO (SEC rules); Herbert Smith Freehills Kramer, Orrick and Mayer Brown (Marriott); Deloitte; KPMG; Kroll; Bloomberg Law, Akerman, DLA Piper, Cliffe Dekker Hofmeyr and Centric Consulting (AI in M&A); NHI Management Group and Oasis Security (non-human identities); Intralinks (redaction).
- *Tools:* OneTrust and DataGuidance are subscription or vendor resources; I read only public product pages and did not test them.

**Not verified in Part B:** the full text of the NIST CSF 2.0 subcategory references and of SP 800-53 and SP 800-161 (named in the author's review note; I did not open it); the Khan and ISACA articles beyond their abstracts or excerpts; any ENISA findings beyond the headings; vendor statistics on non-human identities and shadow AI; current EU AI Act and NIS2 duties for a specific target; CCPA and state-law points for a US target; the ISO 42001 and NIST AI RMF clause mapping; whether warranty and indemnity insurance excludes a given issue (commonly yes for known issues, but policy wording decides).

Training material, not legal advice on any matter.
