# NIST SP 800-88: clause module

`US, global use · Clear, Purge, Destroy`

## At a glance

| Attribute | Detail |
|---|---|
| **Type** | Guidance (media sanitisation) |
| **Applies to** | Deletion and return of data at end of engagement |
| **Status** | Revision 1 (2014) widely cited; check for a later revision |
| **Contract use** | Secure deletion and certificate clause |

## What it asks of the contract

- Name the sanitisation standard instead of promising "secure deletion".
- Require certification of deletion, covering backups and subprocessors.
- Match method (clear, purge, destroy) to data sensitivity.

## Clause language

Drafting starting point only. Square brackets are choices or figures to set per deal.

> **Sanitisation.** On termination or on Customer's request, Supplier shall sanitise all Customer Data, including backups, replicas and subprocessor copies, in accordance with NIST SP 800-88 [Purge for storage holding sensitive data] or equivalent, within [30] days.
>
> **Certificate.** Supplier shall deliver a certificate signed by an officer confirming the date, method, scope and systems sanitised.
>
> **Retention exception.** Supplier may retain Customer Data only where law requires, shall notify Customer of the legal basis, and shall keep it confidential and secure until deletion is possible.

## Tier application

| Tier | Application |
|---|---|
| High | Purge or destroy with certificate; subprocessors included |
| Medium | Clear or purge with certificate |
| Low | Deletion statement |

## Negotiation positions

| Position | Wording or outcome |
|---|---|
| Preferred | Named standard, certificate, backups and subprocessors included |
| Fallback | Backups deleted on normal rotation, within [90] days, with certificate |
| Walk-away | Deletion at supplier's discretion, no certificate |

## Evidence to request

- Deletion certificate
- Subprocessor confirmations
- Backup rotation schedule

## Verify before use

- Confirm the current revision of SP 800-88.
- Check cloud provider's ability to evidence deletion in multi-tenant storage (crypto-erase).

## Related clause modules

- [Exit and termination procedure](exit-termination.md)

## Primary sources

- [NIST SP 800-88 Rev. 1](https://csrc.nist.gov/pubs/sp/800/88/r1/final)

---
*Reference material for drafting and review, not legal advice. Obtain local counsel review before use in binding contracts. Clause language is original drafting; the standards and laws are cited to their public sources.*
