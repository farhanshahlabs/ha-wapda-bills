# 11 — 3-Phase Connection

A 3-phase connection reports **three** readings for the month.

## The three readings to expose
| Sensor | Meaning |
|--------|---------|
| **Total Units Imported** | total across all phases |
| **Units Imported — Off Peak** | ToU off-peak imported |
| **Units Imported — Peak** | ToU peak imported |

## How it appears on the bill
The `UNITS` (and PREVIOUS/PRESENT READING) cells contain **multiple
`<br>`-separated values**. For a 3-phase net-metering sample the raw `UNITS`
cell was `1098 / 394 / 1247 / 1` (that example was also net metering, hence 4).
A pure 3-phase (no export) connection shows the three imported values.

> **Must pin down** the exact column order (which `<br>` line = total, which =
> off-peak, which = peak) from clean 3-phase *non-net* sample bills. The
> `06-connection-types.md` decision tree + the `bills_html` samples are the
> ground truth. (Logged as an open question in `23`.)

## What to expose
- The 3 imported-unit sensors above (see `16-entities.md` for naming).
- The 4 base fields (`05`).
- `SAN LOAD` + `CURR MDI` as attributes (3-phase connections usually have a real
  MDI value, unlike 1-phase).

## Notes
- 3-phase and net-metering overlap: a **3-phase net-metering** connection shows
  *both* the 3-phase split *and* the export side (6 rows) → it is classified as
  `net_metering` (`06`) and shows the full `12` set.
- ToU (peak/off-peak) without export = a 3-phase `tou` connection.
