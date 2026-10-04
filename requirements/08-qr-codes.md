# 08 — QR Codes on the Bill

The new-format bill renders its data into **`<textarea>` elements** (visible via
a "tap to expand" UI). There are **two distinct QR payloads**, sometimes a third.

## 1. `header_qr_text_1` — RAAST P2M **payment** QR (EMV-QR / TLV)
- An EMV QR (starts with `0002…`, contains `…RAAST P2M…`, merchant `5921 GEPCO…`).
- Carries the pay-to amount + RAAST routing for the bill.
- **Absent** on credit / net-metering bills that have nothing to pay.
- We **capture it for display** (e.g. so the user can scan to pay) but do NOT
  attempt to pay (`01-overview.md` scope).
- Identify it by prefix `0002` or `RAAST` in the first ~200 chars.

## 2. `charges_qr_text_1` — **charges breakdown** QR (plain text)
- Human/machine-readable key→value lines, grouped into sections:
  ```
  ----- CONSUMER DETAILS -----
  REF NO / CONSUMER ID / OLD REF / NTN NO / STRN NO / AC / CONN DATE / SAN LOAD
  ----- ENERGY DETAILS = <total> -----
  UNITS / VARIABLE CHRG / FIXED CHRG / METER RENT / SERVICE RENT / FPA ENERGY /
  F.C. SUR / QTA …
  ----- TAXES = <total> -----   (ED / TV FEE / GST / ITAX / ETAX / FTAX / STAX)
  ----- TAXES ON FPA = … -----
  ----- BILL CALC -----          (slab lines like " 13.0100 X 87 ")
  ```
- This is the **most stable** data source — it's generated, not scraped.
- **Use it as the fallback** for ref/consumer/units/amounts when the visible
  HTML cells are empty, and to enrich the `charges_summary` dict (`04`).

## 3. (optional) `subsidy_qr_text_1`
- A **URL** QR (e.g. `https://css.pitc.com.pk/check-eligibility?refno=…`) for the
  subsidy / energy-efficiency eligibility check. Not a data payload.
- Capture it if present (nice-to-have link), ignore otherwise.

## Handling rules
- Scan **all** `<textarea>` whose id/class contains `qr`; classify each with the
  rules above.
- If several non-payment QRs exist, keep the one with the richest
  "bill-details" score (contains REF/CONSUMER/UNITS/ENERGY/TAXES/BILL keywords).
- Store the chosen payloads on `Bill.payment_qr` / `Bill.charges_qr`
  (`04-data-model.md`).
