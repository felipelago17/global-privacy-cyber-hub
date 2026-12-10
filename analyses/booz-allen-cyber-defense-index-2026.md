# Booz Allen Cyber Defense Index: AI models on SOC tasks (Dec 2026)

`analysis` `AI-security` `SOC` `benchmarks` `evaluation`

**Status as of 10 Dec 2026.** Summarises Booz Allen Hamilton's Cyber Defense Index (CDI), page metadata dated 8 December 2026. Based on a tool-generated summary of the web page, not the full report or methodology, so details may be incomplete. Not verified: all scores, model names and false-alarm rates (vendor-published, not independently replicated), and the underlying test data. Disclosure: Anthropic models are among those evaluated, and this page was drafted with Claude. Wording is paraphrased.

## What it measures

A benchmark of how AI models perform security operations centre (SOC) work: 37 models evaluated, 36 ranked (one lacked full category coverage). Seven categories: alert triage, incident investigation, incident response (written plans), detection engineering, vulnerability remediation, threat hunting and malware analysis. The overall index is an equal-weighted average of seven adjusted category scores (0 to 100).

## Method (as reported)

- Models tested out of the box, minimal human guidance, no specialised harnesses or added products.
- Evidence from one Active Directory environment (network captures, intrusion-detection records, domain-controller logs) mixing obvious and subtle attacks with routine and decoy-alert benign activity.
- Withheld attacker execution records served as the answer key; detection rules replayed on unseen data; fixes checked by automated tests.
- False-alarm penalties of up to 50% on triage, investigation and response; **refusals scored as zero**; best of three attempts kept for detection engineering and remediation.

## Headline findings

- Top overall score was 64.6 out of 100 (two models tied). No model was reliable across all seven categories.
- 25 of 36 ranked models raised false alarms on harmless activity.
- Similar overall scores can hide very different behaviour: one model scoring 63.9 had an 80% false-alarm rate against 20% for the leaders; two models 0.1 apart had false-alarm rates of 0% and 100%.
- Category leaders differ from overall leaders (a model ranked 25th overall led alert triage).
- One model refused all 26 incident-analysis cases yet wrote detection rules in separate tests.
- Authors conclude autonomous network defence is unproven; response planning was weak even for top models.

## Recommendations reported

Pick models per verified defensive task, not overall rank; test the whole system (model, tools, workflow) in your own environment; keep human oversight, especially for response; measure accuracy and completion of authorised work; plan fallbacks for refusals and failures; consider specialised products, workflows or model combinations.

## Why a privacy and cyber hub should care

- **Procurement evidence:** a ready list of questions for vendor claims about "AI SOC" tools: false-alarm rate, refusal rate, task-level scores, test realism.
- **Refusals as a control failure:** safety refusals on legitimate defensive work are an operational risk to plan for, which links to dual-use evaluation work in [AI agent risk tiering](../ai-agents/risk-tiering.md).
- **Governance:** supports human-in-the-loop requirements for incident response and the need for logging and accountability when AI triages alerts that may be notifiable incidents.

## Gaps and cautions

- Vendor-authored, single environment, single program for remediation and malware tests; the authors call it a baseline, not a deployment-readiness test.
- Models received pre-gathered evidence; live response execution was not tested.
- Equal weighting and the zero score for refusals shape rankings; a different weighting could reorder them.
- Booz Allen also sells cyber services, so treat comparative claims as unaudited.
- Model names and versions are as reported by the page and were not verified.

Source: https://www.boozallen.com/insights/cyber/cyber-defense-index.html
