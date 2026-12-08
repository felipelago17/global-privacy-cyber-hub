# SIPRI backgrounder: emerging risks at the interface of AI and quantum computing (Dec 2026)

`analysis` `quantum` `AI-governance` `post-quantum-cryptography` `export-controls`

**Status as of 8 Dec 2026.** Summarises the SIPRI topical backgrounder "Emerging risks at the interface of artificial intelligence and quantum computing" by Dr Alexander Blanchard and Dr Michal Krelina, published 8 December 2026. Based on a tool-generated summary of the web page, not a read of the full text, so details may be incomplete. Not verified: the claims about an AI attack on the HAWK signature scheme and about a Claude-found quantum algorithm (both reported by SIPRI as "reportedly"; no primary source opened), the qubit estimates, and every legal instrument named. Disclosure: Anthropic is named in one reported claim, and this page was drafted with Claude. Wording is paraphrased.

## Core argument

AI and quantum computing are usually governed on separate tracks, and AI governance is far more mature. SIPRI argues the two meet in three ways, and separate tracks may miss risks at the join.

1. **AI inside quantum computers:** AI helps design error-correcting codes, decode errors in real time and calibrate qubits. Already in use.
2. **AI around quantum computers:** hybrid AI, quantum and supercomputer workflows. Shown in chemistry, not yet beating classical methods.
3. **Quantum inside AI:** quantum machine learning. Mostly speculative.

## Risks identified

| Area | Point made |
|---|---|
| Cryptography | Estimated qubits needed to break public-key encryption have fallen sharply (reported as roughly 20 million in 2019, under 1 million in 2025, about 100,000 for one hardware type in 2026). AI-assisted research could shorten timelines further, so adopted standards might need replacing sooner. |
| Security and oversight | Failures or manipulation of AI-run quantum systems could go undetected; accountability unclear. |
| Military and intelligence | Decisions might rest on quantum results that cannot be checked; worst-case planning raises tension. |
| Arms-race dynamics | Uncertain capability estimates may push states to speed up programmes. |
| Proliferation | Low entry barriers (AI fees, consumer GPUs, automated control software) may spread capability beyond well-resourced states. |
| Verification | Quantum-advantage claims are hard to check without comparable hardware. |
| Governance gaps | EU AI Act and export-control thresholds may miss these capabilities; no duty to disclose vulnerabilities; reliance on a few suppliers; widening gap between builders and users. |

Nuclear risk is not discussed.

## Recommendations

- Put the AI-quantum interaction on existing forums (UN scientific panel on AI, Global Dialogue on AI Governance, REAIM).
- Wassenaar participants should consider covering AI decoders, calibration software, training data and remote access, not only hardware.
- Build shared capacity to verify quantum claims, starting with agreed benchmarks.
- Make post-quantum migration plans track AI-assisted research progress, not only hardware milestones.

## Instruments and dates SIPRI names (unverified here)

EU AI Act and Code of Practice; NATO Quantum Technologies Strategy (2024); Commission sensitive-technology recommendation (Oct 2023); EU Quantum Europe Strategy (2025); OECD Recommendation on Quantum Technologies (May 2026); draft EU Quantum Act (Nov 2026); EuroHPC mandate extension (Jan 2026); a US rule on remote access to advanced AI chips effective 19 Nov 2026; Global Risk Institute 2025 survey (cryptographically relevant quantum computer likely within 15 years). SIPRI webinars are listed for 14 and 16 December 2026.

## Why a privacy and cyber hub should care

- **Migration planning:** supports treating post-quantum timelines as uncertain and revisable. See [NIST IR 8547](../resources/frameworks/nist-ir-8547-transition-to-post-quantum-cryptography-2026.md) and the [CFR analysis of the NSA warning](cfr-nsa-post-quantum-warning-segal-2026.md).
- **Crypto-agility:** an inventory and swap-ability of algorithms matters more if standards may be replaced early.
- **Access as the control point:** remote-access rules are the same lever used for AI compute, relevant to export-control and cloud-access reviews.

## Gaps and cautions

- Summary-based; the AI-found-attack claims are second-hand and need the primary papers.
- Qubit estimates vary by hardware type and assumptions; do not compare them as a single trend without the sources.
- A policy backgrounder, not a technical assessment.

Source: https://www.sipri.org/commentary/topical-backgrounder/2026/emerging-risks-interface-artificial-intelligence-and-quantum-computing
