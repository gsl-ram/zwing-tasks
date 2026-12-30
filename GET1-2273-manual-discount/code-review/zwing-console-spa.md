# Code review — zwing-console-spa — GET1-2273 Manual Discount

PR: zwing-console-spa#797 · base `staging` · branch `feature/manual-discount` · checklist: `../../_template/code-review.md`
Status per finding: Open / Fixed (`<commit>`) / Won't fix (reason) / Not a bug.
Each new review round goes on top as a new `### … reviewed at <commit>` section.

### zwing-console-spa — reviewed at `26b90d25b` (2026-12-17)

Run: eslint ✅ · prettier ✅ · `tests/utility/manualDiscountUtils.spec.js` 33/33 ✅ · browser: no
(this round is from the code; earlier sessions tested list, form, toggle in the browser).

| # | Label | File:line | Finding | Suggestion | Status |
|---|---|---|---|---|---|
| 1 | Blocker | `.github/workflows/stage-preview-deployment.yaml:39` | Temp commit `6d303a29b` points every stage preview at `pr-3018` backend. | Revert before merge. | Deferred (user, 2026-12-18): keep the preview URL while the backend is on preview; revert before merge |
| 2 | Should fix | `FormSidebar.vue:817-820`, `:839` | Edit keeps all saved ids, grid shows only visible stores/CGs. Any click rebuilds `selectedIds` from visible rows → stores outside the user's access, inactive stores and CRM-removed groups are silently de-allocated on Update. Count says "10 selected", 6 ticks. | Keep hidden ids in the selection (and let the API accept unchanged hidden ids), or warn. Product decision. | Fixed (uncommitted, 2026-12-18): hidden saved ids stay selected, note "N store(s) already allocated … will stay allocated"; API accepts saved ids (services #4). Browser: discount 103 → 5 selected, Update disabled, untick/retick keeps store 5 |
| 3 | Should fix | `ListView.vue:296-307`, `DetailsSidebar.vue:120-123` | Effective Date / Valid Upto are date-only but go through `convertISTToUserTimezone`: shows "16 Dec 2026 12:00 AM (+05:30)"; users west of IST see the previous day (UTC+4 → 15 Dec 10:30 PM). | Format date-only values without timezone conversion (`DD MMM YYYY`). | Fixed (uncommitted, 2026-12-18): `formatDateOnly` in list + details → "15 Dec 2026" |
| 4 | Should fix | `ListView.vue:297, 305, 324, 346` | `cellDataType: 'date'` + `valueFormatter` → filter builder shows "Value is not a valid date" (same as #784). | Drop `cellDataType` on these columns, as ExchangeRate list does. | Fixed by staging merge (AgGridWrapper #800 keeps YYYY-MM-DD for the filter): model kept and sent. **New, pre-existing backend bug:** shared `filter-query-builder.ts:429` turns the date into `new Date()` → DB +05:30 → `= '2026-12-15 05:30'`, so *equals* on a DATE column finds nothing (all lists). Separate ticket |
| 5 | Should fix | `ListView.vue:506-509`, `FormSidebar.vue:877` | 404 (discount deleted by someone else) leaves the row / open form; user can retry forever. | On 404: `refreshGrid()`; in the form, close and emit `saved`. | Fixed (uncommitted, 2026-12-18): 404 on toggle/delete/bulk → `refreshGrid()`; form open/save and details open → close + refresh. Browser: id 113 → 404 toast, list reloaded |
| 6 | Should fix | `ListView.vue:424` | Toast variant `'error'` — AGENTS.md allows `success | warning | danger`. | Use `'danger'`. | Fixed (uncommitted, 2026-12-18): `'danger'` |
| 7 | Should fix | `ListView.vue:201, 326, 348` | Own `dateRenderer` duplicates `dateTimeCellRenderer`. | Use `dateTimeCellRenderer`; keep the `valueFormatter` for export. | Fixed (uncommitted, 2026-12-18): `getAuditColumns({ hasDateFilter: true })` |
| 8 | Nit | `FormSidebar.vue:854` | `saveManualDiscount` has no `isLoading` guard of its own. | `if (isLoading.value) return`. | Fixed (uncommitted, 2026-12-18) |
| 9 | Nit | `ListView.vue:320-351, 364` | Audit columns "Created On … Updated On"; column "Action". | "Created At, Created By, Updated At, Updated By"; "Actions". | Fixed (uncommitted, 2026-12-18): Created At / Created By / Updated At / Updated By, "Actions" |
| 10 | Nit | `ListView.vue:220, 310` | Nothing pinned; wide list hides name/status on scroll. | Name `pinned: 'left'`, Status `pinned: 'right'`. | Won't fix: pinning Name left puts it before the checkbox and # columns (the wrapper can't pin the row-index column). Tried in browser, reverted |
| 11 | Nit | `ListView.vue:150-153` | Empty state "Create a new manual discount…" shown to view-only users too. | "Manual discounts will appear here once they are added." | Fixed (uncommitted, 2026-12-18) |
| 12 | Nit | `ListView.vue:547-560` | Copy of `src/sass/_status-toggle.scss`. | Remove the scoped copy. | Fixed (uncommitted, 2026-12-18) |
| 13 | Nit | `ListView.vue:40`, `FormSidebar.vue:12, 20` | Three `DiscardDialog`s with the default `dialogId="discardDialog"` (aria ids clash). | Give each its own `dialog-id`. | Fixed (uncommitted, 2026-12-18): `manualDiscountConfirmDialog`, `manualDiscountFormDiscardDialog`, `manualDiscountAllocateToDialog` |
| 14 | Nit | `FormSidebar.vue:37, 57, 80, 96, 132, 148, 170, 193, 217, 243` | Labels not linked to fields. | `for` / `id` pairs. | Fixed (uncommitted, 2026-12-18): `for`/`id` on text fields and date pickers; radio groups `role=radiogroup` + `aria-labelledby`. Assortment: SearchableDropdown does not pass `id` to its input |
| 15 | Nit | `FormSidebar.vue:49, 69, 125 …` | `fs-medium` is not a class. | `fw-medium` or remove. | Fixed (uncommitted, 2026-12-18): removed (no visual change) |
| 16 | Nit | `FormSidebar.vue:196, 218, 901-904`, `:591-596` | Error border via wrapper + `--bs-danger !important`; clearing reaches into `$refs.datePickerRef.ej2Instances`. | `SingleDatePicker` now has `cssClass` and `clear()`: use them. | Fixed (uncommitted, 2026-12-18): `css-class` + `clear()` |
| 17 | Nit | `stores/modules/manualDiscount.js:30` | `mapNodeListRowsForGrid(body, (row) => row, …)`. | `mapNodeListResponseForGrid(body, pageNumber, itemCount)`. | Fixed (uncommitted, 2026-12-18) |
| 18 | Nit | `router/customer-benefits.js:34` | Breadcrumb lacks the last "List" item. | Add `{ text: 'List', disabled: true }`. | Fixed (uncommitted, 2026-12-18) |
| 19 | Nit | `manualDiscountUtils.js:3-61` | Constants in the utils file. | Move to `src/constants/manualDiscount.js`. | Fixed (uncommitted, 2026-12-18): `src/constants/manualDiscount.js` |
| 20 | Nit | `FormSidebar.vue:379-383`, `manualDiscountUtils.js:145` | "Today" uses browser time; API uses IST. `todayDate` computed never recomputes (page open overnight). | Compute today in IST, refresh on open. | Fixed (uncommitted, 2026-12-18): `getTodayInIST()`, set on every open |
| 21 | Nit | `FormSidebar.vue:200` | Running discount: saved effective date < `min-date` → Syncfusion may style it as invalid. Not checked in browser. | Use `min(savedDate, today)` as min in edit. | Fixed (uncommitted, 2026-12-18): min = saved date in edit; saved date set one tick before the value (Syncfusion kept `e-error` otherwise). Browser: discount 111 no red border |
| 22 | Nit | `FormSidebar.vue:822`, `DetailsSidebar.vue:212` | `open()` race: a slow earlier response can overwrite the newer record. | Ignore responses for a stale id. | Fixed (uncommitted, 2026-12-18): form and details ignore a response for an older id |
| 23 | Nit | `ListView.vue:530` | Bulk delete fallback toast says "updated". | Per-action fallback text. | Fixed (uncommitted, 2026-12-18): per-action text |
| 24 | Question | `ListView.vue:266-277` | Gemini (4 comments, unanswered): Discount Value shows "50" with no %/₹; Min Bill Value no ₹. | Use `formatDiscountValue`, or reply and resolve. | Fixed (uncommitted, 2026-12-18): "₹ 30", "40.56%", min bill "₹ 45" (list + details). Gemini: 4 threads answered and resolved (2026-12-21) |

### PR description (#797)

- [ ] Screenshots empty.
- [ ] Deploy steps miss migrations `20261215120000_manual_discount_decimal_discount_factor.sql` and
      `20261216120000_manual_discount_updated_by.sql`.
- [ ] Changes Made misses bulk actions, Updated At/By, edit-without-allocation, header select-all removed
      (description still says "select-all" for the picker, which is right, but not for the list).
- [ ] Manual testing: roles (incl. no permission), timezone, CRM down.
- [ ] Unit test count is 33 now; "Build passes" unticked.
- [ ] Backend link placeholder at the bottom (already linked at the top).

### Browser verification — 2026-12-17 (local SPA + console-service, staging DB, admin user)

| # | Verdict | What happened |
|---|---|---|
| Routing | ✅ works | Sidebar → Customer Benefits → Manual Discount → `/customer-benefits/manual-discount` redirects to `/list`; tab "Manual Discount - Zwing Console". |
| 18 | Confirmed | Breadcrumb "Customer Benefits / Manual Discount" (Advice shows "Inventory / Advice / List"). |
| 2 | **Confirmed, worse** | Discount 103 has 5 stores; store 5 is not in the allocation options (real data). Opening "Change Stores" alone drops it: "4 selected", Update enabled with no user change. One click would de-allocate it. With one more store hidden: 5 → 3. |
| 3 | Confirmed (adjusted) | Date-only shown as noon: "15 Dec 2026 12:00 PM (+05:30)"; +04:00 → 10:30 AM; −05:00 → 01:30 AM; −08:00 → **14 Dec** 10:30 PM. Day shifts only west of UTC−6:30. |
| 4 | Confirmed | `setAdvancedFilterModel` on `effectiveDate` → model becomes `null`, no `filterModel` sent, all rows stay. Text filter on `name` is sent. |
| 5 | Confirmed | Discount 113 (test, created and deleted by Claude) → toggle → API 404 "No record found for id(s): 113." → row stays in the list. |
| 6 | Confirmed | `'error'` toast: grey (`rgb(248,249,250)`), no `e-toast-danger`; `'danger'` is red. |
| 10 | Partly wrong | Status and Actions are already pinned right (wrapper does it). Only Name is not pinned left. |
| 13 | Confirmed | 3 elements with `id="discardDialog"` on the page. |
| 14 | Confirmed | 10 form labels have no `for`. |
| 21 | **Confirmed, worse** | Edit discount 111 (effective 15 Dec): picker gets `e-error`, red border `rgb(220,4,4)`, no message. |
| Applicable Level filter | Confirmed | Filter "Item level" (what the grid shows) → 0 rows; "item" / "ITEM_LEVEL" → rows. |
| 24 (Gemini) | Confirmed | Discount Value shows "50" with no % or ₹. |
| 8, 20, 22, 23 | Not tested | From the code only. |

### Fix verification — 2026-12-18 (local SPA + local console-service :5001, uncommitted)

| What | Result |
|---|---|
| Applicable Level filter (unnumbered) | Fixed: `translateApplicableLevelFilter` (label → API value, like tax recal). "Item level" → only ITEM_LEVEL rows; "level" → both. 4 unit tests |
| #2 + services #4 | 103: 5 selected (1 hidden), note shown, Update disabled; untick/retick → 4 → 5. API: add hidden store → 400, keep saved → 200 |
| #3, #24 | "15 Dec 2026"; "₹ 30", "40.56%", "₹ 45" |
| #4 | Model kept and sent; backend *equals* on DATE broken in the shared builder (pre-existing, all lists) |
| #5 | Toggle / edit on deleted id 113 → 404 toast, list reloaded, form closed |
| #13, #14 | 3 distinct dialog ids; every `for` points at an existing input |
| #16, #21 | Create: date error style like other fields; edit 111 (15 Dec): no red border |
| #10 | Tried: Name lands before checkbox/#; reverted (Won't fix) |
| Tests | utils spec 37/37; full vitest 1187 passed, 19 files fail only on missing `jszpl` (barcode labels, from staging) |

## Himanshu's review of 2026-12-22/23 on #797 — fixed 2026-12-23 (uncommitted)

| Point | Status |
|---|---|
| New/Edit as a page; `AllocatedStores`; `useUnsavedChangesGuard`; one page, no steps | Fixed |
| Details as a page, `ManualDiscountSummary.vue` at `/:id/summary` | Fixed |
| Switching the allocation asks first (worked in the sidebar, lost in the page) | Fixed |
| AgGridWrapper dead code | Fixed: only the store registration is left |
| Dates with time and offset | Fixed: `formatDateOnlyAsDateTime`, shared with Tax Recalculation |
| `parseApiDate` / `formatDateForApi` duplicates | Fixed: shared helpers |
| Ticks kept on search or filter | Fixed: cleared |
| Empty state text | Fixed |
| Copied filter rule | Fixed: `translateLabelFilter`, shared with Tax Recalculation |
| Bulk limit and reload after one toggle | Fixed: as in Carry Bags |
| Expired discounts look active | Fixed: "Expired" badge next to Valid Upto |
| Discount Code pinned left | Fixed |
| Store grid order, filters, gap | Fixed |
| Validation timing, shorter texts, "(optional)" once, same labels | Fixed |
| Constants, `labelColumn`, `HeaderField`, `fetchNodeGridList`, breadcrumb, `filter-fetched-options` | Fixed |
| Preview URL in the workflow | Fixed in 2cfb4767a (staging API again) |

## Review of 2026-12-30 (head 2cfb4767a) — fixed in bc85023b0

| Point | Status |
|---|---|
| Discount Type filter never matches | Fixed: label translated to P / A, like Applicable Level |
| Summary crash when `allocateTo` is null | Fixed: defaults to stores, with a "No stores allocated" text |
| Allocation helpers copied from Cash Points | Fixed: `utility/allocatedStores.js`, used by both forms |
| File names, `rowActions.js`, extra spec, column builders, Expired badge class, "not found", page split, `todayDate`, link `maxWidth`, "Manual Discounts" title | Fixed |
| After Save open the summary | Fixed for edit; a new discount goes to the list, the create API returns no id |
| Gift Voucher breadcrumb | Fixed: file reverted to staging |
| Past Valid Upto on edit | Not changed: same as legacy (picker minimum is the effective date, save has no check); replied |
| One composable for the summary load (with Coupon) | Fixed here in 401b583f8 (`useRouteRecord`); Coupon switches in #806 |
| `useRowConfirmActions` vs `useStatusChangeConfirm` | Follow-up |

Checked in the browser on 5173 with mocked API answers (session expired): filter request, summary without allocations, 404, edit and save, Cashpoint edit with a locked store.
