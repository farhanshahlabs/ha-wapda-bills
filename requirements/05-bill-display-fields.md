# 05 — Bill Display Fields (base, every bill)

Regardless of connection type, the integration should surface these **four**
core figures for the current bill. These map directly to HA sensors and the
primary dashboard card.

| Field | Meaning | Source on bill |
|-------|---------|----------------|
| **Bill Due Amount** | what the user must pay by the due date (PKR) | the big **PAYABLE WITHIN DUE DATE** card (`payable-card-amount` / `slip-main-amount`) |
| **Due Date** | payment deadline | **DUE DATE** (⚠) → `datetime.date` |
| **Amount after Due Date** | the higher amount if paid late (late-charge / "payable after" figure) | the **slip** block `slip-payable-after` value (`slip-matrix-*`) |
| **Total Units Consumed** | net energy for the billing month (kWh) | **UNITS** value cell (or `UNITS` line in the charges QR as fallback) |

## Notes
- **Amount after due date** is a late-payment figure, typically ≥ the within-due
  amount. Locate it in the payment slip area of the bill. If a given bill has no
  slip / it's a credit bill, this is `None` (and the sensor shows unavailable).
- **Total units** for a *net metering* bill is the **net** figure (import −
  export) shown in the main UNITS cell; the import/export split is separate
  (`12-net-metering.md`).
- For **credit** bills (`is_credit=True`) the "due amount" is 0 / the credit
  balance; the dashboard should render it clearly as a credit, not a debt.
- All money values are **PKR**; keep the original string for display (the
  portal sometimes writes `NOT TO BE PAID` or `-311,072 CR` instead of a number).
