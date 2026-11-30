# UK NCSC guidance: defending against agentic offensive frameworks (24 Nov 2026)

`UK (voluntary, global use) · NCSC blog guidance · Agentic attacks · Attack surface management · Zero trust · Primary source`

Status as of 30 Nov 2026. Based on the full text of the NCSC blog "Familiar weaknesses, exploited faster: defending against agentic cyber attacks" (24 Nov 2026; written by Kris B, Ellen T and David Chismon for cyber security professionals), supplied as a PDF. This is a blog post, not a binding standard or a formal framework, so treat it as expert guidance. The NCSC documents it points to (asset management, logging, vulnerability management, API security, authentication, Cyber Assessment Framework, Cyber Essentials, CHECK) were not read for this page. The incident pattern behind it is in the [companion case study](../../case-studies/ncsc-agentic-offensive-frameworks-forgotten-assets-2026.md).

## At a glance

| Attribute | Detail |
|---|---|
| Issuer | UK National Cyber Security Centre |
| Audience | Cyber security professionals |
| Core message | The weaknesses are familiar; agents find and exploit them faster and more persistently at low cost, so fundamentals matter more |
| Structure | Eight questions defenders should be able to answer, then pointers to zero trust, the Cyber Assessment Framework and Cyber Essentials |
| Stated limit | AI-enabled defence will take time to mature and is not the sole answer |

## The eight questions

| # | Question | What the NCSC suggests |
|---|---|---|
| 1 | Do you know what is exposed? | Know which systems are internet-exposed and who owns them; review known assets regularly and test the perimeter with internal skills or a consultancy, since forgotten sites and legacy equipment are targets |
| 2 | Can you take services off the public internet? | Put services behind an identity-aware proxy with phishing-resistant authentication, restrict by firewall to VPN or internal ranges, or require mutual TLS; then focus hardening on what cannot be locked down |
| 3 | Can you detect agentic frameworks? | Look for bursts of requests with short pauses, many endpoints and parameters including junk variants, and rising error rates; correlate logs and retain what you need; make external error messages reveal as little as possible |
| 4 | Are vulnerabilities patched and misconfigurations fixed? | Keep patching pace with automated exploitation; watch for IAM drift; use external attack surface management and penetration testing (CHECK-assured firms, or adversary simulation for smaller organisations) |
| 5 | Have you installed bot challenges? | Protect account and identity flows, inventory, checkout and resource-heavy endpoints such as search, reports and LLM-backed features; keep challenges low-friction until risk rises and offer an accessible alternative |
| 6 | Are your APIs protected adequately? | Enforce challenges at the API, not just the browser; rate-limit by account, token and session, not IP address; watch behaviour as well as volume; enable pre-commit secret scanning for public repositories |
| 7 | Who can create an account, and how quickly? | Throttle sign-ups, more heavily for disposable email addresses; protect accounts with strong authentication |
| 8 | Could you exploit an agent's perseverance? | Use honeytokens, tripwires, decoys and tarpits to raise high-confidence alerts and burn the agent's attempt budget; the NCSC cites Microsoft reporting that deception reduced attack traffic reaching real systems |

## Using it in practice

- **Asset and secrets register.** Pair question 1 with a retirement checklist: when a service is decommissioned, list its credentials and revoke access that is no longer needed. This is the practical lesson drawn in the LinkedIn commentary on the guidance, and is not stated in the NCSC text itself.
- **Privacy link.** Exposed or forgotten systems that hold personal data raise breach-notification and storage-limitation exposure; error-message hygiene and logging also touch personal data, so set retention and access rules for security logs.
- **Agent logs and controls.** For organisations running their own agents, the same ideas (least privilege, strong identity, detailed logging) appear in the hub's [agent security checklist](../checklists/agent-security-checklist.md).
- **Framework mapping.** The NCSC points readers to zero trust principles (verify identity explicitly, least privilege, assume attackers are inside), the Cyber Assessment Framework for essential services, and Cyber Essentials for baseline controls. I have not mapped these to NIST CSF 2.0 subcategories; see the hub's [NIST IR 8596 page](nist-ir-8596-cyber-ai-profile.md) for the AI-related profile.

## Gaps and cautions

- A blog is not a regulation; its effect on regulators' expectations in the UK or elsewhere is untested.
- The guidance states today's frameworks are noisy, and detection advice may age if tools become stealthier.
- Not legal or security advice.
