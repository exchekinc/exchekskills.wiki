# Orchestrator

**Skill name:** `exchek-orchestrator` | **Folder:** `exchek-orchestrator` | **Command:** `/exchek`

Your compliance co-pilot and the hub of the ExChek Engine. The orchestrator routes commands to the right skill, tracks every transaction from classification through documentation, watches for incomplete workflows, alerts on re-screening deadlines, remembers past determinations, and surfaces the single most important action you should take next. It is not a passive dashboard — it watches your back. Invoke with `/exchek`. Free.

The Engine Model: the agent (Claude, Cursor, etc.) is the **wheel**, your ExChek Engine is the **hub**, and the **spokes** are compliance tasks flowing in and audit-ready documents flowing out. Every compliance action routes through the hub, and every result is captured for your records.

---

## When to use

- `/exchek` — Compliance Posture dashboard (no arguments)
- `/exchek status` — full dashboard (alias)
- `/exchek [command]` — route to a sub-skill (e.g. `/exchek classify thermal camera`, `/exchek screen Huawei`)
- `/exchek resume [tx_id]` — pick up an incomplete transaction where it left off
- `/exchek help` — context-aware help based on current state
- "What can ExChek do?", "Show me my compliance posture"

---

## What it does

**Compliance Posture dashboard.** With no arguments, the orchestrator reads your engine state and shows a single pane of glass: complete vs. incomplete transactions, items classified, parties screened, license determinations, documents generated, connector status, and an **Audit Readiness Score** (weighted from completion rate, re-screening cadence, and documentation coverage). It then lists the top three smart suggested actions, ranked from state.

**Regulatory Radar brief.** When assembling the dashboard, the orchestrator can add a single radar line via `get_rule_changes` (free, no auth) — e.g. "Radar: 2 BIS rules published this week touching 15 CFR 740/774 — say 'show rule changes' for the list." If a recent rule's ECCNs match one of your tracked transactions, that becomes a suggested action ("Re-verify tx_004 — 5A002 was touched by a rule published 2026-06-09"). The call never blocks the dashboard; if it fails, the line is skipped. Enterprise accounts get the full feed cross-referenced against their products, notes, and monitored parties on the [Enterprise](Enterprise) dashboard.

**Command routing.** `/exchek [command]` parses the command and routes to the matching sub-skill, passing along any arguments and the resolved transaction ID. Unrecognized commands get a closest-match suggestion and the full command list.

**Transaction tracking — the safety net.** Every workflow is a transaction that begins when you classify an item or screen a party, and is not complete until the item is classified, parties screened, a license determination made, and export documentation generated (or explicitly waived). Events are appended to `.exchek/state/transactions.jsonl`. On Enterprise, sub-skills can also mirror that pipeline to the **Transactions** view on the [Enterprise](Enterprise) dashboard at app.exchek.us — opt-in and metadata-only (stage, status, ECCN references; never item specs, party details, or analysis), via `record_compliance_event`, with `list_compliance_transactions` reading it back. The orchestrator passes each sub-skill the `tx_XXX` id so the hosted pipeline lines up with the local log; it never records those events itself. The dashboard's needs-attention queue then flags stale screens (90 days), stale classifications (30 days), and missing stages — each with a ready-made prompt to hand back to your agent.

**Transaction watchdog.** Every time the dashboard displays, the orchestrator groups events by transaction and flags those missing screening, a license determination, or export documentation — sorted oldest first.

**Re-screening alerts.** Parties screened in the past may appear on new lists at any time. The orchestrator calculates the age of each screening against the configured interval (`screening.re_screen_interval_days`, default **90 days**) and flags parties that are past due or approaching the window.

**Transaction memory.** When you start a new `classify` or `screen`, the orchestrator searches for prior determinations on a similar item or party and offers to reuse the result, redo it from scratch, or view the previous report — always recommending a re-screen when the prior screening is more than half the configured interval old.

**Anticipatory next steps.** After a sub-skill completes, the orchestrator records the event and suggests the logical next compliance step (classify → screen → license → export-docs → compliance report), including the transaction ID so you can resume easily.

---

## Example

```
+==============================================================+
|  ExChek Engine -- Acme Manufacturing                          |
|  Engine v2.0.0  |  Updated: 2026-03-28                        |
+==============================================================+
|  COMPLIANCE POSTURE                                           |
|  Complete transactions:    47/52  (90.4%)                     |
|  Items classified:         52                                 |
|  Parties screened:         48  (3 due for re-screening)       |
|  License determinations:   47                                 |
|  Documents generated:      41                                 |
|                                                               |
|  [!] 5 incomplete transactions (see below)                    |
|  [~] 3 parties due for re-screening                           |
+--------------------------------------------------------------+
|  AUDIT READINESS: 90%                                         |
+--------------------------------------------------------------+
|  Suggested Actions                                            |
|    1. Complete screening for 'Thermal Camera' -- /exchek resume tx_001 |
|    2. Re-screen Acme GmbH (2 days overdue) -- /exchek screen Acme GmbH |
|    3. No audit lookback in 7 months -- /exchek audit          |
+==============================================================+
```

`/exchek resume tx_001` then reconstructs that transaction's history, shows what is done and what is missing, and routes to the next step with all context pre-filled.

---

## Command routing table (selected)

| Command | Routes to |
|---------|-----------|
| `/exchek classify [item]` | [ECCN Classification](ECCN-Classification) |
| `/exchek screen [party]` | [CSL Search](CSL-Search) |
| `/exchek license [item] [dest]` | [License Determination](License-Determination) |
| `/exchek jurisdiction [item]` | [Jurisdiction](Jurisdiction) |
| `/exchek docx [report-path]` | [Document Converter](Document-Converter) |
| `/exchek audit` | [Audit / Lookback](Audit-Lookback) |
| `/exchek setup` | [Setup](Setup) |
| `/exchek onboarding` | [Onboarding](Onboarding) |
| `/exchek analytics` | [Analytics](Analytics) |
| `/exchek resume [tx_id]` | (built-in) resume an incomplete transaction |
| `/exchek help` | (built-in) context-aware help |

→ See the full table and every sub-skill in [Skills Overview](Skills-Overview).

---

## State files

| File | Purpose |
|------|---------|
| `.exchek/config.json` | Engine configuration, report folder, screening interval |
| `.exchek/client.json` | Company name, industry, product types |
| `.exchek/state/transactions.jsonl` | All transaction events (full history) |
| `.exchek/state/setup-complete.json` | Setup completion status |
| `.exchek/state/onboarding-progress.json` | Onboarding completion percentage |
| `~/.exchek/analytics/events.jsonl` | Recent skill-run events |

---

## Skills to use with this one

| Step | Skill |
|------|-------|
| First-run configuration | [Setup](Setup) |
| Hands-on guided first hour | [Onboarding](Onboarding) |
| Audit readiness and posture trends | [Analytics](Analytics) |
| Bundle results for a customer | [Compliance Report Card](Compliance-Report-Card) |

→ See [Skill Chains and Workflows](Skill-Chains-and-Workflows) for end-to-end flows.

---

## Notes

- **CUI/Classified gate first.** Before any other action, the orchestrator asks whether the work involves Controlled Unclassified Information or classified material. If yes, it routes to on-prem guidance and stops. See [CUI and Classified Information](CUI-and-Classified-Information).
- **Local state, richest on Claude Code/desktop.** Transaction tracking, the watchdog, and re-screening alerts read and write local logs under `.exchek/` — they are fullest on Claude Code or a desktop runtime. In Claude Cowork, choose the `api` regulatory source for CFR lookups.
- **Paid tier.** `/exchek connect` (CRM/ERP connector) and `/exchek update` (engine updater) are part of the ExChek paid tier and are not bundled with the public plugin. See https://exchek.us for the full engine.
- **Decision-support only.** The orchestrator and its sub-skills do not replace qualified export compliance counsel.
