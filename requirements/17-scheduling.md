# 17 — Scheduling (monthly refresh + retries)

Bills are issued **monthly** and don't change mid-cycle, so we don't poll
aggressively. The cadence is per-consumer and adapts to what we observe.

## Default behaviour
- On HA **start**: fetch all configured consumers once (staggered).
- **Re-fetch** on a low-frequency interval (e.g. every **12–24 h**) but only
  *act* when a **new `issue_date`** appears or the month rolls over.
- Skip work on **weekends** (bills don't change Sat/Sun — mirrors the reference
  script's `is_weekend` guard) to be gentle on the portal.

## "Is a new bill out yet?" logic
- Track the last seen `issue_date` per consumer.
- The DISCO typically publishes a bill a few days after the meter reading.
  After a reading date has passed, start checking more eagerly (e.g. daily) for
  up to ~N days; once a new bill lands, back off to the slow cadence.

## Retry / back-off (`19-error-handling.md`)
- **Site down / maintenance / timeout** → exponential back-off (e.g. 1h → 3h →
  12h, capped), keep last good data, mark device "unavailable" only after
  several consecutive failures.
- **Bill not ready yet** (valid "Bill Not Found") → *expected*, not an error;
  keep the previous bill's values and quietly keep polling until the new one
  appears.
- **Geo-block** → fail fast, stay unavailable with a clear message, do **not**
  hammer retries (`09`).
- Stagger fetches across consumers with a random 30–90 s sleep so we don't burst
  the portal (`C:\scheduled` uses 30–90 s).

## Configurable knobs (optional, sensible defaults)
- `refresh_interval` (default auto), `retry_min/max`, `check_new_bill_after_days`.
- Expose as optional config-flow options, but zero-config must just work.
