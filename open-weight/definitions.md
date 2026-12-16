# Definitions and licence types

## Four deployment patterns

| Pattern | Who holds the weights | Who runs inference | Typical examples of the pattern |
|---|---|---|---|
| **Closed API** | Developer only | Developer or its cloud partner | A frontier model sold as a hosted service |
| **Hosted open-weight** | Public, but you do not download them | A third-party host, or the developer's own hosted service | An open-weight model consumed through a model-as-a-service API |
| **Self-hosted open-weight** | You, after download | You, on your own or rented infrastructure | A downloaded model run in your cloud tenancy or data centre |
| **Open-source AI** | You, after download | You | A model that meets the OSI definition |

The Australian Cyber Security Centre describes a scale of openness running from closed models, operated by the developer or a partner platform, to open-weight models whose parameters are publicly released so organisations can download, modify and operate them on their own infrastructure. It adds that when an open-weight model is consumed as a hosted service, many security and governance considerations resemble those for cloud or hosted commercial AI services.

## What the labels mean

**Open-weight.** The trained parameters are available to download. Nothing more is promised. The code to train the model, the training data and the data-processing steps may all be withheld.

**Open-source AI.** The Open Source Initiative's Open Source AI Definition 1.0 (October 2024) asks for more than weights: the parameters, the code used to train and run the model, and sufficiently detailed information about the training data, all under terms that preserve the freedoms to use, study, modify and share. A model released only as weights does not meet it, whatever the developer calls it.

**Free and open-source under the EU AI Act.** The Act has its own, separate test for relief from some general-purpose model duties. It looks at the licence and at whether weights, architecture and usage information are public, and it does not extend to general-purpose models with systemic risk. It is not the same as the OSI definition, so a model can meet one test and not the other. Confirm the text of Articles 2 and 53 of Regulation (EU) 2024/1689 and the Commission's general-purpose model guidance for the current position.

**"Fully open" claims.** Developers sometimes call a release "fully open". Test the claim against the OSI definition: are the code and the training-data information actually public?

## Why the label matters

| Consequence | Why it depends on the label |
|---|---|
| Contract drafting | A warranty about "open source" may not cover a weights-only release; say exactly what is delivered |
| Due diligence | Training-data information (open-source AI) lets you assess privacy and copyright exposure; weights alone do not |
| Regulatory relief | The EU AI Act relief and the US "published information" treatment are separate tests with separate conditions |
| Procurement | Public buyers may set rules by origin or by openness; read the criterion, not the label |

## Licence terms that change the analysis

Licences for open-weight models vary widely. Typical conditions to look for, without assuming any one model's terms:

- **Permissive or standard licences** (for example, MIT or Apache 2.0 style): broad use rights, with the usual notice and attribution conditions.
- **Custom licences with thresholds:** a separate commercial or hosted-service licence once revenue, user numbers or hosted-service use passes a stated level.
- **Acceptable-use policies:** limits on certain uses that can bind downstream users.
- **Naming or attribution duties** for derived models.
- **Change risk:** a developer can release later versions under different terms.

Thresholds and wording change between releases. Read the licence that ships with the version you download, and record it in the contract schedule (see the [clause module](../clauses/open-weight-model-supply-chain.md)).

## What this page does not do

It does not rate individual models. Licence terms and developer claims for specific models were not verified for this page; read each licence and model card directly.
