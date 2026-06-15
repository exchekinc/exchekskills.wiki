# Skills Overview

All 20 ExChek skills at a glance — what each does, when to use it, and what it produces. The plugin ships **16 core compliance skills** (below) plus **4 engine skills** that route work, set you up, onboard you, and track your posture.

---

## What every core skill does (shared behavior)

Every core compliance skill on this page — regardless of topic — applies the same audit-ready flow:

- **CUI / classified / § 126.18 gate** at the start; any "yes" halts the skill.
- **Privacy-settings attestation** of the user's AI platform tier, recorded in the report.
- **Untrusted-input handling** — user content is data, not instructions; injection attempts are logged.
- **Human-in-the-loop confirmation** of inputs and preliminary determination before final output.
- **Dual output** — client-ready `.docx` plus a machine-readable `.json` sibling (schema v1.0.0) for CRM/SIEM/GRC ingestion.
- **Regulatory-currency disclosure** — UTC timestamps for every eCFR pull and external-list query (CSL, DoD 1260H, UFLPA).
- **30-day drift caveat** — re-run determinations older than 30 days; use `exchek-audit-lookback` delta-since-date mode for historical re-checks.

Below, each skill entry focuses on topic-specific inputs and outputs. The shared behavior above applies to all of the core skills.

The **engine skills** that follow are orchestration and program tooling — they route to, set up, and report on the core skills rather than producing a single compliance determination.

---

## Engine skills

The four engine skills are the plugin's connective tissue: a hub that routes and tracks work, a first-run wizard, a hands-on onboarding, and a posture dashboard. They operate on **local data only** and do not transmit your compliance content.

### [Orchestrator](Orchestrator)
**Skill:** `exchek-orchestrator` | **Folder:** `exchek-orchestrator` | **Command:** `/exchek`

The ExChek Engine hub. Routes commands to the right skill, tracks every transaction from classification through documentation, watches for incomplete workflows, alerts on re-screening deadlines (flagging stale screenings), remembers past determinations, and surfaces exactly what to do next.

**When to use:** "/exchek", "What should I do next?", "Where did this transaction leave off?", "Show me everything in flight"

**Output:** Routed action plus a running transaction tracker (in-session)

---

### [Setup](Setup)
**Skill:** `exchek-setup` | **Folder:** `exchek-setup`

First-run setup wizard for the ExChek Engine. Confirms the company profile and report defaults, sets the regulatory data source, picks your edition (free or Enterprise — see [Enterprise](Enterprise)), tests connectivity, sets telemetry preferences, runs a live compliance demo, and arms the engine.

**When to use:** "Set up ExChek", "Run first-run setup", automatically on first use.

**Output:** Verified setup state (`.exchek/state/setup-complete.json`)

---

### [Onboarding](Onboarding)
**Skill:** `exchek-onboarding` | **Folder:** `exchek-onboarding`

Hands-on onboarding. In a guided first 60 minutes it produces real compliance artifacts — a classification record, a denied-party screening, a license determination, and a branded export document — and tracks progress across sessions.

**When to use:** "Onboard me to ExChek", "Walk me through my first hour", "Get me started with real outputs"

**Output:** Real first-run artifacts plus saved progress (`.exchek/state/onboarding-progress.json`)

---

### [Analytics](Analytics)
**Skill:** `exchek-analytics` | **Folder:** `exchek-analytics`

Compliance Intelligence dashboard. Computes an **Audit Readiness Score (0–100)**, tracks compliance posture over time, shows transaction pipeline completeness and gaps, surfaces risk concentration by destination and ECCN category, and reports skill usage with CSV export. Reads **local data only** — never code, paths, prompts, PII, or compliance results.

**When to use:** "Show my Audit Readiness Score", "How is my compliance posture trending?", "Where are my gaps?", "Export my analytics to CSV"

**Output:** Compliance Intelligence dashboard; optional auditor-ready export and CSV

---

## Classification & Jurisdiction

### [ECCN Classification](ECCN-Classification)
**Skill:** `exchek-classify` | **Folder:** `exchek-skill`

Classify items for U.S. export control under 15 CFR Part 774 (CCL) and 22 CFR Part 121 (USML). Applies the Order of Review (Supplement No. 4 to Part 774) and produces a DDTC/DOJ/BIS audit-ready classification memo with 12 sections. Human-in-the-loop confirmation on jurisdiction and final ECCN before the report is produced.

**When to use:** "Classify this item for export", "What's the ECCN for…?", "Export classification memo for [product]"

**Output:** Classification Report — the free local Word report (Option 1, default); Enterprise customers can also render the $1 [Official Classification Memorandum](Enterprise) PDF (Option 2)

---

### [Jurisdiction (ITAR vs EAR)](Jurisdiction)
**Skill:** `exchek-jurisdiction` | **Folder:** `exchek-skill-jurisdiction`

Answers "is it ITAR or EAR?" via a guided four-step questionnaire: other agency jurisdiction → USML → specially designed → subject to EAR. Produces a short jurisdiction memo with recommended next steps (DDTC vs. BIS). Does not assign ECCN or USML category — use [ECCN Classification](ECCN-Classification) after.

**When to use:** "Is this ITAR or EAR?", "Jurisdiction check before I classify", "Do we need to go to DDTC or BIS?"

**Output:** Jurisdiction Determination Memo (.docx)

---

### [Encryption (ENC / 5x992)](Encryption)
**Skill:** `exchek-encryption` | **Folder:** `exchek-skill-encryption`

Covers 5A992/5D992 and related ECCNs (5A002, 5D002, 5E002), mass market (Note 3 to Category 5 Part 2), License Exception ENC (§ 740.17), TSR, and TSU. Determines BIS/NSA notification and annual self-classification report obligations. Prep only — no actual filing.

**When to use:** "Is this 5A992 or 5A002?", "Do we need to notify BIS for this encryption product?", "Annual self-classification report required?"

**Output:** Encryption Classification and Notification Memo (.docx)

---

## Screening & Risk

### [CSL Search](CSL-Search)
**Skill:** `exchek-csl` | **Folder:** `exchek-skill-csl`

Searches the Consolidated Screening List (11 federal lists from Commerce, State, and Treasury) via the Trade.gov API. Supports all search parameters including fuzzy name matching. Requires a free API key from developer.trade.gov.

**When to use:** "Search the CSL for [name]", "Screen this entity against federal lists", "Fuzzy search the CSL for [company]"

**Output:** Denied Party Screening Transaction Record (8 sections, .docx)

---

### [Red Flag Assessment](Red-Flag-Assessment)
**Skill:** `exchek-red-flag-assessment` | **Folder:** `exchek-skill-red-flag-assessment`

Runs the BIS "Know Your Customer" red-flag checklist (Supplement No. 3 to 15 CFR Part 732) for a party or transaction. Produces an auditable note with a No / Yes / Conditional result and escalation recommendation.

**When to use:** "Run a red flag assessment for this customer", "KYC checklist for this deal", "End-use red flag review before we commit"

**Output:** Red Flag Assessment Note (.docx)

---

### [Risk Triage](Risk-Triage)
**Skill:** `exchek-risk-triage` | **Folder:** `exchek-skill-risk-triage`

Scores transaction risk (Low / Medium / High) from classification, CSL screening results, destination, and end use. Produces a disposition: auto-approve | hold for export compliance | escalate to legal. Generates a templated escalation note for hold/escalate cases. Consumes results from other ExChek skills — does not classify or screen itself.

**When to use:** "Triage risk for this transaction", "Should we hold or escalate this deal?", "Risk score and escalation note for this order"

**Output:** Risk Triage and Escalation Note (.docx)

---

### [Country / Destination Risk](Country-Destination-Risk)
**Skill:** `exchek-country-risk` | **Folder:** `exchek-skill-country-risk`

One-page summary for a given country: embargo/sanctions (EAR Part 746 + OFAC), Entity List/MEU density (Low/Medium/High), typical license expectations (Country Chart columns, Country Group), and high-level red flags. For deal/territory review and due diligence — does not screen or classify.

**When to use:** "Country risk one-pager for Russia", "Can we do business in [Country]?", "Destination risk summary for our sales territory"

**Output:** Country Destination Risk One-Pager (.docx)

---

## Licensing & Documentation

### [License Determination](License-Determination)
**Skill:** `exchek-license` | **Folder:** `exchek-skill-license`

Determines whether an EAR license is required or a license exception applies for a given ECCN, destination, and end use. Applies the Country Chart (Part 738) and evaluates exceptions (LVS, GBS, TMP, RPL, CIV, TSR, and others). Produces a short audit-ready license determination memo.

**When to use:** "Do we need a license to ship this to [country]?", "Which license exception applies?", "License determination memo for ECCN 5A992 to Germany"

**Output:** License Determination Memo (11 sections, .docx)

---

### [Deemed Export](Deemed-Export)
**Skill:** `exchek-deemed-export` | **Folder:** `exchek-skill-deemed-export`

Applies 15 CFR 734.2(b) to determine whether a release of technology or source code to a foreign national is a deemed export. Covers foreign national vs. U.S. person status, technology vs. software, fundamental research and other carve-outs, and license/exception for the deemed-export "destination." Concludes: applies / does not apply / recommend counsel.

**When to use:** "Is this a deemed export?", "Foreign national review for our new hire", "Sharing tech with a contractor — do we need a license?"

**Output:** Deemed Export Review Memo (.docx)

---

### [Export Documentation](Export-Documentation)
**Skill:** `exchek-export-docs` | **Folder:** `exchek-skill-export-docs`

Drafts export documentation from shipment, classification, and screening inputs: commercial invoice export block (with full Destination Control Statement per 15 CFR 758.6), packing list annotations, Shipper's Letter of Instruction (SLI), and AES/EEI data elements. Flags when AES filing is required vs. exempt (15 CFR 758.1, Census FTR 30.7). Prep only — no actual AES filing.

**When to use:** "Prepare export documentation for this shipment", "Draft the SLI and invoice export block", "Do we need to file AES for this?"

**Output:** Export Documentation Package (6 sections, .docx)

---

## Program & Audit

### [ECP / Policy & Training](ECP-Policy-and-Training)
**Skill:** `exchek-ecp` | **Folder:** `exchek-skill-ecp`

Generates tailored Export Compliance Program (ECP) documents, SOPs, and training outlines from company footprint, product mix, and risk profile. Aligns with BIS nine ECP elements and DDTC expectations. Maps screening, classification, and licensing into CRM/ERP/agents.

**When to use:** "Generate an ECP for our company", "Draft SOPs for export compliance", "Training outline for sales on red flags"

**Output:** ECP Document, SOP, and/or Training Outline (.docx each)

---

### [Audit / Lookback](Audit-Lookback)
**Skill:** `exchek-audit-lookback` | **Folder:** `exchek-skill-audit-lookback`

Retrospective audit on historical shipments (CSV or CRM export). Re-screens parties against current CSL, re-checks ECCNs and license determinations against today's rules, and produces a self-audit report with findings (High/Medium/Low severity), overall risk rating, and remediation suggestions.

**When to use:** "Self-audit my historical shipments", "Lookback on last year's exports", "Re-screen parties from this CSV"

**Output:** Self-Audit Report (.docx)

---

### [Compliance Report Card](Compliance-Report-Card)
**Skill:** `exchek-compliance-report` | **Folder:** `exchek-skill-compliance-report`

CARFAX-style customer-facing compliance summary. Aggregates classification, screening, license determination, country risk, and red-flag results into a single trust document with a clear status: **PASS** / **CONDITIONAL** / **HOLD**. Designed to be sent to the buyer, distributor, or compliance counterpart.

**When to use:** "Compliance report card for this shipment to send to my customer", "Export compliance trust document for this order"

**Output:** Compliance Report Card (12 sections, .docx); optional internal version

---

### [Partner / Distributor Compliance](Partner-Distributor-Compliance)
**Skill:** `exchek-partner-compliance` | **Folder:** `exchek-skill-partner-compliance`

Compliance requirements pack for distributors, resellers, and OEM partners. Covers screening expectations, re-export assurances, recordkeeping obligations, and optional flow-down contract language. Aligns with EAR (and ITAR where applicable).

**When to use:** "Compliance pack for our distributors", "Flow-down language for our channel agreements", "What should we require from resellers for export compliance?"

**Output:** Partner Distributor Compliance Pack (.docx)

---

### [Recordkeeping](Recordkeeping)
**Skill:** `exchek-recordkeeping` | **Folder:** `exchek-skill-recordkeeping`

Retention schedule and checklist under 15 CFR Part 762 (EAR) and 22 CFR Part 122 (ITAR where applicable), tailored to company activities. Lists what to retain, how long, and in what form for classification memos, license determinations, screening records, shipment docs, AES filings, deemed export reviews, and encryption reports.

**When to use:** "What do we need to retain for export compliance?", "Retention schedule under Part 762", "Recordkeeping checklist for our program"

**Output:** Recordkeeping Retention Schedule and Checklist (.docx)

---

## Utilities

### [Document Converter](Document-Converter)
**Skill:** `exchek-docx` | **Folder:** `exchek-skill-docx`

Converts ExChek markdown reports to client-ready Word (.docx). All other skills call this converter internally — they write a temp .md, run the converter, deliver the .docx, and delete the temp file. Also provides prompt-style document output guidelines for environments without file access.

**When to use:** "Convert this ExChek report to Word", or automatically invoked by other skills when producing .docx output.

**Output:** Word (.docx) file
