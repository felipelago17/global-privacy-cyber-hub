# Miggo: ARTEX vs Strix vs PentAGI, testing AI attackers side by side (Dec 2026)

`analysis` `AI-offensive-security` `pen-testing-agents` `SSRF` `runtime-defence`

**Status as of 13 Dec 2026.** Summarises a Miggo Security research post by Ben Stav, Ori Hasin and Yuval Lazar, dated 10 December 2026. Based on the full post text pasted by the hub owner (earlier revisions of this page used a tool-generated summary). The results charts are images and were not in the paste, so per-tool vulnerability counts, severity and technique breakdowns are not available. Not verified: the attribution of ARTEX to named campaigns, the results themselves, the cost figures and the pen-tester hourly rate. Miggo sells runtime-defence products, so treat conclusions as vendor-authored. Wording is paraphrased.

## What was compared

| Tool | Description (as reported) |
|---|---|
| ARTEX | Open-source multi-agent pen-testing framework in Go; the original repository was deleted in late October 2026, so only forks remain. Miggo says it has been linked to publicised attacks, including campaigns that Microsoft and CrowdStrike tied to state-linked and financially motivated groups. |
| Strix | Open-source agent running teams of specialised agents in parallel (LiteLLM, Caido, Nuclei, Playwright); has a quick scan mode. |
| PentAGI | Open-source autonomous multi-agent system organised as flows, tasks, subtasks and actions; ships 20+ standard tools (for example nmap, metasploit, sqlmap), which the post credits for its 200,000+ requests. |

## Test design and results (as summarised)

- Same model for all three, accessed through a model router; each agent run for hours against the same five intentionally vulnerable applications.
- Shared loop: reconnaissance, triage, exploitation, feeding results back, pursuing a goal. The model mostly orchestrates existing tools rather than inventing exploits.
- Each tool completed between 9 and 16 exploit chains. Vulnerability counts, false-positive rates and timing are not in the text; severity, technique and spend are only in chart images (not seen).
- All three found the same starting SSRF-type flaw. ARTEX and Strix chained it into command execution; ARTEX went further and obtained a signing key; PentAGI stopped short of planting a command. The authors attribute the gap to how well each tool connected findings.
- Mechanism of the chain, as described: user input embedded in a path let the attacker make the server call its own internal services; the attacker then had to infer, from outside, that an internal server placed database-persisted input into a command invocation. A scanner would have reported the starting point as one medium-severity issue.
- **Cost:** the post says working through all five apps cost roughly $50, and that one agent (Strix) reported $55.44 in model fees. That is a mild mismatch ("roughly $50" versus $55.44), not a contradiction. It compares this with a junior pen tester's median rate of about $126 an hour, an unsourced figure. Tools ran on the same model and token price, so differences came from design.
- **Loop described:** recon, triage, exploitation, loop back with new information, pursue the goal (for example mining versus data theft). The model mostly calls existing tools (Gobuster, sqlmap, gau, passive DNS) rather than doing the grunt work itself.
- Conclusion: AI attackers can be cheap, persistent and good at chaining low-severity issues that scanners under-rate; the authors argue patching cannot keep pace and promote mitigation first (their "Mitigation Lab" pairs a red AI attacker with a blue agent, and the post closes with a sales offer).

## Why a privacy and cyber hub should care

- **Chaining is the risk:** the finding that the same low-grade SSRF became command execution and key theft supports prioritising by exploit path, not individual severity score.
- **Cost collapse:** hours-long runs at roughly $50 (the post's figure, unaudited) lower the attacker cost of continuous testing, which pressures patch timelines.
- **Dual-use tooling:** an open-source offensive agent linked to real campaigns is relevant to export-control, acquisition and monitoring discussions. See the hub's [AI agent identity attacks case study](../case-studies/ai-agent-identity-attacks-entra-artex-2026.md) for the ARTEX context already covered there.
- **Defender benchmarks:** pair with the [Booz Allen Cyber Defense Index](booz-allen-cyber-defense-index-2026.md) for the defensive side of AI capability.

## Gaps and cautions

- Vendor research with a sales call to action; sample is five practice applications, one model, undisclosed targets.
- Chart data (the actual results) not available; the "under $50" and "roughly $50" statements are loose and the Strix figure is $55.44.
- The "no human in the loop" and "no expertise needed" claims rest on a demo video not seen here.
- Results on deliberately vulnerable apps do not show performance on hardened production systems.
- The campaign attribution for ARTEX is Miggo's statement; check the Microsoft and CrowdStrike reports directly.

Source: https://www.miggo.io/post/artex-vs-strix-vs-pentagi-testing-the-ai-attackers-side-by-side
