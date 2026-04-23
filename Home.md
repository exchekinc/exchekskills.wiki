# ExChek Skills Wiki

**Export compliance for AI agents — 16 skills, free to use, no API key required.**

ExChek Skills give any AI agent (Claude Code, Claude Desktop, Cursor, ChatGPT, Perplexity, and more) a complete export compliance toolkit: ECCN classification, denied-party screening, license determination, jurisdiction analysis, encryption classification, country risk, risk triage, and more. Every skill produces an audit-ready document and follows U.S. export control regulations (EAR 15 CFR Parts 730–774, ITAR 22 CFR Parts 120–130).

- **Website:** https://exchek.us
- **Docs:** https://docs.exchek.us
- **API:** https://api.exchek.us
- **Skills Repo:** https://github.com/exchekinc/exchekskills
- **Support:** matt@exchek.us

---

## Quick Install

```
/plugin marketplace add github:exchekinc/exchekskills
/plugin install exchekskills
```

All 16 skills are immediately available. → [Full installation guide](Installation)

---

## Skills Directory

| Skill | Description | Folder |
|-------|-------------|--------|
| [ECCN Classification](ECCN-Classification) | Classify items for U.S. export control (EAR/ITAR). Audit-ready memo. | `exchek-skill` |
| [CSL Search](CSL-Search) | Search the Consolidated Screening List via Trade.gov API. Fuzzy search. | `exchek-skill-csl` |
| [License Determination](License-Determination) | Determine EAR license requirements and exceptions. Audit-ready memo. | `exchek-skill-license` |
| [Jurisdiction (ITAR vs EAR)](Jurisdiction) | ITAR vs EAR guided questionnaire. Jurisdiction memo with next steps. | `exchek-skill-jurisdiction` |
| [Encryption (ENC / 5x992)](Encryption) | 5A992/5D992 classification, License Exception ENC, BIS/NSA notification prep. | `exchek-skill-encryption` |
| [Country / Destination Risk](Country-Destination-Risk) | Embargo/sanctions, Entity List density, license expectations one-pager. | `exchek-skill-country-risk` |
| [Risk Triage](Risk-Triage) | Score transaction risk (low/medium/high). Auto-approve, hold, or escalate. | `exchek-skill-risk-triage` |
| [Red Flag Assessment](Red-Flag-Assessment) | BIS "Know Your Customer" red-flag checklist (Supp. 3 to Part 732). | `exchek-skill-red-flag-assessment` |
| [Deemed Export](Deemed-Export) | Walk through 15 CFR 734.2(b) for foreign national technology releases. | `exchek-skill-deemed-export` |
| [Export Documentation](Export-Documentation) | Draft commercial invoice, packing list, SLI, AES/EEI data. | `exchek-skill-export-docs` |
| [ECP / Policy & Training](ECP-Policy-and-Training) | Generate Export Compliance Program docs, SOPs, and training outlines. | `exchek-skill-ecp` |
| [Audit / Lookback](Audit-Lookback) | Self-audit on historical shipments (CSV/CRM). Re-screen, re-check ECCNs. | `exchek-skill-audit-lookback` |
| [Compliance Report Card](Compliance-Report-Card) | CARFAX-style trust document: PASS / CONDITIONAL / HOLD status. | `exchek-skill-compliance-report` |
| [Partner / Distributor Compliance](Partner-Distributor-Compliance) | Compliance pack for distributors: screening, re-export, recordkeeping. | `exchek-skill-partner-compliance` |
| [Recordkeeping](Recordkeeping) | Retention schedule/checklist per 15 CFR 762 and ITAR parallel. | `exchek-skill-recordkeeping` |
| [Document Converter](Document-Converter) | Convert ExChek markdown reports to Word (.docx). | `exchek-skill-docx` |

---

## Wiki Pages

**Getting started**
- [Installation](Installation) — Plugin install, individual skill install, all skills at once
- [Skills Overview](Skills-Overview) — All 16 skills at a glance with use cases

**Reference**
- [API Reference](API-Reference) — ExChek API endpoints (eCFR data, full-text search)
- [CUI and Classified Information](CUI-and-Classified-Information) — On-prem requirements for sensitive work
- [Skill Chains and Workflows](Skill-Chains-and-Workflows) — How skills connect end-to-end
- [FAQ](FAQ) — Common questions

**Individual skills**
- [ECCN Classification](ECCN-Classification)
- [CSL Search](CSL-Search)
- [License Determination](License-Determination)
- [Jurisdiction](Jurisdiction)
- [Encryption](Encryption)
- [Country / Destination Risk](Country-Destination-Risk)
- [Risk Triage](Risk-Triage)
- [Red Flag Assessment](Red-Flag-Assessment)
- [Deemed Export](Deemed-Export)
- [Export Documentation](Export-Documentation)
- [ECP / Policy & Training](ECP-Policy-and-Training)
- [Audit / Lookback](Audit-Lookback)
- [Compliance Report Card](Compliance-Report-Card)
- [Partner / Distributor Compliance](Partner-Distributor-Compliance)
- [Recordkeeping](Recordkeeping)
- [Document Converter](Document-Converter)

---

## How It Works

Every ExChek skill follows the same pattern:

1. **CUI/Classified check** — Stops immediately if the work involves controlled unclassified or classified material and routes to on-prem guidance.
2. **Collect inputs** — Gathers item, party, destination, and transaction details.
3. **Apply regulatory logic** — Calls the ExChek API for live eCFR data (Parts 774, 738, 740, 742, 744, 746, 121) or falls back to eCFR directly.
4. **Human-in-the-loop confirmation** — Asks for explicit approval before producing any final output.
5. **Generate audit-ready document** — Fills a structured report template and produces a Word (.docx) file.

Skills are designed to chain together: classify first, screen parties, determine license, triage risk, then package everything into a Compliance Report Card.

→ See [Skill Chains and Workflows](Skill-Chains-and-Workflows) for full end-to-end flows.

---

## Compatibility

All skills work on:

- Claude Code
- Claude Desktop
- Claude CoWork
- Claude web (claude.ai)
- Cursor
- ChatGPT Agents
- Perplexity Compute
- Any agent platform that supports the [Agent Skills](https://agentskills.io) standard

The CSL Search skill additionally supports Perplexity and OpenAI (any agent that can make HTTP requests).

---

## License and Ethos

ExChek Skills are **free to use**. Optional donations support the project. An optional donation prompt appears at the end of each skill run.

ExChek, Inc. Proprietary — see [LICENSE.md](https://github.com/exchekinc/exchekskills/blob/main/LICENSE.md) and [Terms](https://docs.exchek.us/docs/legal/terms).

See [ETHOS.md](https://github.com/exchekinc/exchekskills/blob/main/ETHOS.md) for why ExChek exists and what we stand for.
