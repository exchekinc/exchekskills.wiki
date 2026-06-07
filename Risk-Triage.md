# Risk Triage

**Skill name:** `exchek-risk-triage` | **Folder:** `exchek-skill-risk-triage`

Scores **export/transaction risk** (Low / Medium / High) using classification, CSL/denied-party screening results, destination, and end-use/end-user. Recommends a **disposition**: auto-approve | hold for export compliance | escalate to legal. Generates a templated escalation note for hold/escalate cases. **Consumes results from other ExChek skills** — does not classify or screen itself. Free; optional donation.

---

## When to use

- "Triage risk for this transaction"
- "Should we hold or escalate this deal?"
- "Risk score for ECCN 5A992 to Germany with no CSL hits"
- "Escalation note for a potential SDN match"
- "Auto-approve or hold for this order?"

Run this skill **after** classifying the item and screening the parties. It consumes those results to produce the risk score and disposition.

---

## Inputs

| Field | Required | Notes |
|-------|----------|-------|
| Classification | Yes | ECCN or EAR99, jurisdiction (BIS/ITAR) |
| Screening results | Yes | No hits / hits with list(s) and adjudication status |
| Destination country | Yes | Ultimate destination |
| End user / end use | Recommended | Improves accuracy |
| License / exception | No | NLR, exception citation, or license number |
| Transaction ID | No | For reference in the escalation note |

Accepts pasted summaries or references to prior ExChek reports ("use my last CSL report and classification memo").

---

## Risk scoring factors

| Factor | Increases risk |
|--------|---------------|
| ECCN with NS, MT, CB, or WMD controls | Yes |
| ITAR item | Yes |
| CSL / denied-party hit (any list) | High → escalate immediately |
| Embargoed or E:1 destination | Yes |
| D:1, D:5 country group | Yes |
| Unknown or unverified end user | Yes |
| End use is military, WMD, or re-export risk | Yes |
| Missing or incomplete classification | Yes |
| License required but not obtained | Yes |

---

## Disposition logic

| Risk score | Disposition |
|------------|-------------|
| **Low** | Auto-approve — proceed with export |
| **Medium** | Hold for export compliance review |
| **High** | Escalate to legal |

**Override rules:**
- Any unresolved CSL hit → **Escalate to legal** regardless of other factors
- Any unresolved red flag → **Hold** or **Escalate**
- License required but not obtained → **Hold**
- Missing classification → **Hold**

---

## Flow

**Step 0 — CUI/Classified check**
Asks whether the work involves CUI or classified material. If yes, routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).

**Step 1 — Report folder and format**
In file-access environments, asks where to save the triage note and preferred format.

**Step 2 — Collect inputs**
Gathers classification, screening results, destination, end user/use, and optional license/transaction ID. Accepts pasted summaries or references to prior skills' output.

**Step 3 — Score risk**
Applies scoring guidance across all factors. Outputs Low / Medium / High with a short rationale for each factor.

**Step 4 — Determine disposition**
Maps risk score and screening outcome to Auto-approve / Hold / Escalate. States reason.

**Step 5 — Build triage record**
Fills the Risk Triage and Escalation Note template (7 sections) and produces a .docx. When hold or escalate is recommended, the escalation block is fully populated for handoff.

---

## Output: Risk Triage and Escalation Note

Sections:
1. Document header
2. Transaction summary
3. Risk score and rationale
4. Disposition and rationale
5. Red flag assessment (if any)
6. Escalation note (when hold or escalate)
7. AI tool disclosure

**File name:** `ExChek-RiskTriage-YYYY-MM-DD-ShortName.docx`

---

## Skills to use with this one

| Input needed | Skill |
|-------------|-------|
| Classify the item first | [ECCN Classification](ECCN-Classification) |
| Screen the counterparty | [CSL Search](CSL-Search) |
| Red-flag review | [Red Flag Assessment](Red-Flag-Assessment) |
| Country risk context | [Country / Destination Risk](Country-Destination-Risk) |
| Bundle all results for the customer | [Compliance Report Card](Compliance-Report-Card) |

→ See [Skill Chains and Workflows](Skill-Chains-and-Workflows) for the full transaction review flow.

---

## Notes

- **Downstream skill.** Risk Triage is designed to run after classification and screening — it synthesizes those results into an actionable disposition.
- **Precedent-aware scoring.** When a fact pattern matches a recent enforcement theme (e.g., subsidiary/transshipment diversion, gatekeeper role, FDP exposure), the rationale may cite the matching case in a single sentence. Precedent themes are assistive context only and do not override the scoring logic.
- **Escalation notes are handoff-ready.** When escalation is recommended, the note includes all inputs, risk rationale, and recommended next steps for the legal or compliance team.
- **Retention.** Triage and escalation records should be retained per your program and 15 CFR § 762.6 as applicable.
