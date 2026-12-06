# JMM Cyberlab Learning

A structured, hands-on cybersecurity learning portfolio covering core IT foundations, security operations, Microsoft security, DFIR, detection engineering, cloud, and more.

> **Purpose:** document learning and demonstrate practical, ethical security skills. This is a living portfolio—not a claim that every topic or lab is complete.

## Start here

1. Read [About this learning journey](00-ABOUT/README.md) and choose a role or skill goal.
2. Follow the [learning roadmap](00-ABOUT/cybersecurity-roadmap.md), beginning with foundations where needed.
3. Open the README in the relevant section before browsing its notes and labs.
4. Record hands-on work using the [lab write-up template](00-ABOUT/templates/lab-writeup-template.md).
5. Turn substantial work into a polished deliverable under `12-PROJECTS/`, then link it from `13-CAREER-EVIDENCE/` when appropriate.

## Learning path and repository map

| # | Section | Focus |
|---|---|---|
| 00 | [About](00-ABOUT/) | Goals, roadmap, learning journey, and skills matrix |
| 01 | [Foundations](01-FOUNDATIONS/) | Networking, Linux, Windows, cybersecurity fundamentals, cryptography |
| 02 | [SOC](02-SOC/) | SOC fundamentals, SIEM, EDR, IDS/IPS, incident response, threat intelligence |
| 03 | [Microsoft Security](03-MICROSOFT-SECURITY/) | Sentinel, Defender, KQL, SC-200, investigations |
| 04 | [DFIR](04-DFIR/) | Evidence acquisition, disk/browser/email forensics, investigations, tools |
| 05 | [Detection Engineering](05-DETECTION-ENGINEERING/) | Sigma, YARA, Snort, KQL, detection rules and tuning |
| 06 | [Pentesting](06-PENTESTING/) | Authorized assessment methodology, reconnaissance, validation, reporting |
| 07 | [Home Lab](07-HOME-LAB/) | VirtualBox, Windows, Kali, Active Directory, Wazuh, network diagrams |
| 08 | [Cloud Security](08-CLOUD-SECURITY/) | Azure, AWS, IAM, monitoring |
| 09 | [Healthcare Cybersecurity](09-HEALTHCARE-CYBERSECURITY/) | Healthcare threats, medical devices, NHS context, data protection |
| 10 | [AI Security](10-AI-SECURITY/) | AI threats, LLM security, defensive AI, AI-enabled phishing awareness |
| 11 | [CTFs and Challenges](11-CTFS-AND-CHALLENGES/) | Authorized training platforms and challenge notes |
| 12 | [Projects](12-PROJECTS/) | Practical projects, case studies, and deliverables |
| 13 | [Career Evidence](13-CAREER-EVIDENCE/) | Skills, certifications, projects, and technical write-ups |

Each section has its own README describing its scope. Work through the material in an order that suits your goals; the numbering is a suggested path, not a prerequisite system.

## What a useful lab write-up includes

- **Objective and scope:** what you set out to learn and what systems/data were in scope.
- **Environment:** tools, versions, topology, and whether the work was simulated.
- **Method:** reproducible steps, with secrets and sensitive details removed.
- **Observations:** relevant evidence, queries, screenshots, or sanitized output.
- **Analysis:** what the evidence means and what remains uncertain.
- **Outcome:** findings, mitigations or detections, and lessons learned.
- **References:** authoritative sources and tool documentation.

Prefer original explanations and sanitized, reproducible examples over copied notes or unexplained screenshots. Do not publish credentials, tokens, personal data, customer information, or sensitive identifiers.

## Safety and responsible use

All offensive-security exercises must be performed only on systems you own or have explicit permission to test, preferably in an isolated lab or a purpose-built training platform. Respect platform rules, applicable law, privacy, and scope. Do not use this repository to target third-party systems. Keep examples defensive, educational, and safely contained.

## Repository conventions

- Keep the numbered top-level learning areas; place new material in the most relevant existing section.
- Use lowercase `kebab-case` for new topic and project folders, except established product names/acronyms where preserving official spelling improves clarity.
- Give substantial topic folders a short `README.md` explaining purpose, contents, prerequisites, and next steps.
- Keep notes focused: one concept, tool, investigation, or lab per document where practical.
- Separate reusable templates from completed work. Use `00-ABOUT/templates/` for templates.
- Never commit secrets, private data, unlicensed material, or large raw evidence files. See [Contributing](CONTRIBUTING.md).

## Progress and evidence

Use [the skills matrix](00-ABOUT/skills-matrix.md) to track confidence honestly. Mark a topic complete only when you can explain it and demonstrate the skill; distinguish reading from hands-on practice. Link finished projects and write-ups from `13-CAREER-EVIDENCE/` rather than duplicating their contents.

## License

See [LICENSE](LICENSE) for the terms that apply to this repository. Check the license and terms for any referenced third-party tool, dataset, image, or training platform separately.
