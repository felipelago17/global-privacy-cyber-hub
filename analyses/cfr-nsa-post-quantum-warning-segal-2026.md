# CFR (Adam Segal): what the NSA's post-quantum encryption warning really means (Dec 2026)

`US · NSA · CISA · ONCD · Post-quantum cryptography · AI-found cryptographic weaknesses · Harvest now, decrypt later · Source: CFR commentary plus secondary reporting`

Status as of 4 Dec 2026. The core source is a Council on Foreign Relations commentary by Adam Segal, published 3 Dec 2026. I read it through a tool-generated summary of the page, which said the text appeared complete; I did not see the page itself. I did **not** open the NSA press release, the NSA advisory (PP-26-4956), the joint government statement, the eight-company statement or the UK NCSC advisory. Details about those come from trade and technical commentary (SecureWorld, Cyber Kendra, Cybersecurity News and others), which I could only read in part. A Scientific American article could not be fetched. The dates differ between sources (see Gaps). Treat the facts below as reported, not confirmed from primary documents.

## What the commentary says

- **The warning.** The NSA urged owners, operators and vendors of National Security Systems to speed up their move to post-quantum cryptography. Its statement said frontier AI companies had engaged the government to responsibly disclose recent discoveries affecting some cryptographic systems in use.
- **Industry reaction.** Hours later, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement saying they strongly support the guidance.
- **Government reassurance.** A joint statement by the Office of the National Cyber Director, the NSA and CISA said the discoveries were not an immediate and widespread threat.
- **Segal's main point.** Public reaction outran what the warnings said. Many people concluded that current encryption was already broken; the commentary points to social-media claims and a bitcoin price fall. He argues for measured judgment.
- **Why the timeline may shrink.** RSA and elliptic-curve cryptography underpin secure transfer, storage and website identity. The planning assumption had been that a capable quantum computer might arrive in five to ten years. He says AI models now produce mathematical results that threaten deployed encryption as well, so the window may be narrower.
- **Why organisations delayed.** The threat seemed abstract, and migration is costly, disruptive and often means replacing equipment.
- **Smaller organisations.** Segal expects a mixed result: firms on large cloud platforms may inherit those providers' upgrades, while small firms holding critical data on their own networks will struggle near term.
- **Recommendations.** Treat the NSA and UK NCSC warnings as calls to act on a known problem; inventory encryption in use and plan hardware and software replacement; and welcome the coordination between AI labs and government.

## What secondary sources add (partly read, not primary)

- **The finding is undisclosed.** No public statement names the algorithm, the lab or the method (SecureWorld; Cyber Kendra). The UK NCSC's chief technology officer is reported to have confirmed a valid new discovery with no immediate risk.
- **Advisory content as reported.** An NSA advisory dated 1 Dec (PP-26-4956) reportedly tells operators to inventory key-exchange, signature and certificate algorithms; use RSA-3072 or P-384 as a base for root keys, with RSA-2048 only where legacy support requires it; configure hybrid key exchange such as X25519MLKEM768; adopt ML-KEM and ML-DSA; use LMS or XMSS for firmware signing; and avoid buying hardware without post-quantum support. It reportedly lists DSA, curves other than P-384 and P-521, EdDSA, deprecated Diffie-Hellman groups and pairing-based cryptography to find, and RSA is not on the list.
- **Inference, not confirmed.** One cryptographer read the list as hinting at a classical weakness in 256-bit elliptic curves; he said he wrote it quickly and the NSA has not confirmed it. Another commentator argued the advisory showed little new because the NSA has long required P-384. Mozilla is reported to have said it had not been told what was found.
- **A separate story.** Anthropic published four theoretical lattice-cryptography papers on 30 Nov; one describes a quantum attack, reportedly found by an unreleased Claude model. An independent review group called its scale "galactic" and Cloudflare is reported to have concluded the core post-quantum mathematics still holds (SecureWorld; Cyber Kendra). Commentary treats it as separate from the disclosure the NSA mentions, but I could not confirm any link.

## Dates and the policy stack

| Item | Date or rule (as reported) |
|---|---|
| New National Security Systems must support CNSA 2.0 | From 1 Jan 2027 |
| Federal high-value and high-impact systems | PQC key establishment by 31 Dec 2030, signatures by 31 Dec 2031 (see the [NIST IR 8547 page](../resources/frameworks/nist-ir-8547-transition-to-post-quantum-cryptography-2026.md)) |
| NIST: RSA, ECC and DH | Deprecated after 2030, disallowed after 2035 |
| UK NCSC | Milestones reported as 2028, 2031 and 2035 |
| Executive Order 14412 | Signed 22 Jun 2026 |

## Why a privacy and cyber hub should care

- **This resolves a flag on the NIST page.** The LinkedIn post that prompted the NIST IR 8547 page described a joint statement by eight technology companies. CFR confirms such a statement exists and names the same eight companies. I still have not read it.
- **Security duties and long-lived data.** Harvest-now risk is greatest for personal data that must stay confidential for years (health, financial, identity records). Whether this changes what counts as appropriate security under data protection law is my inference, not something the sources say.
- **Supplier dependence.** Segal's point that small firms may ride their cloud providers' upgrades makes provider roadmaps a due-diligence and contract question. See the [M&A training guide](../training-labs/privacy-in-ma-integration-training-guide.md) for how inherited cryptography fits into cyber diligence.
- **Heard it from social media first.** The episode shows how a cautious official warning can be read as a breakdown of encryption; communications teams should plan for that.

## Gaps and cautions

- **Conflicting dates.** CFR places the NSA statement on a Wednesday (2 Dec 2026). One report calls the advisory a 1 December document; another says the joint statement and advisory were both released 2 December. I have not resolved this.
- **Single-source and partial.** The CFR text is known only through a summary; secondary details come from commentary that I read in part. The claim that a specific lab found a specific flaw is unconfirmed.
- **Not checked:** NSA, ONCD and CISA documents; the eight-company statement; the UK NCSC advisory; the lattice papers and the independent review.
- **Disclosure.** Anthropic, whose research and model appear in the sources, signed the industry statement. This page was drafted with Claude, an Anthropic model; verify the facts against the primary documents.

Source: <https://www.cfr.org/articles/what-the-nsas-post-quantum-encryption-warning-really-means>
