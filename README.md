# TabDiff v1.0.0

**100% offline Windows desktop app** for structural CSV & Excel (`.xlsx`) diffing, multi-file batch merge & deduplication, 1-click encoding & leading-zero repair, and high-speed DuckDB SQL querying.

![TabDiff Cover](assets/cover-1280x720.png)

---

## Download & Upgrade

- **Download TabDiff Free v1.0.0 (Windows)**: [GitHub Releases (Latest)](https://github.com/addd123/tabdiff/releases/latest) · [Gumroad Free Mirror ($0+)](https://2444392812098.gumroad.com/l/ffjol)
- **Upgrade to TabDiff Pro ($19 Launch — One-Time Payment, No Subscriptions)**:
  - **Polar Checkout (Primary)**: https://buy.polar.sh/polar_cl_QSv995flcEeJanI6GzhAqHiTdc1bTk6KkEJGE3Tu6vk
  - **Gumroad Store Mirror**: https://2444392812098.gumroad.com/l/hyclbx

---

## Why TabDiff?

Line-by-line text diff tools (`git diff`, WinMerge) break whenever spreadsheet rows are sorted differently, columns are reordered, or files are `.xlsx` workbooks. Meanwhile, opening CSVs in Excel destroys leading zeros (`00412` → `412`) and scrambles legacy encodings (`CP949`, `EUC-KR`, `Shift-JIS`, BOM-less `UTF-8`).

**TabDiff** handles all of it locally on your PC — **zero cloud uploads, zero accounts, zero subscriptions**:

- **Structural Key-Column Diff (CSV, TSV & `.xlsx`)**: Match rows by 1 or more primary/composite key columns regardless of row shuffling or added/removed/reordered columns. Measured **~500 ms** on a 100,000-row × 10-column DuckDB structural diff.
- **1-Click Encoding & Leading-Zero Repair**: Auto-detect `CP949`, `EUC-KR`, `Shift-JIS`, `Windows-1252`, `UTF-16`, and BOM-less `UTF-8` with live mojibake-vs-repaired preview. Export Excel-safe `UTF-8-BOM .csv` or text-safe `.xlsx` (`00412` stays `00412`).
- **Multi-File Batch Merge & Key Deduplication (Pro)**: Combine 2–100+ CSV/TSV/XLSX files with mismatched column orders (`Union` or `Intersection` schema), add `_source_file` lineage, and deduplicate by key (`first`/`last`).
- **Executive Diff Reports (Pro)**: Export standalone zero-CDN HTML diff reports and color-coded multi-sheet `.xlsx` workbooks (`Summary`, `Modified`, `Added`, `Removed`) with cell-level `old → new` highlights.
- **High-Speed Viewer & Read-Only DuckDB SQL**: Profile columns (null counts, distinct counts, min/max) and run `SELECT` / `WITH` / `SUMMARIZE` / cross-file `JOIN` queries locally.
- **Native Zero-Console Windows GUI + Built-in `EN / 한국어 / 日本語` Switcher**: Double-clicking `TabDiff-Free.exe` or `TabDiff-Pro.exe` launches directly with zero terminal window, and the top bar switches instantaneously between English, Korean, and Japanese.
- **CLI & Local MCP Server (Pro)**: Scriptable `tabdiff-cli.exe diff|merge|repair|query` and local JSON-RPC 2.0 MCP server (`tabdiff-cli.exe mcp`).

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

1. Download `TabDiff-Free-v1.0.0-Windows.zip` from [GitHub Releases](https://github.com/addd123/tabdiff/releases/latest) (or [Gumroad](https://2444392812098.gumroad.com/l/ffjol)).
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
| Table Viewer & DuckDB SQL | Up to 10,000 rows/file | **Unlimited rows** |
| Multi-File Batch Merge & Dedup | — | **Included (2–100+ files)** |
| Standalone HTML & Styled XLSX Reports | — | **Included** |
| Full CLI (`diff`, `merge`, `query`) | — | **Included** |
| Local MCP Stdio Server (`tabdiff-cli.exe mcp`) | — | **Included** |
| 100% Offline Privacy + EN/KO/JA UI | Included | **Included** |

---

## How TabDiff Compares

| Feature | TabDiff Pro | Modern CSV ($59) | Easy Data Transform ($99) | Beyond Compare ($35–$70) |
|---|---|---|---|---|
| Price (One-Time) | **$19 Launch** | $59 | $99 | $35 Std / $70 Pro |
| Key-Based `.xlsx` + CSV Diff | **Yes (Composite Keys)** | No | Transform-focused | Table compare (Pro $70) |
| Multi-File Batch Merge + Dedup | **Yes (`_source_file`)** | No | Yes | No |
| 1-Click Mojibake + `00412` Repair | **Yes (CP949/SJIS/BOM)** | Encoding menu | Manual transforms | No |
| Embedded DuckDB SQL | **Yes (`SELECT`/`JOIN`)** | No | No | No |
| Native Local MCP Server | **Yes (4 JSON-RPC tools)** | No | No | No |

---

## FAQ

- **Does TabDiff upload my spreadsheets anywhere?** Never. Everything runs 100% offline on your Windows machine.
- **Why distribute binaries here without Pro source code?** This repository is the official public release channel and issue tracker for **TabDiff Free** binaries and sample datasets; commercial Pro builds and source code remain proprietary.
- **Can I switch languages?** Yes — click `EN | 한국어 | 日本語` in the top navigation bar anytime.
