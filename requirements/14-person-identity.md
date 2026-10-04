# 14 — Person / Identity on the Connection

The bill carries who/what the connection belongs to. Expose these as **attributes**
(or a few display sensors) so dashboards can label a card, and so multi-consumer
homes can tell entities apart (`18`).

| Field | Source | Notes |
|-------|--------|-------|
| **Name** | `NAME & ADDRESS` cell | can be a combined string with the address; split on the first strong delimiter if possible, else keep whole |
| **Address** | same `NAME & ADDRESS` cell | the address portion of that field |
| **Consumer ID** | `CONSUMER ID` cell (or charges QR `CONSUMER ID:`) | the 10-digit Customer ID |
| **Reference No** | `REFERENCE NO` cell (or charges QR `REF NO:`) | 14 digits, cleaned to digits-only |
| **Connection date** | charges QR `CONN DATE:` (e.g. `26-08-2002`) | optional, nice for a "since" display |
| **Old reference** | charges QR `OLD REF:` | useful for cross-referencing; optional |
| **Transformer / Feeder / Sub-division** | respective cells | optional context, attribute-only |
| **NTN / STRN** | charges QR `NTN NO:` / `STRN NO:` | usually zero; optional |

## Rules
- **Name is the human label.** Use it as the default HA entity device name
  suffix so a home with many consumers is readable (e.g. "Ahmed — Bill Due").
- Prefer the **visible cells**; fall back to the **charges QR** values when a
  cell is blank (`07` + `08`).
- Keep name/address as **attributes**, not numeric sensors.
- Clean whitespace: the NAME & ADDRESS cell has padded/cramped spacing
  (`Muhammad Ahmed, Zia Ullah, Waan        Smb`) — normalize runs of spaces.
