# Red Flag Assessment

**Skill name:** `exchek-red-flag-assessment` | **Folder:** `exchek-skill-red-flag-assessment`

Runs the **BIS "Know Your Customer" red-flag checklist** (Supplement No. 3 to 15 CFR Part 732) for a given party or transaction. Produces an auditable **red-flag assessment note** with a No / Yes / Conditional result and escalation recommendation. Complements screening and risk triage with a dedicated end-use/end-user review. Does not classify or screen. Free.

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

BIS has expanded Supplement No. 3 substantially, driven by the advanced-computing / semiconductor / Entity List rulemakings of 2022–2025 (the list ran to **roughly 29 enumerated red flags as of late 2025**, up from the older short list). Because the Supplement is amended often, the skill does **not** rely on a frozen count or date: it **pulls the live text at runtime** and reconciles it against a curated, plain-English, grouped version of the flags. The flags are grouped:

**Group A — General diversion indicators (Supp. 3 §§ 1–12).** Applies to **every** transaction. Examples:
- Reluctant to offer end-use information; evasive about domestic use vs. export vs. reexport (§§ 1, 12)
- Product capabilities don't fit the buyer's line of business or the destination's technical level (§§ 2, 3)
- Little or no business background; unfamiliar with the product's performance yet still wants it (§§ 4, 6)
- Cash for an expensive item when terms call for financing (§5)
- Declines routine installation, training, or maintenance (§7)
- Vague delivery dates or out-of-the-way destinations; a freight forwarder listed as final destination; abnormal shipping route; packaging inconsistent with the stated method/destination (§§ 8–11)

**Group B — Hardware, semiconductor, computing & destination diversion (Supp. 3 §§ 13–23).** Applies when you make or handle controlled hardware, semiconductors, computing items, or 9x515 / "600 series" items. Examples: 9x515/"600 series" "parts"/"components" in quantities inconsistent with known end items, or facts suggesting reexport to a Country Group D:5 destination; "advanced-node IC" production indicators (marketing, technology mismatch, § 744.23 knowledge, FDP thresholds); uncertain ultimate owner/user; license-history uncertainty or servicing of an item altered for a more advanced end use.

**Group C — Entity List, FDP, AI weights & ownership (Supp. 3 §§ 24–29).** Applies when the customer has an Entity List / FDP / ownership dimension. Examples: management or assumed-operations overlap with an Entity List entity (§§ 24–25); Entity List FDP (Footnote 5) / SME FDP product scope (§26); end user physically connected to an advanced-node IC fab (§27); IaaS/compute to train an AI model with ECCN 4E091 weights for an entity HQ'd outside the Supp. 5 to Part 740(a) destinations (§28); **known ownership by an Entity List / MEU-List party (§29)** — which carries an **affirmative duty to determine the ownership percentage and obtain a license if required** (see the 50% Affiliates Rule below).

For each applicable flag the skill sets **Present?** (Yes / No / Conditional) with notes. Groups B and C are noted as non-applicable when the transaction has no hardware/semiconductor/computing/Entity-List dimension, rather than scoring each flag item-by-item.

---

## The BIS "50% Affiliates Rule" (§29 companion)

Red flag §29 (ownership by a listed party) now sits alongside the BIS **Affiliates Rule**:

- **What it is:** On **2025-09-30** BIS adopted an OFAC-style rule under which any entity **≥ 50% owned, individually or in the aggregate, by one or more Entity List or MEU-List parties** is itself subject to the same restrictions — even if not separately listed.
- **Current status:** **Suspended** by BIS from **2025-11-10 through 2026-11-09**. During the suspension the automatic 50% attribution is paused, **but the §29 affirmative duty to determine ownership and the diligence expectation remain in force**, and the Entity List overlap flags (§§ 24–25) still apply.
- **How to apply:** When you find any listed-party ownership, determine the aggregate percentage. If it reaches 50%, treat the affiliate as restricted (noting the suspension window). If ownership cannot be determined, treat it as Yes/Conditional and escalate. This is screening/ownership guidance, not legal advice — recommend counsel for borderline ownership.

---

## Flow

**Step 0 — CUI/Classified check**
Asks whether the work involves CUI or classified material. If yes, routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).

**Step 1 — Report folder and format**
In file-access environments, asks where to save the assessment note and preferred format.

**Step 2 — Refresh the current red-flag list**
Pulls the authoritative current text of Supplement No. 3 to Part 732 (via the local MCP from ecfr.gov) and reconciles it against the curated, grouped 29-flag checklist. If the live pull is unavailable, proceeds with the curated checklist and notes the fallback in the report's currency line.

**Step 3 — Collect inputs**
Gathers party, transaction context, and facts needed for the checklist. Prompts step-by-step when details are missing.

**Step 4 — Run checklist**
For each applicable BIS red flag, sets Present? (Yes / No / Conditional) with notes from the user's inputs. Group A applies to every transaction; Groups B and C apply only when the item or customer has that dimension. Pays particular attention to the §29 ownership flag and the 50% Affiliates Rule.

**Step 5 — Overall assessment**

| Result | Meaning |
|--------|---------|
| **No red flags** | Proceed; document the assessment |
| **Red flags present** | Investigate further or escalate |
| **Conditional** | One or more flags present but explained; note conditions |

**Step 6 — Build and save the note**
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

- **Live list, not a static 12.** Supplement No. 3 is amended frequently (it ran to roughly 29 enumerated flags, in the A/B/C groups, as of late 2025). The skill pulls the current text at runtime and reconciles it against the curated grouping rather than relying on a frozen count or date.
- **Complement to screening.** CSL Search tells you if a party is on a federal list. Red Flag Assessment tells you if the transaction behavior raises concerns even if they're not listed.
- **Escalation is not automatic.** The skill recommends whether to escalate; the final decision rests with the Export Compliance Officer or legal counsel.
- **Retention.** Assessment records should be retained per your program and 15 CFR § 762.6 as applicable.
