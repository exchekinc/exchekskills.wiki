# CUI and Classified Information

This is a **cross-cutting gate that every ExChek skill enforces at entry** — Step 0, before any item or party information is collected. Each skill begins with a **three-question gate** and halts immediately if any answer is "yes":

1. Does the work involve **Controlled Unclassified Information (CUI)**?
2. Does it involve **classified material**?
3. Does it involve an **ITAR § 126.18 retransfer/release authorization** (technical data a TAA / MLA / exemption permits sharing only with specific foreign-person dual / third-country nationals)?

Cloud-hosted AI agents — including Claude web, Claude Desktop, Claude CoWork, ChatGPT, Perplexity, Gemini, and Cursor's cloud modes — must **never** be used to process CUI, classified, or retransfer-controlled ITAR technical data unless the environment is certified for it.

---

## Why this matters

Export control classifications, ITAR-controlled technology data, and program-specific items may constitute CUI under the National Archives CUI Program (32 CFR Part 2002). Classified information is subject to additional handling requirements under E.O. 13526. Processing either through a commercial cloud API or cloud-hosted LLM is not authorized.

Sending restricted content (item descriptions, specs, source code, party lists) to a third-party cloud LLM can violate several regimes at once:

- **Agency / contractor security requirements** — 32 CFR Part 2002, DFARS 252.204-7012, NIST SP 800-171, CMMC 2.0.
- **ITAR retransfer rules** — 22 CFR § 127.1 and § 126.18 authorization conditions (a cloud send is an unauthorized retransfer).
- **EAR deemed-export rules** — 15 CFR § 734.2(b), where the cloud provider's staff includes foreign persons without a deemed-export license.

Violating CUI handling requirements carries real consequences — civil penalties, loss of clearances, and potential criminal liability depending on the classification level and context.

This gate is exactly why CUI, classified, and § 126.18 matter must **never** be sent to the hosted ExChek API or dashboard. The hosted API and dashboard receive only opt-in metadata — never item specs, party details, file contents, or analysis — so the free local report (Option 1) exists precisely for restricted work: it keeps the memo and its underlying content on-machine, with nothing transmitted off the environment.

---

## The three-question gate

At the start of every skill, you'll be asked:

> 1. Does this involve **Controlled Unclassified Information (CUI)** — e.g. CUI-marked or ITAR-controlled technical data, CUI under a government contract, or Law Enforcement Sensitive (LES) material?
> 2. Does this involve **classified material** at any level (Confidential / Secret / Top Secret / SCI)?
> 3. Does this involve **ITAR technical data subject to a § 126.18 retransfer/release authorization** (a TAA / MLA / exemption that limits release to specific foreign-person dual / third-country nationals)?
>
> Please answer **Yes**, **No**, or **Don't know** for each.

| Any answer | Skill behavior |
|-----------|---------------|
| **Yes** to any | Skill stops immediately. Routes to on-prem guidance. Does not collect item info or call APIs with your data. |
| **No** to all three | Skill continues to the privacy-settings attestation, then normal flow. |
| **Don't know** | Skill gives a quick brief on that category, then re-asks with plain options. |

## Privacy-settings attestation (after the gate)

After a clean "No" on all three gate questions, the skill asks you to attest your AI platform tier — Claude Enterprise / ChatGPT Enterprise / Workspace with training off / consumer tier with training disabled. Your tier and attester identity are recorded in the final report metadata. This is a compliance signal, not just a nice-to-have: the audit-ready memo reflects what environment produced it.

---

## What counts as CUI for export control purposes?

Common CUI categories relevant to export compliance:

- **ITAR-controlled technical data** (22 CFR Part 121) — schematics, specifications, source code for USML items
- **Export-controlled technical data** with CUI markings (e.g., "CONTROLLED // EAR CONTROLLED")
- **Program-specific CUI** — items under a government contract with explicit CUI designation
- **Law enforcement sensitive (LES)** — enforcement case details

If you are unsure whether your information is CUI, treat it as CUI and use the on-prem path.

---

## On-prem setup

For CUI and classified work, ExChek skills must run **on-premises with a local LLM** — no cloud APIs, no cloud LLMs.

### Steps

1. **Download the skills as a ZIP**
   Go to [github.com/exchekinc/exchekskills](https://github.com/exchekinc/exchekskills), click **Code → Download ZIP**.

2. **Transfer to on-prem environment**
   Transfer the ZIP to your approved on-prem environment via your organization's approved process (classified courier, approved media, etc.).

3. **Install into your on-prem agent**
   Unzip and install the skill folder(s) into your on-prem agent's skills directory — same process as manual install, but inside the air-gapped or on-prem environment.

4. **Obtain regulatory data on-prem**
   The ExChek API and eCFR API are internet-based and cannot be called from an air-gapped environment. You have two options:
   - **Run the ExChek refresh script** (available in the private repo) to pre-fetch and store Part data before going into the on-prem environment
   - **Download directly from eCFR** ([ecfr.gov](https://www.ecfr.gov)) and extract the relevant Parts (774, 738, 740, 742, 744, 746, 121)

5. **Run on a local LLM**
   Use an on-prem model (Ollama, LM Studio, or equivalent) with the on-prem agent. No requests should leave the environment.

---

## Approved cloud use (non-CUI, non-classified)

For **unclassified, non-CUI** export control work, cloud-hosted agents are appropriate:

- ECCN classification of commercial items with public specifications
- Screening of commercial parties
- License determination for commercial transactions
- Country risk reviews
- Export documentation for commercial shipments

The key question: **would you be comfortable including this information in an unclassified email?** If yes, cloud use is likely fine. If no — or if the information carries a CUI marking — use on-prem.

---

## Additional resources

- [ExChek CUI/Classified docs](https://docs.exchek.us/docs/cui-classified) — Full guidance on on-prem setup
- 32 CFR Part 2002 — CUI Program regulations
- NARA CUI Registry — https://www.archives.gov/cui
- E.O. 13526 — Classified National Security Information

---

## Questions?

Contact ExChek support at matt@exchek.us if you have questions about whether a specific use case requires on-prem handling.
