# 18 — Multiple Consumers / Connections

One HA installation should support **many** bill connections (different family
members, properties, shops).

## Model
- Each **config entry** = one consumer = one DISCO + identifier (`02`).
- Users add as many entries as needed via "Add Integration" → same wizard.
- Each entry is an independent **device** in HA with its own entity set and its
  own fetch schedule/history.

## Uniqueness
- Prevent exact duplicates (same DISCO + same number) at config time with a
  friendly error.
- Entity IDs derive from the stored number so they're stable:
  `wapda.gepco_02124442124805.amount_due` etc.

## Namespacing & readability
- Device name: `<consumer name> (<DISCO>)` when known, else `<DISCO> <number>`
  (`14`).
- All entities share the per-consumer device so dashboards can group per person.

## Independence of failure
- One consumer failing to fetch (maintenance, geo, not-ready) must **not**
  affect the others. Each entry's retry/back-off and availability is independent
  (`17`, `19`).

## Scale
- The reference pipeline tracks hundreds of subscriptions and staggers them.
  Our HA integration targets a handful, but reuse the same *staggered,
  one-at-a-time* fetching discipline so a large household doesn't flood the portal.
