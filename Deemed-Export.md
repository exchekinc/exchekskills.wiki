# Deemed Export

**Skill name:** `exchek-deemed-export` | **Folder:** `exchek-skill-deemed-export`

Applies **15 CFR 734.2(b)** to determine whether a **release of technology or source code to a foreign national** is a deemed export under the EAR. Covers foreign national status, technology vs. software, fundamental research and other carve-outs, and license/exception for the deemed-export "destination." Produces a short **Deemed Export Review Memo** with a clear conclusion. Does not classify or screen. Free; optional donation.

---

## When to use

- "Is this a deemed export?"
- "Foreign national review for our new hire"
- "We're sharing this tech with a contractor — do we need a license?"
- "Deemed export memo for this release"
- "Does fundamental research apply here?"
- "Can we give this foreign national access to our controlled tech?"

---

## What is a deemed export?

Under 15 CFR 734.2(b), a **release** of technology or source code to a **foreign national** in the U.S. is **deemed to be an export** to the person's country of nationality (or most recent country of citizenship, if multiple). This means a U.S. export license or exception may be required — not for physical goods leaving the country, but for knowledge transferred to someone inside the U.S.

**Green card holders and U.S. citizens are U.S. persons** — deemed export rules do not apply to them.

---

## Inputs

| Field | Required | Notes |
|-------|----------|-------|
| Recipient citizenship / nationality | Yes | The foreign national's country of nationality |
| Immigration status | Recommended | Green card = U.S. person (no deemed export) |
| What is being released | Yes | Technology and/or source code — brief description |
| Context | Yes | Employment, site visit, collaboration; where/how access occurs |
| ECCN / classification for the tech | No | If already determined |
| Fundamental research assertion | No | If asserted as a carve-out |
| Case / transaction ID | No | For reference |

---

## Four-step 734.2(b) analysis

**Step 1 — Is the recipient a foreign national?**
Green card holders and U.S. citizens are treated as U.S. persons. Visa status (H-1B, F-1, J-1, etc.) generally indicates foreign national status.

**Step 2 — Is there a release of technology or source code?**
Technology includes technical data, know-how, design documents, manuals, and oral instruction. Source code is covered. General skills and expertise (not item-specific) are generally not controlled.

**Step 3 — Carve-outs apply?**
- **Fundamental research** (15 CFR 734.8/734.11): Research ordinarily published without restriction (university labs, not subject to publication restrictions or proprietary claims)
- **Public domain** (15 CFR 734.7): Information already publicly available
- **Educational information** (15 CFR 734.9): General instruction in science and math
- **Patent applications** (15 CFR 734.10): Necessary to prepare a filing

**Step 4 — License or exception for the deemed-export destination**
If a deemed export applies, what authorization is available for the recipient's country of nationality? Applies Country Chart and license exceptions.

---

## Flow

**Step 0 — CUI/Classified check**
Asks whether the work involves CUI or classified material. If yes, routes to on-prem guidance. See [CUI and Classified Information](CUI-and-Classified-Information).

**Step 1 — Report folder and format**
In file-access environments, asks where to save the memo and preferred format.

**Step 2 — Collect inputs**
Gathers recipient nationality/status, what is being released, context, and optional ECCN/carve-out.

**Step 3 — Apply 734.2(b) analysis**
Walks through the four steps above using the best-practices reference.

**Step 4 — Reach conclusion**

| Conclusion | Meaning |
|------------|---------|
| **Deemed export does not apply** | Release is not a deemed export (e.g., U.S. person, carve-out applies) |
| **Deemed export applies** | License or exception required; cites applicable section |
| **Recommend counsel** | Facts are ambiguous or high-stakes; legal review needed |

**Step 5 — Build and save the memo**
Fills the Deemed Export Review Memo template (5 sections) and produces a .docx.

---

## Output: Deemed Export Review Memo

Sections:
1. Document header
2. Scenario summary
3. Analysis (foreign national status, nature of release, fundamental research/carve-out, license/exception)
4. Conclusion
5. AI Tool Usage & Regulatory-Currency disclosure (privacy-settings attestation, eCFR pull timestamps, model/platform/skill version/input hash)

**File name:** `ExChek-DeemedExport-YYYY-MM-DD-ShortName.docx`

A machine-readable `.json` sibling is written alongside the `.docx` so downstream systems (CRM, SIEM, GRC) can ingest the determination, citations, and metadata.

---

## Regulatory references

- 15 CFR § 734.2(b) — Deemed export definition
- 15 CFR § 734.7 — Public domain
- 15 CFR § 734.8 — Fundamental research
- 15 CFR § 734.9 — Educational information
- 15 CFR § 734.11 — Research in science, engineering, and mathematics
- 15 CFR Part 762 — Recordkeeping

---

## Skills to use with this one

| Step | Skill |
|------|-------|
| Classify the technology being released | [ECCN Classification](ECCN-Classification) |
| Determine license/exception for the destination | [License Determination](License-Determination) |
| Screen the recipient | [CSL Search](CSL-Search) |

---

## Notes

- **Counsel recommended for high-stakes cases.** When the technology is controlled, the nationality is from a restricted country, or facts are ambiguous, the skill recommends legal or compliance review.
- **ITAR is a different regime — don't conflate.** This skill covers only EAR deemed exports (15 CFR 734.2(b)). If the technical data is ITAR-controlled, the EAR deemed-export analysis does not apply; the release of ITAR technical data to a foreign person is governed by the ITAR, whose closest analog is **22 CFR § 126.18** (intra-company transfers to bona fide regular employees who are dual or third-country nationals). Part 126 was amended on 2025-12-30 (the AUKUS final rule adding the § 126.7 exemption), but § 126.18's core scope is unchanged. For ITAR data, route to the CUI / § 126.18 gate and DDTC rather than producing an EAR determination.
- **30-day currency caveat.** U.S. export controls change frequently; a deemed-export memo older than 30 days should be re-run before reliance.
- **Retention.** Deemed export review memos should be retained per your program and 15 CFR § 762.6 as applicable.
