# Automated decision-making in the age of agentic AI: eight jurisdictions compared (Dec 2026)

`ADM · Agentic AI · GDPR Art. 22 · UK Arts 22A–22D · CCPA ADMT · Korea PIPA Art. 37-2 · Australia APP 1.7–1.9 · EU AI Act`

Status as of 17 Dec 2026.

## Basis and limits

This page distils a comparative report, "Automated Decision-Making in the Age of Agentic AI", by Kyoungsic Min (Privacy Counsel at VeraSafe and IAPP country leader, per his LinkedIn post of 17 Dec 2026). The post says it supports his IAPP article "The ADM Moment", which argues that privacy law, not AI law, will govern AI agents. The report is about 296 pages. It brings together 43 primary sources from Australia, California, the EU, France, Korea, Spain, Singapore and the UK, reproduces them in their original text, and analyses each for requirements and effects. The IAPP article itself was not opened for this page.

This page is a secondary summary. The summary, the comparison chapters (scope, models, requirements and effects matrices, human-involvement standards, timeline) and the practical-implementation chapter were read. The eight jurisdiction chapters and the legislative-design chapter (14 design issues) were not read.

Points are given as the report states them unless marked otherwise. Three dates were checked against other public sources and are marked **checked**. Everything else needs confirming at the primary text, which the [sources section](#sources-and-status) lists. Cite the report and the primary sources, not this page.

## The headline

**There are five regulatory models, not one.** The same system can be out of scope in one country and fully regulated in another.

| Model | Where | What it does |
|---|---|---|
| Prohibition in principle, with exceptions | EU (GDPR Art. 22), France | Fully automated significant decisions are barred unless an exception applies |
| Permission with safeguards | UK (UK GDPR Arts 22A–22D) | Generally allowed; four safeguards for every in-scope decision (information, representations, human intervention, contesting) |
| Ex post rights | Korea (PIPA Art. 37-2) | No ban; duties arise when the person asks for an explanation or review, or refuses |
| Pre-use notice with choice | California (CCPA regulations, Art. 11) | Pre-use notice, opt-out (with exceptions), explanation on request, risk assessment, for five decision areas |
| Disclosure | Australia (APP 1.7–1.9) | Privacy-policy disclosure only; applies even where a person takes the final decision |

Two layers sit on top: the **EU AI Act** (product regulation by use case, with duties on providers and deployers) and **soft law** (Spanish AEPD guidance, a CNIL–CIANum note on agentic AI, Singapore's IMDA framework), which are the only documents that address agents directly.

## Six findings worth keeping

1. **The line on automation differs.** The EU, France, UK and Korea ask whether a decision is "solely" or "fully" automated. California asks whether technology "replaces or substantially replaces" human decision-making. Australia asks whether a program's output is "substantially and directly related" to the decision, which reaches cases where a person decides.
2. **Human-involvement standards are converging.** Across the EU, UK, Korea and California, and the supervisory guidance, three elements recur: real authority to change the decision, substantive review of the output and other relevant information, and no rubber-stamping. Other sources add competence, sufficient time, review of each individual decision before it takes effect, awareness of automation bias, records, and audits of whether oversight works.
3. **"Decision" is not only the final step.** The CJEU's SCHUFA judgment (C-634/21) treated producing a score that a third party draws on strongly as a decision. The ICO treats earlier stages of a multi-stage process as potentially in scope. Australia captures outputs substantially and directly related to a decision.
4. **Proof depends on records.** The report finds no data-protection law with an express duty to keep a record for every decision; the duty is drawn from guidance and case law. The closest statutory equivalent is the logging duty for high-risk systems under the EU AI Act.
5. **Individual challenge rights live in data-protection law.** The AI Act gives a right to an explanation (Art. 86) and a right to lodge a complaint, not rights to refuse or contest.
6. **EU AI Act timing moved.** Annex III high-risk obligations now apply from 2 December 2027 and Annex I from 2 August 2028 (**checked**: Regulation (EU) 2026/1744, in force 27 July 2026). The report notes the reach of Art. 86 before then is disputed.

## Timeline

| Date | Measure | Note |
|---|---|---|
| 15 Mar 2024 | Korea Art. 37-2 and Enforcement Decree Arts 44-2 to 44-4 in force | As reported |
| 1 Jan 2026 | California: risk assessment before new ADMT use | As reported |
| 5 Feb 2026 | UK: Data (Use and Access) Act 2025 s 80 and Sch. 6 in force | As reported |
| 9 Dec 2026 | UK: ICO final guidance, "Automated decision-making, including profiling" | **Checked** (published 9 Dec 2026) |
| 10 Dec 2026 | Australia: APP 1.7–1.9 in force, for decisions made after this date | As reported |
| 1 Jan 2027 | California: compliance deadline for Art. 11 (pre-use notice, opt-out, access) | **Checked** against several law-firm summaries; one summary gives a later date, so confirm |
| During 2027 | EDPB coordinated enforcement on automated decisions in recruitment | See the hub's [analysis](edpb-cef-2027-automated-recruitment-art22.md) |
| 2 Dec 2027 | EU AI Act Annex III high-risk obligations | **Checked** |
| 31 Dec 2027 | California: risk assessments for processing begun before 2026 | As reported; matches law-firm summaries |
| 2 Aug 2028 | EU AI Act Annex I high-risk obligations | **Checked** |

## A single internal standard

The report's practical recommendation is to manage **the decision, not the system**, and to set scope by the broadest rule, then add jurisdiction-specific duties.

**Step 1: decision inventory.** One line per decision type: what is decided (including refusals and failures to act), who it concerns, the effect and whether it can be reversed, the automation set-up and supplier, the inputs (including special-category and inferred data), the output and its downstream use, the human involvement, the lawful basis, and current notices and records. Include external tools and AI tools staff use with the organisation's permission.

**Step 2: four tiers.**

| Tier | Definition |
|---|---|
| 1. Fully automated, significant | Significant effect, no substantive human involvement. Most rules apply |
| 2. Human decision, significant, program output central | A person decides but relies heavily on the output; Australia, the EU AI Act deployer duties and the SCHUFA reasoning can still apply |
| 3. Fully automated, not significant | Mainly transparency; Korea's request rights still apply |
| 4. Other | Ancillary use; general data-protection duties |

Common tiering mistakes: treating a person as involved when the override rate is close to zero; ignoring automated screening at an earlier stage; treating a reversible temporary measure as outside scope when the effect on a person's livelihood is significant; and assuming advertising or recommendations are always out of scope.

**Step 3: design path for Tier 1.** (A) accept the decision is automated and put safeguards in place; (B) change the process so a person decides and the human-involvement elements can be proved; (C) limit the automated step to reversible temporary measures with a person confirming adverse outcomes. The report recommends A as the default and warns that "human approval" added only to escape the rules is hard to sustain.

## Thirteen common controls

1. Privacy-policy disclosure, listing fully automated decisions separately from decisions in which a program is involved.
2. Pre-use notice where required (California, EU, UK).
3. Decision-time notice that the decision was automated, with a short explanation of grounds and how to exercise rights.
4. Explanation on request: outcome, main types of personal information used, influence, criteria, procedure and the human role; handing over the algorithm or full logs is not a substitute.
5. A single channel for representations, objection and human review, with reviewers who can change the decision.
6. Handling refusals and opt-outs by not applying the decision, or having a person reprocess it.
7. Time-limit management against the shortest applicable clock.
8. Decision records: inputs, model, prompt and tool configuration versions, intermediate and final outputs, human involvement and reasons, what was notified.
9. A prior DPIA or risk assessment, repeated on change.
10. Checks for special-category data (including inferred) and children's data.
11. Supplier contracts covering explanation information, help with requests and regulator queries, and notice of version changes.
12. Regular checks of output differences between groups and error rates.
13. Consistency checks between notices and actual practice, updating notices first when a model or workflow changes. The report says this one is its own recommendation, not a direct legal duty.

**Time limits to design to** (as reported): Korea 30 days (extendable twice) for action on a refusal or explanation request and notice of refusal within 10 days; EU, UK and Spain one month (extendable by two); California 10 business days to confirm receipt, 45 days to respond and 15 business days to stop processing after an opt-out. The report suggests one internal standard: the earlier of 30 days or one month, 10 days for refusals, 15 business days to cease, 10 business days to confirm receipt.

## Extra controls for AI agents

The report draws these mostly from non-binding guidance (AEPD, CNIL–CIANum note, IMDA) and presents them as the standard supervisors are likely to apply:

- **Decision-point map:** mark every agent action that affects an individual (rejection, suspension, deletion, payment, price, ranking exclusion) and assign a tier to each; mark an intermediate output where the next step relies on it.
- **Autonomy levels:** set and record a level per processing operation (propose, collaborate, approve, observe).
- **Approval points:** human approval before execution for high-risk, irreversible, unusual or over-limit actions, **enforced at system level, not by prompt instructions**; default to refusal if the approval mechanism fails.
- **Oversight metrics:** track override rates and review response times; treat an unusually low override rate or short review time as a sign of rubber-stamping.
- **Traceability:** a chronological record of data used, agents involved, third-party services called and content exchanged, with model, prompt and tool-configuration versions.
- **Reversibility** for automated actions that are not Art. 22 decisions.
- **Tool permissions and prompt injection:** minimum tools and data, separation of data from instructions, blocking mechanisms.
- **Memory:** personal data in agent memory, logs and prompts can be subject to access and erasure requests.
- **Change of purpose:** configuring a general-purpose model or agent for an Annex III use such as recruitment or credit can make the organisation a provider under the AI Act.

See the hub's [AI agent controls clause module](../clauses/ai-agent-controls.md) and [agent security three layers](agent-security-three-layers.md).

## Open questions the report flags

- Whether an agent's intermediate output within one organisation is itself a decision (SCHUFA involved three parties); the report suggests managing everything up to the point where the downstream step relies on the output as Tier 1.
- The status of a provider that supplies only the model; the AEPD treats agent and LLM providers as processors in principle.
- How far Art. 86 of the AI Act reaches before December 2027; the report advises preparing to answer explanation requests now.
- Whether UK ministerial regulations will define "meaningful human involvement"; whether Korea's PIPC Notice is binding and how far Art. 37-2 reaches abroad; how Australia's employee-records exemption interacts with APP 1.8; penalty amounts in Australia and California.

## Contract hooks

- [Automated decision-making clause module](../clauses/automated-decision-making.md)
- [AI agent controls](../clauses/ai-agent-controls.md)
- [EU AI Act](../clauses/eu-ai-act.md)
- [Evidence schedule](../clauses/evidence-schedule.md)

## Sources and status

None of these was opened in full for this page. Read the primary text before relying on a point.

| Source | Status |
|---|---|
| GDPR Art. 22, Regulation (EU) 2016/679, and CJEU C-634/21 (SCHUFA) and C-203/22 (Dun & Bradstreet Austria) | Cited in the report; confirm at source |
| EU AI Act as amended by Regulation (EU) 2026/1744 | Dates checked in public law-firm and parliamentary summaries; confirm in the Official Journal |
| UK GDPR Arts 22A–22D (Data (Use and Access) Act 2025) and ICO final guidance of 9 Dec 2026 | Guidance publication date checked in search results; confirm at the ICO |
| CCPA regulations Art. 11 (ADMT), CPPA | Compliance date checked in law-firm summaries; confirm at the CPPA |
| Australia: Privacy Act 1988 as amended 2024, APP 1.7–1.9, OAIC APP guidelines | Cited in the report; confirm at source |
| Korea: PIPA Art. 37-2, Enforcement Decree Arts 44-2 to 44-4, PIPC Notice 2024-9 and guide | Cited in the report; confirm at source |
| France: CNIL–CIANum note on agentic AI; Spain: AEPD guidance on agentic AI; Singapore: IMDA Model AI Governance Framework for Agentic AI | Cited in the report; confirm at source |

Reference material, not legal advice.
