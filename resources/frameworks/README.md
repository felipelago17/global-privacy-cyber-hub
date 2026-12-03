# Frameworks

Structured notes on the laws, standards and regulatory frameworks that recur across the analyses. One file per framework; keep each to a scannable reference, not a treatise.

## Planned / in progress

| Framework | Jurisdiction | Status | Notes |
|---|---|---|---|
| GDPR (Regulation (EU) 2016/679) | EU/EEA | planned | Anchor for lawful basis, DPIA, transfers; see EDPB Opinion 28/2024 analysis |
| EU AI Act (Regulation (EU) 2024/1689) | EU | planned | High-risk classification (Annex I/III), GPAI duties; see medical-AI analysis |
| UK GDPR / DPA 2018 / Data (Use and Access) Act | UK | planned | IDTA, Data Bridge, ICO AI guidance |
| India DPDP Act 2023 + Rules 2025 | India | summarised in analysis | Phased commencement to May 2027 |
| US — FTC Act §5, state comprehensive privacy laws, HIPAA, GLBA | US | planned | Sectoral + state patchwork; FTC independence ruling |
| EU–US DPF / UK–US Data Bridge | EU/UK/US | summarised in analysis | Transfer mechanism and litigation risk |
| NIST Privacy Framework 1.0 / AI RMF 1.0 / CSF 2.0 | US (voluntary, global use) | planned | Crosswalk to ISO 27001/27701/42001 |
| [NIST IR 8596 — Cyber AI Profile (CSF 2.0 Community Profile)](nist-ir-8596-cyber-ai-profile.md) | US (voluntary, global use) | **written** (preliminary draft, Dec 2025) | Secure / Defend / Thwart focus areas; prioritised CSF subcategories; companion SP 800-53 COSAiS overlays |
| [UK NCSC guidance: defending against agentic offensive frameworks](ncsc-agentic-offensive-frameworks-guidance-2026.md) | UK (voluntary, global use) | **written** (blog guidance, 24 Nov 2026) | Eight defender questions: exposure, lock-down, detection, patching, bot challenges, API protection, account creation, deception; paired with a [case study](../../case-studies/ncsc-agentic-offensive-frameworks-forgotten-assets-2026.md) |
| [NIST IR 8547: transition to post-quantum cryptography](nist-ir-8547-transition-to-post-quantum-cryptography-2026.md) | US (voluntary benchmark; binding on federal agencies) | **written** (final, Oct 2026) | Quantum-vulnerable algorithms deprecated after 2030, disallowed after 2035; ML-KEM, ML-DSA, SLH-DSA; earlier federal deadlines for sensitive systems; hybrid modes |
| [ISO/IEC 27090:2026 — AI security](iso-27090-ai-security.md) | International | **written** | Published 14 Oct 2026; AI-specific threats (poisoning, extraction, evasion) across the lifecycle; companion 27091 (AI privacy) at FDIS |
| [ISO/SAE TR 8477:2026 — Road vehicle cybersecurity V&V](iso-sae-tr-8477-cybersecurity-vv.md) | International (automotive) | **written** | Informative Technical Report under ISO/SAE 21434; ISO page shows "under publication" (Edition 1, 2026-10); verification vs validation, method groups, traceable evidence; companions PAS 8475 and SAE J3322 |
| [Breach liability regimes — UAE, DIFC, ADGM, India](breach-liability-regimes-uae-difc-adgm-india.md) | UAE / India | **written** | Notification clocks, penalties, DIFC private right of action, PDPL executive-regulations status, DPDP Rules |
| ISO/IEC 27001, 27701, 42001 | International | planned | ISMS, PIMS, AIMS |
| UAE PDPL (FDL 45/2021), ADGM DPR 2021, DIFC DPL 2020 | UAE | planned | Three regimes in one state; useful comparator. Criminal-law counterpart (FDL 34/2021 Cybercrime Law) summarised in [analysis](../../analyses/uae-cybercrime-law-offences.md) |
| Brazil — BCB Res. 519/520/521/2025, 552/2026; CMN Res. 5.280/2026 (VASP regime) | Brazil | summarised in analysis | Bank-grade cyber (Res. 85/2021) extended to crypto; key-custody certification; banking secrecy; see [ABToken guide note](../../analyses/brazil-abtoken-spsav-compliance-cyber-guide.md) |
| NIS2 Directive / Cyber Resilience Act / DORA | EU | planned | Cyber obligations overlapping with privacy |

## Template

```markdown
# <Framework name>

**Jurisdiction / scope:**
**Status and key dates:**
**Who it applies to:**
**Core obligations (bullet list):**
**Enforcement and penalties:**
**Interaction with other frameworks:**
**Primary sources:**
**Related analyses in this hub:**
```
