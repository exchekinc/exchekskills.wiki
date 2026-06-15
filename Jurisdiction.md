# Jurisdiction (ITAR vs EAR)

**Skill name:** `exchek-jurisdiction` | **Folder:** `exchek-skill-jurisdiction`

Guides users through a **jurisdiction-only** analysis to answer "is it ITAR or EAR?" via a four-step questionnaire. Produces a short, audit-ready **jurisdiction memo** with recommended next steps (DDTC vs. BIS). Does **not** assign an ECCN or USML category — use [ECCN Classification](ECCN-Classification) after. Free.

---

## When to use

- "Is this ITAR or EAR?"
- "Jurisdiction check for this item before I classify"
- "Do we need to go to DDTC or BIS?"
- "ITAR vs EAR questionnaire for [product]"

Run this skill **before** ECCN Classification when you're unsure whether an item belongs to the Department of State (ITAR/USML) or Department of Commerce (EAR/CCL).

---

## Inputs (gathered via questionnaire)

- Item description / type (hardware, software, technology, data)
- Intended use (military vs. civilian)
- Whether designed for military use or for a USML item
- Other agency jurisdiction (NRC, DOE, etc.)
- Origin (U.S. vs. foreign)
- Any known USML categories to review

Accepts pasted text or references to prior documents.

---

## Flow

**Step 0 — CUI/Classified check**
Asks whether the work involves CUI or classified material. If yes, routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).

**Step 1 — Report folder and format**
In file-access environments, asks where to save the memo and preferred format (.docx or .pages).

**Step 2 — Collect inputs via questionnaire**
Walks through four steps:
1. **Other agency?** — Is the item subject to NRC, DOE, or other agency jurisdiction (not Commerce or State)?
2. **On the USML?** — Does the item appear in 22 CFR Part 121?
3. **Specially designed?** — Is it specially designed for a defense article per 22 CFR § 121(d)?
4. **Subject to the EAR?** — Does it meet 15 CFR § 734.3 criteria?

**Step 3 — Apply jurisdiction logic**

| Result | Recommendation |
|--------|---------------|
| Other agency | Route to that agency's regulations |
| On USML or specially designed | **ITAR** — contact DDTC |
| Subject to EAR | **EAR** — proceed with BIS/ExChek classification |
| Unclear | **Uncertain** — recommend Commodity Jurisdiction (CJ) request per 22 CFR § 120.4 |

**Step 4 — Build the memo**
Fills the Jurisdiction Determination Memo template and produces a .docx.

**Step 5 — Next steps**
Recommends the next skill based on the result:
- **EAR** → run [ECCN Classification](ECCN-Classification)
- **ITAR** → contact DDTC or classify under USML
- **Uncertain** → submit CJ request per 22 CFR § 120.4 before exporting

After the final confirmation, the skill can also **mirror this pipeline stage to the app.exchek.us dashboard** — see [Dashboard sync](#dashboard-sync-enterprise-opt-in) below.

---

## Output: Jurisdiction Determination Memo

Sections:
1. Document header
2. Questionnaire summary
3. Recommended jurisdiction
4. Rationale (citing 15 CFR 734.3, 22 CFR 120.4, 121(b), 121(d), and Supplement No. 3 to 15 CFR Part 730 as applicable)
5. Next steps
6. AI Tool Usage & Regulatory Currency Disclosure
7. Retention and disclaimer

**File name:** `ExChek-Jurisdiction-YYYY-MM-DD-ShortName.docx`

Every .docx is accompanied by a machine-readable **JSON sibling** for downstream CRM/SIEM/GRC ingestion.

---

## Regulatory references

- 22 CFR Part 120 — ITAR definitions, including § 120.4 (Commodity Jurisdiction)
- 22 CFR Part 121 — U.S. Munitions List (USML)
- 22 CFR § 121(b) — USML categories
- 22 CFR § 121(d) — "Specially designed" for defense articles
- 15 CFR § 734.3 — Items subject to the EAR
- Supplement No. 3 to 15 CFR Part 730 — Items not subject to the EAR

---

## When to submit a CJ request

If the questionnaire result is **Uncertain**, do not export until jurisdiction is resolved. Submit a Commodity Jurisdiction request to DDTC per 22 CFR § 120.4. The memo will note this recommendation and provide the regulatory citation.

---

## Skills to use with this one

| Next step | Skill |
|-----------|-------|
| After jurisdiction → classify the item | [ECCN Classification](ECCN-Classification) |
| Encryption item? | [Encryption](Encryption) |

→ See [Skill Chains and Workflows](Skill-Chains-and-Workflows) for end-to-end flows.

---

## Dashboard sync (Enterprise, opt-in)

This skill can **mirror its pipeline stage to the Transactions page at app.exchek.us** — recording `jurisdiction` with the result (`EAR` or `ITAR`) via `record_compliance_event`. Sync is **metadata-only** (stage/status only — never item or party details, file contents, or analysis) and runs only under three gates: the **Step 0 CUI gate** (flagged → prohibited, never asked), an **authenticated ExChek API connection** (none → skipped silently, no upsell for free users), and your **consent** (the `transaction_sync` setting; default asks once, folded into the opening questions). Recording is fire-and-forget — a failure leaves your local audit log complete. See [Enterprise](Enterprise).

---

## Notes

- **Jurisdiction only.** This skill does not determine ECCN or USML category. It answers "which agency?" only.
- **Uncertain results.** When facts are ambiguous, the skill errs toward recommending a CJ request rather than guessing.
- **Human-in-the-loop.** The skill captures explicit user approval of the recommended jurisdiction and a final confirmation of inputs before generating the memo.
- **Regulatory drift.** Determinations carry a 30-day regulatory-drift caveat — re-run before reliance if older than 30 days.
- **Retention.** Jurisdiction memos should be retained per 15 CFR § 762.6 as applicable to your program.
