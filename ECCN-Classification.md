# ECCN Classification

**Skill name:** `exchek-classify` | **Folder:** `exchek-skill-classify`

Classify items for U.S. export control under 15 CFR Part 774 (Commerce Control List) and 22 CFR Part 121 (U.S. Munitions List). Applies the Order of Review (Supplement No. 4 to Part 774) and produces a DDTC/DOJ/BIS audit-ready classification memorandum. Classification is done **in-skill** from the CCL (774) and USML (121) data — no `/api/classify` endpoint. Human-in-the-loop confirmation on jurisdiction and ECCN before the report is produced. **No paid API required.** Free; optional donation.

---

## When to use

- "Classify this item for export"
- "What's the ECCN for [product]?"
- "Is this ITAR or EAR?"
- "Export classification memo for [item]"
- "Do we need a license for shipping to [country]?"

If you already have a jurisdiction memo from the [Jurisdiction](Jurisdiction) skill, provide it and the skill proceeds directly to ECCN/USML classification.

---

## Inputs

| Field | Required | Notes |
|-------|----------|-------|
| Item description | Yes | Plain-language description |
| Technical specifications | Yes | Key technical parameters |
| Performance parameters | No | Optional but improves accuracy |
| Valuation | Yes | Unit price |
| Units | Yes | Quantity |
| HTS Code | No | Harmonized Tariff Schedule |
| Schedule B number | No | Optional |
| End user | Yes | Who receives the item |
| End use | Yes | How it will be used |
| Destination country | Yes | Country of ultimate destination |

You can also pull inputs from a CRM (HubSpot, Salesforce) or paste a spec sheet/datasheet.

---

## Flow

**Step 0 — CUI/Classified check**
The skill asks upfront whether the work involves Controlled Unclassified Information (CUI) or classified material. If yes, it stops and routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).

**Step 1 — Report folder and format**
In environments with file access (Claude Code, Claude Desktop, Cursor, CoWork), the skill asks where to save reports and whether you want Word (.docx) or Apple Pages.

**Step 2 — Collect item info**
Gathers the inputs above via questionnaire, CRM pull, or file read (spec sheet).

**Step 3 — Get regulatory data**
Runs the **data-source gate** (`regulatory_source`), then pulls live Part 774 (CCL) and Part 121 (USML) structure via the chosen source — the hosted **ExChek API MCP** (`get_ecfr_part`) or the **local MCP** (`ecfr_get_part`, ecfr.gov primary). Only CFR part numbers and search terms ever transit the hosted API. The local server falls back to the `api.exchek.us` mirror automatically if ecfr.gov is unreachable. See [API Reference](API-Reference).

**Step 4 — Classify**
Applies the Order of Review (Supplement No. 4 to Part 774) using the system prompt and regulatory data, and resolves "specially designed" per the **15 CFR § 772.1 catch-and-release** (paragraph (a) catch → (b)(1)–(6) release). 600 series and 9x515 take precedence; 1A995 is preferred over 1A004 for civilian-use signals. Presents jurisdiction and rationale → asks for confirmation → presents ECCN → asks for approval. Refines until the user explicitly approves.

**Step 5 — Human-in-the-loop confirmation**
Before generating the report, presents a summary of inputs and the preliminary determination(s) and asks the user to confirm (yes / revise / cancel). This confirmation timestamp is recorded in the report's AI disclosure section. It is **in addition to** the separate jurisdiction and ECCN approvals captured in Step 4.

**Step 6 — Build the report**
Fills the 12-section Classification Report template. Produces a .docx with a JSON sibling (or outputs the full report in chat on Claude web).

**Step 7 — Push to CRM (optional)**
Can write the ECCN, jurisdiction, and determination date back to a HubSpot or Salesforce record.

**Step 8 — Suggest donation**
ExChek is free. Offers: donate now / donate later / just trying.

---

## Output: Classification Report

The report has 12 sections, plus a draft-CCATS appendix:
1. Purpose and scope
2. Item description and technical specifications
3. Classification methodology and classifier/AI disclosure
4. Order of review analysis (Steps 1–6)
5. Software and encryption analysis (if applicable)
6. License determination
7. Restricted party and end-use screening
8. Classification conclusion — including a **Determination confidence** rating (High / Medium / Low)
9. AI Tool Usage & Regulatory Currency Disclosure
10. Caveats and limitations
11. Reviewer certification and approval
12. Version control and amendment log
- **Appendix A — Draft CCATS submission** (completed when a CCATS is recommended)

**v3.5.0 memo upgrade.** The Order of Review analysis (Step 5) now runs a structured **15 CFR § 772.1 "specially designed" catch-and-release**: paragraph (a) is the "catch" (prongs (a)(1)–(a)(2)) and paragraphs (b)(1)–(b)(6) are the "release" — an item caught by (a) but released by any (b) prong is *not* "specially designed." Step 5 also adds a **controlling-parameter comparison** table that quotes each control threshold from the CCL text and maps the item's measured specification against it. Section 8 records a **Determination confidence** (High/Medium/Low); where confidence is **Medium or Low** — a contested technical parameter, a non-clear-cut catch-and-release, or genuine ITAR-vs-EAR ambiguity — a **CCATS** request to BIS via SNAP-R (or a DDTC CJ) is recommended before reliance, and **Appendix A** (draft CCATS, pre-staging SNAP-R Block 22(a) recommended classification and Block 24 justification per **15 CFR § 748.3**) is completed.

All report tables render with **visible borders** (v3.5.0). Every .docx is accompanied by a machine-readable **JSON sibling** for downstream CRM/SIEM/GRC ingestion.

**File name:** `ExChek-Report-YYYY-MM-DD-ShortItemName.docx`

---

## Regulatory data sources

Regulatory text is pulled through the **data-source gate** (`regulatory_source`) via one of two MCP servers — you choose at runtime (default: ask):

| Source | How it's reached |
|--------|------------------|
| Local MCP (`exchek`) | Pulls Part 774 / Part 121 from **www.ecfr.gov** (cached locally), with automatic fallback to the `api.exchek.us` mirror if ecfr.gov is unreachable. Needs a local Node runtime. |
| ExChek API MCP (`exchek-api`) | Hosted at **https://api.exchek.us/mcp** — eCFR data, edge-cached at Cloudflare. Works in Claude Cowork. Only CFR part numbers and search terms transit it; never item descriptions, party names, or results. |

Both sources return identical part structure, so the Order-of-Review and citation logic is unchanged. Full-text search within a part is available on either source. In Cowork, the stdio local MCP cannot spawn in-browser, so choose the `api` source.

→ See [API Reference](API-Reference) for endpoint and tool details.

---

## Regulatory references

- 15 CFR Part 774 — Commerce Control List (CCL)
- 22 CFR Part 121 — U.S. Munitions List (USML)
- Supplement No. 4 to Part 774 — Order of Review
- 15 CFR § 772.1 — "Specially designed" (catch/release)
- 15 CFR § 748.3 — Classification requests (CCATS) via SNAP-R
- 15 CFR Part 762 — Recordkeeping

---

## Skills to use with this one

| Next step | Skill |
|-----------|-------|
| Not sure if ITAR or EAR first? | [Jurisdiction](Jurisdiction) — run before classification |
| Screen the end user | [CSL Search](CSL-Search) |
| Determine if a license is needed | [License Determination](License-Determination) |
| Check if it's a deemed export | [Deemed Export](Deemed-Export) |
| Score overall transaction risk | [Risk Triage](Risk-Triage) |
| Bundle all results for the customer | [Compliance Report Card](Compliance-Report-Card) |

→ See [Skill Chains and Workflows](Skill-Chains-and-Workflows) for end-to-end flows.

---

## Notes

- **Human-in-the-loop is required.** The skill will not produce a final report without explicit user approval of the jurisdiction and ECCN.
- **CRM integration.** Supports HubSpot and Salesforce for pulling item data and pushing results.
- **On Claude web.** The skill outputs the full report in chat and instructs you to save it. The .docx converter requires file access.
- **Retention.** Classification memos must be retained per 15 CFR Part 762 (5 years for most EAR records).
- **Advanced-computing / AI controls are volatile — verify the current rule.** The January 2025 "AI Diffusion" Interim Final Rule was rescinded by BIS in May 2025 and never took effect. Advanced-computing ECCNs (e.g., 3A090/4A090, 4E091 AI model weights) and the § 742.6 case-by-case review policy for China/Macau (amended January 2026) keep changing. Confirm the live CCL entry and BIS guidance at the time of analysis.
- **Regulatory drift.** Every determination carries a 30-day regulatory-drift caveat — re-run before reliance if older than 30 days.
