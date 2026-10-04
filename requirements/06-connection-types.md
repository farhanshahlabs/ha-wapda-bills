# 06 — Connection Types (how to classify the bill)

The same bill template carries *different* meters/tables depending on the
connection. The integration must **auto-classify** from the fetched bill and
then expose the right subset of entities. Never ask the user to declare the type
— infer it.

## Signals to classify on
- **`CATEGORY`** cell → `Net Metering`, `Protected`, `Unprotected`, `Lifeline`, `Normal`, …
- **`TARIFF CATEGORY`** cell → `Domestic`, `Commercial`, `Total General Services`, …
- **`TARIFF`** code → encodes phase + sanctioned load (see `20-tariff-categories.md`).
  e.g. `A-1B(03)T` = 3-phase net-metering 5 kW domestic ToU.
- **`METER NO` / `MF` / readings layout** → single value vs multiple `<br>`-separated
  values reveals the meter/phase structure.
- Presence of the **`net-metering-card`** block in the HTML = net metering.

## The shapes we must handle
| Type | Meter readings | Distinguishing signal |
|------|----------------|----------------------|
| **Domestic 1-phase** | 1 (total imported) | single UNITS value, tariff like `A-1A(01)` |
| **3-phase** | 3 (import total / off-peak / peak) | 3 reading columns, tariff `…(03)…` 3-phase |
| **Net metering / net billing** | 6 (import+export × peak/off-peak) | `CATEGORY = Net Metering` + net-metering card |

## `connection_type` inference (decision tree)
1. `CATEGORY` contains **"Net"** (and "meter") → `net_metering`.
   *(Net metering and net billing both show the import/export table.)*
2. Otherwise, reading block has **3** column values → `3phase`.
3. Otherwise, **1** column value → `1phase`.
4. ToU-only (peak/off-peak import, no export) → `tou`.
5. Fallback → `unknown` (expose only the 4 base fields from `05`).

> The exact column-order mapping for multi-value reading cells (which `<br>`
> line = off-peak vs peak vs total) must be pinned down from sample bills.
> See `21-reference-implementation.md` — the `bills_html` samples are ground truth.
