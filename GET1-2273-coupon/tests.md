# Tests — last run 2026-12-16

## zwing-services
- `npx jest --config jest.unit.config.js apps/console-service/tests/coupon-group.spec.ts` — 18 passed
  (create: mappings/flags, duplicate ref code + rollback, new category in trx, rollback on failure, wrong assortment
  type, unknown cluster; update: no ref code, partner only, 404; status; delete soft + redeemed blocked; details split;
  DTOs: ref code required, category id or name, default empty lists, no ref code on update)
- console-service + test/unit/console suite: 90 suites, 1756 passed
- `tsc --noEmit` data-schemas + console-service: clean
- Read-only queries run against local stag_zwing_new (vendor 105): list (search, sort), categories, clusters,
  group mappings, ref code check, redemptions, coupon code → C7961QCG00001, sequence. Inserts NOT run against a DB.

## zwing-console-spa
- `npx vitest run tests/utility/couponUtils.spec.js` — 13 passed; full suite 51 files / 643 passed
- eslint + prettier on changed files: clean
- `vite build`: ok

## Browser test — 2026-12-16 (localhost:5173 + console-service :5001, stag DB, vendor 105 user with all coupon permissions)
Menu row (id 122) already had url2 + routes, and the user already had coupon-group.* permissions on this tenant
(the seeder/migration were not run by us).
- Sidebar: Customer Benefits → "Coupons" → /customer-benefits/coupon → redirects to list. OK
- List: 8 groups, columns, status toggles, edit/delete icons; search by code / name / ref code / category / no match /
  clear. OK
- Status toggle → "Deactivate Coupon Group" dialog; Cancel → no API call, status unchanged. OK
- Delete → "Delete Coupon Group" dialog with POS warning; Cancel → no API call. OK
- Details (id 8): all fields, Edit button. OK
- Create: empty save → 4 required-field errors, no API call. OK
- BUG fixed: edit form showed the mapped assortments/clusters empty (and Save enabled) — the multiselect got its
  options async and dropped the values. Now ejs-multiselect with the options set before render; mapped rows missing
  from the options are merged in (mergeSelectedOptions). Verified: get=[1182], clusters=[1], Save disabled.
- BUG fixed: edit → create reused the form instance and kept the edit data (a save was attempted and refused by the
  backend with "Reference Coupons Code Already Exist!" — rolled back, nothing written). Form/details now reload on
  route id change, with a route-name guard so leaving the page makes no extra call. Verified.
- Removed grid export (out of scope per decision).
- After fixes: vitest 51 files / 643 passed; eslint + prettier clean.

## Not done
- Saving create/edit, status change and delete against the shared staging DB (writes; awaiting the user's OK).
- A user without coupon-group.* permissions (needs a role without them).
- Smoke/integration tests (need Docker).

## 2026-12-21 — audit columns + pinned status
- zwing-services: coupon-group.spec 19 passed (new transformer test for the audit fields); console-service tsc clean;
  updated_by join SELECT ran on the local DB (cp_group there was empty, so no rows to compare).
- zwing-console-spa: eslint + prettier clean; vitest 1509 tests passed; 19 BarcodeLabels files fail on the missing
  `jszpl` package (needs npm install; unrelated). Not checked in the browser (debug Chrome not running).

## 2026-12-21 — sidebars
- New: tests/components/Coupon/FormSidebar.spec.js (6: edit prefill incl. inactive cluster kept, update payload without
  ref code, create resets after edit + validation, stale edit response ignored, discard on close, 404 closes) and
  DetailsSidebar.spec.js (4: fields and "all"/empty texts, Edit hand-off, Edit hidden without permission / non-partner, 404).
- Coupon tests 23 passed; full vitest 1519 passed; 19 BarcodeLabels files and `vite build` fail on the missing `jszpl`
  package (npm install needed; unrelated). eslint + prettier clean. Not checked in a browser.
- 2026-12-21: description field → InventoryDescriptionField (500 limit). Coupon tests 25 passed; eslint/prettier clean.
- 2026-12-21 chips → products: zwing-services coupon-assortment-products.spec 4 (+19 coupon-group); console unit
  135 suites / 2637 passed; tsc clean; route registered on the running service (no-auth 500, unknown 404).
  SPA: FormSidebar 8, DetailsSidebar 5, coupon store 1, utils 14; full vitest 1524 passed (19 BarcodeLabels files: jszpl).
  Not checked in a browser (sidebar over sidebar still to verify).
- 2026-12-21: multiselects changeOnBlur=false (Update enables on pick); details status uses StoreBadgeRenderer pill. Coupon component tests 13 passed.
- 2026-12-21: details cluster chips. Coupon component tests 14 passed.

### 2026-12-21 — purchase field removed, category opens on click
- `npx vitest run tests/components/Coupon tests/utility/couponUtils.spec.js tests/stores/modules/coupon.spec.js`: 30 passed (FormSidebar 9, DetailsSidebar 6, utils 14, store 1).
- eslint + prettier clean on the changed files. Not browser-tested.

### 2026-12-21 — cluster stores sidebar
- `npx vitest run tests/components/Coupon tests/stores/modules/coupon.spec.js tests/utility/couponUtils.spec.js`: 35 passed (ClusterStoresSidebar 3, FormSidebar 10, DetailsSidebar 6, store 2, utils 14). eslint + prettier clean. Not browser-tested.

### 2026-12-22 — browser run (localhost:5173 = zwing-console-coupon, API pr-3056, cluster stores pr-2913, vendor 105)
All pass, no console errors:
- List: loads (10 groups), search "chips" → 1 row, clear, Status pinned right, audit columns.
- Details: green Active pill, assortment and cluster chips, Purchase hidden when not mapped, Edit button.
- Assortment products sidebar: 1 and 30 products; search ("Turmeric" → 1), page 2 (21–30 of 30); body does not scroll (overflow hidden), grid scrolls, search stays visible.
- Cluster chip (details and form) → Cluster Stores sidebar, 200 from pr-2913 (CORS/auth OK), 68 stores, Close. Form chip does not open the dropdown.
- Edit form: prefilled, ref code locked with hint, no Purchase field, Update disabled until a change, category opens on click, Discard → dialog → Yes closes.
- Create: empty Save → 4 required errors, no API call. Created "ZZ Claude test" (id 11, C7961QCM00001) with category Test, coupons6, Test Clusters. Duplicate ref code → 422 "Reference Coupons Code Already Exist!" toast, form stays open.
- Edit id 11: rename + remove cluster → payload has no refCouponCode, list shows All Stores.
- Status: toggle → confirm; Cancel reverts; Yes → INACTIVE.
- Delete id 11: confirm text warns about POS; deleted, list back to 10.
Not tested: a user without coupon/cluster permissions (403 message).
Seen: sidebar slide animations look stuck in CDP screenshots because the debug window gets no frames (not an app bug).
