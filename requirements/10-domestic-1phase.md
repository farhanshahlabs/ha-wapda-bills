# 10 — Domestic 1-Phase Connection (simplest case)

The common case: a plain single-phase residential meter with **one** reading.

## What to expose
- **One energy reading: Total Units (imported/consumed)** for the billing month.
  - Source: the single-line `UNITS` value cell (e.g. `187`, `634`), or the
    `UNITS:` line in the charges QR as fallback.
- Plus the 4 base fields from `05-bill-display-fields.md`.
- Plus identity/tariff context (`14`, `20`) as attributes — e.g. consumer name,
  `A-1A(01)` tariff, sanctioned load.

## Sample (real, new format)
```
METER NO = S-P 8448480        MF = 1
PREVIOUS READING = 8164
PRESENT READING  = 8351
UNITS = 187
```
→ `units_total = 187`. Only **one** reading cell (no `<br>` split).

## Notes
- Sanctioned load (`SAN LOAD`, e.g. `2` kW) is present — expose as attribute.
- `CURR MDI` is typically **empty** on simple 1-phase; don't force it.
- This is the baseline entity set every other connection type *adds onto*.
  Keep the 1-phase path dead simple; it's the highest-volume case.
