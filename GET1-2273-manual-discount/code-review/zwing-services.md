# Code review — zwing-services — GET1-2273 Manual Discount

PR: zwing-services#3018 · base `develop` · branch `feature/manual-discount` · checklist: `../../_template/code-review.md`
Status per finding: Open / Fixed (`<commit>`) / Won't fix (reason) / Not a bug.
Each new review round goes on top as a new `### … reviewed at <commit>` section.

### zwing-services #3018 — reviewed at `cebbe20a5` (2026-12-17)

Run: unit `manual-discount.spec.ts` 51/51 ✅ · `tsc -p apps/console-service` ✅ · eslint (changed files) ✅ · smoke: none exists for these routes.
Diff: 20 files, +2491/−123, 10 commits (3 develop merges).

| # | Label | File:line | Finding | Suggestion | Status |
|---|---|---|---|---|---|
| 1 | **Blocker** (confirm with Electron owner) | `services/manual-discount.ts:428-477`, `tenant-repositories/manual-discount.ts:100-125` | Offline POS sync (`repository-gateway.ts:209,215`) pulls a store's discounts only when **both** the allocation row and the discount have `updated_at >= lastPulledAt`. Legacy `save` deleted and re-inserted every allocation (`ManualDiscountController.php:253`), so each edit reached the stores. `syncAllocations` now keeps the unchanged rows without touching their `updated_at`. An edit to value, dates or level that keeps the stores never reaches an offline store, which keeps billing the old discount. | In `syncAllocations`, also bump `updated_at` on the kept rows (or on all rows of the discount) whenever the discount is saved. | Open |
| 2 | Should fix | `services/manual-discount.ts:298` | `delete` hard-deletes the allocations. Legacy only soft-deleted the discount and kept them. With the rows gone, neither the allocation sync nor the store-scoped discount sync can tell an offline store the discount is deleted. | Keep the allocations (legacy parity) and bump their `updated_at`. The same bump in `updateStatus` would fix deactivation sync too (see #17). | Open |
| 3 | Should fix | `transformers/manual-discount/index.ts:16`, `services/manual-discount.ts:355` | `toDateOnly` uses local `getFullYear/getMonth/getDate`. mysql2 uses `timezone: '+05:30'` (`utils/mysql-connection-timezone.ts`), so DATE `2026-12-15` becomes `2026-12-14T18:30Z`. With `TZ=UTC` on the server that is **14 Dec**: checked with `TZ=UTC node`. The API then sends dates one day early, and `validateDates` treats an unchanged saved date as changed, so "Effective date cannot be in the past" blocks edits of running discounts. The test (`spec:393`) builds `new Date(2026, 11, 1)` (local midnight), so it passes in any TZ. Local dev is IST, so it never shows. Gemini comment #6 is about this. | Format with `Intl.DateTimeFormat('en-CA', { timeZone: 'Asia/Kolkata' })`, i.e. the DB connection zone, in one shared helper. Make the test build the Date the way mysql2 does, and run it with `TZ=UTC`. | Open |
| 4 | Should fix | `services/manual-discount.ts:402-422` | `validateAllocations` rejects any id not in the current options. A saved store that is now inactive or not mapped to the user makes the whole update fail with "Some stores are not available.". This is the backend half of SPA #2: the SPA drops such ids instead. | Allow ids already saved for this discount (`listByDiscountId`) even when they are not in the options; validate only the added ones. | Open |
| 5 | Should fix | `config/report.ts` | 239-line formatting-only change from merge `c02a2b3db`. Unrelated, and it touches an existing config file (AGENTS.md: codeowner). | `git checkout origin/develop -- config/report.ts`. | Open |
| 6 | Should fix | `test/smoke/` | New controller with 8 routes but no smoke case. AGENTS.md:132 asks for one for every new route; `reason-api` and `mop-category-api` have one. | Add `manual-discount-api.smoke.spec.ts` (list, details, create, update, status, delete; 403 without permission). | Open |
| 7 | Should fix | PR #3018 conversation | 6 Gemini comments, none answered. | #1 (`vendor_code` vs `vendorCode`): false positive, `KnexCamelCaseMappers.postProcessResponse` camelizes (`core/helpers.ts:77`). #2 (`deleteWhere` with an array): false positive, it uses `whereIn` for arrays (`core/repositories/database.ts:508-513`). #3/#4: not needed after that. #5: test already covers it. #6: valid, see #3. Reply and resolve. | Open |
| 8 | Question | `md-allocations.ts`, `tenant-repositories/manual-discount.ts`, `tenant-schemas/manual-discount.ts`, `libs/common/src/enums/permission.ts`, `module.ts`, index files | Existing files modified. AGENTS.md asks for codeowner sign-off first. | Tag the codeowners in the PR. All of it is additive except `getManualDiscountList` and `ManualDiscountDocument`. | Open |
| 9 | Question | `services/manual-discount.ts:38,517-551` | CRM groups: only page 1 of 500 (legacy parity). A tenant with more than 500 POS-taggable groups can't pick the rest, and validation rejects them. `getDetails` for CG also throws when CRM is down, although the comment at :113 promises a fallback to ids. | Loop the pages (or go up to `total`). In `getDetails`, catch the CRM error and return the ids without names. | Open |
| 10 | Nit | `tenant-repositories/manual-discount.ts:268` | `nameExists(vId, …)` ignores `vId`, yet the doc says "of the vendor". The list and `findActiveRecordsByIds`/`updateManyByIds` do filter `v_id`. | Pick one (the earlier decision: one DB per tenant, no `v_id` needed) and drop the unused parameter. | Open |
| 11 | Nit | `md-allocations.ts:54` | Stray JSDoc "Allocations of one manual discount." sits above `discountIdsWithAllocations`, which has its own. | Move it to `listByDiscountId`. | Open |
| 12 | Nit | `services/manual-discount.ts:181,198,298,449,457,473` | `as never` on every `updateWhere`/`create`/`deleteWhere`/`bulkInsert` switches off type checks. The schema mixes `updateAt` (old typo), `updatedAt` and `updated_by`. | Type the values as `Partial<ManualDiscountDocument>`; add `updatedBy` in camelCase (wrapIdentifier maps it). | Open |
| 13 | Nit | `dtos/manual-discount.ts:120-163` | `SaveManualDiscountDto` and `CreateManualDiscountDto` repeat the same 6 decorators for `allocationIds`. `MANUAL_DISCOUNT_ALLOCATE_TO` duplicates `ManualDiscountAllocateTo` from data-schemas. `toDateOnly` exists twice. | Share them. | Open |
| 14 | Nit | `services/manual-discount.ts:242` | `allocated.has(row.id)`, while everywhere else uses `Number(row.id)`. | `allocated.has(Number(row.id))`. | Open |
| 15 | Nit | `services/manual-discount.ts:130,179` | `ensureExists` runs outside the transaction, and `updateWhere({ id })` has no `deleted_at IS NULL`. A delete that happens at the same time still lets the edit "succeed" on a deleted row. | Re-check inside the transaction, or add `deleted_at` to the where. | Open |
| 16 | Nit | `services/manual-discount.ts:617` | 'No Record Found' vs 'No record found for id(s): …' at :602. | Same casing. | Open |
| 17 | Pre-existing | `tenant-repositories/manual-discount.ts:100-125`, `md-allocations.ts` sync | Store-scoped sync ANDs the two `updated_at`s, so a status change never reached offline stores, in legacy either. The allocation sync uses `>` while the discount sync uses `>=`. | Separate ticket (existing file, codeowner); #1/#2 work around it on our side. | Open |

Migrations and seeder: OK. `20261215…decimal_discount_factor` keeps `NULL` (legacy: `integer()->nullable()`). `20261216…updated_by` is idempotent. The seeder follows the Exchange Rate pattern (menu stays on `manualdiscount.manage`; grants copied from legacy codes). Butler still has to run both migrations and the seeder.

### PR description (#3018)

- [ ] API list is stale: `DELETE :id` is now `POST delete {ids}`; add `POST update-status {ids,status}` (bulk, max 200).
- [ ] "No table schema changes" is wrong: there are the `discount_factor` DECIMAL(10,2) and `updated_by` migrations.
- [ ] Tests: 27 → 51.
- [ ] Missing behaviours: unique name, no past effective date (unless unchanged), min bill ≥ 0.01, optional allocation on update, updatedAt/updatedBy in the list.
- [ ] Screenshots/logs empty; preview and staging checks unticked.
- [ ] The reviewer note about the `discount_factor` type is answered by the migration: say so.
