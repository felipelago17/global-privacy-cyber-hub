# Incident notification: clause module

`Awareness-based clock · content · updates · cooperation`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Procedure |
| **Applies to** | Security Incidents and Personal Data Breaches affecting customer data or systems |
| **Status** | Core clause; set hours by tier |
| **Contract use** | Notice, update and cooperation clause |

## What it asks of the contract

- Start the clock at awareness or reasonable suspicion, never at internal "confirmation".
- Set hours by tier (suggested 24, 48, 72) and require a shorter clock for regulated personal data and for OT events.
- Specify content of the initial notice, update cadence and a final root-cause report.
- Require evidence preservation, cooperation with investigations and regulators, and no public statements naming the customer.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Definitions.** "Security Incident" means any actual or reasonably suspected unauthorised access, loss, disclosure, alteration or unavailability affecting Customer Data or Customer systems, including a successful prompt injection or compromise of an AI System. "Personal Data Breach" has the meaning in applicable law.
>
> **Notice.** Supplier shall notify Customer without undue delay, and in any event within [24 / 48 / 72] hours, after becoming aware of a Security Incident or having reasonable grounds to suspect one. The clock does not wait for Supplier to complete its investigation.
>
> **Content.** The notice shall state what is known: nature and time of the incident, systems and data affected, categories and approximate number of data subjects, containment steps, and a named contact. Supplier shall supplement it as facts become known.
>
> **Updates and report.** Supplier shall update Customer at least every [24] hours until containment and deliver a written root-cause report within [30] days.
>
> **Evidence.** Supplier shall preserve logs and forensic evidence and give Customer or its forensic provider access where Customer Data is involved.
>
> **Cooperation.** Supplier shall cooperate with Customer, regulators and law enforcement, and shall not make any public statement naming Customer without its written consent, unless law requires.
>
> **Costs.** Where an incident results from Supplier's breach of this Agreement, Supplier shall bear the reasonable costs of investigation, notification, call-centre support, credit or identity monitoring, and regulatory fines to the extent the law allows.

## Tier application

| Tier | Application |
|---|---|
| High | 24 hours; OT events and regulated data inside that clock |
| Medium | 48 hours |
| Low | 72 hours |

## Negotiation positions

| Position | Wording or outcome |
|---|---|
| Preferred | Awareness-based clock, content list, updates, costs |
| Fallback | Reasonable-suspicion trigger with a longer first notice and fuller update |
| Walk-away | Trigger on "confirmation" with no outer limit; no cost allocation |

## Evidence to request

- Incident response plan and test results
- Named contact and escalation path
- Past incident post-mortems, if available

## Verify before use

- The customer's own regulator clocks (for example 72 hours under GDPR Article 33(1), 24 hours for an NIS2 early warning) run from the customer's awareness, so supplier clocks must be shorter.
- Confirm the definitions line up with the DPA and AI module definitions.

## Related clause modules

- [Forensics and communications](forensics-communications.md)
- [GDPR Article 28 DPA](gdpr-article-28.md)
- [NIS2 supply-chain terms](nis2-supply-chain.md)
- [Ransomware and extortion procedure](ransomware-extortion.md)
- [Liability and insurance terms](liability-insurance.md)

## Primary sources

- [GDPR Article 33](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [NIS2 Directive](https://eur-lex.europa.eu/eli/dir/2022/2555/oj)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
