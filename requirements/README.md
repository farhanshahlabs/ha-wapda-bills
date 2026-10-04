# Requirements Index — `ha-wapda-bills`

Each file in this folder captures **exactly one key point** about the project.
This is the durable source of truth. Read this index first, then pull only the
specific files you need (the design LLM runs on a ~50k-token context, so files
must stay small and focused).

> **Crash-safety rule:** The design LLM has a limited context window and may die
> at any moment. Every idea MUST be written to a file here *as soon as it is
> formed*, before moving on. Never let more than one file's worth of work exist
> only in the conversation buffer. If a new idea appears, add a new numbered
> file and register it in this index.

## Files

| File | Covers |
|------|--------|
| [01-overview.md](01-overview.md) | What we're building, who it's for, success criteria |
| [02-setup-flow.md](02-setup-flow.md) | Configuration flow in the Home Assistant UI |
| [03-fetch-flow.md](03-fetch-flow.md) | The 3-step ASP.NET postback that retrieves the bill HTML |
| [04-data-model.md](04-data-model.md) | The central parsed-bill dataclass (fields + types) |
| [05-bill-display-fields.md](05-bill-display-fields.md) | The 4 base fields shown for every bill |
| [06-connection-types.md](06-connection-types.md) | How to classify 1-phase / 3-phase / net metering / ToU |
| [07-bill-format-2026.md](07-bill-format-2026.md) | The redesigned 2026 bill layout we must parse |
| [08-qr-codes.md](08-qr-codes.md) | The two QR codes: RAAST payment + charges breakdown |
| [09-geo-lock.md](09-geo-lock.md) | Pakistan-only access constraint |
| [10-domestic-1phase.md](10-domestic-1phase.md) | Simplest bill: one total-imported-units reading |
| [11-3phase.md](11-3phase.md) | 3-phase: imported total / off-peak / peak |
| [12-net-metering.md](12-net-metering.md) | 6 import/export ToU readings + remaining kWh + net |
| [13-credit-load-dg.md](13-credit-load-dg.md) | Credit units, sanctioned load, MDI, DG capacity, license expiry |
| [14-person-identity.md](14-person-identity.md) | Name, address, consumer id, ref no, connection date |
| [15-bill-history.md](15-bill-history.md) | Storing history for charts/trends |
| [16-entities.md](16-entities.md) | HA sensors, numbers, attributes exposed to dashboards |
| [17-scheduling.md](17-scheduling.md) | Monthly refresh cadence, retries, back-off |
| [18-multiple-consumers.md](18-multiple-consumers.md) | Supporting many connections in one integration |
| [19-error-handling.md](19-error-handling.md) | Maintenance page, not found, credit, empty field, geo |
| [20-tariff-categories.md](20-tariff-categories.md) | NEPRA tariff codes (A-1B(03)T etc.) and their meaning |
| [21-reference-implementation.md](21-reference-implementation.md) | Pointers to the proven `C:\scheduled` scripts as source of truth |
| [22-packaging.md](22-packaging.md) | Component layout, repo naming, HACS/distribution |
| [23-open-questions.md](23-open-questions.md) | Unresolved items to verify with the user later |
