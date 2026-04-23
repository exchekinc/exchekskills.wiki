# Red Flag Assessment

**Skill name:** `exchek-red-flag-assessment` | **Folder:** `exchek-skill-red-flag-assessment`

Runs the **BIS "Know Your Customer" red-flag checklist** (Supplement No. 3 to 15 CFR Part 732) for a given party or transaction. Produces an auditable **red-flag assessment note** with a No / Yes / Conditional result and escalation recommendation. Complements screening and risk triage with a dedicated end-use/end-user review. Does not classify or screen. Free; optional donation.

---

## When to use

- "Run a red flag assessment for this customer"
- "Know Your Customer checklist for this deal"
- "End-use red flag assessment for [party]"
- "Do we have any red flags for this transaction?"
- "Dedicated end-user review before we commit"

---

## Inputs

| Field | Required | Notes |
|-------|----------|-------|
| Party / counterparty | Yes | Name, role (buyer, distributor, agent), country |
| Transaction context | Yes | Item, destination, stated end use/end user |
| Payment / delivery facts | Recommended | Cash payment, unusual routing, etc. |
| Business history | Recommended | New relationship, unusual order quantities, etc. |
| Ownership / KYC facts | Recommended | Shell company indicators, ownership opacity |
| Prior CSL / classification refs | No | "Use my last CSL report and classification memo" |

When the user has not provided enough detail, the skill prompts step-by-step for each red-flag area.

---

## BIS red-flag checklist (Supplement No. 3 to Part 732)

The BIS KYC red-flag indicators include (non-exhaustive):

| Red flag | Example |
|----------|---------|
| Payment / financing | Cash payment for high-value items, unwillingness to use normal financing |
| Shipping routing | Shipping destination differs from buyer location or billing address |
| End-use evasion | Customer avoids end-use questions, vague about application |
| Unusual order | Quantities inconsistent with stated use, orders with no apparent business rationale |
| Customer knowledge | Customer unfamiliar with the product's basic function |
| Diversion risk | Goods route through high-risk transit points |
| Reluctance to provide information | Refuses to identify end user or end use |
| Prior violations | Known history of EAR violations |

For each indicator the skill sets **Present?** (Yes / No / Conditional) and captures notes.

---

## Flow

**Step 0 — CUI/Classified check**
Asks whether the work involves CUI or classified material. If yes, routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).

**Step 1 — Report folder and format**
In file-access environments, asks where to save the assessment note and preferred format.

**Step 2 — Collect inputs**
Gathers party, transaction context, and facts needed for the checklist. Prompts step-by-step when details are missing.

**Step 3 — Run checklist**
For each BIS red flag, sets Present? (Yes / No / Conditional) with notes from the user's inputs.

**Step 4 — Overall assessment**

| Result | Meaning |
|--------|---------|
| **No red flags** | Proceed; document the assessment |
| **Red flags present** | Investigate further or escalate |
| **Conditional** | One or more flags present but explained; note conditions |

**Step 5 — Build and save the note**
Fills the Red Flag Assessment Note template (7 sections) and produces a .docx.

---

## Output: Red Flag Assessment Note

Sections:
1. Document header
2. Party and transaction summary
3. Red flag checklist (each BIS indicator with Present? and Notes)
4. Overall assessment and rationale
5. Escalation recommendation
6. AI tool disclosure
7. Retention and certification

**File name:** `ExChek-RedFlagAssessment-YYYY-MM-DD-ShortName.docx`

---

## Regulatory references

- 15 CFR Part 732, Supplement No. 3 — BIS "Know Your Customer" guidance and red-flag indicators
- 15 CFR Part 762 — Recordkeeping

---

## Skills to use with this one

| Step | Skill |
|------|-------|
| Screen the party on federal lists | [CSL Search](CSL-Search) |
| Score overall transaction risk | [Risk Triage](Risk-Triage) |
| Full transaction compliance bundle | [Compliance Report Card](Compliance-Report-Card) |

→ See [Skill Chains and Workflows](Skill-Chains-and-Workflows) for the full transaction review flow.

---

## Notes

- **Complement to screening.** CSL Search tells you if a party is on a federal list. Red Flag Assessment tells you if the transaction behavior raises concerns even if they're not listed.
- **Escalation is not automatic.** The skill recommends whether to escalate; the final decision rests with the Export Compliance Officer or legal counsel.
- **Retention.** Assessment records should be retained per your program and 15 CFR § 762.6 as applicable.
