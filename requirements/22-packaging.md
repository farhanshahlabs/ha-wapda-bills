# 22 — Packaging & Component Structure

## Repo / naming
- Repo: **`ha-wapda-bills`** (already cloned here). "WAPDA" is the user-facing
  umbrella name for Pakistan's electricity boards — good for discoverability.
- **Integration (domain) name in HA:** `wapda_bill` (domain) → shown as
  "WAPDA Bill" in the UI.
- **Custom integration** (distributed via **HACS** + a pip-installable custom
  component). Not a core HA PR (no API — we scrape a public portal).

## Component layout
```
custom_components/
  wapda_bill/
    __init__.py            # async_setup, create config entries
    config_flow.py         # the 3-step wizard (02) + options
    const.py               # DISCO list/URLs, defaults, strings, version
    manifest.json          # domain, name, version, requirements, i18n
    strings/en.json        # config-flow + error strings (user-facing, 19)
    wapda_client.py        # the 3-step fetch (03) — pure requests, no HA deps
    parser.py              # new-format parser + QR (07, 08) — pure stdlib/bs4
    bill.py                # the Bill dataclass (04) + connection_type logic (06)
    sensors.py             # entity set per connection type (16)
    history.py             # SQLite store + upsert (15)
    coordinator.py         # async refresh, stagger, back-off, error mapping (17, 19)
    services.yaml          # wapda.refresh service (19)
    requirements: beautifulsoup4, requests   (declare in manifest)
```

## Dependencies
- **`requests`** (sync → wrap with `asyncio.to_thread` / HA's `async_get_clientsession`).
- **`beautifulsoup4`** for HTML parsing.
- **SQLite** via stdlib `sqlite3` (or HA's `runner`) for history — keep the DB
  under `config/.storage` or a `bills/` dir; no external service needed.
- Avoid heavy deps. If bs4 isn't allowed in some HA setups, it ships as a normal
  pip requirement in the manifest (standard for custom integrations).

## Distribution
- Add a **HACS** entry / GitHub release so users install in one click.
- Include a **README** at repo root: install (HACS), the **Pakistan/geo note**
  (`09`), the 3-field setup (`02`), and example dashboard cards.
- A small **`test/`** suite driven by sample bills from `bills_html` (`21`).

## Conventions
- Follow HA core integration conventions (dataclass config entry, async,
  device registry) even though it's a custom component — so it can *become* core
  later if the portal ever gets an official API.
- One **device per consumer** (`18`); all entities hang off that device.
