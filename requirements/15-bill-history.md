# 15 — Bill History (store for charts & trends)

Each successful fetch appends a **history record** so the user can chart spending
over time and see when a new bill appeared.

## Stored per bill (one row per issue_date)
- `issue_date` (the natural unique key together with consumer)
- `ref_no` / `consumer_no` (for multi-consumer homes)
- `bill_month`, `due_date`, `reading_date`
- `amount_due`, `amount_after_due`, `is_credit`
- `units_total` + the ToU import/export split + MDI (for net/3-phase)
- `connection_type`, `category`, `tariff`
- `db_load_timestamp` (when *we* fetched it)

## Deduplication
- A given `issue_date` for a consumer should be **upserted**, not duplicated —
  re-fetching the same month overwrites the row (bills can be re-issued/adjusted).
- Key: `(consumer_no or ref_no, issue_date)`.

## Why store
1. **Monthly spend chart** in the dashboard (amount over 12 months).
2. **Units trend** — spot a spike / a faulty meter.
3. **"New bill" automations** — trigger an alert/notification when a fresh
   `issue_date` appears.
4. **Credit/offset balance trend** for net-metering (remaining kWh over months).

## HA-side note
- Persistence in HA is available via the standard recorder for sensors, but the
  structured history (esp. ToU splits + credit) is better kept in the integration's
  own lightweight store (SQLite) so charts/attributes survive HA recorder config.
  See `22-packaging.md` for the storage location.
