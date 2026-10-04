# 21 — Reference Implementation (ground truth)

A working bill pipeline **already exists** and proves the hard parts. Reuse its
logic rather than reinventing.

## Locations
- **`C:\scheduled`** — the proven pipeline:
  - `bill_common.py` — config, **`fetch_bill_html()`** (the 3-step ASP.NET
    postback, `03`), `DISCO_URLS`, maintenance/not-found detectors, and the
    MySQL `tracked_bills` / `billing_history` schema (the history model for `15`).
  - `download_bills.py` — **stage 1: download-only** (saves raw HTML; never
    parses) + weekend skip + staggered sleep + retry-after knobs.
  - `bill_parser.py` — **stage 2: parser** with **new (2026) layout** auto-detect,
    label-relative field extraction, **QR extraction/parsing** (`08`), and a
    legacy-`<h4>` fallback.
  - `process_bills.py` — parses raw HTML + writes history.
  - `bills_html/`, `bills_raw/`, `bills_debug/` — sample fetched bills.
- **`D:\projects\pk_scheduled_jobs\bills_html`** — a large archive of real
  fetched bills (hundreds of consumers).

## What to lift / adapt
1. **Fetch flow** → `03` (copy the 3-step sequence + headers + UA verbatim).
2. **New-format parser** → `07`/`08` (label classes, value classes, QR handling,
   `_parse_amount` for `CR`/`NOT TO BE PAID`).
3. **Detectors** → `19` (`is_maintenance_page`, `is_bill_not_found`).
4. **History schema** → `15` (adapt the `billing_history` columns).
5. **Sample bills** → test fixtures. **Only use bills from the last few months**
   (2026) — older ones are the pre-redesign format and are out of scope.

## Key proven facts (do NOT re-litigate)
- The site is `bill.pitc.com.pk`; each DISCO = one slug path.
- New-format detection = `.gbn-app-shell` / `[class*='val-space']` / QR textarea.
- Multi-value cells are `<br>`-separated; labels are `en-lbl`/`right-panel-en`.
- Charges QR is the stable fallback source; RAAST QR starts `0002…`.

## Porting caveat
The reference targets **MySQL + a cron script**. The HA integration instead runs
in-process with HA's async model. So: keep the *logic* (fetch/parse/detect), but
re-implement persistence (SQLite or HA recorder) and scheduling (HA helpers)
natively. Don't drag the MySQL/cron scaffolding in.
