# 07 — Bill Format 2026 (the layout we must parse)

The PITC bill page was **redesigned in 2026**. We target **only the new layout**.

## Structural facts (from sample bills)
- The page has a **`.gbn-app-shell`** root and a right-hand panel. Every field
  is a **label/value pair**: a `<span class="en-lbl">LABEL</span>` next to a
  value cell.
- **Value cells** use these classes: `val-space`, `right-main-val`,
  `right-panel-date-val`, `slip-matrix-value`.
- **Label cells** use: `en-lbl`, `right-panel-en`. (Search stops at the next
  label, so an *empty* field never borrows the next field's value.)
- **Multi-value cells** (meters/readings) are one cell with several `<br>`-
  separated lines — e.g. a 3-phase bill's `UNITS` cell = `1098<br>394<br>1247<br>1`.

## Detection
A document is "new format" if it contains any of: `.gbn-app-shell`,
`.right-panel-en`, `[class*='val-space']`, or a QR `<textarea id="*qr*text*">`.
(A legacy `<h4>`-header parser can stay as a fallback for old archives, but new
format is the only thing we actively support.)

## Reliable label inventory observed on new-format bills
REFERENCE NO · CONSUMER ID · NAME & ADDRESS · TRANSFORMER · FEEDER · SUB DIVISION ·
CATEGORY · STATUS · TARIFF CATEGORY · SAN LOAD · CURR MDI · TARIFF · METER NO ·
MF · PREVIOUS READING · PRESENT READING · UNITS · Deferred Amount ·
Outstanding Install. · BILL MONTH · READING DATE `(Pro-Rata)` · ISSUE DATE ·
⚠ DUE DATE

> **Robustness principle:** locate fields by **English label text** (case-
> insensitive, substring), never by a fixed CSS path — the site tweaks class
> names. When the visible HTML value is empty, **fall back to the charges QR**
> payload (`08-qr-codes.md`), which is machine-written and stable.
