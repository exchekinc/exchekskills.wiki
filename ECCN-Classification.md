# ECCN Classification

**Skill name:** `exchek-classify` | **Folder:** `exchek-skill-classify`

Classify items for U.S. export control under 15 CFR Part 774 (Commerce Control List) and 22 CFR Part 121 (U.S. Munitions List). Applies the Order of Review (Supplement No. 4 to Part 774) and produces a DDTC/DOJ/BIS audit-ready classification memorandum. Classification is done **in-skill** from the CCL (774) and USML (121) data — no `/api/classify` endpoint. Human-in-the-loop confirmation on jurisdiction and ECCN before the report is produced. The full analysis and the local Word report are **free**; an official branded PDF memorandum is available as a paid option ([Enterprise](Enterprise)).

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

**Step 1 — Deliverable, report folder, and format**
In the same opening question set, the skill asks which deliverable you want:
- **Option 1 — Free Word report (default)** — the audit-ready .docx built locally from the bundled template; everything stays on your machine.
- **Option 2 — Official ExChek PDF, $1 per report ([Enterprise](Enterprise))** — the branded ~28-page classification memorandum rendered by the ExChek API. Requires an ExChek Enterprise account; you can buy prepaid report credits ($1 each, one-time) at app.exchek.us and connect mid-flow. The choice is only executed at report time (Step 6), so classification proceeds either way. Not offered if the Step 0 gate flagged CUI/classified — that is a cloud render.

In environments with file access (Claude Code, Claude Desktop, Cursor, CoWork), the skill also asks where to save reports and whether you want Word (.docx) or Apple Pages. (Dashboard sync, when applicable, is offered here too — see [Dashboard sync](#dashboard-sync-enterprise-opt-in) below.)

**Step 2 — Collect item info**
**Prior-determination check (Enterprise, when credentials exist):** before collecting full specs, the skill calls `get_prior_classification` with a generic label for the item. If a match comes back and is not stale, it shows it ("You classified *thermal imaging module* as **6A003** on 2026-05-02") and offers to reuse it — classified once, reused — skipping straight to the report (still running the Step 5 human confirmation). If the entry is stale (>30 days) it recommends re-verifying, optionally pulling `get_rule_changes` filtered by that ECCN to show whether anything actually changed. No credentials → the check is skipped silently. Then gathers the inputs above via questionnaire, CRM pull, or file read (spec sheet).

**Step 3 — Get regulatory data**
Runs the **data-source gate** (`regulatory_source`), then pulls live Part 774 (CCL) and Part 121 (USML) structure via the chosen source — the hosted **ExChek API MCP** (`get_ecfr_part`) or the **local MCP** (`ecfr_get_part`, ecfr.gov primary). Only CFR part numbers and search terms ever transit the hosted API. The local server falls back to the `api.exchek.us` mirror automatically if ecfr.gov is unreachable. See [API Reference](API-Reference).

**Team notes (Enterprise, when credentials exist):** the skill also calls `get_regulatory_notes` filtered by the candidate ECCNs or parts — notes your own compliance team pinned to citations (e.g. "treat our laser modules under 6A005 Note 3, confirmed with counsel"). Applicable notes are cited in the analysis as organizational guidance (context from your team, not law). No credentials → skipped silently.

**Step 4 — Classify**
Applies the Order of Review (Supplement No. 4 to Part 774) using the system prompt and regulatory data, and resolves "specially designed" per the **15 CFR § 772.1 catch-and-release** (paragraph (a) catch → (b)(1)–(6) release). 600 series and 9x515 take precedence; 1A995 is preferred over 1A004 for civilian-use signals. Presents jurisdiction and rationale → asks for confirmation → presents ECCN → asks for approval. Refines until the user explicitly approves.

**Step 5 — Human-in-the-loop confirmation**
Before generating the report, presents a summary of inputs and the preliminary determination(s) and asks the user to confirm (yes / revise / cancel). This confirmation timestamp is recorded in the report's AI disclosure section. It is **in addition to** the separate jurisdiction and ECCN approvals captured in Step 4.

**Step 6 — Build the report**
Uses the deliverable chosen in Step 1. For **Option 1 (free)**, fills the 12-section Classification Report template and produces a .docx with a JSON sibling (or outputs the full report in chat on Claude web). For **Option 2 (Enterprise PDF)**, follows the **draft → review → finalize** flow below instead. When dashboard sync is on, records the approved milestones and — with the same consent — saves the determination to the **Products registry** (`record_product_classification`: generic label + ECCN, upserted by label, so future sessions find it via `get_prior_classification` instead of re-deriving it).

**Step 7 — Push to CRM (optional)**
Can write the ECCN, jurisdiction, and determination date back to a HubSpot or Salesforce record.

**Step 8 — Wrap up**
Offers the logical next ExChek step (screening, license determination). The free flow is complete on its own.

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

## Official Classification PDF (Option 2 — Enterprise, $1 per report)

The free local Word report (Option 1) is always the default. As an alternative at report time, **ExChek Enterprise** renders the **official branded classification memorandum**: a ~28-page PDF with native page numbering, document-control block, executive summary, full Order-of-Review analysis, screening tables, and signature page — the same document an enterprise compliance program (or a regulator) expects to see. It is the same analysis the free flow produces, rendered as a finished document. See [Enterprise](Enterprise).

- **Credentials first.** Resolution order: the `https://api.exchek.us/mcp/pro` OAuth connector (preferred on claude.ai/Claude Desktop), the plugin `enterprise_api_key` setting, `EXCHEK_API_KEY`, or a pasted key (never on claude.ai/Desktop — use the connector). No account → sign in and buy credits at app.exchek.us ($1 per report). Nothing is fetched or built without valid credentials.
- **Draft → review → finalize.** Watermarked draft previews are **free and unlimited** (consume no credit, never stored); only the final clean render charges **1 credit ($1)**. The skill renders a draft, reviews it with you, applies corrections, and re-renders drafts freely — it never finalizes a memo you have not reviewed as a draft.
- **Link-only delivery.** On claude.ai/Claude Desktop you click the one-hour download link; on Claude Code/Cursor the skill fetches the link and saves the file. The PDF is never attached to the MCP response. Rendering is stateless — variables in, PDF out, nothing stored.
- **CUI gate.** Option 2 sends memo variables to api.exchek.us for rendering, so it must never be used for CUI, classified, or § 126.18-restricted matter — Option 1 is the air-gapped path for those memos.

---

## Dashboard sync (Enterprise, opt-in)

When an authenticated ExChek API connection exists, the skill can mirror this transaction's pipeline stage to your **Transactions** page at app.exchek.us via `record_compliance_event`. Sync is **metadata-only** — stage/status and a generic item label + ECCN, never item specifications, party details, file contents, or analysis text — and runs only under three gates: the **Step 0 CUI gate** (flagged → prohibited, never asked), an **authenticated connection** (none → skipped silently, no upsell), and your **consent** (the `transaction_sync` setting; default asks once, folded into the opening questions). With consent, the skill records `jurisdiction` and `classify` milestones as you approve them, plus any `screen` event, so the dashboard's needs-attention queue can flag stale screens and classifications.

The same consent feeds the **Products registry** (confirmed determinations saved as generic label + ECCN, reused via `get_prior_classification` — see Step 2) and the **Regulatory Radar**: `get_rule_changes` (free, no auth) returns recent BIS/DDTC/OFAC rulemaking, optionally filtered by ECCN, so a prior determination can be re-verified rule-aware before you re-rely on it. Recording is fire-and-forget — a sync failure changes nothing about the analysis or your local audit log.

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
