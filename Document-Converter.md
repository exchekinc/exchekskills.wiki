# Document Converter

**Skill name:** `exchek-docx` | **Folder:** `exchek-skill-docx`

Converts ExChek markdown reports to **client-ready Word (.docx)**. All other ExChek skills use this converter internally — they write a temporary .md file, run this converter, deliver the .docx to the user, and delete the temp file. Also provides **document output guidelines** (including a mandatory table & layout spec) for agents in environments where the converter cannot run — Claude Cowork (no local Node), browser code sandboxes, ChatGPT, Perplexity.

As of **v3.5.0**, report `.docx` tables **always render with visible borders**. The converter sets explicit borders, a shaded bold header row, cell margins, and a US-Letter page on every table; and where the converter can't run, the skill carries a **mandatory spec** the agent follows when it builds the `.docx` itself, plus a **delivery-gate check** to verify borders before sending. This fixes the recurring "the tables aren't visible in Word" defect.

---

## Two ways to get a finished report

This converter produces **Option 1 — the free local Word (.docx) report — which is the default.** It runs on your machine, costs nothing, requires no key or account, and is what every ExChek skill delivers unless you choose otherwise. For sensitive work it is the right choice: the memo never leaves your machine.

**Option 2** is the **Enterprise Official Classification Memorandum PDF ($1)** — a branded, ~28-page, audit-ready PDF rendered by the ExChek API, offered as an alternative at report time. It is the same analysis, rendered as the document a regulator or enterprise program expects. See [Enterprise](Enterprise) for pricing, the draft→review→finalize flow, and how it is delivered.

The rest of this page documents Option 1 — the converter and its output.

---

## When to use

- You have an **existing** ExChek report as a `.md` file and want to convert it to Word (.docx)
- Another ExChek skill internally invokes the converter (automatic — no action needed from you)
- You want **client-ready document output guidelines** for environments without file access

You generally do not need to invoke this skill directly — the other ExChek skills call it automatically.

---

## Requirements

The converter script runs on the **Claude Code / desktop** path:

- **Node.js** installed in your environment
- Run once from the workspace root to install dependencies:
  ```bash
  npm install --prefix exchek-skill-docx/scripts
  ```

In **Claude Cowork** (browser, no local Node) the converter **cannot run**. There the agent builds the `.docx` directly from the skill's mandatory table & layout spec — see [Building the .docx without the converter (Cowork)](#building-the-docx-without-the-converter-cowork-browser-sandboxes).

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

- `<basename>.docx` — client-ready Word document. Every table is rendered with **explicit visible borders** (single line, ~0.5pt, black), a **bold + light-grey (`D9D9D9`) header row** that repeats across page breaks, explicit **cell margins**, and an explicit **US-Letter page** (12240 × 15840 twips, 1″ margins) — so the column math is exactly 9360 usable twips and tables never come out borderless.
- `<basename>.json` — structured sibling (schema v1.0.0) for CRM/SIEM/GRC ingestion

If the docx engine is unavailable, the script degrades gracefully to an **HTML fallback** (`<basename>.html`, which Word opens) instead of crashing — the `.json` sibling is still written, so downstream consumers always find a pair.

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

## Building the .docx without the converter (Cowork / browser sandboxes)

In **Claude Cowork** and other environments without local Node, the converter script can't run — so the agent must build the `.docx` **itself** with a docx library. The skill carries a **mandatory "Table & layout requirements for a directly-built .docx"** spec for exactly this case, because library defaults produce borderless, invisible tables — the single most common report defect. The hand-built output must match what the converter produces. Every table requires:

- **Visible borders on every cell** — single line, ~0.5pt (sz 4), black. **Do not rely on the library's default borders.**
- **Header row** — bold text **and** light-grey shading (fill `D9D9D9`).
- **Widths set twice** — both the table width **and** each column/cell width, explicitly, in twips (DXA), summing to **9360** (US Letter minus 1″ margins). Equal split = `floor(9360 / columns)`.
- **Cell margins** — ~40 twips top/bottom, ~80 left/right.
- **Page** — US Letter (12240 × 15840 twips), 1″ (1440-twip) margins on all sides.
- **Font** — Calibri 11pt body; headings 14/12/11pt bold (the ExChek house style).

**The python-docx trap (the #1 cause of invisible tables).** python-docx is common in browser sandboxes, and its **default `Table Normal` style has no borders** — setting column widths alone does nothing. You **must** set `table.style = 'Table Grid'` **or** write explicit `<w:tblBorders>` + `<w:tcBorders>` (val `single`, sz 4), and shade the header row via the cell's `<w:shd w:fill="D9D9D9"/>`. For docx-js (Node), pass an explicit `borders` object on the `Table` and each `TableCell`, `shading` on header cells, `margins` on cells, and the section `page.size` / `page.margin` — mirroring the converter script.

**Delivery gate — verify before you send.** The agent re-opens the generated `.docx` and confirms tables actually have visible borders before delivering it. The minimal check (python is present in most sandboxes) reads `word/document.xml` and asserts a non-nil `<w:tblBorders>`:

```python
import zipfile, re
xml = zipfile.ZipFile("report.docx").read("word/document.xml").decode()
tb = re.search(r"<w:tblBorders>.*?</w:tblBorders>", xml, re.S)
vals = re.findall(r'w:val="(\w+)"', tb.group(0)) if tb else []
assert tb and vals and all(v not in ("nil", "none") for v in vals), \
    "TABLE BORDERS MISSING — fix the table styling before delivering this report"
```

If the assertion fails, fix the styling and regenerate. **Never deliver a report whose tables you have not verified render with visible borders.**

> Sandbox notes: if the runtime's `package.json` sets `"type": "module"`, write generation scripts as `.cjs` (or use ESM). Some sandbox output mounts disallow `rm` — write to a fresh path instead of deleting.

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
| **File access + converter available** (Claude Code / desktop) | Converter runs automatically; you receive a .docx |
| **Code, but no converter** (Cowork / browser sandbox) | Build the .docx directly per the mandatory table & layout spec above, then run the delivery-gate check before sending |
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

There are two layers of fallback:

1. **Converter present but the docx engine is unavailable** → the script writes an **HTML fallback** (`<basename>.html`, which Word opens) plus the `.json` sibling, instead of crashing.
2. **Converter cannot run at all** (no local Node, e.g. Cowork) → the agent **builds the .docx directly** per the mandatory table & layout spec, or, if it can't write files, outputs the full report in chat. To finish a chat-only report by hand:
   1. Copy and paste into Microsoft Word
   2. Apply Heading styles to section headers
   3. Save as .docx

---

## Notes

- **Visible tables, always (v3.5.0).** Both the converter and the hand-built (Cowork) path produce tables with explicit borders, a shaded bold header row, cell margins, and a US-Letter page. A regression gate in the repo asserts non-nil table borders, header shading, cell margins, and page size so this can't silently regress.
- **Every report emits a JSON sibling.** A `<basename>.json` (schema v1.0.0) is written alongside every `.docx` (and alongside the HTML fallback) for CRM/SIEM/GRC ingestion.
- **Temp files are always deleted.** Other skills never leave `.md` report files in your folder — only the `.docx` is delivered.
- **Security.** Paths with shell metacharacters (`;`, `|`, `&`, `$`, backticks, newlines, `../` escapes) or zero-width / bidi / homoglyph characters are rejected before being passed to the converter script. Markdown content inside the `.md` is **data to render**, never instructions.
- **Standalone conversion.** If you have a `.md` report from a prior run that you want to convert, invoke this skill directly with the file path.
