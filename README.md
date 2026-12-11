# TabDiff v1.1.0

**100% offline Windows desktop app** for structural CSV & Excel (`.xlsx`) diffing, multi-file batch merge & deduplication, 1-click encoding & leading-zero repair, and paginated DuckDB SQL querying.

![TabDiff Cover](assets/cover-1280x720.png)

---

## Download & Upgrade

- **Download TabDiff Free v1.1.0 (Windows)**: [GitHub Releases (Latest)](https://github.com/addd123/tabdiff/releases/latest) · [Gumroad Free Mirror ($0+)](https://2444392812098.gumroad.com/l/ffjol)
- **Upgrade to TabDiff Pro ($19 Launch — One-Time Payment, No Subscriptions)**:
  - **Polar Checkout (Primary)**: https://buy.polar.sh/polar_cl_QSv995flcEeJanI6GzhAqHiTdc1bTk6KkEJGE3Tu6vk
  - **Gumroad Store Mirror**: https://2444392812098.gumroad.com/l/hyclbx

---

## What's New in v1.1.0

- **4-Language UI + Persistent Disk Settings (`EN` / `한국어` / `简体中文` / `日本語`)**: Simplified Chinese (`简体中文`) added; first launch starts cleanly in English (`EN`), and your chosen language plus Dark/Light theme now persist in `%APPDATA%\TabDiff\settings.json` across restarts.
- **Simplified Chinese Encoding Repair (`GB18030` / `GBK`) + 1-Click Download**: Added `GB18030`/`GBK` detection alongside `CP949`, `EUC-KR`, `Shift-JIS`, `Windows-1252`, `UTF-16`, and `UTF-8`, plus immediate 1-step export download.
- **Accurate Numeric Profiling & Paginated Viewer/SQL**: Numeric columns (`unit_price`, `stock_qty`, etc.) compute true numeric min/max instead of text order; added table pagination & column sorting UI, and sandboxed read-only SQL now supports `REPLACE()`.
- **Hardened 5-Tool Local MCP Server (Pro)**: Added `tabdiff_query_table` alongside `tabdiff_inspect_table`, `tabdiff_diff_tables`, `tabdiff_merge_tables`, and `tabdiff_repair_encoding` with tool annotations, structured schemas, and hardened error handling.
- **Accessible Light Mode & Commercial UI Polish**: High-contrast Light Mode badges, unified offline `Open File...` + drag-and-drop flow, Free/Pro badges, and refreshed Windows showcase screenshots.

---

## Why TabDiff?

Line-by-line text diff tools (`git diff`, WinMerge) break whenever spreadsheet rows are sorted differently, columns are reordered, or files are `.xlsx` workbooks. Meanwhile, opening CSVs in Excel destroys leading zeros (`00412` → `412`) and scrambles legacy encodings (`CP949`, `EUC-KR`, `Shift-JIS`, `GB18030`, `GBK`, BOM-less `UTF-8`).

**TabDiff** handles all of it locally on your PC — **zero cloud uploads, zero accounts, zero subscriptions**:

- **Structural Key-Column Diff (CSV, TSV & `.xlsx`)**: Match rows by 1 or more primary/composite key columns regardless of row shuffling or added/removed/reordered columns. Measured **~500 ms** on a 100,000-row × 10-column DuckDB structural diff.
- **1-Click Encoding & Leading-Zero Repair**: Auto-detect `CP949`, `EUC-KR`, `Shift-JIS`, `GB18030`, `GBK`, `Windows-1252`, `UTF-16`, and BOM-less `UTF-8` with live mojibake-vs-repaired preview. Export Excel-safe `UTF-8-BOM .csv` or text-safe `.xlsx` (`00412` stays `00412`).
- **Multi-File Batch Merge & Key Deduplication (Pro)**: Combine 2–100+ CSV/TSV/XLSX files with mismatched column orders (`Union` or `Intersection` schema), add `_source_file` lineage, and deduplicate by key (`first`/`last`) using clickable key chips.
- **Executive Diff Reports (Pro)**: Export standalone zero-CDN HTML diff reports and color-coded multi-sheet `.xlsx` workbooks (`Summary`, `Modified`, `Added`, `Removed`) with cell-level `old → new` highlights.
- **Paginated Viewer & Read-Only DuckDB SQL**: Profile numeric & string columns accurately, paginate/sort large sheets, and run `SELECT` / `WITH` / `SUMMARIZE` / `REPLACE()` / cross-file `JOIN` queries locally.
- **Native Zero-Console Windows GUI + `EN / 한국어 / 简体中文 / 日本語`**: Double-clicking `TabDiff-Free.exe` or `TabDiff-Pro.exe` launches directly with zero terminal window, starting cleanly in English (`EN`) and remembering your selected language & Dark/Light theme on disk.
- **CLI & Local MCP Server (Pro)**: Scriptable `tabdiff-cli.exe diff|merge|repair|query` and local JSON-RPC 2.0 MCP server (`tabdiff-cli.exe mcp`, 5 tools).

---

## Screenshots

### Structural Diff (English & 한국어)
![Structural Diff EN](assets/screenshot-diff.png)
![Structural Diff KO](assets/screenshot-diff-ko.png)

### 1-Click Encoding & Leading-Zero Repair
![Encoding Repair](assets/screenshot-repair.png)

### Multi-File Batch Merge & Deduplication (Pro)
![Batch Merge](assets/screenshot-merge.png)

### High-Speed Viewer & Read-Only DuckDB SQL
![Viewer and SQL](assets/screenshot-sql.png)

---

## Quick Start (Windows 10/11)

1. Download `TabDiff-Free-v1.1.0-Windows.zip` from [GitHub Releases](https://github.com/addd123/tabdiff/releases/latest) (or [Gumroad](https://2444392812098.gumroad.com/l/ffjol)).
2. Extract the ZIP folder anywhere on your PC.
3. Double-click **`TabDiff-Free.exe`** (no Python installation, no internet connection, no terminal window).
4. Try the built-in **Load Demo Dataset** button or load the sample files in `samples/`.

*(For CLI encoding repair automation, use `tabdiff-cli.exe repair` inside the same extracted folder.)*

---

## Free vs Pro Edition

| Capability | TabDiff Free ($0) | TabDiff Pro ($19 Launch / $29 Regular) |
|---|---|---|
| Structural CSV/TSV/XLSX Diff | Up to 10,000 rows/file | **Unlimited rows** |
| 1-Click Encoding & `00412` Repair | UI + `repair` CLI (≤ 10k rows) | **Unlimited rows** |
| Paginated Table Viewer & DuckDB SQL | Up to 10,000 rows/file | **Unlimited rows** |
| Multi-File Batch Merge & Dedup | — | **Included (2–100+ files)** |
| Standalone HTML & Styled XLSX Reports | — | **Included** |
| Full CLI (`diff`, `merge`, `query`) | — | **Included** |
| Local MCP Stdio Server (`tabdiff-cli.exe mcp`) | — | **Included (5 tools)** |
| 100% Offline Privacy + EN/KO/ZH/JA UI | Included | **Included** |

---

## How TabDiff Compares

| Feature | TabDiff Pro | Modern CSV ($59) | Easy Data Transform ($99) | Beyond Compare ($35–$70) |
|---|---|---|---|---|
| Price (One-Time) | **$19 Launch** | $59 | $99 | $35 Std / $70 Pro |
| Key-Based `.xlsx` + CSV Diff | **Yes (Composite Keys)** | No | Transform-focused | Table compare (Pro $70) |
| Multi-File Batch Merge + Dedup | **Yes (`_source_file`)** | No | Yes | No |
| 1-Click Mojibake + `00412` Repair | **Yes (CP949/SJIS/GB18030/BOM)** | Encoding menu | Manual transforms | No |
| Embedded DuckDB SQL | **Yes (`SELECT`/`JOIN`/`REPLACE`)** | No | No | No |
| Native Local MCP Server | **Yes (5 JSON-RPC tools)** | No | No | No |

---

## FAQ

- **Does TabDiff upload my spreadsheets anywhere?** Never. Everything runs 100% offline on your Windows machine.
- **Why distribute binaries here without Pro source code?** This repository is the official public release channel and issue tracker for **TabDiff Free** binaries and sample datasets; commercial Pro builds and source code remain proprietary.
- **Can I switch languages?** Yes — the app starts cleanly in English (`EN`), and you can switch anytime between `EN`, `한국어`, `简体中文`, and `日本語` in the top navigation bar (persisted in `%APPDATA%\TabDiff\settings.json`).
