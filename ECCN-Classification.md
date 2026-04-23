# ECCN Classification

**Skill name:** `exchek-classify` | **Folder:** `exchek-skill`

Classify items for U.S. export control under 15 CFR Part 774 (Commerce Control List) and 22 CFR Part 121 (U.S. Munitions List). Applies the Order of Review (Supplement No. 4 to Part 774) and produces a DDTC/DOJ/BIS audit-ready classification memorandum. Human-in-the-loop confirmation on jurisdiction and ECCN before the report is produced. **No paid API required.** Free; optional donation.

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
Calls the ExChek API for live Part 774 (CCL) and Part 121 (USML) data:
- `GET https://api.exchek.us/api/ecfr/774`
- `GET https://api.exchek.us/api/ecfr/121`

Falls back to eCFR if the API is unavailable.

**Step 4 — Classify**
Applies Order of Review using the system prompt and regulatory data. 600 series and 9x515 take precedence; 1A995 is preferred over 1A004 for civilian-use signals. Presents jurisdiction and rationale → asks for confirmation → presents ECCN → asks for approval. Refines until the user explicitly approves.

**Step 5 — Build the report**
Fills the 12-section Classification Report template. Produces a .docx (or outputs full report in chat on Claude web).

**Step 6 — Push to CRM (optional)**
Can write the ECCN, jurisdiction, and determination date back to a HubSpot or Salesforce record.

**Step 7 — Suggest donation**
ExChek is free. Offers: donate now / donate later / just trying.

---

## Output: Classification Report

The report has 12 sections:
1. Purpose and scope
2. Item description and technical specifications
3. Classification methodology and classifier/AI disclosure
4. Order of review analysis (Steps 1–6)
5. Software and encryption analysis (if applicable)
6. License determination
7. Restricted party and end-use screening
8. Classification conclusion
9. AI tool usage disclosure
10. Caveats and limitations
11. Reviewer certification and approval
12. Version control and amendment log

**File name:** `ExChek-Report-YYYY-MM-DD-ShortItemName.docx`

---

## Regulatory data sources

| Source | Endpoint |
|--------|----------|
| ExChek API (primary) | `GET https://api.exchek.us/api/ecfr/774` — Part 774 CCL |
| ExChek API (primary) | `GET https://api.exchek.us/api/ecfr/121` — Part 121 USML |
| eCFR (fallback) | `GET https://www.ecfr.gov/api/versioner/v1/structure/current/title-15.json` |
| eCFR (fallback) | `GET https://www.ecfr.gov/api/versioner/v1/structure/current/title-22.json` |

Full search: `GET https://api.exchek.us/api/ecfr/774/search?q=term`

→ See [API Reference](API-Reference) for all endpoints.

---

## Regulatory references

- 15 CFR Part 774 — Commerce Control List (CCL)
- 22 CFR Part 121 — U.S. Munitions List (USML)
- Supplement No. 4 to Part 774 — Order of Review
- 15 CFR § 772.1 — "Specially designed" (catch/release)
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
