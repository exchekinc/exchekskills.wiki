# API Reference

ExChek ships **two MCP servers** with the plugin. Skills talk to them through MCP tools — not raw HTTP — so calls are sanitized, audit-logged, and routed by the data-source gate. No authentication required; no payment required; no PII transits the network.

**Hosted API base URL (MCP):** `https://api.exchek.us/mcp`

**Full API reference:** https://docs.exchek.us/docs/api-reference

---

## The two MCP servers

| Server | Transport | Where it runs | What it provides |
|--------|-----------|---------------|------------------|
| `exchek` (local) | stdio, local-first | Claude Code / desktop (needs a local Node runtime) | eCFR lookups (www.ecfr.gov primary, api.exchek.us fallback), Trade.gov CSL screening, input sanitization, CUI gate, HMAC-chained audit log, `.docx` converter |
| `exchek-api` (hosted) | HTTP at `https://api.exchek.us/mcp` | Anywhere, including Claude Cowork | eCFR lookups + skill retrieval (`list_skills` / `get_skill` / `get_skill_bundle`). No auth, no PII |

**Local `exchek` tools** include `regulatory_source` (the data-source gate), `ecfr_get_part`, `ecfr_full_text`, `csl_search`, `csl_sources`, `sanitize_input`, `cui_gate`, `audit_log` / `audit_verify` / `audit_tail`, and `report_to_docx`. Screening, sanitization, audit logging, the CUI gate, and report generation always run on this **local** server — regardless of the data-source setting.

**Hosted `exchek-api` tools** cover eCFR part/section structure and full-text search plus skill retrieval. In Claude Cowork the local stdio server cannot spawn, so the hosted server is the one that runs.

---

## `regulatory_source` setting (the data-source gate)

Skills call `regulatory_source` before pulling any CFR text. The setting decides which server serves eCFR data:

| Value | Behavior |
|-------|----------|
| `ask` (default) | A one-time, per-session gate lets the user choose (ExChek API recommended). |
| `local` | Always use the local `exchek` MCP (www.ecfr.gov primary, api.exchek.us fallback, cached on-machine). |
| `api` | Always use the hosted `exchek-api` MCP at `https://api.exchek.us/mcp`. |

Only **CFR part numbers and search terms** ever transit the hosted API — never item descriptions, party names, or results. In Claude Cowork, choose `api` (the local stdio server can't spawn there).

---

## eCFR Part endpoints (hosted HTTP)

The hosted service also exposes plain HTTP/JSON eCFR endpoints under `https://api.exchek.us`. Skills reach this data through the MCP tools above; the routes below document the underlying data surface.

These endpoints return the full structure of a given CFR Part as JSON. Skills use them to apply regulatory logic with current rule text.

| Endpoint | Description | Used by |
|----------|-------------|---------|
| `GET /api/ecfr/774` | 15 CFR Part 774 — Commerce Control List (CCL) | ECCN Classification, License Determination |
| `GET /api/ecfr/738` | 15 CFR Part 738 — Commerce Country Chart | License Determination, Country Risk |
| `GET /api/ecfr/740` | 15 CFR Part 740 — License Exceptions | License Determination |
| `GET /api/ecfr/742` | 15 CFR Part 742 — CCL-based Controls (incl. encryption § 742.15) | Encryption |
| `GET /api/ecfr/744` | 15 CFR Part 744 — End-use Controls (Entity List, MEU) | ECCN Classification, License Determination |
| `GET /api/ecfr/746` | 15 CFR Part 746 — Embargoes and Special Controls | Country Risk, License Determination |
| `GET /api/ecfr/121` | 22 CFR Part 121 — U.S. Munitions List (USML) | ECCN Classification, Jurisdiction |

---

## Full-text search endpoints

Search within a specific Part for a keyword or phrase.

| Endpoint | Description |
|----------|-------------|
| `GET /api/ecfr/:part/search?q=term` | Full-text search within a specific Part |
| `GET /api/ecfr/search?q=term&title=15` | Search across all Parts in Title 15 |

**Examples:**

```
GET https://api.exchek.us/api/ecfr/774/search?q=pressure+sensor
GET https://api.exchek.us/api/ecfr/746/search?q=Russia
GET https://api.exchek.us/api/ecfr/742/search?q=encryption
GET https://api.exchek.us/api/ecfr/search?q=specially+designed&title=15
```

---

## Response format

All part endpoints return JSON with a `nodes` structure. Each node has:

```json
{
  "identifier": "774",
  "label": "Part 774 — The Commerce Control List",
  "children": [
    {
      "identifier": "774.1",
      "label": "§ 774.1 — Introduction",
      "children": []
    }
  ]
}
```

Skills traverse the node tree to find applicable sections and cite specific parts in the output.

---

## eCFR source endpoints

Under the **local** `exchek` MCP, the primary regulatory source is the official eCFR developer API at www.ecfr.gov (the hosted api.exchek.us is the automatic fallback; the source used is recorded on every response). Under the **hosted** `exchek-api` MCP, api.exchek.us serves the data directly.

| Endpoint | Description |
|----------|-------------|
| `GET https://www.ecfr.gov/api/versioner/v1/structure/current/title-15.json` | Title 15 (Commerce) — extract Part 774, 738, 740, 742, 744, 746 |
| `GET https://www.ecfr.gov/api/versioner/v1/structure/current/title-22.json` | Title 22 (Foreign Relations) — extract Part 121 |

The eCFR API requires no key and returns the same node structure.

---

## Trade.gov CSL API (CSL Search skill only)

The [CSL Search](CSL-Search) skill screens parties against the Trade.gov Consolidated Screening List — a separate system from the eCFR data. Screening runs through the **local** `exchek` MCP (`csl_search` / `csl_sources`), so it requires Claude Code or a desktop runtime and is not available in Cowork. This one needs a **free API key** from developer.trade.gov.

| Endpoint | Description |
|----------|-------------|
| `GET https://data.trade.gov/consolidated_screening_list/v1/search` | Search the CSL by name and other parameters |
| `GET https://data.trade.gov/consolidated_screening_list/v1/sources` | List available source abbreviations |

**Authentication:** API key as a query parameter or header (see developer.trade.gov for exact method).

**Key parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | string | Party name to search |
| `fuzzy_name` | boolean | Enable fuzzy matching (use with `name`) |
| `sources` | string | Comma-separated source abbreviations (DPL, EL, SDN, etc.) |
| `countries` | string | ISO alpha-2 codes, comma-separated |
| `size` | integer | Results per page (max 50) |
| `offset` | integer | Pagination offset |

Full parameter list: [developer.trade.gov](https://developer.trade.gov/api-details#api=consolidated-screening-list&operation=search)

---

## Rate limits and availability

Neither MCP server has documented rate limits for normal skill use. The local `exchek` MCP uses www.ecfr.gov as its primary source and falls back to api.exchek.us automatically if it is unreachable.

The Trade.gov CSL API is maintained by ITA. Check developer.trade.gov for current status and rate limit terms.

---

## Keeping data current

Both servers serve live eCFR data. The local `exchek` MCP fetches current regulatory text at runtime and caches part structure on-machine (24h) so repeat lookups stay fast; the hosted `exchek-api` MCP is edge-cached. Every response records the source and pull timestamp, and any determination older than **30 days** should be re-run.
