# Digital forensics, chain of custody and communications control: clause module

`Evidence preservation · forensic access · public-statement control · cost allocation`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Procedure |
| **Applies to** | Any engagement where a Security Incident could involve customer data or systems |
| **Status** | Companion to incident notification |
| **Contract use** | Forensics, chain-of-custody, communications and cost clause |

## What it asks of the contract

- Preserve volatile memory, network logs and system images, and keep a documented chain of custody.
- Set criteria for an independent forensic investigator both sides can accept, and say who instructs and pays.
- Deliver raw logs and telemetry to the customer so it can meet its own regulatory duties.
- Control public statements, customer notices and press releases that name the other party, subject to legal deadlines.
- Allocate investigation, notification, call-centre, monitoring and service-credit costs.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Preservation.** On becoming aware of a Security Incident, each party shall preserve relevant logs, memory captures, images and records for at least [12] months, shall document chain of custody, and shall not wipe or rebuild affected systems before an image is taken unless needed to stop ongoing harm.
>
> **Investigator.** The investigation shall be led by [an independent forensic firm approved by Customer, not to be unreasonably withheld]. Where the incident results from Supplier's breach, Supplier bears the fees; otherwise each party bears its own costs.
>
> **Access and delivery.** Supplier shall deliver relevant raw logs and telemetry within [48] hours of request and shall give the investigator access to affected systems and personnel.
>
> **Statements.** Neither party shall issue a public statement, regulatory filing or customer notice naming the other, or its systems, without the other's prior written review, except where law or a regulator requires it, in which case the disclosing party shall give as much notice as is lawful.
>
> **Costs.** Where an incident results from Supplier's breach, Supplier shall bear reasonable costs of forensic investigation, legally required notifications, call-centre support, [12–24] months of credit or identity monitoring, and service credits in addition to, not in place of, damages.

## Stance variants

Tag each alternative by whose side it favours; see [Stance tags](stance-tags.md).

| Stance | Wording or position |
|---|---|
| Customer-protective | Customer chooses the investigator, receives raw logs, approves all statements; supplier pays when the incident touches supplier systems. |
| Balanced | Mutually acceptable investigator; logs on request within a set period; statements reviewed but not vetoed past legal deadlines; supplier pays where in breach. |
| Vendor-friendly | Supplier investigates internally and shares a summary; supplier controls its own statements; each party bears its own costs. |

## Tier application

| Tier | Position |
|---|---|
| High | Independent investigator, raw-log delivery within hours, statement approval, full cost allocation |
| Medium | Preservation, cooperation and statement control; costs by fault |
| Low | Preservation and cooperation only |

## Negotiation positions

| Position | Content |
|---|---|
| Preferred | Customer chooses the investigator, receives raw logs, approves all statements; supplier pays when the incident touches supplier systems. |
| Fallback | Mutually acceptable investigator; logs on request within a set period; statements reviewed but not vetoed past legal deadlines; supplier pays where in breach. |
| Walk-away | Walk-away: supplier will not preserve evidence or give any log access after an incident touching customer data. |

## Watch-outs

- Walk-away: supplier will not preserve evidence or give any log access after an incident touching customer data.
- Chain of custody pairs with litigation hold and the backup-retention cycle in the deletion clause.
- A supplier's cap on liability can swallow forensic costs; carve them out under [Liability and insurance](liability-insurance.md).
- Statement control can conflict with mandatory regulatory deadlines; always include the legal-requirement exception.

## Evidence to request

- Incident-response plan with forensic roles and tooling
- Log-retention periods and sample log export
- Retainer or panel of forensic providers

## Verify before use

- Confirm local rules on privilege for forensic reports and who commissions them.
- Check that raw-log delivery does not breach other customers' confidentiality in multi-tenant systems.

## Related clause modules

- [Incident notification](incident-notification.md)
- [Ransomware and extortion](ransomware-extortion.md)
- [Liability and insurance](liability-insurance.md)
- [Government access requests](government-access-requests.md)

## Primary sources

- [NIST SP 800-61 Rev. 3 (incident response)](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [DFARS 252.204-7012 (72-hour reporting, media preservation, forensic access)](https://www.ecfr.gov/current/title-48/chapter-2/subchapter-H/part-252/subpart-252.2/section-252.204-7012)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
