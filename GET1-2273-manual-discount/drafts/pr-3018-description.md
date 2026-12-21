## Related PRs
- Console: https://github.com/Ginesys-One/zwing-console-spa/pull/797
- WebPOS: https://github.com/Ginesys-One/zwing-web-pos/pull/931

## JIRA Ticket
- [GET1-2273](https://ginesysone.atlassian.net/browse/GET1-2273) (Dec-26 | Coupon & Manual Discount)

## Summary
Adds console-service APIs for the Manual Discount master, so the page can move from the legacy console to the SPA. Also returns the description in the POS item-level discount list (core-billing), which Web POS shows.

Legacy issues fixed by design:
- Records are scoped to the tenant.
- Validations run on the server.
- Edits keep `created_by`; `updated_at` / `updated_by` are recorded.
- Customer group names come from CRM (all pages, not only the first 500).
- An edit or delete now reaches offline POS stores (see "Offline POS sync").

## Changes
- [x] Feature / enhancement
- [ ] Bugfix
- [ ] Refactor
- [ ] Other: ___________

**API** (`apps/console-service`, `/console/manual-discount`, guarded by `JwtAuthGuard` + `PermissionsGuard`):

| Method | Path | Permission |
|---|---|---|
| POST | `list` (AG Grid, paginated; includes Updated At / Updated By) | `manual-discount.view` |
| GET | `:id` (details + allocations) | `manual-discount.view` |
| POST | `allocation-list` `{ allocateTo: STORE \| CG }` | `manual-discount.view` |
| GET | `assortment-list` (assortments of type `M`) | `manual-discount.view` |
| POST | `create` | `manual-discount.create` |
| POST | `update` (`id` required) | `manual-discount.update` |
| POST | `update-status` `{ ids, status }` (one or many, max 200) | `manual-discount.status` |
| POST | `delete` `{ ids }` (one or many, max 200) | `manual-discount.delete` |

**Rules in `ManualDiscountService`:**
- **Validations:**
  - Name unique per tenant (case and spaces ignored).
  - Percentage at most 100, amount at most 9,999,999, at most 2 decimals.
  - `validUpto` on or after `effectiveDate`. A new effective date cannot be in the past (IST); an edit that keeps the saved one (a running discount) is allowed.
  - Assortment required for item level and optional for bill level. `minBillValue` (≥ 0.01) for bill level only.
- **Allocation ids:**
  - Store ids must be active stores the user can access; customer group ids must be CRM groups with `allowGroupTaggingAtPos` (same filter as legacy).
  - On update, ids already saved for the discount may stay even if they are no longer listed (store inactive / not mapped to the user, group removed from CRM). Only added ids are checked.
  - An update may leave out the allocation: then it is not touched (no store or CRM lookup).
- **Discount code:** legacy format `M + vendorCode + ddmmyy (IST) + 4-digit sequence`, generated in the transaction under a `FOR UPDATE` lock on the vendor row.
- **Create:** saves the discount as Active. There is no Draft.
- **Update:** one transaction; writes only the allocation changes; switching STORE ↔ CG replaces all rows; a discount deleted meanwhile answers 404.
- **Status / delete:** all or nothing for the given ids. Activating needs an allocation (legacy drafts may have none). Delete is a soft delete (`deleted_at`, status `0`).
- **Offline POS sync:** offline POS pulls a store's discount only when both its allocation row and the discount changed. Save, status change and delete therefore also bump `updated_at` on all the discount's `md_allocations` rows, and delete keeps them (legacy parity), so stores get the edit, the new status and the deletion.
- **Dates:** DATE columns are read back in IST (the DB connection zone), so the day does not shift on a server running in UTC.

**Other code changes:**
- **data-schemas:**
  - `ManualDiscountDbRepository`: `getManualDiscountList`, `findActiveRecord(s)`, `nameExists`, `updateManyByIds`, `nextDiscountCode`, `listAssortmentOptions`, `findAssortmentOption`.
  - `ManualDiscountAllocationsRepository`: `listByDiscountId`, `discountIdsWithAllocations`, `touchByDiscountIds`.
  - Types in `types/manual-discount.ts`; `description`, `updatedAt`, `updated_by` on the schema type.
- **core-billing:** item-level discount list returns `description`.
- **libs/common:** `ManualDiscountPermissions` enum.

Existing files changed (codeowner review please): `tenant-repositories/manual-discount.ts`, `tenant-repositories/md-allocations.ts`, `tenant-schemas/manual-discount.ts`, `types/index.ts`, `libs/common/src/enums/permission.ts`, `core-billing/src/services/manual-discount.ts`, console-service `module.ts` and index files. All additive except `getManualDiscountList` and `ManualDiscountDocument`.

## Database
- [ ] No migrations
- [x] Includes migrations →
  - `database/seeders/tenant/20261211120000_manual-discount-permissions.js`: adds `manual-discount.manage` (parent, menu of `manualdiscount.manage`) and `.view`, `.create`, `.update`, `.status`, `.delete`. Every IAM template that grants a legacy `manualdiscount.*` permission also gets the matching new one. Legacy permissions are not changed.
  - `database/schema/tenant/20261211120000_update_manual_discount_menu_url2.sql`: sets `url2` / `routes` of the "Manual Discount" menu to `customer-benefits/manual-discount/list`. The legacy `url` and `resource` stay the same.
  - `database/schema/tenant/20261215120000_manual_discount_decimal_discount_factor.sql`: `discount_factor` becomes `DECIMAL(10,2)` (was `int` in the legacy migration; the form allows 2 decimals). Stays nullable.
  - `database/schema/tenant/20261216120000_manual_discount_updated_by.sql`: adds `updated_by` (idempotent).

  All are additive and backward compatible.

## Monitoring
- [x] N/A
- [ ] Sentry issue(s): [link]

## Testing & Verification
- [x] Verified locally
- [x] Verified on Preview (`pr-3018`, with Console and Web POS)
- [ ] Verified on staging
- [ ] Verified on UAT

- Unit: `apps/console-service/tests/manual-discount.spec.ts`, 60 tests (also with `TZ=UTC`): DTOs, create/update, allocation diff, saved hidden allocations, past effective date, unique name, status/delete in bulk, allocation touch for offline sync, CRM paging and CRM-down fallback, date handling.
- Smoke: `test/smoke/console-manual-discount-api.smoke.spec.ts`, 10 tests: every route, 422 validation, `update` without `id` rejected, 404, 403 without permission.
- core-billing: `packages/core-billing/test/manual-discount-item-list.test.ts` (description in the item list).
- Local run against the console: create, edit, deactivate, delete; update without `id` → 422 and nothing created; adding a store the user can't see → 400.

## Screenshots / Logs
<!-- Postman / jest output -->

## Checklist
- [x] Linked to correct JIRA ticket
- [x] Migrations backward compatible (if applicable)
- [x] No breaking API changes without versioning
- [ ] Sufficient logging/metrics added
- [ ] Documentation updated (if needed)

## Additional Notes (Eg: Steps to Test)
- **Deploy order:** run the seeder and the three migrations through Butler (seed-specific / migrate). Deploy together with the Console and Web POS PRs. Users must log in again to get the new permissions.
- **Steps to test:**
  1. Create a bill level and an item level discount, one allocated to stores and one to customer groups; check the code and the `md_allocations` rows.
  2. Edit one: change the stores, then switch between stores and customer groups.
  3. Deactivate, activate, and delete (single and bulk). After delete, the allocations stay with a new `updated_at`.
  4. Check that online POS lists only active, undeleted discounts, and that an offline store picks up an edit.
- **Please confirm (Electron owner):** keeping allocations on delete and touching them on save/status/delete is what offline sync needs.
- **Known, not in this PR:** the shared `filter-query-builder` compares a DATE filter with a `Date` shifted to the DB zone, so *equals* on a DATE column returns nothing (all AG Grid lists). The store-scoped discount sync ANDs both `updated_at`s (pre-existing). Separate tickets.
