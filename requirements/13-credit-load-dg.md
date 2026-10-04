# 13 — Credit, Sanctioned Load, MDI, DG Capacity, License Expiry

Fields that appear on **net metering / net billing** connections (mostly absent
on plain 1-phase).

| Field | Meaning | Source on bill |
|-------|---------|----------------|
| **Credit units (peak)** | off/peak import units carried as credit | `Remaining kWh (P)` / `STATUS` `(I)` |
| **Credit units (off-peak)** | | `Remaining kWh (O)` / `STATUS` `(E)` |
| **Sanctioned load** | approved capacity, kW | **`SAN LOAD`** cell (also in charges QR `SAN LOAD:`) |
| **Actual import MDI** | max demand imported last cycle, kVA | **`CURR MDI`** cell (or `Import` row's MDI col in net table) |
| **Total export DG capacity** | approved DG / generation capacity, kW | `DG Capacity (11 KW)` in the `net-metering-capacity` block |
| **Actual export MDI** | max demand exported last cycle, kVA | `Export` row's MDI column in the net table |
| **Contract / license expiry** | when the net-metering agreement ends | sentence in bill: *"Your net meter license expiry date is 13/09/2030."* |

## Parsing notes
- **Sanctioned load** `SAN LOAD` is a plain number (kW). Expose as an attribute
  and/or `number` (settable? no — read-only, so attribute).
- **`CURR MDI`** is frequently **empty** on 1-phase; on net-metering use the MDI
  column of the import/export table when the cell is blank.
- **DG capacity** lives in the `net-metering-capacity` / `__dg` block, formatted
  as `DG Capacity (11 KW)` — parse the number + unit.
- **License expiry** is a **free-text sentence**, not a labelled cell. Extract
  with a regex like `net meter license expiry date is (\d{2}/\d{2}/\d{4})` and
  normalize to a `date`. This is the "when does the contract expire" requirement.
- `W.E Credit` / `Lock Open Credit` are **adjustment** line items in the charges
  area (usually `0`); keep in `charges_summary`, not top-level, unless nonzero.

## What the dashboard shows (net metering)
Credit units (peak + off-peak), sanctioned load, actual import MDI, DG capacity,
actual export MDI, and a **license expiry** date (ideally as an upcoming-date
suggestion so users get reminded before it lapses).
