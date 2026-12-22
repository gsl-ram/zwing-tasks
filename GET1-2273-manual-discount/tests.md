# Tests

Manual test cases for the whole Manual Discount module, one file per app:
- Console: [tests-console.md](tests-console.md) (C-xx)
- WebPOS: [tests-webpos.md](tests-webpos.md) (W-xx)

Automated tests in the repos:

| Repo | File | What it covers |
|---|---|---|
| zwing-console-spa | `tests/utility/manualDiscountUtils.spec.js` | Validation, payload, labels, hidden saved ids |
| zwing-console-spa | `tests/components/ManualDiscount/AllocationStep.spec.js` | Allocation step: hidden saved ids, note, selection events |
| zwing-console-spa | `tests/components/ManualDiscount/FormSidebar.spec.js` | Stores/CG switch confirmation, saved allocation, load error toast |
| zwing-services | `test/smoke/console-manual-discount-api.smoke.spec.ts` | Console API (18 smoke tests) |
| zwing-web-pos | none (manual testing only for this repo) | |

## Last run
2026-12-22, manual run in Chrome (console localhost:5173 on local console-service :5001; WebPOS localhost:8081, store "Online Book Store").
- Console: 75 PASS, 1 FAIL, 3 SKIP. FAIL C-37 is the known shared date "equals" filter bug. SKIP: permission cases (no restricted user).
- WebPOS: 29 PASS, 9 SKIP/N/A. Not run: offline, exchange, order, adaptive, approval, long text, min bill above cart.
- Test data: QA-MD-Bill-25 and QA-MD-Item-10.5 were created, used in WebPOS, then deleted.
- Unit: console vitest 75/75 (utils, ManualDiscount, DataTable); WebPOS jest 15 suites / 299 tests after the staging merge.

Observations (not bugs in this module, all in shared code or pre-existing):
- Server-side grids show the generic empty state on a search/filter with no match (AgGridWrapper does the "no match" text only for client-side grids).
- CSV export includes an empty first column (checkbox column) and only the loaded page.
- "Created At > date" includes rows from that date (compared at midnight).
- Some older rows have Updated At but Updated By "None". Records created and edited in this run have Updated By filled; the cause of the older rows is not checked.
- WebPOS: applying a bill-level discount shows no success alert (same on staging).
