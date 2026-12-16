# Export-controls lens

The export-controls question is: *is the thing published, where does the compute sit, who is the end user, and which jurisdiction's rules follow the item?* This page concentrates on US controls because they set the pace, and notes other regimes where relevant. It is not export-control advice.

## 1. What is controlled, and what is not

| Item | Typical position under US rules | Status |
|---|---|---|
| **Publicly released weights** | Information that is published, with no restriction on further dissemination, is generally outside the EAR (15 C.F.R. § 734.7). Published weights fit this reasoning; confirm for the specific release | In force (general rule) |
| **Unpublished or access-controlled weights** | Not covered by the published-information carve-out. Whether a licence is needed turns on classification and the destination | In force; classification-specific |
| **Model-weight classification ECCN 4E091** (January 2025 AI Diffusion Framework) | Created, never enforced, and removed when the framework was rescinded by an interim final rule published in November 2026 | Rescinded |
| **Advanced computing items (chips, servers)** | Still controlled; the rule kept the advanced-computing foreign direct product rule and a licence exception for them | In force |
| **Remote access to advanced computing** | New end-use control for data centres serving certain entities, in new § 744.24 | In force (interim final rule, Nov 2026) |

## 2. The November 2026 rule

BIS published "Addressing Remote Access to Advanced Semiconductors" as an interim final rule (91 Fed. Reg. 74970; released on 16 November and published on 19 November 2026 per law-firm alerts). As summarised by law firms it:

- rescinds the January 2025 AI Diffusion Framework, including the model-weight control in ECCN 4E091, the country tiers and related licence exceptions;
- keeps targeted advanced-computing controls;
- adds a licensing requirement for data centres that give certain entities (headquartered, or with an ultimate parent headquartered, in Country Group D:5 or Macau) access to large amounts of computing power, above a threshold set in the rule;
- extends destination-based advanced-computing licence requirements to five countries; and
- raises know-your-customer expectations across the chip and data-centre chain.

One commentary notes the rule does not treat remote access as an export in itself; it works through licensing requirements on covered shipments and changes of end use. Interpretations differ between alerts, and the rule interacts with other instruments, including UAE-specific treatment cited in one summary. Read the rule and the BIS guidance directly.

**What it means for open weights.** The rescission removes a weight-specific control that never took effect. It does not make open weights a free-for-all: what matters now is the compute, the end user and any licence conditions, not a weight classification.

## 3. Hosted access versus downloaded weights

| Question | Downloaded open-weight | Hosted (open-weight or closed) |
|---|---|---|
| Is there an export of the model? | Generally no, if the weights are published | Access to a hosted model can be regulated as a service or by end-use controls instead |
| What is controlled? | The compute you run it on and your end users | The provider's compute and its customers |
| Who carries the duty? | You | The provider, and you as customer through its terms |
| Related precedent | | A June 2026 directive to a US developer on access by foreign persons to its frontier models, later unwound; dates and scope differ between secondary sources (see the hub's [analysis](../analyses/export-controls-cybersecurity-convergence-aug2026.md)) |

Practical effect: even where the weights are public, running a model at scale can need advanced compute that is itself controlled, and serving a restricted party remotely can raise a licensing question.

## 4. Proposals and reports (not law)

These are included because they affect planning. None was in force when this page was written.

| Item | What is reported | Status |
|---|---|---|
| **TRACE Act (H.R. 11301)** | Introduced 9 December 2026; would require platforms hosting covered AI models and tools to verify and record uploaders and downloaders; covered items tied to foreign entities of concern and models derived from them | Introduced; referred to committee |
| **SAFE AI Act** | Discussion draft reported 2 December 2026 on oversight of frontier AI models; some commentators say it could make developers less willing to release weights | Discussion draft |
| **Other open-model and anti-PRC-model bills** | Several have been reported; some name restrictions on federal use or on exports | Check each bill's text and status |
| **US House committees' report on PRC models** | Joint investigative report reported 20 November 2026, with recommendations on keeping PRC models out of federal and high-risk-infrastructure use | Report; recommendations are not law |
| **China's draft export catalogue** | Reported in October 2026: AI-related technologies in scope, thresholds by compute, parameters or ranking, "report-and-export" treatment for open-source releases and a reported rule that running a restricted model on overseas servers counts as an export | Press-reported draft; confirm finalisation and text |

## 5. Distillation and model theft

Distillation, using a model's outputs to train a competitor, sits across cyber (account abuse and extraction), IP and export control. Enforcement routes are unsettled. See the hub's analyses of the [distillation paradox](../analyses/ai-model-distillation-paradox-lawfare-2026.md) and the [export controls and cyber convergence](../analyses/export-controls-cybersecurity-convergence-aug2026.md).

## 6. Open-source AI versus open-weight on export controls

The published-information reasoning applies to both. Open-source AI can make the "published" argument stronger because more of the artefact set is public, but the compute, end-user and sanctions questions are unchanged. Sanctions apply regardless of how open a model is: do not deal with a sanctioned party or a prohibited destination on the basis that the model is public.

## 7. What to do

1. Identify the weights' status: published release, or access-controlled.
2. Map where you will run the model, on whose compute and with what chips.
3. Screen end users and any hosting counterparties (restricted parties, destinations).
4. Check whether any current rule or licence condition attaches to the compute or the service, not just the model.
5. Record origin-based rules that may apply to you, such as public procurement exclusions of models by developer country.
6. Put change-in-law, model-swap and suspension terms in the contract (see the [clause module](../clauses/open-weight-model-supply-chain.md) and [export controls and sanctions](../clauses/export-controls-sanctions.md)).

## Verify before use

- Read the interim final rule in the Federal Register and BIS guidance; do not rely on summaries for scope, thresholds or dates.
- Confirm the status of each bill before citing it; bills change or lapse.
- Confirm whether China's catalogue was finalised and in what form.
- Take specialist advice on classification and licensing for any specific model or deployment.
