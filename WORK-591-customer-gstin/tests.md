# Tests

| Case | Type | Status |
|---|---|---|
| Service rules and DTO validation | Unit | Pass |
| Four routes, errors, `updated_by`, migration run twice (real MySQL) | Smoke | Pass |
| Customer, enrich, OpenAPI | Smoke | Pass |
| data-schemas package | Unit | Pass on Node 20 |
| Typecheck, ESLint (not `module.ts`), pos-service build | Static | Pass |
| Full unit lane | Unit | Stopped early: 222 files passed, 2 failed |
| pos-service boot | Smoke | No result: setup timed out while `mongo:7` downloaded (now present) |
| Web POS: modal, payloads, errors, patterns, routing in every billing mode | Jest | Pass (36 new; 608 in all) |
| Web POS in the browser, tenant 153, against local pos-service | Manual | Pass (details below) |

The 2 failures are local: `better-sqlite3` is built for Node 20, the repo runs on Node 24.

## Last run
2026-12-30, branch rebased on `origin/develop` at d9a0fe1b9.

## Browser run, 2026-12-30, tenant 153
Passed:
- Billing customer: list, create (GSTIN with D, UIN), edit a UIN, remove, "Add Selected".
- Errors: unknown state, bad format (422), duplicate in lower case (409), remove of a row already removed (404: row stays, no success message).
- API: remove with another customer's id answers 404.
- Delivery mode, shipping customer: list and create (GSTIN with C) from the tag sidebar and from the shipping details.
- Database: `is_deleted`, `updated_by` and dates are right; older rows unchanged.
- The cart keeps only the five GSTIN fields (plus `c_id`).

Not run: desktop app (online, adaptive, offline), return / exchange / order modes in the browser, GSTIN on a printed invoice, the GSTIN refresh after saving in the Edit Customer form.
Customer profile page: add, edit, remove, state codes 38 and 00: pass.
Test rows left as removed: ids 69, 70, 71, 73, 74.

## 2026-12-31: Web POS after merging `staging` (4393bb94a) and the format fix
Local commits 725c4eb9b (merge) and f42435372 (format), not pushed.
- Jest: 687 of 687 pass.
- Browser, tenant 105, save calls stubbed: the two numbers from Himanshu's review are refused without a request; a 409 shows next to the field; a saved wrong-format GSTIN opens as GSTIN and can be edited; UIN edit works.
- The real list API answers 500 on tenant 105: `Unknown column 'is_deleted'` (the rename has not run there). This is point 1 of Himanshu's review.
- Still to do before the push: list, create, edit and remove against the real API on tenant 153, and the customer profile page.

### Playwright run on the pushed code (f42435372), tenant 105, GSTIN API replaced by an in-memory one
Customer profile page, 10 of 10 steps pass: refuse the two wrong formats, create in lower case, duplicate, create and edit a UIN, edit a wrong-format GSTIN, form resets to GSTIN, remove.
Not run on the merged code: the real API (last run 2026-12-30 on tenant 153; request code and backend unchanged since) and tagging a GSTIN on a bill.
Seen, also in staging: after an edit for a customer without name or address the save works, but the panel stays open and the list is not refreshed (early return on `validateTaxInvoice`).
