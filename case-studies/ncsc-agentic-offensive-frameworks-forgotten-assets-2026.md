# Case study: NCSC reports a surge in agentic attacks that find forgotten assets (Sep to Nov 2026)

`UK NCSC · Agentic offensive frameworks · ARTEX · Forgotten websites and legacy assets · Exposed credentials · Primary source · Sector-wide pattern, not a single incident`

Status as of 30 Nov 2026. This page is based on the full text of the NCSC blog "Familiar weaknesses, exploited faster: defending against agentic cyber attacks" (published 24 Nov 2026, by Kris B, Ellen T and David Chismon), supplied as a PDF by the hub owner, plus a LinkedIn post by Yusuf Purna that draws a lesson from it. The NCSC describes a pattern across many organisations, not one named victim, so the usual victim, timeline and loss fields do not apply. The "forgotten website" credential scenario in the LinkedIn post is the post author's illustration; it does not appear in the NCSC text I read, and I treat it as hypothetical. The companion guidance page is [NCSC guidance on defending against agentic offensive frameworks](../resources/frameworks/ncsc-agentic-offensive-frameworks-guidance-2026.md).

## What the NCSC reports

- Since September 2026 the NCSC has seen a marked rise in AI-assisted attacks across multiple sectors, by actors using "agentic offensive frameworks": software built for red teaming and applied beyond its defensive purpose.
- Incidents involved automated identification and exploitation attempts against internet-facing services and assets in quick succession. Consequences included downtime for some services and compromised systems that gave attackers a foothold for further agent-driven, or sometimes human-driven, activity inside the network.
- The NCSC stresses that none of the exploited weaknesses is new, and the tools involved add no new capability for a typical threat actor. What has changed is speed, persistence and cost, using these frameworks with cheap open models or illegal API resellers.
- As of November 2026 the activity is associated with the ARTEX framework, a multi-agent penetration-testing tool. Others named are Cairn, PentAGI, RedAmon, Xalgorix and Darkmoon.

## Pattern of exploitation

| Stage | What the NCSC describes |
|---|---|
| Discovery | Agents map every reachable device and service, then move from discovery to exploitation in minutes |
| Entry points | Credentials mistakenly committed to code repositories, infrastructure-as-code misconfigurations, default credentials or no authentication, API weaknesses |
| Forgotten assets | Services that were successfully compromised were sometimes ones the organisation had forgotten, such as old websites and legacy equipment |
| After foothold | Agents explore the environment, exploiting over-privileged credentials and flat or interconnected networks |
| Detectability | Today's frameworks are noisy: bursts of requests, many endpoints and parameters, junk variants and high error rates. The NCSC warns future ones may prioritise stealth |

## The forgotten-website lesson (LinkedIn commentary, illustrative)

Purna's post, a 30 Nov 2026 reaction to the NCSC piece, takes the "forgotten assets" point further with a hypothetical: an old website holds an application credential that reads files from cloud storage; if that credential is accidentally published in a public code repository, an agent could use it within minutes, and taking the site offline does not help if the credential stays valid. His conclusion is that a site is fully retired only when its owner verifies its credentials can no longer reach sensitive data, and that teams should compare internet-visible services against the asset inventory and assign an owner to each discrepancy. This is commentary, consistent with the NCSC's themes but not a reported incident.

## What went wrong, in control terms

- **Asset inventory gaps.** Internet-facing assets nobody owned or reviewed.
- **Secrets hygiene.** Credentials in repositories, and credentials that outlive the system they served.
- **Excess privilege and flat networks.** One foothold became many.
- **Weak API and account controls.** Rate limits tied to IP addresses, sign-ups that agents can repeat faster than defenders block.
- **Verbose errors.** An agent reads every error and adapts, so detailed messages help the attacker.

## Why a privacy and cyber hub should care

- Forgotten systems often hold personal data or credentials to systems that do, so retirement is a data-protection control as well as a security one: data minimisation, storage limitation and breach notification all start from knowing what you run.
- The NCSC's framing of attackers as faster, not smarter, supports investing in fundamentals. It lines up with the hub's [Unit 42 Cairn page](../analyses/unit42-cairn-cl-sta-1238-ai-driven-attacks-2026.md) (valid credentials taken in China-nexus AI-driven operations) and the [AI-agent identity attacks case](ai-agent-identity-attacks-entra-artex-2026.md), which also names ARTEX.
- Decommissioning, secrets rotation and external attack-surface review belong in vendor, M&A and legacy-system diligence. Compare the [Maersk inherited legacy system case](maersk-legacy-system-whitearmor-extortion-2026.md).

## Gaps and cautions

- No named victims, dates of specific incidents, counts or sectors are given; the NCSC reports a pattern only.
- The NCSC mentions Microsoft reporting on deception measures but I have not checked that report.
- The LinkedIn scenario is hypothetical and its author's own framing.
- Not legal or security advice.
