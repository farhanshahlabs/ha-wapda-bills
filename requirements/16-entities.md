# 16 — Entities Exposed in Home Assistant

The integration creates **sensors** (numeric, for charts/automations) plus
**attributes** (non-numeric context) per consumer. Base set is always present;
the connection type adds more (`06`).

## Base sensors (every bill — `05`)
| Entity | Device class / unit |
|--------|--------------------|
| `wapda.<id>.amount_due` | money, PKR |
| `wapda.<id>.amount_after_due` | money, PKR |
| `wapda.<id>.due_date` | timestamp / date |
| `wapda.<id>.units_total` | energy, kWh |

## 3-phase additions (`11`)
`units_import_total`, `units_import_offpeak`, `units_import_peak` (kWh)

## Net-metering additions (`12`)
`units_import_offpeak`, `units_import_peak`, `units_export_offpeak`,
`units_export_peak` (kWh), `units_net` (kWh), `mdi_import`, `mdi_export` (kVA),
`remaining_kwh_offpeak`, `remaining_kwh_peak` (kWh)

## Optional / event sensors
- `wapda.<id>.new_bill` (boolean, resets each new issue_date) → drives notifications.
- `wapda.<id>.license_expiry` (date, net-metering only) → drives a reminder.

## Attributes (attached to a main device, not separate entities)
- name, address, consumer_no, ref_no, meter_no, category, tariff_category,
  `tariff` (code), sanctioned_load, conn_date, feeder, sub_division,
  `layout`, `bill_month`, `is_credit`, and the raw `amount_due_str`.

## Conventions
- **Device** per consumer; entities are its children. Device name uses the
  consumer's name + DISCO (`14`).
- Use standard HA **device classes** where they fit (`ENERGY`, `MONEY`,
  `TIMESTAMP`) so native dashboards/automation behavior works.
- Keep entity count lean: expose the connection type's *relevant* subset, not
  all fields for all types (`06` controls which appear).
- `state` = latest fetched value; `last_updated` reflects fetch time. A
  stale/failed fetch leaves the last good value but sets the device to
  `unavailable` only after repeated failures (`19`).
