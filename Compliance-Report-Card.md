# Compliance Report Card

**Skill name:** `exchek-compliance-report` | **Folder:** `exchek-skill-compliance-report`

Generates a **CARFAX-style customer-facing compliance summary** — a single trust document that aggregates classification, screening, license determination, country risk, and red-flag results with a clear status: **PASS / CONDITIONAL / HOLD**. Designed to be sent to a buyer, distributor, or compliance counterpart. Does not perform classification or screening itself — it aggregates results from other ExChek skills. Free; optional donation.

---

## When to use

- "Compliance report card for this shipment to send to my customer"
- "Export compliance trust document for this order"
- "Generate a CARFAX-style report for my buyer"
- "Bundle all our compliance checks into one customer-facing report"
- "Compliance certificate for this transaction"

---

## Inputs

This skill consumes results from other ExChek skills or user-provided summaries. For each element below, the user provides results or notes "Not assessed" (which triggers HOLD status).

| Element | Source | Required for PASS |
|---------|--------|-------------------|
| Classification | [ECCN Classification](ECCN-Classification) or user-provided | Yes |
| Screening | [CSL Search](CSL-Search) or user-provided | Yes |
| License determination | [License Determination](License-Determination) or user-provided | Yes |
| Country risk level | [Country / Destination Risk](Country-Destination-Risk) or user-provided | Recommended |
| Red-flag assessment | [Red Flag Assessment](Red-Flag-Assessment) or user-provided | Recommended |
| End-use / end-user verification | User-provided | Recommended |

If any required element is missing → **HOLD** (incomplete vetting).

---

## Compliance status logic

| Status | Criteria |
|--------|----------|
| **PASS** | Classification complete, no screening hits, NLR or valid license exception, no red flags, low country risk |
| **CONDITIONAL** | Classification complete but: license required (and obtained or in process), medium country risk, minor red flags resolved, screening hits adjudicated as false positives |
| **HOLD** | Any: unresolved screening hits, unresolved red flags, license required but not obtained, high country risk, incomplete classification, missing required elements |

**Hard rules:**
- Any unresolved CSL/denied-party hit → **HOLD** regardless
- Any unresolved red flag → **HOLD**
- License required but not obtained → **HOLD**
- ITAR items → minimum **CONDITIONAL**
- Missing classification or screening → **HOLD**

---

## Flow

**Step 0 — CUI/Classified check**
Asks whether the work involves CUI or classified material. If yes, routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).

**Step 1 — Report folder and format**
In file-access environments, asks where to save and preferred format.

**Step 2 — Collect transaction and compliance data**
Transaction details (reference number, item, buyer, end user, end use, destination) and all compliance results from prior skill runs or user input.

**Step 3 — Determine compliance status**
Applies the status logic above. Walks through each factor and presents the status and rationale to the user.

**Step 4 — Human-in-the-loop confirmation**
Presents a summary of inputs and the preliminary determination and asks the user to confirm before the final report is built (yes / revise / cancel). The confirmation timestamp is recorded in the report's AI disclosure section. Not skippable.

**Step 5 — Build the report card**
Fills the 12-section template with professional, plain-language customer-facing copy. Produces a .docx (plus the .json sibling).

**Step 6 — Internal version (optional)**
Produces a second document with additional internal detail: red-flag checklist, screening hit details, adjudication notes, analyst name. Named `ExChek-ComplianceReport-INTERNAL-YYYY-MM-DD-ShortName.docx`.

**Step 7 — Push to CRM (optional)**
Can attach or log the report in a HubSpot or Salesforce record.

**Step 8 — Donation (optional)**
ExChek is free; an optional donation is offered at the end (I'll donate now / later / just trying).

---

## Output: Compliance Report Card

Customer-facing document with 12 sections:
1. Report header (PASS/CONDITIONAL/HOLD badge, report number, date, prepared by)
2. Transaction summary (item, buyer, destination, end use — plain language)
3. Compliance status overview (badge + one-paragraph plain-language explanation)
4. Classification check (ECCN, jurisdiction, plain-language meaning)
5. Screening check (denied-party/restricted-party results)
6. License & authorization check (NLR, exception, or license details)
7. Destination risk check (country risk level and context)
8. End-use / end-user verification (status and notes)
9. Red-flag assessment (flags and resolution)
10. Conditions & notes (for CONDITIONAL status)
11. Validity & disclaimer (report validity period, regulatory disclaimer)
12. AI tool disclosure

**File names:**
- Customer version: `ExChek-ComplianceReport-YYYY-MM-DD-ShortName.docx`
- Internal version: `ExChek-ComplianceReport-INTERNAL-YYYY-MM-DD-ShortName.docx`

Each `.docx` ships with a machine-readable **`.json` sibling** (schema v1.0.0) for CRM/SIEM/GRC ingestion. Because this skill aggregates other skills' outputs, the JSON's `source_determinations` field **references** the underlying classify/CSL/license/country-risk/red-flag reports rather than duplicating their content.

---

## Why CARFAX-style?

Like a CARFAX vehicle history report, the Compliance Report Card gives the recipient a structured, easy-to-read summary showing that a transaction has been fully vetted. Instead of accident history and mileage, it shows:
- Classification status
- Denied-party screening results
- License authorization
- Destination risk
- End-use/end-user verification

The customer doesn't need to understand export regulations — they see PASS, CONDITIONAL, or HOLD and the plain-language explanation.

---

## Skills to use with this one

Run these first, then feed results into the Compliance Report Card:

| Skill | Result to feed in |
|-------|------------------|
| [ECCN Classification](ECCN-Classification) | ECCN, jurisdiction, memo date |
| [CSL Search](CSL-Search) | Screening result (no hits / hits with adjudication) |
| [License Determination](License-Determination) | NLR, exception, or license number |
| [Country / Destination Risk](Country-Destination-Risk) | Risk level (Low/Medium/High) |
| [Red Flag Assessment](Red-Flag-Assessment) | Red flags (Yes/No/Conditional) |

→ See [Skill Chains and Workflows](Skill-Chains-and-Workflows) for the full compliance bundle flow.

---

## Notes

- **Not a government certification.** The report card is a compliance summary, not an export license or regulatory certificate. The disclaimer section makes this clear to recipients.
- **Aggregator only.** This skill does not independently verify classification, screening, or license determinations — it presents what was provided.
- **30-day currency caveat.** U.S. export controls change frequently. Every report records the ISO 8601 timestamps at which eCFR and any list data were pulled; determinations older than **30 days** should be re-run before reliance.
- **Retention.** Retain compliance records per your program and 15 CFR § 762.6 as applicable.
