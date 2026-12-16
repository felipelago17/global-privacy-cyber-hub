# Cyber vs privacy vs export controls

Each lens gives a different answer for the same deployment. This page puts them side by side.

## 1. Matrix by deployment pattern

Ratings show *where the burden falls on you*, not how risky a model is. "Heavy" means you carry most of the duty; "Shared" means you and the provider both do; "Light" means mainly the provider.

| | Closed API | Hosted open-weight | Self-hosted open-weight | Open-source AI (self-hosted) |
|---|---|---|---|---|
| **Cyber: model provenance and loading** | Light | Shared (host vets the files) | Heavy | Heavy, but auditable |
| **Cyber: safeguards and monitoring** | Light (provider) | Shared | Heavy (you own both) | Heavy |
| **Cyber: availability and maintenance** | Light | Shared | Heavy | Heavy |
| **Privacy: roles and processor terms** | Processor terms needed | Processor terms needed | You are controller or processor; no model vendor to contract with | Same |
| **Privacy: transfers** | Depends on provider region | Depends on host and developer region | Can be kept local | Can be kept local |
| **Privacy: model as personal data** | Provider's issue for base model | Provider's issue; yours for your data | Yours | Yours; training-data information helps |
| **Export: weights** | Not delivered to you | Not delivered to you | Published weights generally outside the EAR; verify | Same; stronger "published" case |
| **Export: compute and end users** | Provider's duty, passed on by contract | Host's duty, passed on by contract | Yours | Yours |
| **Procurement and origin rules** | Provider's origin | Developer and host origin | Developer origin | Developer origin |

## 2. The same fact through three lenses

| Fact | Cyber consequence | Privacy consequence | Export-control consequence |
|---|---|---|---|
| You download weights from a public repository | Verify hash or signature; load in isolation; prefer non-executable formats | You now hold an artefact that may contain personal data | Published weights are generally outside the EAR; the compute and users are not |
| You fine-tune the model on company data | New artefact needs encryption, access control and disclosure testing | Derived data; add to inventory, retention and subject-request process | A derived model may inherit origin-based restrictions in some proposals; check |
| The developer changes the licence | Version pinning and re-review | Check whether data-use terms changed | Check whether access conditions or origin rules changed |
| A host serves the model to you | Cloud-style assessment of the host | Processor terms; transfers | Host's compute and your location may matter |
| Safeguards are removed | Reassess; test for misuse | Test for leakage and harmful output about individuals | May change the risk assessment for an end-use or licence application |
| A bill would require identity checks on downloads | Traces misuse; adds data to protect | Platforms would collect and retain identity data | An access-based control with new compliance duties on platforms |

## 3. Where the lenses pull against each other

| Tension | Explanation |
|---|---|
| **Self-hosting helps privacy, burdens cyber** | Keeping data in-house avoids a vendor processor and many transfers, but you lose vendor-side monitoring and take on patching and safeguard testing |
| **Openness helps audit, widens misuse** | Public weights allow independent testing and red-teaming, and also allow misuse that cannot be recalled |
| **Published weights ease export controls, not compute controls** | The model may be free to move while the chips or data-centre access that run it are licensed |
| **Origin rules cut across all three** | A buyer may exclude a model by developer country for security, data-protection or trade reasons, even where the licence is permissive |
| **Traceability versus data minimisation** | Identity-collection ideas aim at cyber or export-control goals and create privacy duties |
| **Cheaper models, weaker guarantees** | Cost advantages of open-weight models can lead teams to adopt them before the checks above are done |

## 4. Decision steps

1. **Pattern.** Which of the four patterns applies? If hosted, who is the host and where?
2. **Origin and licence.** Who developed the model, under what licence, and does any procurement, sanctions or origin rule apply to you?
3. **Provenance.** Can you verify the file and its source? If not, stop.
4. **Data.** What personal data will the model see, produce or be fine-tuned on? Complete or update the DPIA.
5. **Compute.** Where will it run, on what hardware, and for whom? Screen end users and counterparties.
6. **Controls.** Sandbox, test, isolate, limit agent permissions, define monitoring and incident response.
7. **Contract.** Disclosure, licence-change notice, model-swap right, change-in-law clause, evidence schedule.
8. **Review.** Re-run steps 1 to 6 on each model version and on any change in law.

## 5. One-page deployer checklist

| Lens | Question | Evidence to keep |
|---|---|---|
| Cyber | Source approved? Hash or signature verified? Loaded in isolation? | Source register; verification log |
| Cyber | Backdoor and safeguard-removal tests run? | Test report with model version |
| Cyber | Agent permissions limited, human approval on high-risk actions? | Permission matrix |
| Privacy | Training-data information obtained? Gaps recorded? | Developer documents; gap note |
| Privacy | DPIA done; fine-tuned files treated as derived data? | DPIA; data inventory entry |
| Privacy | Telemetry and transfers reviewed? | Network and telemetry review |
| Export | Weights status checked; compute and end users screened? | Classification note; screening record |
| Export | Origin and procurement rules checked? | Rule list; decision record |
| Contract | Model-swap, licence-change and change-in-law terms agreed? | Signed schedule |

## 6. Contract modules to pair with this page

- [Open-weight and third-party model supply chain](../clauses/open-weight-model-supply-chain.md)
- [Export controls and sanctions](../clauses/export-controls-sanctions.md)
- [EU AI Act](../clauses/eu-ai-act.md)
- [AI agent controls](../clauses/ai-agent-controls.md)
- [PETs, telemetry and anonymisation](../clauses/pets-telemetry-anonymisation.md)
- [AI sector page](../clauses/sectors/ai.md)

*Reference material, not legal advice. Verify against the primary sources listed on the [sources page](sources.md).*
