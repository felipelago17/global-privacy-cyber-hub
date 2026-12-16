# Open-source vs open-weight AI: cyber, privacy and export controls

`Global / US / EU / Australia · Open-weight models · Open-source AI · Cyber · Privacy · Export controls`

Most people say "open source" for any AI model they can download. The three bodies of law and guidance that matter to a deployer do not. Cybersecurity guidance asks *what you are running and where it came from*. Privacy law asks *what the model contains and who handles the data*. Export controls ask *what is published, where the compute sits and who gets access*. A model can be easy on one lens and hard on another.

This section sets out the differences and breaks the analysis down by lens.

## The short answer

| Question | Open-weight (weights only) | Open-source AI (OSI definition) |
|---|---|---|
| What you can download | Trained parameters | Parameters, code and enough training-data information to study and rebuild |
| Can you inspect how it was built? | Limited | Yes, by design |
| Typical licence | Custom or permissive, often with commercial or hosted-service conditions | Terms that preserve use, study, modify and share |
| Main **cyber** exposure | You run unvetted artefacts; safeguards can be removed; no vendor monitoring | Same, with better chance to audit |
| Main **privacy** exposure | The model may contain personal data; fine-tuned copies are derived data | Same, but training-data information helps a DPIA |
| Main **export-control** exposure | Published weights are generally outside the EAR, but compute, hosted access and end users can still be controlled | Same |

Few models released today meet the OSI definition. Treat "open-weight" as the default description unless the training-data information and code are also public.

## Pages

| Page | What it covers |
|---|---|
| [Definitions and licence types](definitions.md) | Closed, hosted open-weight, open-weight, open-source AI; the OSI test; the EU AI Act relief; what licences restrict |
| [Cyber lens](cyber.md) | Supply chain, safe loading, safeguard removal, capability gap, deployer controls |
| [Privacy lens](privacy.md) | Models as personal data, derived files, DPIAs, hosting and transfers, identity-collection proposals |
| [Export-controls lens](export-controls.md) | US model-weight and remote-access rules, published information, hosted access, proposed measures, China's draft |
| [Cyber vs privacy vs export controls](comparison.md) | Side-by-side matrix, where the lenses pull against each other, decision steps, deployer checklist |
| [Sources and status](sources.md) | Every source with its status: opened, seen in search, or press-reported |

## How to use it

1. Decide which of the four deployment patterns you have: closed API, hosted open-weight, self-hosted open-weight, or open-source AI (see [definitions](definitions.md)).
2. Read the matrix in [comparison](comparison.md) for that pattern.
3. Go to the lens pages for the detail and to the [clause module](../clauses/open-weight-model-supply-chain.md) for contract language.

## Status of the material

- Written 16 December 2026. The area is moving quickly: a major US rule changed in November 2026 and several bills were introduced in December 2026.
- Each point is marked as **in force**, **guidance**, **proposal** or **reported** on the lens pages. Treat proposals and press-reported items as unconfirmed until you have read the primary text.
- The [sources page](sources.md) says which sources were opened and which were seen only in search results.
- Reference material, not legal advice. Take specialist export-control and data-protection advice before relying on any point.

## Related in this hub

- Contract language: [Open-weight and third-party model supply chain](../clauses/open-weight-model-supply-chain.md), [Export controls and sanctions](../clauses/export-controls-sanctions.md), [EU AI Act](../clauses/eu-ai-act.md), [AI sector page](../clauses/sectors/ai.md)
- Analyses: [EDPB Opinion 28/2024 on AI models](../analyses/edpb-ai-models.md), [Export controls meet cybersecurity](../analyses/export-controls-cybersecurity-convergence-aug2026.md), [AI model distillation paradox](../analyses/ai-model-distillation-paradox-lawfare-2026.md)
- Case study: [OpenAI / Hugging Face autonomous-agent intrusion](../case-studies/openai-hugging-face-2026.md)
