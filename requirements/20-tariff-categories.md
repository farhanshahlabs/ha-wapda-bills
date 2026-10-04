# 20 — NEPRA Tariff Categories (decoding the TARIFF code)

The `TARIFF` cell holds a code like `A-1B(03)T`. It encodes supply class +
phase + sanctioned load + ToU. Parsing it (lightly) helps classify and label.

## Code anatomy (from the brief's examples)
- **Letter class:** `A-1` Residential · `A-2` Commercial · `B-1…B-4` Industrial ·
  `D-1/D-2` Agricultural · `A-3/G` General Services & Public Lighting · `E/F`
  temporary/seasonal.
- **Suffix letter(s):** e.g. `A`, `B`, `C` → variant/phase/tier.
- **`(NN)`** = **sanctioned load in kW** (e.g. `(03)` = 3 kW, `(15)` = 15 kW,
  `(66)` = 66 kW).
- **Trailing `T`** = **Time-of-Use** (peak/off-peak) metering.
- **Net metering** is signalled by the `CATEGORY` cell (`Net Metering`), not the
  tariff code alone.

## Given examples (keep as reference / test vectors)
| Code | Meaning (per brief) |
|------|--------------------|
| `A-1B(03)T` | 3-phase net-metering domestic, 5 kW / 15 kW sanctioned (ToU) |
| `A-1(01)` | 1-phase, 1 kW domestic |
| `A-1A(01)` | 1-phase, 2 kW / 3 kW domestic |
| `A-3A(66)` | 1-phase, 1 kW / 3 kW government building |
| `A-2A(04)` | 1-phase, 2 kW commercial |

> ⚠ The brief lists `A-1B(03)T` for *both* 5 kW and 15 kW and `A-1A(01)` for
> both 2 kW and 3 kW — the **sanctioned-load digit in the code can differ in
> reality** from the brief's shorthand. **Don't over-trust the code for the kW
> figure; prefer the `SAN LOAD` cell** (`13`). Logged in `23`.

## NEPRA category catalogue (for display/labels)
- 🏠 **Residential (A-1):** Lifeline/Protected (subsidized, low usage) ·
  Un-Protected (progressive slabs + fixed charge) · ToU (optional peak/off-peak
  for higher sanctioned loads).
- 🛒 **Commercial (A-2):** shops/offices, variable rate + per-kW capacity charge.
- 🏭 **Industrial (B-1…B-4):** ≤25 kW → 25–500 kW (11 kV) → >500 kW up to 66 kV+.
- 🌾 **Agricultural (D-1/D-2):** tube wells, heavily subsidized ToU for irrigation.
- 💡 **General Services & Public Lighting (A-3/G):** streetlights, government.
- **Temporary/Seasonal (E/F):** short-term construction/seasonal.

## How we use it
- Display the raw code + a decoded human label (e.g. "3-phase domestic ToU, 5 kW").
- Cross-check `connection_type` inference (`06`) against the code (phase from
  suffix, ToU from `T`).
- Keep the tariff code verbatim as an attribute — the decode is best-effort.
