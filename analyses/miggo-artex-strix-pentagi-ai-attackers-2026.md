# Miggo: ARTEX vs Strix vs PentAGI, testing AI attackers side by side (Dec 2026)

`analysis` `AI-offensive-security` `pen-testing-agents` `SSRF` `runtime-defence`

**Status as of 13 Dec 2026.** Summarises a Miggo Security research post by Ben Stav, Ori Hasin and Yuval Lazar, dated 10 December 2026. Based on a tool-generated summary of the web page, not the full text or its chart images, so the numbers below are incomplete. Not verified: the attribution of ARTEX to named campaigns, all results, and the cost figures (the post is reported to give inconsistent totals). Miggo sells runtime-defence products, so treat conclusions as vendor-authored. Wording is paraphrased.

## What was compared

| Tool | Description (as reported) |
|---|---|
| ARTEX | Open-source multi-agent pen-testing framework in Go; the original repository was deleted in late October 2026, so only forks remain. Miggo says it has been linked to publicised attacks, including campaigns that Microsoft and CrowdStrike tied to state-linked and financially motivated groups. |
| Strix | Open-source agent running teams of specialised agents in parallel (LiteLLM, Caido, Nuclei, Playwright); has a quick scan mode. |
| PentAGI | Open-source autonomous multi-agent system organised as flows, tasks, subtasks and actions; ships 20+ standard tools (for example nmap, metasploit, sqlmap). |

## Test design and results (as summarised)

- Same model for all three, accessed through a model router; each agent run for hours against the same five intentionally vulnerable applications.
- Shared loop: reconnaissance, triage, exploitation, feeding results back, pursuing a goal. The model mostly orchestrates existing tools rather than inventing exploits.
- Each tool completed between 9 and 16 exploit chains. Vulnerability counts, false-positive rates and timing are not in the text; severity, technique and spend are only in chart images.
- All three found the same starting SSRF-type flaw. ARTEX and Strix chained it into command execution; ARTEX went further and obtained a signing key; PentAGI stopped short of planting a command. The authors attribute the gap to how well each tool connected findings.
- Conclusion: AI attackers can be cheap, persistent and good at chaining low-severity issues that scanners under-rate.

## Why a privacy and cyber hub should care

- **Chaining is the risk:** the finding that the same low-grade SSRF became command execution and key theft supports prioritising by exploit path, not individual severity score.
- **Cost collapse:** hours-long runs at roughly tens of dollars (the post's figures conflict) lower the attacker cost of continuous testing, which pressures patch timelines.
- **Dual-use tooling:** an open-source offensive agent linked to real campaigns is relevant to export-control, acquisition and monitoring discussions. See the hub's [AI agent identity attacks case study](../case-studies/ai-agent-identity-attacks-entra-artex-2026.md) for the ARTEX context already covered there.
- **Defender benchmarks:** pair with the [Booz Allen Cyber Defense Index](booz-allen-cyber-defense-index-2026.md) for the defensive side of AI capability.

## Gaps and cautions

- Vendor research with a sales call to action; sample is five practice applications, one model, undisclosed targets.
- Internal inconsistencies in cost figures; chart data not in the text.
- Results on deliberately vulnerable apps do not show performance on hardened production systems.
- The campaign attribution for ARTEX is Miggo's statement; check the Microsoft and CrowdStrike reports directly.

Source: https://www.miggo.io/post/artex-vs-strix-vs-pentagi-testing-the-ai-attackers-side-by-side
