# Open-source vs open-weight AI: what changes for cyber, privacy and export controls (Dec 2026)

`Global / US / EU / Australia · Open-weight models · Cyber · Privacy · Export controls`

## Summary

"Open source" is used loosely for any downloadable model. The Open Source Initiative's definition asks for much more than weights: code and sufficiently detailed training-data information as well. Most releases are open-weight only. The distinction matters because cyber guidance, privacy law and export controls each ask a different question of the same model.

| Lens | Question it asks | Headline for a downloaded open-weight model |
|---|---|---|
| Cyber | What am I running, and where did it come from? | You carry provenance, safe loading, safeguard testing, monitoring and maintenance that a closed API provider would carry |
| Privacy | Does the model contain personal data, and who handles the data? | An EDPB-style anonymity assessment is needed case by case; fine-tuned files are derived data; self-hosting can keep data local |
| Export controls | What is published, where does the compute sit, who is the user? | Published weights are generally outside the EAR, but the November 2026 US rule controls remote access to advanced computing, and proposals would add identity checks and origin rules |

## Key points

1. **The label is not a legal category.** The OSI definition, the EU AI Act's open-source relief and the US published-information rule are three separate tests.
2. **Cyber:** ASD's ACSC (Nov 2026) treats open-weight adoption as a supply-chain and operations problem; the UK AI Security Institute reports leading open-weight models trailing closed cyber capability by roughly 4 to 7 months (July 2026) and warns that open release of dangerous-capability models is irreversible.
3. **Privacy:** EDPB Opinion 28/2024 says models trained on personal data are not always anonymous; training-data information, which only open-source AI guarantees, is what makes a DPIA workable.
4. **Export controls:** the November 2026 BIS interim final rule rescinded the 2025 AI Diffusion Framework, including the ECCN 4E091 weight control, and added remote-access controls on advanced computing. Bills such as the TRACE Act (introduced Dec 2026) are proposals, not law.
5. **The lenses conflict.** Self-hosting helps privacy and burdens cyber; traceability aims add personal-data collection; published weights ease export controls while compute stays controlled.

## Where to read more

- Full section: [Open-weight AI overview](../open-weight/README.md)
- Side-by-side matrix and deployer checklist: [Cyber vs privacy vs export controls](../open-weight/comparison.md)
- Lens pages: [cyber](../open-weight/cyber.md), [privacy](../open-weight/privacy.md), [export controls](../open-weight/export-controls.md)
- Contract language: [Open-weight and third-party model supply chain](../clauses/open-weight-model-supply-chain.md)
- Related analyses: [EDPB Opinion 28/2024](edpb-ai-models.md), [Export controls meet cybersecurity](export-controls-cybersecurity-convergence-aug2026.md), [AI model distillation paradox](ai-model-distillation-paradox-lawfare-2026.md)

## Source notes

Primary sources are listed with their status on the [sources page](../open-weight/sources.md). None was opened in full for this summary; proposals and press-reported items need confirming at the source before use. Reference material, not legal advice.
