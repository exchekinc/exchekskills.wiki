# ECP / Policy & Training

**Skill name:** `exchek-ecp` | **Folder:** `exchek-skill-ecp`

Generates **tailored Export Compliance Program (ECP) documents**, **SOPs**, and **training outlines** from company footprint, product mix, and risk profile. Aligns with **BIS nine ECP elements** and **DDTC** expectations where ITAR applies. Maps screening, classification, and licensing into CRM/ERP/agents. Does not classify, screen, or determine licenses. Free; optional donation.

---

## When to use

- "Generate an ECP for our company"
- "Draft SOPs for our export compliance process"
- "Create a training outline for sales on red flags"
- "ECP and training outline based on our product mix and risk profile"
- "How should screening and classification fit into our CRM?"
- "Update our export compliance program"

---

## Inputs

| Field | Required | Notes |
|-------|----------|-------|
| Company footprint | Yes | Geography, subsidiaries, high-risk jurisdictions |
| Product mix | Yes | EAR/ITAR, ECCN bands, encryption presence |
| Risk profile | Yes | Low / medium / high |
| Existing controls and systems | No | CRM, ERP, agent tools in use |
| Output type | Yes | ECP / SOPs / Training outline / combination |
| Training audience | If training | Sales, shipping, compliance, engineering, etc. |
| Training depth | If training | Awareness vs. detailed |

Accepts short free-form descriptions ("small SaaS with EAR99 and some 5A992").

---

## BIS nine ECP elements

The skill aligns all generated content with the nine elements BIS considers when evaluating an Export Compliance Program:

1. Management commitment
2. Risk assessment
3. Export authorization (ECCN, license, exceptions)
4. Recordkeeping
5. Training
6. Audits and compliance monitoring
7. Handling export violations
8. Voluntary self-disclosure
9. Program review

ITAR-applicable companies also get DDTC-aligned program expectations.

---

## Flow

**Step 0 — CUI/Classified check**
Asks whether the work involves CUI or classified material. If yes, routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).

**Step 1 — Output choice**
Asks what to generate: ECP only / SOPs only / Training outline only / combination.

**Step 2 — Report folder and format**
In file-access environments, asks where to save and preferred format (.docx or .pages).

**Step 3 — Collect inputs**
Company footprint, product mix, risk profile, systems, training audience and depth.

**Step 4 — Generate**
Applies ECP best-practices reference and SOP/training guidance to tailor content for the company's specific footprint and risk profile. Maps controls into CRM/ERP/agent workflows when systems are provided.

**Step 5 — Save and convert**
Produces separate .docx files for ECP, SOPs, and/or Training Outline. Each is independently saved and converted.

---

## Outputs

### ECP Document
A full Export Compliance Program document aligned with BIS nine elements. All sections tailored to company footprint, product mix, and risk profile. Optional subsection on embedding controls in CRM/ERP/agents.

**File name:** `ExChek-ECP-YYYY-MM-DD-ShortName.docx`

### SOP — Export Compliance
Standard Operating Procedure covering:
- Purpose and scope
- Roles and responsibilities
- Procedure steps (screening, classification, license determination, recordkeeping, escalation)
- Regulatory references (EAR/ITAR)
- Where steps touch CRM/ERP/agents

**File name:** `ExChek-SOP-YYYY-MM-DD-ShortName.docx`

### Training Outline
Role-specific training outline including:
- Audience (role)
- Learning objectives
- Topics with suggested duration/depth
- References to ECP/SOPs
- Quiz / certification placeholder

**File name:** `ExChek-TrainingOutline-YYYY-MM-DD-RoleOrTopic.docx`

Each document closes with an AI Tool Usage & Regulatory-Currency disclosure (privacy-settings attestation, eCFR pull timestamps, model/platform/skill version/input hash) and is written with a machine-readable `.json` sibling alongside the `.docx` for CRM/SIEM/GRC ingestion.

---

## CRM/ERP/Agent mapping

When you provide your current systems (HubSpot, Salesforce, NetSuite, etc.), the skill maps export compliance controls into those workflows (mapping table rendered with visible borders):

| Compliance step | CRM/ERP touchpoint |
|----------------|-------------------|
| Denied-party screening | Contact / account creation trigger |
| ECCN classification | Product catalog or deal stage |
| License determination | Quote or order approval |
| Escalation | Custom status / alert field |
| Recordkeeping | Document attachment or linked record |

---

## Regulatory references

- BIS "Don't Let This Happen to You" — ECP guidance
- DDTC "Preparing and Submitting Commodity Jurisdiction Requests" — ITAR program expectations
- 15 CFR Parts 730–774 — EAR
- 22 CFR Parts 120–130 — ITAR

---

## Skills to use with this one

| Step | Skill |
|------|-------|
| Build a retention schedule to go with the ECP | [Recordkeeping](Recordkeeping) |
| Compliance pack for your distributors | [Partner / Distributor Compliance](Partner-Distributor-Compliance) |

---

## Notes

- **Legal review recommended.** The skill generates assistive ECP and SOP content. Legal or compliance counsel should review before formal adoption.
- **Does not classify or screen.** The ECP references classification and screening workflows but delegates actual classification and screening to the relevant ExChek skills.
- **Enforcement precedents.** Where a drafted ECP element, SOP control, or training topic clearly matches an enforcement theme (e.g. subsidiary/transshipment diversion, VSD scoping, repeat-violation aggravator, gatekeeper role), the skill may cite one precedent in a single sentence as assistive context — not a legal conclusion.
- **30-day currency caveat.** U.S. export controls change frequently; program content older than 30 days should be re-run before reliance.
