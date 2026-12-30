# Tests — last run 2026-12-30

## 2026-12-30 — Himanshu re-review fixes + option A (uncommitted)
- vitest full: 203 files / 2313 passed (3 skipped); eslint/prettier clean; vite build OK.
- Browser: local SPA 5174 (Claude's dev server, `.env` Node URL temporarily `https://stage-node-aks.api.gozwing.com`, restored to localhost:5001 after) + Claude's Chrome 9334, user logged in.
  - List: grid colDefs show `filter=false` on type / getAssortments / clusters, text filter kept on name / category; couponCode `maxWidth=260`. PASS
  - Summary 10: card with "Coupon Information" header, no accordion. PASS
  - Keyboard: Enter on cluster chip opens Cluster Stores (68 stores); Space on assortment chip opens products, no page scroll. PASS (note: the chip tooltip stays visible over the open stores panel while focus is on the chip; gone after close)
  - No cluster.view simulated by a temporary local edit of MappedRowChip (`false &&` on the check; reverted, file identical to backup): cluster chips have no role/tabindex, aria-disabled, no cursor; hover tooltip "Additional permission required to view cluster stores"; click opens nothing and sends no request; assortment chips still open. Same on the edit form chips. PASS
  - Edit 10: reference code has `locked-input` (grey). New form: empty multiselects 40px, same as inputs. PASS
  - Test group 20 (C7961QCU00001, ref CLT1230) created by Claude: Save sent only POST create, then opened /coupon/20/summary. Edit name to "CLAUDE-TEST 1230 <b>edited</b>" → Update opened DialogComponent (header "Update Coupon Group", Yes, Update / Cancel), name shown as text, no request before confirm; Yes → POST update → /coupon/20/summary. PASS
  - Group 20 deleted by Claude from the list (POST delete, list reloaded).


## 2026-12-24 — form in one Coupon Information section (`318a57c55`, pushed)
- SPA full suite on `318a57c55`: 190 files / 2190 passed, 3 skipped. Coupon views + couponUtils 53/53; eslint/prettier clean.
- Browser on 5174 (coupon Chrome 9334): New, Edit (group 10) and Summary (group 10) each show only "Coupon Information"; assortment and cluster fields sit below the description. Nothing saved.
- Checked the SPA (worktree + origin/staging): no other module has two accordion items on one form or summary page; SettlementReport has three separate one-item accordions.

## 2026-12-24 — merge of #797 composable, Coupon Code link, summary audit fields (uncommitted)
- services: coupon unit 49/49 (+2: details user names, no names when unset/gone); smoke 11/11; tsc app + tests clean; eslint/prettier clean.
- SPA: Coupon views/components, Cluster, couponUtils, coupon store, useRowConfirmActions, Manual Discount views, Cluster list — 12 files / 106 passed; eslint/prettier clean.
- Browser on 5174 (coupon Chrome 9334, user's console-service :5001 in watch mode, staging DB vendor 105): Coupon Code cells are `<a href=".../:id/summary">`; Ctrl+click opens the summary in a new tab, list tab stays; plain click and a Name cell click open the summary in the same tab without a reload; a Status cell click opens the confirm and does not navigate (Cancel: no API call, status unchanged); summary 10 shows Created At/By and Updated At/By with names ("Ram Admin Purple Admin", same as the list). No data changed.

# Tests — run 2026-12-23

## 2026-12-23 — mappings kept when not sent (uncommitted)
- services: `npx jest --config jest.unit.config.js apps/console-service/tests/coupon` — 47 passed (coupon-group 38: +3 update cases, +2 DTO cases); smoke `console-coupon-group-api` 11 passed (+1); `tsc` app + `test/tsconfig.json` clean; eslint/prettier clean.
- SPA: `npx vitest run tests/views/Coupon tests/utility/couponUtils.spec.js tests/stores` — 23 files / 167 passed (ManageCouponGroup 16: update sends no unchanged list, only the changed cluster list, reorder = no change; couponUtils 18: omit equal lists on update, all lists on create); eslint/prettier clean.
- Browser 2026-12-23 on 5174 (coupon Chrome 9334) + console-service :5001 from zwing-services-coupon dist (built with the change), staging DB vendor 105. Test group 19 (C7961QCN00006, ref CLMAP1223) created via API with get [1182,1183], clusters [2,4]; deleted at the end by Claude.
  - Rename only, while another save set clusters [2,4,5]: request had no id lists; group kept get [1182,1183] and clusters [2,4,5]. PASS
  - Clusters changed only in the UI (stale form), while another save set get [1182]: request sent only `clusterIds:[2,4]`; get stayed [1182]. PASS
  - Clusters cleared in the UI: `clusterIds:[]` sent; list shows Assortment "coupon", Redemption Stores "All Stores"; summary the same. PASS
  - Not checked in the browser: the DB flag columns (`is_cluster` etc.); covered by unit tests.

# Tests — run 2026-12-16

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

### 2026-12-22 — review round 1 fixes
- Services: `npx jest --config jest.unit.config.js apps/console-service/tests/coupon` 32 passed (coupon-group 28, assortment-products 4). Smoke spec run with the unit config (stubs, no DB): `--testMatch '**/test/smoke/console-coupon-group-api.smoke.spec.ts' --roots '<rootDir>/test'` 10 passed (the smoke config's global setup needs built packages + Docker). `tsc --noEmit` app + `test/tsconfig.json` clean. eslint: only old errors left (`permission.ts` duplicate enum values, `constant.ts` regex).
- SPA: `npx vitest run tests/views/Coupon tests/components/Coupon tests/stores/modules/coupon.spec.js tests/utility/couponUtils.spec.js` 46 passed (ListView 7, FormSidebar 12, DetailsSidebar 7, ClusterStoresSidebar 3, store 2, utils 15). eslint + prettier clean. `vite build`: first run OOM (exit 134) with the default heap; re-run with `NODE_OPTIONS=--max-old-space-size=8192` passes (41 s).
- Browser (localhost:5173, pr-3056): list columns `… Type | Assortment | Redemption Cluster(s) | … | Status | Actions`, breadcrumb ends in List; products sidebar found by `coupon-details-assortment-products-sidebar`, badge "1 Product", header still "coupon" right after Close; Stock Audit v2 plan 204 summary → "Lak_test_90" sidebar: 27 Products, search at top, paging 1 of 2, body overflow hidden, grid scrolls. Not checked: ManagePlan sidebar, stale chips with real data (pr-3056 does not return `isAvailable` yet).

### 2026-12-22 — browser run against the local backend (worktree code, uncommitted)
Setup: console-service from `zwing-services-coupon` on :5001 (local-only tunnel patch in `tenant-options-factory.ts` + `nodemon.json`, never commit); SPA `.env` → `http://localhost:5001`; vendor 105.
- List from :5001, 10 groups; columns with "Assortment", no Buy column.
- Details (id 9): `isAvailable: true` on every row; assortment chip → products (local `assortment-products`, 10 products).
- Cluster chip → `store-list` on pr-2913: status 0. PR #2913 was merged into develop today (preview gone); the route is not in our branch yet.
- Edit prefill: ref code locked, Update disabled, no purchase field. Discard untouched closes.
- Category: typing "2" → new name "2" (not id 2); typing "test" → existing id 1. Saved with "Test" (no category created).
- Ref code = another group's generated code (C7961NAL00001) → 422, form stays open.
- Create id 12 (C7961QCM00002) → toast "Coupon group created successfully", top of list. Edit: rename + clusters cleared → no refCouponCode, "All Stores", Updated By filled.
- Stale rows (details response intercepted in the browser, DB not changed): details chips "(no longer available)", grey (`e-badge-gray`; `e-badge-secondary` looked like the normal cyan chip, fixed), clicks call nothing. Form: missing cluster 3 labelled, muted, inert. Saving it → 400 "Some store clusters are not available." (added inactive cluster refused).
- Discard with changes → dialog → Yes closes.
- Status: Cancel → no call, switch back on; Yes → INACTIVE, "Coupon group deactivated successfully".
- Delete + 404: group deleted through the store while the dialog was open, then Yes → 404 → list reloaded (ids 12 and 13 both deleted; 13 created for this re-run). Already-deleted id: delete/status/details all 404.
- Stock Audit v2 ManagePlan (plan 204): "Assortment Lak_test_90", 27 Products, body does not scroll, header kept while closing. Nothing saved.
Not tested: saved-but-unavailable mappings with real data (none on vendor 105; unit-tested), non-partner rows (none on vendor 105; unit-tested), a role without `coupon-group.*`.

## 2026-12-23 — after the services round-2 fixes and the base merge (local backend :5001, staging DB, vendor 105)
Branches: SPA `e958887aa` (merge of feature/manual-discount), services `2bd76e2e3` (merge) + round-2 fixes uncommitted.
Automated: services unit 104/104 (coupon-group, coupon-assortment-products, coupon-code, manual-discount), smoke 10/10; SPA vitest 71/71 (coupon, manual discount, StockAudit, clusterUtils).
Browser/API, all pass:
- List: no `buyAssortments` in the response; names full; search (all columns, getAssortments, createdBy) and sort on getAssortments work.
- API create x2 with a new category name: codes C7961QCN00001 / 00002 (2026-12-23 = QCN), coupons_sequence 14 / 15, category 4 created once and reused, partner columns NULL.
- Duplicate ref code and a ref equal to another coupon code: 422.
- Update (ref code ignored), status INACTIVE (group + coupon), delete (group + coupon soft deleted).
- On the deleted group: delete, status, update and details all 404.
- Details sidebar; cluster chip "Test Clusters" opens 10 stores from `/console/cluster/store-list/1` (200).
- UI edit (name + clusters) → update 200, toast, list refresh; UI create → C7961QCN00003; UI status toggle dialog → INACTIVE; UI delete dialog x2.
Test data left: groups 14, 15, 16 soft deleted; category 4 "Claude Test Cat 1223" (vendor 105, ACTIVE) stays: no delete in the app.

## 2026-12-23 — #806 review round 2 (pages) — 5174 + local console-service :5001 (ac4e37ffc), staging DB, vendor 105
Automated: full vitest 188 files / 2174 passed (3 skipped); coupon + cluster + manual discount + stock audit 27 files / 193 passed; eslint + prettier clean; `vite build` OK.
Browser (separate Chrome 9334, 5173 not touched), all pass:
- List: Coupon Code pinned left with #, "New Coupon Group", names "+N" (NamesListCell), "All Stores"/"All Products" as plain text, search `zzqqxx` → "No coupon groups found / … or none match your search."
- New page: empty multiselects 40px like the other inputs (were 56px, placeholder at the bottom); errors after leaving ref code / description; Save tooltip names the first problem; create → no question, toast, back to list (group 18, C7961QCN00005).
- Row click on the code → summary; cluster chip → shared Cluster Stores panel, 10 stores; Edit → edit page.
- Edit: ref code locked + grey (e9ecef); Update disabled until a change; Update → "Update Coupon Group" dialog with the name; Cancel stays; Yes → toast "Coupon group updated successfully", list. Discard and back arrow → "Discard Changes"; Do not Discard stays; Yes, Discard → list.
- Status switch → dialog → Yes → update-status INACTIVE, list reloaded in place. Delete dialog (danger, POS warning) → deleted.
- Cluster list (`/settings/cluster/list`): stores panel opens through the shared component (empty cluster → "No stores in this cluster").
Test data: group 18 created, edited, deactivated, deleted by Claude. Nothing else written.
Not tested in the browser: the panel's 403 / failed-load state (unit-tested), non-partner edit redirect (no such group on vendor 105; unit-tested).
