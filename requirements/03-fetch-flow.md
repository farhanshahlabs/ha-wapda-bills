# 03 — Fetch Flow (how we actually get the bill)

Source of truth: `C:\scheduled\bill_common.py` → `fetch_bill_html()`.
The bill portal is **`https://bill.pitc.com.pk`** and is an **ASP.NET WebForms**
site. Retrieving a bill is a fixed 3-step HTTP sequence using a `requests.Session`.

## The 3 steps
1. **GET** the DISCO page to capture ASP.NET state:
   `__VIEWSTATE`, `__VIEWSTATEGENERATOR`, `__EVENTVALIDATION`,
   `__EVENTTARGET`, `__EVENTARGUMENT`, `__LASTFOCUS`, and the
   `__RequestVerificationToken` (antiforgery) hidden fields.
2. **(Only when looking up by Consumer No)** POST a radio-button postback
   `rbSearchByList=appno` to switch the form into "search by Customer ID" mode.
   Skip this step entirely when looking up by **Reference No** (`refno`).
3. **POST** the search: `rbSearchByList=<refno|appno>`,
   `searchTextBox=<the number>`, `btnSearch=Search`, plus the state from step 1.
   The response body **is** the rendered bill HTML.

## Headers (important)
- Send **only** a realistic `User-Agent` (Chrome on macOS, see reference).
- Do **not** add `Referer` / `Origin` / `Sec-Fetch-*` headers — the server's
  request validation **rejects** them.
- Reuse one `requests.Session` so cookies + state carry across the steps.
- Timeout ~30s.

## Per-DISCO URLs (identical path pattern, different slug)
```
gepco  -> https://bill.pitc.com.pk/gepcobill
iesco  -> https://bill.pitc.com.pk/iescobill
mepco  -> https://bill.pitc.com.pk/mepcobill
lesco  -> https://bill.pitc.com.pk/lescobill
fesco  -> https://bill.pitc.com.pk/fescobill
pesco  -> https://bill.pitc.com.pk/pescobill
hesco  -> https://bill.pitc.com.pk/hescobill
qesco  -> https://bill.pitc.com.pk/qescobill
sepco  -> https://bill.pitc.com.pk/sepcobill
tesco  -> https://bill.pitc.com.pk/tescobill
```
(Extendable: any new DISCO = add one slug to this map.)

## Note on "WAPDA"
The repo is named `ha-wapda-bills`, but the real fetch target is the **PITC**
portal (`bill.pitc.com.pk`), which hosts the bill pages for all these DISCOs.
"WAPDA" is the common umbrella term users use for their electricity board.
See `22-packaging.md` for the naming decision.
