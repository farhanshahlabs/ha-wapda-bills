# 09 — Geo-Lock / Pakistan-Only Access

The bill portal (`bill.pitc.com.pk`) is (per the project brief) **geo-locked to
Pakistan** — the integration is expected to run where it is reachable.

## Implication for Home Assistant
- The HA instance making the fetches should be **in Pakistan** (or the request
  must originate from a Pakistan IP). Document this clearly in the setup flow and
  the README so users aren't confused when it fails from elsewhere.

## What to do in code
1. **Surface the failure explicitly.** If the GET/POST to `bill.pitc.com.pk`
   returns a geo-block / empty / redirect-to-block page, raise a *distinct*
   error type `GeoBlocked` (see `19-error-handling.md`) with a clear message:
   "The bill site appears to be geo-restricted; run Home Assistant in Pakistan
   or route traffic through a Pakistan IP."
2. Do **not** retry hundreds of times on a geo-block — fail fast and stay
   "unavailable" with the geo reason (a geo-block won't fix itself by retrying).

## ⚠ Verify before building (open question — logged in `23-open-questions.md`)
- The reference script (`C:\scheduled\bill_common.py`) notes that **as of 2026 the
  site "used to be geo-locked" but is now "reachable worldwide, no VPN required."**
  So the geo-lock status **may have changed**. We must **test from a non-PK IP**
  before deciding whether the geo constraint is still real. Keep this requirement
  soft until verified — code the detection, don't assume it's still enforced.
