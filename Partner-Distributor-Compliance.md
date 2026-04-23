# Partner / Distributor Compliance

**Skill name:** `exchek-partner-compliance` | **Folder:** `exchek-skill-partner-compliance`

Generates a **compliance requirements pack for distributors, resellers, and OEM partners** covering screening expectations, re-export assurances, recordkeeping obligations, and optional flow-down contract language. Aligns with EAR (15 CFR Parts 730–774) and ITAR (22 CFR Parts 120–130) where applicable. Does not classify or screen. Free; optional donation.

---

## When to use

- "Compliance pack for our distributors"
- "Requirements for partners on re-export and screening"
- "Flow-down language for our channel agreements"
- "Partner compliance requirements for our resellers"
- "What should we require from distributors for export compliance?"
- "OEM compliance expectations for our channel"

---

## Inputs

| Field | Required | Notes |
|-------|----------|-------|
| Supplier / company name | Yes | Your company name |
| Product mix | Yes | EAR/ITAR, ECCN bands or summary |
| Channel type | Yes | Distributor / reseller / OEM |
| Sections to include | Yes | Full pack or subset (screening only, etc.) |
| Include flow-down annex? | Yes | Yes/No — contract-ready language |
| Geography / scope | No | Countries or regions |
| Screening tools / lists | No | Tools the partner should use |
| Recordkeeping storage | No | Format or system |

Accepts short free-form descriptions ("VAR channel, mostly EAR99 with some 5A992, global distribution").

---

## What the pack covers

### Screening expectations
- What lists the partner must screen against (minimum: CSL / SDN)
- Frequency of screening (at onboarding, per transaction, periodic)
- Documentation requirements (screening records, adjudication notes)
- Escalation path for hits

### Re-export assurances
- Written re-export assurance requirements
- Downstream customer screening obligations
- End-use and end-user verification requirements
- Re-export authorization (under original license or license exception)

### Recordkeeping
- Record types the partner must maintain
- Retention periods (per 15 CFR Part 762 / ITAR Part 122)
- Format and access requirements (audit rights)

### Flow-down language (optional annex)
Contract-ready clauses covering:
- Compliance representations and warranties
- Indemnification for compliance failures
- Audit rights
- Termination for compliance violations
- Required certifications

---

## Flow

**Step 0 — CUI/Classified check**
Asks whether the work involves CUI or classified material. If yes, routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).

**Step 1 — Report folder and format**
In file-access environments, asks where to save the pack and preferred format.

**Step 2 — Collect inputs**
Company name, product mix, channel type, sections, flow-down preference, and optional geography/tools/storage.

**Step 3 — Generate pack**
Applies partner/distributor compliance best-practices and flow-down language guidance to tailor content. Cites EAR and ITAR where applicable.

**Step 4 — Save and convert**
Produces a .docx. If flow-down annex was requested, it is included as Section 4.

---

## Output: Partner Distributor Compliance Pack

Sections:
1. Document control (company, date, version)
2. Introduction and scope
3. Screening requirements
4. Re-export and transfer assurances
5. Recordkeeping
6. Optional annex — Flow-down language (if requested)
7. AI tool disclosure

**File name:** `ExChek-PartnerCompliancePack-YYYY-MM-DD-ShortName.docx`

---

## Regulatory references

- 15 CFR Part 730 — Purpose and general information
- 15 CFR Part 734 — Scope of EAR (re-exports)
- 15 CFR Part 740 — License exceptions (re-export conditions)
- 15 CFR Part 762 — Recordkeeping
- 22 CFR Part 122 — ITAR recordkeeping
- 22 CFR Part 123 — ITAR re-export requirements

---

## Skills to use with this one

| Step | Skill |
|------|-------|
| Build an internal ECP alongside the partner pack | [ECP / Policy & Training](ECP-Policy-and-Training) |
| Build a retention schedule | [Recordkeeping](Recordkeeping) |

---

## Notes

- **Legal review required for flow-down language.** Contract clauses should be reviewed by legal counsel before inclusion in distribution agreements.
- **Tailor to product mix.** ITAR items require stricter re-export controls and DDTC-facing language than EAR-only items. Describe your product mix accurately so the skill can tailor appropriately.
- **Retention.** Retain copies of the compliance pack per your program and 15 CFR § 762.6 as applicable.
