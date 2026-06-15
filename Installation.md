# Installation

ExChek Skills can be installed in three ways. **Plugin install is recommended** — it gives you all 20 skills (16 core + 4 engine) and both MCP servers in one step and makes updates easy.

The plugin works in **Claude Cowork**, Claude Code, Claude Desktop/web, and Cursor — and any other AI agent that supports the [Agent Skills](https://agentskills.io) standard, with or without file access.

---

## Option 1: Plugin install (recommended)

```
/plugin marketplace add exchekinc/exchekskills
/plugin install exchekskills@exchek
```

All 20 skills are available immediately. Start with the orchestrator or invoke any skill by name:

- "/exchek" — the [Orchestrator](Orchestrator) hub routes and tracks your work
- "Classify this item for export"
- "Search the CSL for [name]"
- "License determination for ECCN 5A992 to Germany"

On first run, the [Setup](Setup) wizard confirms your company profile, report defaults, regulatory data source, and edition (free or Enterprise); the [Onboarding](Onboarding) skill walks you through a hands-on first hour.

To update:

```
/plugin update exchekskills
```

---

## Option 2: Install individual skills

Clone the repo and copy the skill(s) you want into your agent's skills directory:

```bash
git clone https://github.com/exchekinc/exchekskills.git
cp -r exchekskills/skills/exchek-skill ~/.claude/skills/exchek-skill
```

Replace `exchek-skill` with any skill folder name. Restart your agent or run `claude skills list` to pick up new skills.

**Available skill folders:**

| Folder | Skill |
|--------|-------|
| `exchek-orchestrator` | Orchestrator (`/exchek` hub) |
| `exchek-setup` | Setup (first-run wizard) |
| `exchek-onboarding` | Onboarding |
| `exchek-analytics` | Analytics |
| `exchek-skill` | ECCN Classification |
| `exchek-skill-csl` | CSL Search |
| `exchek-skill-license` | License Determination |
| `exchek-skill-jurisdiction` | Jurisdiction (ITAR vs EAR) |
| `exchek-skill-encryption` | Encryption (ENC / 5x992) |
| `exchek-skill-country-risk` | Country / Destination Risk |
| `exchek-skill-risk-triage` | Risk Triage |
| `exchek-skill-red-flag-assessment` | Red Flag Assessment |
| `exchek-skill-deemed-export` | Deemed Export |
| `exchek-skill-export-docs` | Export Documentation |
| `exchek-skill-ecp` | ECP / Policy & Training |
| `exchek-skill-audit-lookback` | Audit / Lookback |
| `exchek-skill-compliance-report` | Compliance Report Card |
| `exchek-skill-partner-compliance` | Partner / Distributor Compliance |
| `exchek-skill-recordkeeping` | Recordkeeping |
| `exchek-skill-docx` | Document Converter |

---

## Option 3: Install all skills at once

```bash
git clone https://github.com/exchekinc/exchekskills.git
cp -r exchekskills/skills/* ~/.claude/skills/
```

Restart your agent or run `claude skills list`.

---

## Keeping skills current

### Plugin users

```
/plugin update exchekskills
```

### Manual install users

```bash
cd /path/to/exchekskills && git pull
cp -r skills/* ~/.claude/skills/
```

---

## Free and Enterprise editions

The plugin installs the same way for everyone; the `edition` setting (`ask` / `free` / `enterprise`) picks which experience you get, and the [Setup](Setup) wizard sets it on first run (recorded in `.exchek/config.json`).

- **Free** — the entire compliance core: all 20 skills, both MCP servers, CSL screening, the audit log, and the local audit-ready Word report. No API key, no account, and no mid-flow Enterprise asks.
- **Enterprise** — adds the $1 **Official Classification Memorandum** PDF and dashboard sync to **https://app.exchek.us** (both on by default in this edition). The free local Word report is always available; the Enterprise PDF is purely an option on top.

→ See [Enterprise](Enterprise) for the PDF, prepaid credits, and the dashboard.

---

## CSL Search: API key setup

The [CSL Search](CSL-Search) skill requires a **free API key** from Trade.gov. All other skills require no API key.

1. Go to [developer.trade.gov](https://developer.trade.gov)
2. Sign in and subscribe to **Data Services Platform APIs**
3. Copy your API key from your Profile
4. When the CSL skill asks for your key, provide it (or set the `TRADE_GOV_API_KEY` environment variable)

The key is never stored in the skill.

---

## Regulatory data source: two MCP servers

The plugin install ships **two MCP servers**, and a one-time gate lets you choose between them per session:

- **Local `exchek` (stdio, local-first)** — pulls live CFR text direct from www.ecfr.gov (with api.exchek.us as an automatic fallback) and caches it on your machine. It also provides the local-only capabilities: Trade.gov CSL screening, input sanitization, the CUI gate, the HMAC-chained audit log, and the Word `.docx` converter. Runs only where a local Node runtime exists (Claude Code / desktop).
- **Hosted `exchek-api` (HTTP, https://api.exchek.us/mcp)** — eCFR lookups plus skill retrieval (`list_skills` / `get_skill` / `get_skill_bundle`). No auth, no PII. Works in Claude Cowork, where the stdio server cannot spawn.

The `regulatory_source` setting controls which is used:

- `ask` (default) — a one-time, per-session gate lets you choose (ExChek API recommended)
- `local` — always use the local MCP
- `api` — always use the hosted ExChek API MCP

Only CFR part numbers and search terms ever transit the hosted API — never item descriptions, party names, or results. Screening, sanitization, audit logging, and report generation always run locally regardless of this setting. See [API Reference](API-Reference) for endpoint details.

---

## Running in Claude Cowork

In Claude Cowork (browser), the local `exchek` stdio MCP can't spawn, so choose the hosted data source (`regulatory_source: api`). Plugin hooks degrade gracefully. The local-only capabilities — CSL screening, the audit log, and Word `.docx` generation — require Claude Code or a desktop runtime.

---

## CUI and classified information

If any work involves **Controlled Unclassified Information (CUI)** or **classified information**, do not use cloud-hosted agents. Every ExChek skill checks for this at the start and routes you to on-prem guidance if needed.

→ See [CUI and Classified Information](CUI-and-Classified-Information) for full on-prem setup instructions.

---

## Document Converter dependency

Several skills produce Word (.docx) output using the ExChek Document Converter. If you install skills individually, also install `exchek-skill-docx`:

```bash
cp -r exchekskills/skills/exchek-skill-docx ~/.claude/skills/exchek-skill-docx
```

The converter requires Node.js. Run once from your workspace root to install its dependencies:

```bash
npm install --prefix exchek-skill-docx/scripts
```

If the Document Converter is unavailable, skills fall back to outputting the full report in chat.

→ See [Document Converter](Document-Converter) for details.
