## JIRA Ticket
- Epic: [GET1-2273](https://ginesysone.atlassian.net/browse/GET1-2273) (Dec-26 | Coupon & Manual Discount)
- [GET1-2674](https://ginesysone.atlassian.net/browse/GET1-2674): schemas, repositories, permissions and menu
- [GET1-2675](https://ginesysone.atlassian.net/browse/GET1-2675): lookup APIs (categories, assortments, store clusters)
- [GET1-2676](https://ginesysone.atlassian.net/browse/GET1-2676): coupon group list API
- [GET1-2677](https://ginesysone.atlassian.net/browse/GET1-2677): create coupon group API
- [GET1-2678](https://ginesysone.atlassian.net/browse/GET1-2678): details and edit APIs
- [GET1-2679](https://ginesysone.atlassian.net/browse/GET1-2679): status change and delete APIs

## Related PRs
- Console SPA: https://github.com/Ginesys-One/zwing-console-spa/pull/806
- Base: Manual Discount https://github.com/Ginesys-One/zwing-services/pull/3018. This PR targets `feature/manual-discount`, so merge that one first.
- Cluster store list: https://github.com/Ginesys-One/zwing-services/pull/2913 (another developer). The SPA cluster chips call its `GET /console/cluster/store-list/:id`; nothing in this PR depends on it.

## Summary
Adds the console-service APIs for the Coupon module, moved from the legacy console (`CouponsController`) to Console 2.0. Only **Partner** coupon groups are supported, as in the legacy console. Users can list, view, create, edit, activate/deactivate and delete coupon groups, and list the products of a coupon assortment.

The behaviour matches the legacy flow, with these changes:
- Category, group, coupon and mappings are saved in **one transaction**. In legacy, a new category and the preset were inserted outside it.
- **Edit** is new (Partner groups only). The reference coupon code cannot be changed after create, because customers may already have it. Assortments and store clusters can be changed. Rows already saved on the group stay valid even if the assortment was deleted or the cluster deactivated since; only newly added ones are checked.
- **Delete** is new. It is a soft delete that also sets the group's coupons INACTIVE (POS checks `cp_coupons.status`), and it is blocked once a coupon of the group has been redeemed (`cp_transaction_logs`).
- The list shows every coupon type; edit is refused for non-Partner groups (400).
- Lookups exclude deleted rows; assortments are filtered by vendor (as legacy) and the category must be ACTIVE.
- The reference code is required and trimmed, and it must not match another group's reference **or generated** code (POS looks a code up by either).
- Not changed, by decision: the category list has no `v_id` filter, same as legacy.

## Changes
- [x] Feature / enhancement
- [ ] Bugfix
- [ ] Refactor
- [ ] Other: ___________

**APIs** (`apps/console-service`, `@Controller('coupon')`)

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/console/coupon/list` | `coupon-group.view` | paginated; returns `createdAt/By`, `updatedAt/By` (names), searchable by Updated By |
| GET | `/console/coupon/:id` | `coupon-group.view` | saved assortments and clusters carry `isAvailable` |
| GET | `/console/coupon/category-list` | `coupon-group.view` | |
| GET | `/console/coupon/assortment-list` | `coupon-group.view` | the vendor's CP_BUY/CP_GET assortments |
| GET | `/console/coupon/cluster-list` | `coupon-group.view` | |
| POST | `/console/coupon/assortment-products` | `coupon-group.view` | body `{ assortmentId, page, perPage, search… }`; 404 for a non-coupon assortment |
| POST | `/console/coupon/create` | `coupon-group.create` | |
| POST | `/console/coupon/update` | `coupon-group.update` | |
| POST | `/console/coupon/update-status` | `coupon-group.status` | |
| POST | `/console/coupon/delete` | `coupon-group.delete` | |

- `services/coupon-group.ts` (`CouponGroupService`):
  - **create**: generates the coupon code, checks the reference code is unique (`422 Reference Coupons Code Already Exist!`), creates the category when a new name is typed, checks the assortment types (`CP_BUY` / `CP_GET`) and clusters, then inserts the group with the legacy Partner defaults, its coupon and the mappings.
  - **update**: Partner groups only. Updates name, description, category and mappings, never the reference code. Sets `updated_by`/`updated_at`. A group deleted meanwhile gives 404.
    - Each id list (`buyAssortmentIds`, `getAssortmentIds`, `clusterIds`) is optional. A list that is not sent (or `null`) keeps its saved mappings and its `buy_assortment` / `get_assortment` / `is_cluster` flag; `[]` clears it (all products / all stores). Buy and get share one table, so when only one of them is sent the other is rebuilt from the saved rows. The SPA (#806) sends only the lists that changed, so a rename does not overwrite mappings changed by someone else.
  - **update-status**: sets the status of the group and its coupons (`updated_by`/`updated_at` too).
  - **delete**: sets `INACTIVE` + `deleted_at` / `deleted_by` / `updated_by` on the group and its coupons.
- `services/coupon-assortment-products.ts` (`CouponAssortmentProductsService`): same product query as `/console/audit-plan/products`, behind the coupon permission, for coupon assortments of the vendor only.
- Coupon code in the legacy format (`voucher_code_generate`): `C` + `7` + vendor code + base62 year/month/day + 5-digit daily counter, e.g. `C7961QCG00001`. The vendor row is locked (`FOR UPDATE`) while the next number is read, so two creates cannot get the same code.
- `dtos/coupon-group.ts`: list, id (`@Min(1)`), create, update, status and assortment-products DTOs. Name and description (max 5000) are required. The category is either `categoryId` or a new `categoryName`. Mapping lists default to `[]` on create; on update a list left out stays unset (kept).
- `transformers/coupon-group`: list, details and option responses. The details carry `createdBy` / `updatedBy` with the users' full names (as in the list), read through `VendorAuthDbRepository.getUsersByIds` like Manual Discount's details.

**Data layer** (`packages/data-schemas`, additive)
- `CouponGroupConsoleRepository`: queries only. List (search, sort, pagination through `AgGridQueryBuilder`, with the discount assortment and cluster names; the name subqueries only read the vendor's live groups, and a `SET_VAR(group_concat_max_len)` hint keeps long name lists whole), details, mappings, reference-code check, typed group/coupon/category inserts, `updateLiveGroup` (vendor, not deleted), redemption check, vendor lock and last code/sequence lookups.
- The coupon code format (legacy `C` + `7` + vendor code + base 62 date + 5 digit daily sequence) is in `apps/console-service/src/helpers/coupon-code.ts` with its constants in `constants/coupon.ts`; the service builds the code and decides find-or-create for the category.
- `cp_category` schema, coupon group types, and the `COUPON_GROUP_CONSOLE_REPOSITORY` token.

**Shared files** (additive one-liners; codeowner sign-off requested): `apps/console-service/src/module.ts`, `dtos/index.ts`, `services/index.ts`, `transformers/index.ts`, `libs/common/src/enums/permission.ts` (`CouponPermissions`), `packages/data-schemas/src/constant.ts` (token), `tenant-repositories/index.ts`, `tenant-schemas/index.ts`, `types/index.ts`. Existing repositories (`CpGroupDbRepository` etc.) are not touched.

## Known limitations
- The assortment product list uses the assortment's include rules only (same query as Stock Audit), so a product excluded by the assortment can be listed. POS applies both. To fix later in the shared query.
- The category list is not vendor-scoped (legacy, by decision).
- The SPA cluster → stores sidebar uses #2913's `store-list/:id` (merged into `develop` on 2026-12-22, not yet in this branch's base), which has no pagination and no `v_id` filter.
- The legacy coupon page is switched off for migrated tenants. If it were still used, activating a group there could make a group deleted here redeemable again (legacy does not read `deleted_at`).

## Database
- [ ] No migrations
- [x] Includes migrations → see Deploy Steps below

## Monitoring
- [x] N/A
- [ ] Sentry issue(s): [link]

## Testing & Verification
- [x] Verified locally
- [x] Verified on Preview
- [ ] Verified on staging
- [ ] Verified on UAT

- Unit (`npx jest --config jest.unit.config.js apps/console-service/tests/coupon`): 49 tests (with manual-discount: 113, on `dfe7ed0b8`).
  - `coupon-group.spec.ts` (40): create (mappings and flags, vendor filter, duplicate reference code with rollback, new category inside the transaction, rollback on failure, wrong assortment type, unknown cluster), update (no reference code, saved-but-unavailable mappings kept, unavailable added assortment refused, deleted meanwhile → 404, inactive category, Partner only, 404, lists not sent keep their mappings and flags, only discount assortments sent keeps the saved purchase ones, empty cluster list clears only clusters), status, delete (`updated_by`, soft delete, blocked when redeemed), details (with the creator and updater names; none when unset or the user is gone), options, details `isAvailable` and names, DTO rules (update leaves a list not sent or `null` unset, and still checks a list that is sent).
  - `coupon-code.spec.ts` (5), `coupon-assortment-products.spec.ts` (4).
- Smoke: `test/smoke/console-coupon-group-api.smoke.spec.ts` (11): every route, status codes, DTO 422s, 404, 403 without the permission, update without id lists reaches the service with them unset. Run with stub services.
- `tsc --noEmit` (console-service app and `test/tsconfig.json`): clean. eslint on the new files: clean.
- Preview (pr-3056) with the SPA, 2026-12-22, role with every `coupon-group.*` permission: list/search, details, assortment-products, create, duplicate reference code 422, update without `refCouponCode`, update-status, delete.
- After review round 2 (`ac4e37ffc`, merged with the latest `feature/manual-discount`), run locally against the staging DB, API and UI: list without `buyAssortments`, search and sort; create with codes `C7961QCN00001`-`00003` and coupons_sequence +1; a new category created once and then reused; duplicate reference code → 422; edit (reference code unchanged); status (group + coupon); delete; delete/status/update/details of a deleted group → 404; cluster stores sidebar from `/console/cluster/store-list/:id`. Unit 104/104 (coupon-group, coupon-code, coupon-assortment-products, manual-discount), smoke 10/10.
- After the review fixes (`d61fe1a05`), run locally against the staging DB with the SPA: details `isAvailable`, assortment-products, reference code equal to another group's coupon code → 422, create, update, status, delete; delete/status/details of a deleted group → 404; adding an inactive cluster on update → 400.
- After the mapping-lists change (`c3705549f`), locally against the staging DB with the SPA (#806 `b1b072edf`): update with no id lists keeps every mapping; only `clusterIds` sent keeps the assortments another save had changed; `clusterIds: []` clears the clusters only (list and summary show "All Stores"). Unit 47/47, smoke 11/11, `tsc` app + tests clean.
- After the audit names (`dfe7ed0b8`), with the SPA (#806 `cd29985ed`): the summary shows Created By / Updated By with the same names as the list.
- Not tested: a role without `coupon-group.*`; saved-but-unavailable mappings with real data and non-partner groups (none on the test vendor; covered by unit tests).

## Screenshots / Logs
See the SPA PR.

## Checklist
- [x] Linked to correct JIRA ticket
- [x] Migrations backward compatible (if applicable)
- [x] No breaking API changes without versioning
- [ ] Sufficient logging/metrics added
- [ ] Documentation updated (if needed)

## Additional Notes (Eg: Steps to Test)
### Deploy Steps
Deploy order: #3018, then this PR, then SPA #806.

Prerequisite: the tenant migration `20260428170109_assortment_migrations.sql` (adds `pro_promo_assortment.deleted_at`, which the lookups filter on) must have run on every tenant.

Run for every tenant (Butler runs both):

1. **Migration** `database/schema/tenant/20261216120000_update_coupon_menu_url2.sql`: points the Coupons menu (`resource = 'coupons.groupList'`) to the SPA route `customer-benefits/coupon/list` and sets its route names. The legacy `url` is unchanged. The route names match the SPA's routes (list, create `/new`, edit `/:id/edit`, and details = the summary page `/:id/summary`).
2. **Seeder** `database/seeders/tenant/20261216120000_coupon-group-permissions.js` (runs once): adds `coupon-group.manage` (module key) and `coupon-group.view` / `create` / `update` / `status` / `delete`. Roles keep the same access: every IAM template with a legacy permission also gets the new ones.

   | Legacy | New |
   |---|---|
   | `coupons.groupList` | `coupon-group.manage`, `coupon-group.view` |
   | `coupons.view` | `coupon-group.view` |
   | `coupons.add` | `coupon-group.create` |
   | `coupon.edit` | `coupon-group.update`, `coupon-group.delete` |
   | `coupon.status` | `coupon-group.status` |

   The new prefix is `coupon-group.*` because `coupon.edit` and `coupon.status` already exist as legacy resources. The legacy permissions are not changed.

3. Users must **log in again** after the seeder to get the new permissions.

Without these, the menu stays hidden and the APIs return 403.

### Steps to Test
1. Customer Benefits → Coupons → **Create New Group**, with a new category name and a reference code. Check the coupon code format and the new category.
2. Create again with the same reference code (or with another group's coupon code): expect 422 and nothing saved.
3. Edit the group: change the assortments and clusters. The reference code stays locked.
4. Deactivate the group: its coupon is no longer accepted at POS.
5. Delete a group that was never redeemed: it leaves the list. Delete a redeemed one: expect 400.
6. Delete (or deactivate) an assortment or cluster used by a group, then edit the group: it is shown as "(no longer available)" and the group still saves.


[GET1-2273]: https://ginesysone.atlassian.net/browse/GET1-2273?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[GET1-2674]: https://ginesysone.atlassian.net/browse/GET1-2674?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[GET1-2675]: https://ginesysone.atlassian.net/browse/GET1-2675?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[GET1-2676]: https://ginesysone.atlassian.net/browse/GET1-2676?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[GET1-2677]: https://ginesysone.atlassian.net/browse/GET1-2677?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[GET1-2678]: https://ginesysone.atlassian.net/browse/GET1-2678?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[GET1-2679]: https://ginesysone.atlassian.net/browse/GET1-2679?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ



🤖 Generated with [Claude Code](https://claude.com/claude-code)
