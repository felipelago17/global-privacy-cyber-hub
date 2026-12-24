# Akin: "Encryption Protocols Under Attack", PQC migration as a legal and governance issue (22 Dec 2026)

`analysis` `post-quantum` `ECC` `TLS-certificates` `board-oversight` `vendor-contracts` `disclosure`

**Status as of 24 Dec 2026.** Summarises the Akin Gump Strauss Hauer & Feld client alert "Encryption Protocols Under Attack: Migration as Legal, Regulatory, and Governance Imperative" by Evan D. Wolff, dated 22 December 2026 (11 pages), read in full from the PDF supplied by the hub owner. Not verified: the underlying primary sources the alert cites (the Chrome Root Program announcement, the 2 December joint statement, AWS's announcement, Executive Order 14412 text, FAR Case 2027-002, DORA text), and the technical claims about AI-assisted attacks. Disclosure: Anthropic is named in the alert, and this page was drafted with Claude. Wording is paraphrased.

## Core claims

- **Technical premise:** the alert says elliptic-curve cryptography (P-256) can no longer be relied on after an AI-accelerated classical attack, and that AI is also producing more efficient quantum algorithms that threaten RSA-2048. NIST's post-quantum standards are reported as unaffected.
- **Tension to note:** the same alert reports that NSA, CISA and ONCD say recent AI-assisted findings pose no immediate, widespread threat, and that OpenAI and Anthropic confirmed the findings do not affect NIST's PQC standards. The "no longer rely on ECC" framing is the author's reading and goes further than that government messaging. See the [CFR analysis](cfr-nsa-post-quantum-warning-segal-2026.md).
- **Two clocks:** confidentiality (harvest now, decrypt later; fix is hybrid PQC key exchange, available now) and authentication (certificates and signatures only need to hold until replaced; the March 2027 deadline is a classical stopgap).

## Dates the alert lists

| Date | Event (as reported) |
|---|---|
| 2 Dec 2026 | Joint statement by nine major technology firms supporting US guidance to migrate to NIST PQC "as soon as possible"; Anthropic and OpenAI accelerating their own migration to the first half of 2027; Cloudflare moving its full-PQC target from 2029 to 2027. |
| 3 Dec 2026 | Chrome Root Program announces it will block TLS certificates chaining through a CA with an ECDSA P-256 key, from 00:00 UTC on 15 March 2027, with no grandfathering; Edge and WebView2 apps to follow. Chrome estimates affected CAs cover about 25% of unexpired certificates it trusts; private enterprise PKI not affected; Chrome reserves the right to move the date earlier. |
| 16 Dec 2026 | AWS accelerates its migration: 90% of services support PQ key exchange on public endpoints; all public TLS endpoints by March 2027; PQ certificates in ACM by 31 Dec 2027. |
| 19 Dec 2026 | Deadline for a proposed FAR rule under EO 14412 (22 June 2026) passed without publication; FAR Case 2027-002 report due 20 Jan 2027. |
| 1 Jan 2027 | New National Security Systems acquisitions must support CNSA 2.0 algorithms. |
| 15 Mar 2027 | Browser P-256 CA deadline; maximum validity of new public TLS certificates falls from 200 to 100 days (CA/Browser Forum Ballot SC-081), then 47 days in 2029. |
| 19 Mar 2027 | Proposed rule on contractor vulnerability disclosure covering cryptography due; CISA guidance on minimum CBOM elements due. |
| H1 2027 | Anthropic and OpenAI target completing their own migrations, critical systems earlier. |
| End 2027 | Cloudflare and F5 target fully post-quantum products. |
| 31 Dec 2030 | Proposed contractor compliance date; NIST deprecation of quantum-vulnerable public-key algorithms begins; SHA-1 withdrawn; Department of War systems support PQC or are phased out. |
| 31 Dec 2031 | Department of War systems use PQC; federal high-value systems move signatures to PQC. |

The alert notes the EO does not itself make 31 December 2030 an operative contract deadline.

## Legal exposure map (six areas)

- **Regulatory:** few laws name PQC; "reasonable security" is judged against risk and peer practice, and the alert says industry targets of mid-2027 may become the reference point even though they are not legal mandates. Federal standards do not by themselves set a generally applicable PQC deadline. For EU financial entities, DORA's delegated regulation (2024/1774, Article 6) requires encryption policies to allow changing cryptography as cryptanalysis develops. False Claims Act risk turns on contract terms, representations and materiality; treat any PQC attestation as a representation needing documented support.
- **Contracts and litigation:** harvest-now, decrypt-later means capture, decryption and notice can be years apart, so check whether warranties, indemnities, caps and confidentiality survival cover late-surfacing loss. A delayed-decryption class claim is plausible but faces standing, injury, causation and timeliness hurdles.
- **Vendors:** your timeline depends on theirs; "industry standard encryption" clauses lack a roadmap, CBOM, change notice or verification rights; platforms (browsers, cloud providers) set deadlines without contracts.
- **Disclosure:** SEC Item 106 and Form 8-K Item 1.05; quantum exposure alone generally will not trigger 1.05, but gaps between public readiness statements and internal facts are the nearer risk (the alert uses SEC v. SolarWinds, since dismissed, as an illustration). Assess encrypted-data exceptions to breach notification, and analyse NYDFS Part 500, HIPAA and GDPR Articles 32 to 34 separately.
- **Board oversight:** under Delaware's Caremark line, liability needs bad faith (no reporting system, or conscious failure to monitor); management should own monitoring and escalation.
- **Insurance:** policy period, notice, retroactive dates, exclusions and underwriting representations for delayed losses; review cyber and D&O together.

## Action items for GCs and CCOs (as listed)

Sponsor a cryptographic inventory (start with one critical service; fix P-256 CA chains and automate renewal first; build a continuous CBOM; distinguish supported, enabled and verified; retire MD5 and SHA-1); enable hybrid key exchange (X25519MLKEM768) on public servers; require cryptographic agility, limit data retention, preserve cryptographic evidence in incident response; add PQC roadmap, CBOM, notice, audit rights, remedies and base-licence inclusion to vendor contracts; diligence providers and M&A targets on inventory, contracts, past exposure and migration cost; engage counsel and technical advisors.

## Why a privacy and cyber hub should care

- A single dated checklist for what needs doing before 15 March 2027 (public certificate chains) versus mid-2027 (vendors) versus 2030 (federal).
- Ties PQC to disclosure and breach-notification analysis, not only engineering.
- The M&A diligence points extend the hub's [M&A integration guide](../training-labs/privacy-in-ma-integration-training-guide.md); standards context is in [NIST IR 8547](../resources/frameworks/nist-ir-8547-transition-to-post-quantum-cryptography-2026.md); AI-and-quantum risk context in the [SIPRI backgrounder](sipri-ai-quantum-interface-risks-2026.md).

## Gaps and cautions

- Law-firm client alert; general information, not legal advice; US-centric apart from DORA and GDPR references.
- The technical assertions about a practical AI-assisted break of P-256 are stated without primary technical sources in the alert and conflict in tone with government statements; verify before acting on the cryptographic premise.
- Several dates (for example the Chrome policy date and 25% estimate) come from the alert's account of Chrome's announcement; check the primary announcement.
- The alert uses the term "Department of War" as written.
- Earlier hub pages flagged date differences between sources on the NSA advisory (1 versus 2 December); this alert gives 2 December for the industry joint statement.

Source: Akin Gump, Evan D. Wolff, "Encryption Protocols Under Attack: Migration as Legal, Regulatory, and Governance Imperative", 22 December 2026 (PDF supplied by the hub owner).
