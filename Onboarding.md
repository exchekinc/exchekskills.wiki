# Onboarding

**Skill name:** `exchek-onboarding` | **Folder:** `exchek-onboarding` | **Command:** `/exchek onboarding`

Hands-on onboarding for the ExChek Engine. This is not a tour — it is your first hour of real compliance work. In about 60 minutes you classify your first item, screen your first party, make your first license determination, and generate your first branded export document. Every module produces something real: by the end you have actual compliance artifacts in your reports folder and a compliance posture score above 0%. Free.

Progress is tracked across sessions in `.exchek/state/onboarding-progress.json`, and each module is context-aware based on your industry and product type.

---

## When to use

- `/exchek onboarding` — start or resume the guided first hour
- You completed [Setup](Setup) and accepted the tour offer
- "Give me a tour", "show me how ExChek works", "I'm new, where do I start?"
- Returning to continue a previous onboarding session

---

## How it works

The onboarding loads your context (`config.json`, `setup-complete.json`, and any prior `onboarding-progress.json`), then either resumes from where you left off or presents "The First Hour" promise. If setup is not yet complete, it routes you to [Setup](Setup) first. Work proceeds in four modules, each producing artifacts that the next module reuses — your real item, real party, real destination, no hypotheticals. The tour **adapts to your edition** (set in [Setup](Setup)): the same hands-on compliance work either way, with the Enterprise-only surfaces — the official PDF and the app.exchek.us dashboard — shown as previews on the free plugin and as live features on Enterprise. See [Enterprise](Enterprise).

**Module 1 — Classify & Screen.** Build your first records:
- **Classify** an item against the CCL ([ECCN Classification](ECCN-Classification)) — reusing the `demo_item`/`demo_eccn` from setup if present. Saved as `artifacts.classification`.
- **Jurisdiction** check (ITAR vs EAR) with an industry-tailored example ([Jurisdiction](Jurisdiction)).
- **Screen** a real party against the Consolidated Screening List ([CSL Search](CSL-Search)). Saved as `artifacts.screening`.
- **Red-flag** review against BIS's Know Your Customer checklist ([Red Flag Assessment](Red-Flag-Assessment)).
- **Country risk** assessment for the destination ([Country / Destination Risk](Country-Destination-Risk)). Saved as `artifacts.country_risk`.

Module 1 ends at **25%** posture.

**Module 2 — License & Document.** Complete the compliance chain using Module 1's actual data:
- **License determination** for the classified item to the screened party's destination ([License Determination](License-Determination)).
- **Export documentation** generated end-to-end and saved to your reports folder ([Export Documentation](Export-Documentation)).
- **Recordkeeping** retention schedule for what you just created ([Recordkeeping](Recordkeeping)).

Module 2 ends at **50%** posture, with the full Classify → Screen → License → Docs chain complete.

**Module 3 — Risk & Compliance Programs.** Program-level tools, demonstrated against the transaction you just built: risk triage ([Risk Triage](Risk-Triage)), the Export Compliance Program generator ([ECP Policy and Training](ECP-Policy-and-Training)), the CARFAX-style report card ([Compliance Report Card](Compliance-Report-Card)), and the retrospective audit ([Audit / Lookback](Audit-Lookback)). Ends at **75%**.

**Module 4 — Engine Features.** A quick tour of analytics ([Analytics](Analytics)), plus previews of the CRM/ERP connector and the engine updater. The engine skills you actually have here are the four in the public plugin (Orchestrator, [Setup](Setup), Onboarding, [Analytics](Analytics)); the connector and updater are **Enterprise add-ons, not bundled** with the public plugin, so they appear as previews on the free edition. Ends at **100%**.

---

## Example

```
┌─────────────────────────────────────────────────────────────┐
│   The First Hour                                            │
│                                                             │
│   In 60 minutes, you will:                                  │
│     1. Classify a real item against the CCL                 │
│     2. Screen a real party against 12+ government lists     │
│     3. Determine if you need an export license              │
│     4. Generate a branded export document                   │
│                                                             │
│   Everything you create is saved, logged, and audit-ready.  │
└─────────────────────────────────────────────────────────────┘

Module 1 Complete
  1 classification record    (6A003.b.4.a — thermal camera)
  1 denied-party screening   (Acme GmbH — clear)
  1 country risk assessment  (Germany — Low)

  Your compliance posture: 25%  |=====               |
```

---

## What it produces

Real artifacts, all branded with your company name and logged in your transaction history:

| Artifact | Saved as |
|----------|----------|
| Classification record | `artifacts.classification` (item + ECCN) |
| Denied-party screening | `artifacts.screening` (party + result) |
| Country risk assessment | `artifacts.country_risk` (country + level) |
| License determination | `artifacts.license_determination` (result) |
| Export document set | `artifacts.export_docs` (path in reports folder) |

Progress and accumulated artifacts persist in `.exchek/state/onboarding-progress.json`, so Module 2 can reference Module 1's outputs even across sessions. You can take a break at any module boundary and resume with `/exchek onboarding`.

---

## Skills to use with this one

| Step | Skill |
|------|-------|
| Finish setup first if not done | [Setup](Setup) |
| Return to your command center | [Orchestrator](Orchestrator) |
| Check your posture after onboarding | [Analytics](Analytics) |

→ See [Skills Overview](Skills-Overview) for all 20 skills, and [Skill Chains and Workflows](Skill-Chains-and-Workflows) for end-to-end flows.

---

## Notes

- **CUI/Classified gate first.** Onboarding asks the CUI/classified question before anything else; a "yes" routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).
- **Richest on Claude Code/desktop.** Onboarding writes artifacts, the transaction log, and progress to local state, and generates `.docx` documents — these capabilities are fullest on Claude Code or a desktop runtime. In Claude Cowork, choose the `api` regulatory source for CFR lookups.
- **Paid tier.** The CRM/ERP connector and engine updater shown in Module 4 are previews only — they are part of the ExChek paid tier and not bundled with the public plugin. See https://exchek.us.
- **Decision-support only.** The artifacts you create here support — but do not replace — review by a qualified export compliance professional.
