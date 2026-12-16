# Clause interdependencies and watch-outs

`Pairs that must be negotiated together`

Changing one clause without its partners leaves gaps. Check each pair before closing a draft.

| If you negotiate | Also check | Why |
|---|---|---|
| [Audit and assurance](audit-assurance.md) | Confidentiality, auditor cost allocation, multi-tenant isolation | Audit access can expose other customers' data; agree who pays and how access is limited |
| [Exit and termination](exit-termination.md) (deletion) | Backup-retention cycles, legal-hold exceptions | Deletion dates are meaningless if backups persist or a hold applies |
| [Incident notification](incident-notification.md) | [Forensics and communications](forensics-communications.md), [Liability and insurance](liability-insurance.md) | A fast clock needs log access and a cap that does not swallow response costs |
| [Subprocessor flow-down](subprocessor-flow-down.md) | [Cross-border transfers](cross-border-transfers-localisation.md), [Government access requests](government-access-requests.md) | A new sub-processor can change data location and who can compel access |
| [Resilience, switching and escrow](resilience-continuity-escrow.md) | [Exit and termination](exit-termination.md), [Software supply chain and SBOM](software-supply-chain-sbom.md) | Support periods, escrow and transition terms must match |
| [Software supply chain and SBOM](software-supply-chain-sbom.md) | Confidentiality, [Cyber Resilience Act](cyber-resilience-act.md) | SBOMs are sensitive and must meet product-law duties |
| [Ransomware and extortion](ransomware-extortion.md) | Sanctions, insurance conditions, regulator notice | Paying can breach sanctions and void cover |
| [AI agent controls](ai-agent-controls.md) | [Subprocessor flow-down](subprocessor-flow-down.md), [Post-quantum and crypto-agility](post-quantum-crypto-agility.md) | Fourth-party models and key handling change as agents get tool access |
| [Open-weight model supply chain](open-weight-model-supply-chain.md) | [Export controls and sanctions](export-controls-sanctions.md), [Software supply chain and SBOM](software-supply-chain-sbom.md) | Model origin, licence gates and file handling can change export, procurement and security exposure together |
| [PETs and anonymisation](pets-telemetry-anonymisation.md) | AI data-use terms, [GDPR Article 28 DPA](gdpr-article-28.md) | Derived data must not escape purpose limits |
| Liability caps | Super-cap size, uncapped carve-outs, insurance minimums | A super-cap is only as good as the insurance that backs it |

---
*Reference material for drafting and review, not legal advice.*
