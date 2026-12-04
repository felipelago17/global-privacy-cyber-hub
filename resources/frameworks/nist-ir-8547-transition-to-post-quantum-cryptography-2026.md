# NIST IR 8547: Transition to Post-Quantum Cryptography Standards (Oct 2026)

`US · NIST · Post-quantum cryptography · Cryptographic migration · Harvest now, decrypt later · Source: NIST Internal Report, full text read`

Status as of 3 Dec 2026. I read the full 34-page report supplied by the user (NIST IR 8547, approved by the NIST Editorial Review Board on 2026-10-21, DOI 10.6028/NIST.IR.8547). I did not open the executive order or the OMB memorandum it relies on, so the federal deadlines below are NIST's description of them. A LinkedIn post that prompted this page says several large technology companies signed a short statement on migrating to post-quantum standards. My first search did not find it, but a later [CFR commentary](../../analyses/cfr-nsa-post-quantum-warning-segal-2026.md) reports a joint statement by Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle backing a new NSA warning (early Dec 2026). I have not read the statement itself, so its wording is **unverified**. The report is a technical planning document for federal agencies and vendors; it is not a legal obligation for private organisations.

## What the report does

It lists the quantum-vulnerable public-key standards, names the post-quantum replacements, and sets NIST's own deprecation and disallowance dates. It also supports Executive Order 14412 (22 Jun 2026) and OMB Memorandum M-26-15 (24 Jun 2026), which direct agencies to migrate their most sensitive systems early. It describes itself as the first step in a wider strategy and as a blueprint for critical infrastructure and other organisations.

## Timeline in the report

| Item | Date or rule |
|---|---|
| NIST deprecates quantum-vulnerable public-key algorithms | After 2030 |
| NIST disallows them under its standards and guidelines | After 2035 |
| Federal high-value assets and high-impact systems: post-quantum key establishment | By 31 Dec 2030 |
| Same systems: post-quantum digital signatures | By 31 Dec 2031 |
| Agencies to reduce as much quantum risk as feasible | By end of 2030 |
| Agencies to support TLS 1.3 | No later than 2 Jan 2030 |
| Overall federal migration target (from NSM-10, 2022) | 2035, unchanged |

The 2030 to 2035 window is for lower-risk and legacy systems. The report states that it does not relax the earlier deadlines for high-value, high-impact and other highly sensitive federal systems. Earlier NIST planning had projected disallowing 112-bit public-key schemes on 1 Jan 2031; this report replaces that with the dates above.

## Algorithms

- **Vulnerable (to Shor's algorithm):** RSA, ECDSA and EdDSA (FIPS 186); finite-field and elliptic-curve Diffie-Hellman and MQV (SP 800-56A); RSA key establishment (SP 800-56B).
- **Replacements:** ML-KEM for key establishment (FIPS 203; NIST recommends ML-KEM-768 as the default); ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) for signatures; stateful hash-based schemes LMS and XMSS (SP 800-208) for niches such as firmware signing, because they need strict state tracking.
- **Coming:** a FALCON-derived signature standard and an HQC-based KEM are in development. NIST has no current plans to select further KEMs.
- **Symmetric cryptography:** AES, SHA-2, SHA-3 and similar are much less exposed; NIST does not expect to move away from them, except 112-bit-strength items, which are to be disallowed in 2030.

## Practical points for organisations

- **Why encryption comes first.** "Harvest now, decrypt later" means key establishment (TLS, VPNs, email encryption) is the priority. Signatures and authentication are not exposed to that attack, but the report still calls their migration urgent because it is slow and needs many parties to coordinate.
- **Mosca's inequality.** If data must stay secret for X years and migration takes Y years, you must start before X + Y exceeds the time until a cryptanalytically relevant quantum computer exists.
- **Hybrid modes.** NIST allows combining classical and post-quantum key establishment (SP 800-56C) and dual signatures, and will accommodate them in FIPS 140 validation. It calls hybrids temporary, and warns of added complexity and a possible second migration.
- **Dependencies.** Protocols, libraries, HSMs and TPMs, PKI and applications all need updating, and hardware lead times are long. The report says vendors should start integrating post-quantum support immediately.
- **Devices that cannot be updated.** Where signature-checking code cannot be changed after manufacture, devices should require quantum-resistant signatures if they will outlive a capable quantum computer.
- **Inventory and agility.** The report urges cryptographic inventories, migration planning and early deployment, and says systems that cannot support post-quantum cryptography should be identified for replacement or decommissioning.
- **Next documents.** NIST says SP 800-131A and SP 800-52 (TLS) will be revised, with TLS key exchange an early priority.

## Why a privacy and cyber hub should care

- Long-lived personal data (health, financial, identity records) is the clearest case for the harvest-now risk, and encryption choices feed "state of the art" arguments under GDPR Art. 32 and similar security duties. That legal link is my inference; the report does not make it.
- Vendor and processor contracts, cloud providers and IoT or embedded suppliers are where migration will be decided. Asking suppliers for post-quantum roadmaps is a due-diligence question, not only a technical one.
- Regulators elsewhere are moving too. See the [SAMA quantum readiness circular](../../analyses/sama-quantum-readiness-circular-2026.md) for a financial-sector example with its own inventory deadline.

## Gaps and cautions

- **Federal scope.** The deadlines bind federal agencies. For everyone else the report is a benchmark, and any contractual or regulatory duty has to come from elsewhere.
- **Not checked:** the text of EO 14412 and OMB M-26-15; the CMVP revisions mentioned; the industry statement (reported by CFR, not read).
- **Table layout.** The PDF text of the key-establishment table was jumbled around the RSA row; I relied on the surrounding text, which says all quantum-vulnerable key-establishment schemes follow the same 2030 and 2035 dates.
- **Original source:** <https://doi.org/10.6028/NIST.IR.8547>; further details at <https://csrc.nist.gov/pubs/ir/8547/final>.
