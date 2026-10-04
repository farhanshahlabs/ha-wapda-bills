# 01 — Overview

**What we're building:** a Home Assistant custom integration that automatically
fetches a user's electricity bill **every month** and exposes the bill's data to
Home Assistant (sensors, dashboard cards, history, automations).

**Target users:** electricity consumers in **Pakistan** who want their bill in
their smart home without logging into their distributor's website.

**In one sentence:** point the integration at your distribution company + your
reference/consumer number, and it pulls your monthly bill and surfaces the key
figures (amount due, due date, units, and for solar/net-metering connections the
import/export breakdown).

## Success criteria
1. A user adds the integration in the HA UI and completes setup in under 2 minutes.
2. After setup, the latest bill's key figures are visible in the UI within a minute.
3. It refreshes automatically around each billing cycle without user action.
4. It works for the three connection shapes we support (see `06-connection-types.md`):
   simple 1-phase domestic, 3-phase, and net metering / net billing.
5. It fails gracefully and clearly when the bill site is down, the bill isn't
   ready yet, or the site geo-blocks the request.

## Out of scope (for now)
- **Payment** — we *read* the bill; we do not pay it (the RAAST payment QR is
  parsed for display only, see `08-qr-codes.md`).
- **Legacy (pre-2026) bill format** — only the new 2026 layout is in scope
  (`07-bill-format-2026.md`).
