# Privacy lens

The privacy question is: *does the model contain personal data, who is the controller or processor at each step, and what data moves where?* Open weights cut both ways: they can keep data in-house, and they put the model itself in scope.

## 1. Is the model personal data?

EDPB Opinion 28/2024 (adopted 17 December 2024) says that AI models trained on personal data cannot always be considered anonymous. Anonymity has to be shown case by case, by assessing whether personal data can be extracted from the model or obtained from queries, with documented evidence. See the hub's [analysis of the Opinion](../analyses/edpb-ai-models.md).

| Pattern | Privacy consequence |
|---|---|
| **Downloaded open-weight model** | You hold a file that may contain or reveal personal data. If anonymity is not shown, treat the model as in scope for storage, security and access control |
| **Fine-tuned model** | Fine-tuning on your own personal data creates a new model that may contain it. Treat it as derived data: restrict, encrypt, log and test for disclosure (the cyber guidance gives the same advice) |
| **Hosted open-weight** | The host processes your prompts and outputs. Apply the usual processor analysis, including where the host and its subprocessors sit |
| **Closed API** | Same as hosted, with a single provider's terms on retention and training use |

## 2. Roles and duties

| Topic | Open-weight (self-hosted) | Hosted or closed |
|---|---|---|
| Controller / processor | You are controller (or processor for your customer) for all processing; there is no model vendor processor to rely on | Provider is typically a processor; a data processing agreement applies ([GDPR Article 28](../clauses/gdpr-article-28.md)) |
| Transfers | Prompts and outputs can stay in your jurisdiction if you run the model locally. Check telemetry, update checks and any tooling that phones home | Transfers to the host or developer's region need a transfer mechanism ([cross-border transfers](../clauses/cross-border-transfers-localisation.md)) |
| Security | Your duty in full (for the EU, Article 32 GDPR) | Shared; evidenced by the provider |
| DPIA | Likely needed for large-scale or sensitive use; the missing training-data information is itself a finding | Likely needed on the same triggers; rely on provider documentation |
| Lawful basis for development | If you fine-tune on personal data, the EDPB's legitimate-interest steps and the lawfulness of the original model's training both matter | Largely the provider's issue for the base model; yours for your own data |

The EDPB Opinion also points to a downstream risk: unlawful processing in developing a model can affect the lawfulness of later deployment, depending on the facts. For a deployer, this makes training-data information from the developer valuable evidence.

## 3. Open-source AI helps privacy review

Training-data information, which the OSI definition requires and a weights-only release does not, lets you:

- judge the likelihood of personal data in the training set;
- assess memorisation risk more specifically;
- document your legitimate-interest balance and your DPIA.

With a weights-only model, ask the developer for what it will share, record what it will not, and treat the gap as a residual risk.

## 4. Identity collection proposals create new privacy duties

In December 2026 two US lawmakers introduced the TRACE Act (H.R. 11301). It would require platforms that host certain covered AI models and tools to verify and record who uploads or downloads them. Press and bill-text summaries describe covered items as models made or provided by a foreign entity of concern, or derived from one, and records that include date, time, IP address and the model. It has not been enacted; reported details differ between sources.

If a measure of this kind were adopted, platforms would have to collect and keep identity data on model users, and users of covered models would be identifiable. That creates data-minimisation, retention, security and cross-border questions of its own. It also shows a tension: a cyber or export-control aim (trace misuse) can be met only by adding personal-data collection.

Read the bill text and the committee record, not summaries, before drawing conclusions.

## 5. Privacy checklist for an open-weight deployment

1. Pattern chosen and documented: self-hosted, hosted or closed.
2. Developer's training-data information requested and filed; gaps recorded.
3. Anonymity of the base model: assessed or accepted as a residual risk; do not assume.
4. Fine-tuned files treated as derived data and covered by the data inventory and retention schedule.
5. Telemetry, update checks and logging reviewed for personal data leaving the environment.
6. DPIA completed or updated; processor terms in place for any host.
7. Transfer mechanism in place for any host or developer service outside the data's jurisdiction.
8. Deletion and subject-request handling defined for prompts, logs, embeddings and fine-tuned files.

## 6. Contract and programme hooks

- [PETs, telemetry and anonymisation](../clauses/pets-telemetry-anonymisation.md)
- [GDPR Article 28](../clauses/gdpr-article-28.md)
- [Cross-border transfers and localisation](../clauses/cross-border-transfers-localisation.md)
- [Open-weight and third-party model supply chain](../clauses/open-weight-model-supply-chain.md)

## Verify before use

- Re-read the EDPB Opinion for its exact test; it sets criteria, not a general rule.
- Check each applicable regime (GDPR, UK GDPR, UAE PDPL, DIFC and ADGM rules, US state law) for how it treats models and derived data.
- Confirm the status and text of any identity-collection bill before planning around it.
