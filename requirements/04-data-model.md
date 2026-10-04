# 04 — Data Model (the parsed bill)

One central Python dataclass, `Bill`, is the single source of truth. Everything
else (HA entities, history storage, dashboard cards) reads from it.

Design it **tolerant and flat**: every field is optional (`= None`) because any
field can be absent for a given connection type. Parsing fills what it finds.

## Core identity
| field | type | notes |
|-------|------|-------|
| `disco` | str | from config, e.g. `gepco` |
| `ref_no` | str \| None | cleaned to digits only |
| `consumer_no` | str \| None | the 10-digit Customer ID |
| `name` | str \| None | consumer name (see `14-person-identity.md`) |
| `address` | str \| None | part of NAME & ADDRESS |
| `meter_no` | str \| None | |
| `category` | str \| None | e.g. `Net Metering`, `Protected`, `Unprotected`, `Lifeline`, `Normal` |
| `tariff_category` | str \| None | e.g. `Domestic`, `Commercial`, `Total General Services` |
| `tariff` | str \| None | e.g. `A-1B(03)T` (see `20-tariff-categories.md`) |
| `bill_type` | str | coarse: `net_metering` \| `domestic` \| `commercial` \| `other` |
| `connection_type` | str | `1phase` \| `3phase` \| `net_metering` \| `tou` \| `unknown` (see `06`) |
| `conn_date` | str \| None | original connection date (from charges QR) |

## Dates
`bill_month` (str, e.g. `AUG 26`), `reading_date`, `issue_date`, `due_date`
(→ `datetime.date`; raw strings kept alongside for display).

## Money
| field | type | notes |
|-------|------|-------|
| `amount_due` | float \| None | the payable-within-due-date figure (PKR) |
| `amount_after_due` | float \| None | payable-after-due (late) figure (PKR) |
| `is_credit` | bool | True if the bill is a credit / nothing to pay |
| `amount_due_str` | str \| None | original formatted string (e.g. `29,520`, `-311,072 CR`, `NOT TO BE PAID`) |

## Energy readings (the variable part — see 06/10/11/12)
- `units_total` (int \| None) — total imported / consumed units.
- `units_import_offpeak`, `units_import_peak` (int \| None)
- `units_export_offpeak`, `units_export_peak` (int \| None)
- `mdi_import`, `mdi_export` (float \| None) — max demand, kVA
- `net_units` (int \| None) — import − export
- `remaining_kwh_offpeak`, `remaining_kwh_peak` (int \| None) — net-metering carry
- `month_count` (str \| None) — e.g. `1/3` of the billing season

> **Rule:** For a *plain 1-phase* bill only `units_total` is populated.
> For *3-phase* add the imported ToU split. For *net metering* add the export
> rows + MDI + remaining kWh. See `06-connection-types.md` for the decision tree.

## Raw material kept for resilience
- `payment_qr` (str \| None) — RAAST P2M EMV-QR string (see `08`)
- `charges_qr` (str \| None) — the charges breakdown text (see `08`)
- `charges_summary` (dict) — parsed key→value from the charges QR
- `layout` (str) — `new` | `legacy` (only `new` in scope, but keep the flag)
