# 23 — Open Questions (to verify before/while building)

Unresolved items. Resolve each and either convert the answer into a numbered
requirement file or delete it here.

1. **Is the geo-lock still real?** (`09`) The brief says Pakistan-only, but the
   reference script (2026) says the site is now "reachable worldwide, no VPN."
   → **Test a fetch from a non-PK IP.** Decide: hard requirement vs. soft warning.

2. **Multi-value reading column order** (`11`, `12`, `06`). For a 3-phase
   non-net bill, which `<br>` line is total vs off-peak vs peak? And for the
   net-metering `UNITS` 4-value cell (`1098 394 1247 1`), map each value to a
   named reading definitively. → **Pull clean sample bills of each type from
   `bills_html` and confirm the mapping.**

3. **Where is "amount after due date"?** (`05`) The main card shows payable-
   within-due. Confirm the **late** figure's exact cell/label (looked like a
   `slip-payable-after` block) and whether it's always present.

4. **Net-metering `UNITS` cell vs net-table.** The main `UNITS` cell on a
   net-metering bill showed 4 values; the net table shows per-peak/off.
   Confirm which is the canonical "total consumed" for the base units sensor.

5. **Sanctioned-load from code vs cell** (`20`). The brief's tariff-code ↔ kW
   mapping was inconsistent (same code → different kW). → **Trust `SAN LOAD`
   cell**, treat the code's `(NN)` as secondary/best-effort. Confirm.

6. **License/contract expiry** (`13`). Confirmed present as free text ("Your net
   meter license expiry date is …"). Confirm format is always `DD/MM/YYYY` and
   present on every net-metering bill, or only some.

7. **Which DISCOs first?** (`03`) Ship all 10 slugs, or start with GEPCO/IESCO/
   LESCO and add the rest? (The `DISCO_URLS` map makes adding trivial.)

8. **`REF NO` vs `CONSUMER NO` during fetch** (`02`, `03`). `refno` = 14-digit
   `02124442124805`; the reference script's "appno" = Customer ID. Confirm the
   10-digit **Consumer No** users are given maps to `appno`, and whether the
   optional `ruCodeTextBox` (RU code) is ever needed.

9. **Payment in scope later?** (`01`, `08`) We display the RAAST payment QR.
   Is there appetite for a future "open RAAST app / copy amount" action? Keep
   out of v1.

10. **Storage: SQLite vs HA recorder only** (`15`, `22`). Confirm we persist our
    own structured history (SQLite) rather than relying on HA's recorder.
