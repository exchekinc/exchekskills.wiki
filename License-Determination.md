# License Determination

**Skill name:** `exchek-license` | **Folder:** `exchek-skill-license`

Determines whether a **license is required** or a **license exception** may be used for an export or reexport under the EAR. Given an ECCN, destination country, and end user/end use, the skill applies the Commerce Country Chart (15 CFR Part 738) and evaluates license exceptions (Part 740), then produces a short, audit-ready **license determination memo**. **No paid API required.** Free.

---

## When to use

- "Do we need a license to ship this to [country]?"
- "Can we use LVS for this export?"
- "License determination for ECCN 5A992 to Germany"
- "Walk me through license exceptions for this item"
- "Which exception applies — GBS, TMP, or TSR?"

---

## Inputs

| Field | Required | Notes |
|-------|----------|-------|
| Item summary / product name | Yes | Brief description |
| ECCN | Yes | Or EAR99 if already determined |
| Destination country | Yes | Ultimate destination |
| End user | Yes | Who receives it |
| End use | Yes | How it will be used |
| Value / quantity | No | Required for LVS exception analysis |

The user may provide an ECCN from a prior [ECCN Classification](ECCN-Classification) run — the skill accepts it directly.

---

## Flow

**Step 0 — CUI/Classified check**
Asks whether the work involves CUI or classified material. If yes, routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).

**Step 1 — Report folder and format**
In file-access environments, asks where to save memos and preferred format (.docx or .pages).

**Step 2 — Collect inputs**
Gathers ECCN, destination, end user, end use, and optional value/quantity.

**Step 3 — Get regulatory data**
Runs the **data-source gate** (`regulatory_source`), then pulls Part 774 (reasons for control), Part 738 (Commerce Country Chart), and Part 740 (License Exceptions) via the chosen source — the hosted **ExChek API MCP** (`get_ecfr_part`) or the **local MCP** (`ecfr_get_part`, ecfr.gov primary). Only CFR part numbers and search terms transit the hosted API. The local server falls back to the `api.exchek.us` mirror automatically if ecfr.gov is unreachable. See [API Reference](API-Reference).

**Step 4 — Determine license requirement**
Applies Country Chart for the destination country; lists reasons for control for the ECCN; evaluates license exceptions under § 740.2 and each exception's specific conditions. Concludes with one of:
- **NLR** (No License Required)
- **License Exception** (with citation — e.g., LVS § 740.3, GBS § 740.4, ENC § 740.17)
- **License Required** (formal BIS license)

**Step 5 — Human-in-the-loop confirmation**
Before generating the memo, presents a summary of inputs and the preliminary determination and asks the user to confirm (yes / revise / cancel). The confirmation timestamp is recorded in the memo's AI disclosure section.

**Step 6 — Build the memo**
Fills the license determination memo template (11 sections) and produces a .docx with a JSON sibling.

**Step 7 — Wrap up**
Offers the logical next ExChek step (drafting the export docs). After the final confirmation, the skill can also **mirror this pipeline stage to the app.exchek.us dashboard** — see [Dashboard sync](#dashboard-sync-enterprise-opt-in) below. The free flow is complete on its own.

---

## Output: License Determination Memo

The memo has 11 sections:
1. Purpose and scope
2. Transaction summary
3. Five determinative facts analysis (Classification, Destination, End-user, End-use, Conduct)
4. Commerce Country Chart analysis
5. General Prohibitions 4–10 review
6. Authorization path determination (NLR / License Exception / Formal license)
7. SNAP-R application support package (if formal license needed)
8. Destination Control Statement
9. AI Tool Usage & Regulatory Currency Disclosure
10. Recordkeeping checklist
11. Certification and final authorization

**File name:** `ExChek-License-YYYY-MM-DD-ShortName.docx`

---

## Common license exceptions

| Exception | Citation | When it applies |
|-----------|----------|-----------------|
| LVS | § 740.3 | Low value shipments below value thresholds |
| GBS | § 740.4 | Certain NS-controlled items to Country Group B countries |
| TMP | § 740.9 | Temporary exports and reexports |
| RPL | § 740.10 | Servicing and replacement parts |
| CIV | § 740.5 | Civil end uses in certain countries |
| TSR | § 740.6 | Technology and software under restriction |
| ENC | § 740.17 | Encryption items (see [Encryption](Encryption)) |
| STA | § 740.20 | Strategic Trade Authorization |

---

## Regulatory references

- 15 CFR Part 738 — Commerce Country Chart
- 15 CFR Part 740 — License Exceptions
- 15 CFR Part 742 — CCL-based controls
- 15 CFR Part 744 — End-use and end-user controls
- 15 CFR Part 746 — Embargoes and special controls
- 15 CFR Part 762 — Recordkeeping

---

## Skills to use with this one

| Step | Skill |
|------|-------|
| Don't have an ECCN yet? | [ECCN Classification](ECCN-Classification) |
| Screen the end user first | [CSL Search](CSL-Search) |
| Encryption item (5A992/5A002)? | [Encryption](Encryption) |
| Prepare export documents | [Export Documentation](Export-Documentation) |
| Score overall transaction risk | [Risk Triage](Risk-Triage) |

→ See [Skill Chains and Workflows](Skill-Chains-and-Workflows) for end-to-end flows.

---

## Dashboard sync (Enterprise, opt-in)

This skill can **mirror its pipeline stage to the Transactions page at app.exchek.us** — recording `license` with the determination (`NLR`, the exception symbol, or `license required`) via `record_compliance_event`. Sync is **metadata-only** (stage/status only — never item or party details, file contents, or analysis) and runs only under three gates: the **Step 0 CUI gate** (flagged → prohibited, never asked), an **authenticated ExChek API connection** (none → skipped silently, no upsell for free users), and your **consent** (the `transaction_sync` setting; default asks once, folded into the opening questions). Recording is fire-and-forget — a failure leaves your local audit log complete. See [Enterprise](Enterprise).

---

## Notes

- **EAR only.** This skill covers the Export Administration Regulations. ITAR license determinations require separate DDTC analysis.
- **Formal license applications.** If a formal BIS license is required, the memo includes a SNAP-R application support package section.
- **Regulatory drift.** Determinations carry a 30-day regulatory-drift caveat — re-run before reliance if older than 30 days.
- **Retention.** License determination memos should be retained per 15 CFR Part 762.
