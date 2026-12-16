# Cyber lens

The cyber question is: *what am I running, where did it come from, and what stops it doing harm?* With a closed API the developer carries most of that. With a downloaded open-weight model you carry it.

## 1. What changes when you download weights

| Issue | Why it matters | Status of the source |
|---|---|---|
| **Provenance and supply chain** | A model file is software you did not write. A lookalike repository, a tampered file or an unvetted fine-tune can reach production | Guidance (ASD's ACSC, Nov 2026) |
| **Safe loading** | Some file formats can run code when loaded; non-executable formats and an isolated first load reduce the risk | Guidance (ACSC) |
| **Fine-tuned models** | Adapting a model creates a new artefact that can leak training data and needs its own security controls | Guidance (ACSC) |
| **Safeguard removal** | Developer-added safety behaviour can be stripped by fine-tuning or other changes once you hold the weights | UK AISI and ACSC discussion |
| **No vendor monitoring** | Misuse monitoring that a closed provider runs does not follow the weights | UK AISI discussion |
| **Irreversibility** | A released model cannot be recalled; the AISI describes open release of dangerous-capability models as a persistent and irreversible misuse risk | UK AISI |
| **Responsibility** | The adopting organisation takes on governance, monitoring, maintenance and incident response | Guidance (ACSC) |

## 2. How capable are open-weight models on cyber tasks?

The UK AI Security Institute tracks how far leading open-weight models trail the closed frontier on offensive cyber tasks.

- In July 2026 it reported that two recent open-weight models performed like closed frontier models released 4 to 7 months earlier, a narrower gap than the 6 to 10 months it measured in 2025.
- A later AISI post reported an open-weight model matching a closed model that marked the closed frontier of June 2026 on its new cyber ranges, while saying the gap had broadly held and that the capability level of openly available models had risen.
- The AISI's Frontier AI Trends Report (December 2025) had put the open versus closed gap at four to eight months using external data.

Reading for a deployer: the gap is a preparation window for defenders, and it is short. Do not treat an open-weight model as less capable in cyber terms by default, and do not treat its built-in safeguards as reliable once you or an attacker can modify it.

Caveat: these are evaluations of specific models on specific task sets, run by the institute. Check the post's date, task set and model versions before quoting a number. Secondary summaries (for example, from industry bodies) repeat the figures but are not the source.

## 3. What the Australian guidance asks deployers to do

ASD's ACSC published two companion documents in November 2026: *Open-weight AI models: Opportunities and cyber security risks* and *Selecting, deploying and operating open-weight AI models securely*. Its key actions include setting governance, accountability and approval before deployment, and verifying the suitability, provenance and security of a model before operational use. The controls below are a practical reading of that guidance and of general supply-chain practice; confirm each against the documents.

| Control | In practice |
|---|---|
| Approved sources and intended uses | Keep a register of permitted model sources, intended uses and prohibited uses |
| Integrity checks | Verify hashes or signatures against the publisher's values before use |
| Sandboxed first load | Load new models in an isolated environment first; prefer non-executable file formats |
| Adversarial testing | Test for backdoors, trigger behaviour and removed safeguards before deployment and after change |
| Isolation | Keep external controls between the model and sensitive systems; do not rely on the model to police itself |
| Agent permissions | Limit tools and permissions; require human approval for high-risk actions (see [AI agent controls](../clauses/ai-agent-controls.md)) |
| Reassessment | Reassess any model whose safeguards were altered, and any model after a version change |
| Derived models | Treat fine-tuned files as sensitive: encrypt, restrict access, log use and test for training-data disclosure |
| Maintenance | Track model, runtime and dependency updates; plan retirement and replacement |
| Incident response | Include model compromise, poisoning and misuse in the response plan |

## 4. Where open weights help cyber

Do not read the above as a case against open weights. Public weights allow independent inspection and red-teaming, local control of data and availability, no dependence on one vendor's uptime or policy, and custom hardening. The AISI and the ACSC both say open-weight models bring real benefits. The point is that the benefits come with duties that a closed API would have carried for you.

## 5. Open-source AI versus open-weight on cyber

Open-source AI adds code and training-data information. That helps you check for poisoned or unsuitable training data and reproduce or audit the build, but it does not remove the loading, fine-tuning and monitoring duties above.

## 6. Contract and programme hooks

- [Open-weight and third-party model supply chain](../clauses/open-weight-model-supply-chain.md)
- [Software supply chain and SBOM](../clauses/software-supply-chain-sbom.md)
- [AI agent controls](../clauses/ai-agent-controls.md)
- [Incident notification](../clauses/incident-notification.md)
- Case study: [OpenAI / Hugging Face autonomous-agent intrusion](../case-studies/openai-hugging-face-2026.md)

## Verify before use

- Read the two ACSC documents in full; this page summarises their approach, not their wording.
- Check the date, model versions and method of each AISI evaluation before quoting a gap.
- Confirm current capability evidence; new releases change the picture within weeks.
