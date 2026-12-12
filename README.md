# CTI Ransomware — LockBit 3.0

**Independent bilingual Cyber Threat Intelligence case study | English & Italiano**

This project assesses the LockBit 3.0 ransomware ecosystem using public sources, principally the joint CISA/FBI/MS-ISAC advisory AA23-075A (16 March 2023). It covers the RaaS model, reported behaviours, conservative MITRE ATT&CK mapping, source evaluation, indicator-handling methodology and defensive implications.

## Key analytical principles
- Separate reported facts from analyst judgments and unknowns.
- Do not assume every affiliate uses the same infrastructure or TTP sequence.
- Treat historical IOCs as dated observations, not live blocklist entries.
- Attribute only what the cited source supports.

## Repository contents
- `reports/` — bilingual executive and technical PDF reports.
- `threat-actor/` — LockBit/RaaS profile.
- `campaign-analysis/` — scope and analytic narrative.
- `iocs/` — IOC register schema and handling caveats.
- `mitre-attack/` — conservative behaviour mapping.
- `source-intelligence/` — source register and source evaluation.
- `assessments/` — key judgments and intelligence gaps.
- `references/` — methodology and bibliography.
- `data/` — structured analytic judgments.

## Integrity statement
This is a desk-based educational project based on public reporting. It is not a live threat hunt, a real incident investigation, employment experience, or access to non-public intelligence. No malware or malicious code is included. The IOC CSV contains only an explicitly synthetic schema placeholder, not a LockBit IOC.

## Suggested repository
`cti-ransomware`

Description: `Bilingual independent CTI assessment of the LockBit 3.0 ransomware ecosystem using public sources, source evaluation and MITRE ATT&CK mapping.`
