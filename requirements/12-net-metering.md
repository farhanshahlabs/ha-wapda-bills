# 12 — Net Metering / Net Billing Connection

The richest case. Detected when `CATEGORY = Net Metering` and the
**`net-metering-card`** block is present. Exposes **six** ToU readings plus
carry balances.

## The six unit readings (import + export × peak / off-peak)
From the net-metering table (`net-metering-table`), a row × column grid:

|              | Off Peak | Peak | MDI |
|--------------|----------|------|-----|
| **Export (kWh)**  | `units_export_offpeak` | `units_export_peak` | `mdi_export` |
| **Import (kWh)**  | `units_import_offpeak` | `units_import_peak` | `mdi_import` |
| **Net (kWh)**     | `net_offpeak` | `net_peak` | |

- **Total units exported** = export off-peak + export peak.
- **Total units imported** = import off-peak + import peak (or the main UNITS cell).
- **Net** = import − export (negative net = net exporter, gets credit).

Real sample (`0612…R` 3-phase net metering, 10 kW):
```
Export: off 1247, peak 1, MDI 9.85
Import: off 1098, peak 394, MDI 9.21
Net:    off -149, peak 393
```

## Also expose for net metering
- **Remaining / carry kWh** — `Remaining kWh (O)` and `(P)` with **Previous** and
  **Present** columns (`remaining_kwh_offpeak/peak`). This is the un-billed solar
  credit rolling into next month.
- **Month Count** — e.g. `1/3`, `2/3`, `3/3` of the quarterly billing season.
- **Contract / license expiry** — see `13-credit-load-dg.md`.
- **`STATUS`** cell may hold outstanding carry, e.g.
  `Outstanding Units : 47(I), 38(E)`.

## Notes
- A net-metering bill that is a **net exporter** shows a **negative** UNITS /
  negative amount → `is_credit=True`. The dashboard must render a *credit*, not
  a negative debt.
- Net billing (no full offset) behaves like net metering for the 6 readings;
  the `category` distinguishes them (`06`).
