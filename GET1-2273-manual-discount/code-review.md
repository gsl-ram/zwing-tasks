# Code review — GET1-2273 Manual Discount

Checklist: `../_template/code-review.md`. PR: zwing-console-spa#797 (services #3018, web-pos #931).

### zwing-console-spa — reviewed at `26b90d25b` (2026-12-17)

Run: eslint ✅ · prettier ✅ · `tests/utility/manualDiscountUtils.spec.js` 33/33 ✅ · browser: no
(this round is from the code; earlier sessions tested list, form, toggle in the browser).

| # | Label | File:line | Finding | Suggestion |
|---|---|---|---|---|
| 1 | Blocker | `.github/workflows/stage-preview-deployment.yaml:39` | Temp commit `6d303a29b` points every stage preview at `pr-3018` backend. | Revert before merge. |
| 2 | Should fix | `FormSidebar.vue:817-820`, `:839` | Edit keeps all saved ids, grid shows only visible stores/CGs. Any click rebuilds `selectedIds` from visible rows → stores outside the user's access, inactive stores and CRM-removed groups are silently de-allocated on Update. Count says "10 selected", 6 ticks. | Keep hidden ids in the selection (and let the API accept unchanged hidden ids), or warn. Product decision. |
| 3 | Should fix | `ListView.vue:296-307`, `DetailsSidebar.vue:120-123` | Effective Date / Valid Upto are date-only but go through `convertISTToUserTimezone`: shows "16 Dec 2026 12:00 AM (+05:30)"; users west of IST see the previous day (UTC+4 → 15 Dec 10:30 PM). | Format date-only values without timezone conversion (`DD MMM YYYY`). |
| 4 | Should fix | `ListView.vue:297, 305, 324, 346` | `cellDataType: 'date'` + `valueFormatter` → filter builder shows "Value is not a valid date" (same as #784). | Drop `cellDataType` on these columns, as ExchangeRate list does. |
| 5 | Should fix | `ListView.vue:506-509`, `FormSidebar.vue:877` | 404 (discount deleted by someone else) leaves the row / open form; user can retry forever. | On 404: `refreshGrid()`; in the form, close and emit `saved`. |
| 6 | Should fix | `ListView.vue:424` | Toast variant `'error'` — AGENTS.md allows `success | warning | danger`. | Use `'danger'`. |
| 7 | Should fix | `ListView.vue:201, 326, 348` | Own `dateRenderer` duplicates `dateTimeCellRenderer`. | Use `dateTimeCellRenderer`; keep the `valueFormatter` for export. |
| 8 | Nit | `FormSidebar.vue:854` | `saveManualDiscount` has no `isLoading` guard of its own. | `if (isLoading.value) return`. |
| 9 | Nit | `ListView.vue:320-351, 364` | Audit columns "Created On … Updated On"; column "Action". | "Created At, Created By, Updated At, Updated By"; "Actions". |
| 10 | Nit | `ListView.vue:220, 310` | Nothing pinned; wide list hides name/status on scroll. | Name `pinned: 'left'`, Status `pinned: 'right'`. |
| 11 | Nit | `ListView.vue:150-153` | Empty state "Create a new manual discount…" shown to view-only users too. | "Manual discounts will appear here once they are added." |
| 12 | Nit | `ListView.vue:547-560` | Copy of `src/sass/_status-toggle.scss`. | Remove the scoped copy. |
| 13 | Nit | `ListView.vue:40`, `FormSidebar.vue:12, 20` | Three `DiscardDialog`s with the default `dialogId="discardDialog"` (aria ids clash). | Give each its own `dialog-id`. |
| 14 | Nit | `FormSidebar.vue:37, 57, 80, 96, 132, 148, 170, 193, 217, 243` | Labels not linked to fields. | `for` / `id` pairs. |
| 15 | Nit | `FormSidebar.vue:49, 69, 125 …` | `fs-medium` is not a class. | `fw-medium` or remove. |
| 16 | Nit | `FormSidebar.vue:196, 218, 901-904`, `:591-596` | Error border via wrapper + `--bs-danger !important`; clearing reaches into `$refs.datePickerRef.ej2Instances`. | `SingleDatePicker` now has `cssClass` and `clear()`: use them. |
| 17 | Nit | `stores/modules/manualDiscount.js:30` | `mapNodeListRowsForGrid(body, (row) => row, …)`. | `mapNodeListResponseForGrid(body, pageNumber, itemCount)`. |
| 18 | Nit | `router/customer-benefits.js:34` | Breadcrumb lacks the last "List" item. | Add `{ text: 'List', disabled: true }`. |
| 19 | Nit | `manualDiscountUtils.js:3-61` | Constants in the utils file. | Move to `src/constants/manualDiscount.js`. |
| 20 | Nit | `FormSidebar.vue:379-383`, `manualDiscountUtils.js:145` | "Today" uses browser time; API uses IST. `todayDate` computed never recomputes (page open overnight). | Compute today in IST, refresh on open. |
| 21 | Nit | `FormSidebar.vue:200` | Running discount: saved effective date < `min-date` → Syncfusion may style it as invalid. Not checked in browser. | Use `min(savedDate, today)` as min in edit. |
| 22 | Nit | `FormSidebar.vue:822`, `DetailsSidebar.vue:212` | `open()` race: a slow earlier response can overwrite the newer record. | Ignore responses for a stale id. |
| 23 | Nit | `ListView.vue:530` | Bulk delete fallback toast says "updated". | Per-action fallback text. |
| 24 | Question | `ListView.vue:266-277` | Gemini (4 comments, unanswered): Discount Value shows "50" with no %/₹; Min Bill Value no ₹. | Use `formatDiscountValue`, or reply and resolve. |

### PR description (#797)

- [ ] Screenshots empty.
- [ ] Deploy steps miss migrations `20261215120000_manual_discount_decimal_discount_factor.sql` and
      `20261216120000_manual_discount_updated_by.sql`.
- [ ] Changes Made misses bulk actions, Updated At/By, edit-without-allocation, header select-all removed
      (description still says "select-all" for the picker, which is right, but not for the list).
- [ ] Manual testing: roles (incl. no permission), timezone, CRM down.
- [ ] Unit test count is 33 now; "Build passes" unticked.
- [ ] Backend link placeholder at the bottom (already linked at the top).
