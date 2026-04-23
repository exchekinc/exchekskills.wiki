# Document Converter

**Skill name:** `exchek-docx` | **Folder:** `exchek-skill-docx`

Converts ExChek markdown reports to **client-ready Word (.docx)**. All other ExChek skills use this converter internally — they write a temporary .md file, run this converter, deliver the .docx to the user, and delete the temp file. Also provides **document output guidelines** for agents in environments without file access (Claude web, ChatGPT, Perplexity).

---

## When to use

- You have an **existing** ExChek report as a `.md` file and want to convert it to Word (.docx)
- Another ExChek skill internally invokes the converter (automatic — no action needed from you)
- You want **client-ready document output guidelines** for environments without file access

You generally do not need to invoke this skill directly — the other ExChek skills call it automatically.

---

## Requirements

- **Node.js** installed in your environment
- Run once from the workspace root to install dependencies:
  ```bash
  npm install --prefix exchek-skill-docx/scripts
  ```

---

## Flow

**Step 1 — Input**
You have a path to a markdown report: either your existing `.md` file, or a temporary `.md` path that another ExChek skill wrote.

**Step 2 — Run the converter**

From the workspace root:

```bash
node exchek-skill-docx/scripts/report-to-docx.mjs "<full-path-to-report.md>" ["<full-path-to-metadata.json>"]
```

Optional 2nd arg — a structured metadata JSON that conforms to the skill's `references/json-output-schema.md` (schema version `1.0.0`). Calling skills pass this to carry determinations, citations, the privacy-settings attestation, regulatory-currency timestamps, and the prompt-injection log. If omitted, a minimal stub JSON sibling is still emitted.

Security: paths must not contain shell metacharacters (`;`, `|`, `&`, `$`, backticks, newlines, or `../` escape sequences) or zero-width / bidi / homoglyph characters. Always pass each path as a single quoted argument.

**Step 3 — Output**
The script writes **two** files next to the `.md` (same directory, same base name):

- `<basename>.docx` — client-ready Word document
- `<basename>.json` — structured sibling (schema v1.0.0) for CRM/SIEM/GRC ingestion

Both files carry the full AI-disclosure metadata: skill name/version/commit, model ID, platform, UTC timestamp, input hash, privacy-settings attestation, regulatory-currency timestamps, and HITL confirmation timestamp.

---

## How other skills use this converter

When another ExChek skill (e.g., ECCN Classification, CSL Search) produces a report:

1. The skill writes the filled report content to a **temporary** `.md` file in your chosen folder (e.g., `.ExChek-Report-temp.md`)
2. Runs the converter: `node exchek-skill-docx/scripts/report-to-docx.mjs "<full-path-to-temp.md>"`
3. Renames the resulting `.docx` to a permanent name (e.g., `ExChek-Report-2026-04-22-WidgetA.docx`)
4. Deletes the temporary `.md` file — **you only receive the .docx**

You never see the `.md` report file in your folder.

---

## Document output guidelines (for all environments)

These guidelines apply when producing reports in environments without file access (Claude web, ChatGPT, Perplexity, etc.):

### Structure
- Use a clear document title at the top
- Use distinct section headers on their own line (e.g., "Section 1 — Counterparty information")
- For key-value pairs: use labeled lines ("**Field:** Value") or simple tables
- Prefer plain text, line breaks, and bold/italic where the export preserves them

### By environment

| Environment | What to do |
|-------------|-----------|
| **Environment with export-to-Word** | Use "Export to Word" or "Download as .docx" on the response |
| **File access + converter available** | Converter runs automatically; you receive a .docx |
| **User will copy into Word** | Say: "Copy the report into Microsoft Word, then apply Heading 1/2 from the Styles pane for each section title" |

---

## Report format (Mac/Windows)

After generating the .docx:

| User choice | What to say |
|-------------|-------------|
| **Windows / Word** | "Your document is saved as … .docx. Open it in **Microsoft Word**." |
| **Mac / Word** | "Your document is saved as … .docx. Open it in **Word for Mac**." |
| **Mac / Pages** | "Your document is saved as … .docx. To use in **Apple Pages**: File → Open, then File → Save as .pages." |
| **Windows / Pages** | "Open the .docx in Word, or upload to iCloud and open in Pages if you prefer." |

---

## Installing alongside other skills

Install `exchek-skill-docx` alongside content skills so they can invoke the converter:

```bash
# Manual install
cp -r exchekskills/skills/exchek-skill-docx ~/.claude/skills/exchek-skill-docx
npm install --prefix ~/.claude/skills/exchek-skill-docx/scripts

# Or install all skills at once (includes docx converter)
cp -r exchekskills/skills/* ~/.claude/skills/
```

---

## Fallback

If the Document Converter is unavailable (Node.js not installed, converter not in path), all ExChek skills fall back to outputting the full report in chat. You can then:
1. Copy and paste into Microsoft Word
2. Apply Heading styles to section headers
3. Save as .docx

---

## Notes

- **Temp files are always deleted.** Other skills never leave `.md` report files in your folder — only the `.docx` is delivered.
- **Security.** Paths with shell metacharacters are rejected before being passed to the converter script.
- **Standalone conversion.** If you have a `.md` report from a prior run that you want to convert, invoke this skill directly with the file path.
