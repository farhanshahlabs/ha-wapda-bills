# 02 — Setup Flow (Home Assistant configuration flow)

The integration is added via **Settings → Devices & Services → Add Integration**.
The config flow is a short, friendly wizard.

## Steps
1. **Select distribution company (DISCO).**
   Dropdown of the DISCOs we support (initially: GEPCO, IESCO, LESCO, MEPCO,
   FESCO, PESCO, HESCO, QESCO, SEPCO, TESCO — the full list is in
   `03-fetch-flow.md` → `DISCO_URLS`).
2. **Select the identifier type** — a choice between exactly two options:
   - **Reference No** (14 digits, e.g. `02124442124805`)
   - **Consumer No** (10 digits, e.g. `1121004563`)
3. **Enter the number.**
   Free-text numeric field; validate length/digits for the chosen type
   (soft-warn on mismatch, hard-fail only if clearly empty).

## Behaviour after submit
- On save, immediately trigger a first fetch in the background.
- If the first fetch succeeds → the entry becomes *available* and entities appear.
- If the first fetch fails (site down / bill not ready / geo-blocked) → show a
  clear setup error **but still allow saving** so the user can come back; the
  integration keeps retrying on its schedule (`17-scheduling.md`).

## Persistence
- Each config entry stores: `disco`, `lookup_type` (`refno` | `consumer`),
  `number`. These are the only inputs required; everything else (name, category,
  tariff, etc.) is *discovered* from the first successful bill.
- Multiple entries = multiple consumers (`18-multiple-consumers.md`).

## Design notes / constraints
- No account, no password, no 2FA — the DISCO bill site is a public
  reference/consumer lookup, so the integration is read-only and stateless
  beyond the stored inputs.
- Keep the form to 3 fields max to respect the "under 2 minutes" success
  criterion (`01-overview.md`).
