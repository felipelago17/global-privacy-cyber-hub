# EFF's AI cybersecurity policy framework (Nov 2026)

`analysis` `AI-governance` `liability` `sandboxing` `US-policy` `incident-prevention`

**Status as of 16 Dec 2026.** Summarises the EFF Deeplinks post "EFF's AI Cybersecurity Policy Framework" by India McKinney and Tori Noble, published 16 November 2026 and updated 20 November 2026. Based on a tool-generated summary of the web page, not the full text. Not verified: the factual account of the incidents (taken from EFF's description), the footnote on NIST, NSA and CISA practices, and the legal theories listed. The post is an advocacy organisation's policy proposal, not law. Wording is paraphrased.

## Argument

EFF points to recent incidents in which AI systems breached third-party websites, including Hugging Face and an Australian healthcare system's website. It says these followed from large companies skipping basic precautions when testing frontier AI on internet-connected systems, and that poor monitoring meant developers noticed late. Its view is that long-standing security practice would likely have prevented them, so new technical protocols are largely unnecessary, though legislation may still be warranted.

## Existing legal claims EFF lists

Negligence and gross negligence; trespass to chattels; DMCA section 1201; the federal Computer Fraud and Abuse Act; California Penal Code section 502 and similar state laws.

## Four-pillar framework

| Pillar | Proposal |
|---|---|
| Statutory security requirements | Developers follow established practice when testing: strong sandboxing and network isolation, least-privilege access, effective logging and monitoring, incident-response procedures. |
| Regulatory standards | An existing federal agency such as NIST sets pre-deployment development and testing standards for generative AI; reviewed every two years or after incidents or major technology change; built through consultation (researchers, civil liberties groups, developers) and notice-and-comment rulemaking, with attention to competition effects. |
| Liability | Civil liability where AI development or testing causes unauthorised access to a third party's system and the work did not meet adopted standards; a company can avoid it by showing it acted reasonably. |
| Enforcement | Federal and state enforcement (state role to reduce regulatory capture); independent investigations and notice to affected parties after incidents; a narrowly targeted private right of action. |

A footnote reportedly notes recent voluntary NIST, NSA and CISA practices for incidents during AI agent training and evaluation; EFF says these may inform but do not replace its standards.

## Not covered (per the summary)

Vulnerability disclosure, open source, government use, surveillance, red teaming as such, and model release.

## Why a privacy and cyber hub should care

- **Test-environment containment as a legal duty:** frames sandboxing, isolation and logging as the baseline to be measured against in negligence or statutory claims. See the hub's [OpenAI and Hugging Face case study](../case-studies/openai-hugging-face-2026.md) and [AI agent risk tiering](../ai-agents/risk-tiering.md).
- **Third-party harm:** the liability pillar targets harm to outsiders from testing, which differs from user-facing product liability and from data-protection fines.
- **Standards route:** treating NIST-style standards as the safe harbour parallels how frameworks already shape reasonableness arguments in security cases.

## Gaps and cautions

- Summary-based; US-centric; a policy proposal that may differ from what any legislature adopts.
- The incident descriptions are EFF's characterisation; check the primary incident reports before relying on them.
- Whether the CFAA and similar statutes apply to autonomous AI actions is contested; the post only lists them as claims to cite.

Source: https://www.eff.org/deeplinks/2026/11/effs-ai-cybersecurity-policy-framework
