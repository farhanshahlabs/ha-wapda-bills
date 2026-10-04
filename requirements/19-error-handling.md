# 19 — Error Handling & Edge Cases

Bill fetching is fragile (third-party portal, format changes, geo). Handle each
distinct failure mode with a distinct code path and a **clear, user-facing
message**. Never crash the HA integration; never lose last-good data.

## Distinct failure types (each → its own behaviour + message)
| Type | Detection | Behaviour | User message |
|------|-----------|-----------|--------------|
| **Maintenance** | body contains "Website Under Maintenance" | back off + retry, keep old data | "The bill website is under maintenance; will retry." |
| **Bill not found** | body contains "Bill Not Found" / "bill-not-found" | *expected*; keep polling for the new bill | "Your latest bill isn't published yet." |
| **Geo-block** | empty/block/redirect from non-PK IP | fail fast, no rapid retry | "Bill site is geo-restricted to Pakistan." (`09`) |
| **Network/timeout** | `requests` exception | exponential back-off | "Couldn't reach the bill site; retrying." |
| **Parse failure** | no expected fields after parse | keep old data, flag for inspection, save raw HTML | "Bill fetched but couldn't be read (format change?)." |
| **Credit bill** | `is_credit=True` / "NOT TO BE PAID" | not an error; show as credit | (positive) "You have a credit balance." |

## Principles
1. **Download is decoupled from parse.** Fetch raw HTML first and *save it*,
   then parse. A parser regression never loses the download (this mirrors the
   proven `C:\scheduled` two-stage design — `21`). On parse failure, keep the raw
   HTML on disk (`config/.../raw/<ref>_<date>.html`) for later re-parsing.
2. **Last-good-wins.** A failed refresh leaves the previous bill's entity values
   intact; only mark the device `unavailable` after N consecutive failures.
3. **Classify before acting.** Run the response through the detectors
   (maintenance / not-found / geo / real bill) *before* treating it as a bill.
4. **Log with context.** Each fetch attempt logs: consumer, status, byte size,
   and (on failure) the reason — to HA's logger, not to a DB.
5. **Format-drift safety.** Because the 2026 layout "is still evolving," prefer
   label-relative lookups + the charges-QR fallback (`07`/`08`) so a cosmetic
   class rename degrades to "missing field," not a hard crash.

## Recovery
- Provide a **button service** (`wapda.refresh`) to force an immediate re-fetch
  of one/all consumers (useful after a format change or a missed cycle).
- Optionally auto-reparse saved raw HTML on integration reload if a newer parser
  is available.
