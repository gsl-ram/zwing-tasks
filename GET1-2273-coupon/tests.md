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
