# Code review — zwing-services — GET1-2273 Manual Discount

PR: zwing-services#3018 · base `develop` · branch `feature/manual-discount` · checklist: `../../_template/code-review.md`
Status per finding: Open / Fixed (`<commit>`) / Won't fix (reason) / Not a bug.
Each new review round goes on top as a new `### … reviewed at <commit>` section.

### zwing-services #3018 — reviewed at `f7743eb4d` (2026-12-23)

Format: `../../_template/code-review-pr.md` (🔴 Critical / 🟠 Major / 🟡 Minor / 🔵 Suggestion). Numbering goes on from the last round.
Checks run:
- unit `manual-discount.spec.ts` 60/60 ✅, also with `TZ=UTC`.
- smoke `console-manual-discount-api.smoke.spec.ts` 10/10 ✅.
- core-billing jest 13 suites / 201 tests ✅ (after `pnpm run build:packages`; see the note below).
- `tsc --noEmit -p apps/console-service/tsconfig.app.json` ✅.
- eslint on the manual-discount files ✅.
- `core-billing/src/services/manual-discount.ts`: eslint shows 7 import-order errors, all pre-existing; this PR changes only line 104.
- GitHub CI: build ✅, CodeQL ✅, deploy ✅.

Diff vs `develop`: 25 files, +2934/−15. The branch is 1 commit behind `develop` (#3130, unrelated).

No 🔴 or 🟠 findings. The earlier round's fixes hold.

| # | Severity · Section | File:Line | Issue | Why it matters | Recommendation | Status |
|---|---|---|---|---|---|---|
| 18 | 🟡 Minor · Code Quality | `apps/console-service/src/services/gstin.ts:8-14`, `tests/gstin.spec.ts` | The develop merge `c4f21cc6f` reordered the imports in two GSTIN files that this PR has nothing to do with. (Corrected 2026-12-23: the first check said develop's copy was lint-clean. It is not: develop's copy gives 6 `import-x/order` errors, the merged copy 2. The point stands: unrelated existing files sit in the diff.) | Unrelated existing files sit in the diff (AGENTS.md: codeowner), and they are not in the PR's "Existing files changed" list. | `git checkout origin/develop -- <both files>`, so the diff vs `develop` is empty for both. Their lint errors belong to develop. | Fixed (uncommitted): restored to develop, no diff; gstin spec passes |
| 19 | 🟡 Minor · Logging | `apps/console-service/src/services/manual-discount.ts:118` | `getCustomerGroupOptions(ctx).catch(() => [])` swallows the CRM error with no log. | If CRM is down or misconfigured, details quietly shows group ids without names, and nobody learns why. The PR checklist "Sufficient logging" is also unticked. | `.catch(err => { this.logger.warn({ err, tenantId: ctx.tenantId }, 'CRM groups unavailable for manual discount details'); return []; })` (the Logger the service already uses, or inject one). | Fixed (uncommitted): `Logger.warn` with discount id, tenant and error; spec asserts it |
| 20 | 🟡 Minor · Types & Validation | `apps/console-service/src/dtos/manual-discount.ts:115-120`, `services/manual-discount.ts:344-345` | `@IsDateString()` also accepts a full ISO datetime (`2026-12-25T20:00:00Z`), and the service then keeps `.slice(0, 10)`. | That datetime is 26 Dec in IST but is stored as 25 Dec: the UTC date is taken, not the IST one used everywhere else. The SPA sends `YYYY-MM-DD` today, so this only bites other clients. | Accept date-only: `@Matches(/^\d{4}-\d{2}-\d{2}$/, { message: '… must be YYYY-MM-DD' })` together with `@IsDateString()`. Add one DTO test. | Fixed (uncommitted): `@Matches(DATE_ONLY)` on both dates; 2 DTO specs |
| 21 | 🔵 Suggestion · Constants | `services/manual-discount.ts:371`, `dtos/manual-discount.ts:30` | `'P'` literal, and a local `MANUAL_DISCOUNT_TYPES = ['A','P']`. | data-schemas already has `ChargeBehaviorEnum { AMOUNT='A', PERCENTAGE='P' }` (`enums/discounts.ts:12`). | `@IsIn([ChargeBehaviorEnum.AMOUNT, ChargeBehaviorEnum.PERCENTAGE])` and `=== ChargeBehaviorEnum.PERCENTAGE`. Optional: the schema type uses `'A' \| 'P'` too. | Open |
| 22 | 🔵 Suggestion · Performance | `services/manual-discount.ts:116-119` | To name a few saved group ids, details pages through **all** CRM groups (500 per call, up to 100 calls). | Opening a CG discount costs N CRM calls on a tenant with many groups. The edit form needs all options anyway; details does not. | Check whether CRM can filter by id. If it can, fetch only the saved ids; if not, keep it and note the cost in a comment. | Open |
| 23 | 🔵 Suggestion · Performance / Database | `packages/data-schemas/src/tenant-repositories/manual-discount.ts:161-168` | The list's allocation subquery runs `GROUP BY md_id` over the whole `md_allocations` table on every list call, before the page filter. | It is fine at today's size (one DB per tenant, few discounts). It grows with stores × discounts, and the list is the most-hit route. | Later: put a `WHERE md_id IN (page ids)` inside the subquery, or use correlated `EXISTS`/`COUNT` subselects. No change needed now. | Open |
| 24 | 🔵 Suggestion · Architecture | `tenant-repositories/manual-discount.ts:240-243` | The repository writes back to `dto.selectCols` (adds `allocateTo`). | Mutating a caller's input in a shared repository is a side effect that is easy to miss when the DTO is reused (logging, retry). | `const selectCols = dto.selectCols?.length && !dto.selectCols.includes('allocateTo') ? [...dto.selectCols, 'allocateTo'] : dto.selectCols;`, then pass `{ ...dto, selectCols }`. | Open |
| 25 | 🔵 Suggestion · Correctness (race) | `services/manual-discount.ts:150,356-367` | `ensureUniqueName` runs before the transaction, and there is no unique index on the name. | Two creates with the same name at the same moment can both pass. The risk is low (manual admin action), and legacy had no check at all. | Accept, or move the check inside the trx after `nextDiscountCode`'s `FOR UPDATE` on the vendor row, which serialises creates per tenant. | Open |
| 26 | 🔵 Suggestion · Readability | `http/controllers/manual-discount.ts:152` | The message counts `dto.ids.length`, although the service returns `updated` and `unchanged`. | "3 discounts activated" when 2 were already active is a bit misleading. | Build the message from `result.updated.length`, and mention unchanged ones if any. | Open |

**Note (not a finding):** `core-billing/test/manual-discount-item-list.test.ts` fails with `TS2339 description` until `pnpm run build:packages` is run, because core-billing reads the built data-schemas. `pnpm run test` builds packages first, so CI is fine.

Previous round, still open: #8 (codeowner tagging), #17 (pre-existing sync, separate ticket).

**PR description (re-checked):** up to date: API table, 4 DB changes, 60 unit + 10 smoke tests, deploy order. Left to do:
- [x] Remove the GSTIN files from the diff (#18): done, uncommitted.
- [ ] Screenshots / logs section is empty.
- [ ] "Sufficient logging" is unticked: can be ticked once #19 is pushed.

### zwing-services #3018 — reviewed at `cebbe20a5` (2026-12-17)

Run: unit `manual-discount.spec.ts` 51/51 ✅ · `tsc -p apps/console-service` ✅ · eslint (changed files) ✅ · smoke: none exists for these routes.
Diff: 20 files, +2491/−123, 10 commits (3 develop merges).

| # | Label | File:line | Finding | Suggestion | Status |
|---|---|---|---|---|---|
| 1 | **Blocker** (confirm with Electron owner) | `services/manual-discount.ts:428-477`, `tenant-repositories/manual-discount.ts:100-125` | Offline POS sync (`repository-gateway.ts:209,215`) pulls a store's discounts only when **both** the allocation row and the discount have `updated_at >= lastPulledAt`. Legacy `save` deleted and re-inserted every allocation (`ManualDiscountController.php:253`), so each edit reached the stores. `syncAllocations` now keeps the unchanged rows without touching their `updated_at`. An edit to value, dates or level that keeps the stores never reaches an offline store, which keeps billing the old discount. | In `syncAllocations`, also bump `updated_at` on the kept rows (or on all rows of the discount) whenever the discount is saved. | Fixed (`7bcee68e2`): `touchByDiscountIds` on every save (kept rows too). Confirm with Electron owner |
| 2 | Should fix | `services/manual-discount.ts:298` | `delete` hard-deletes the allocations. Legacy only soft-deleted the discount and kept them. With the rows gone, neither the allocation sync nor the store-scoped discount sync can tell an offline store the discount is deleted. | Keep the allocations (legacy parity) and bump their `updated_at`. The same bump in `updateStatus` would fix deactivation sync too (see #17). | Fixed (`7bcee68e2`): allocations kept on delete and touched; status change touches them too |
| 3 | Should fix | `transformers/manual-discount/index.ts:16`, `services/manual-discount.ts:355` | `toDateOnly` uses local `getFullYear/getMonth/getDate`. mysql2 uses `timezone: '+05:30'` (`utils/mysql-connection-timezone.ts`), so DATE `2026-12-15` becomes `2026-12-14T18:30Z`. With `TZ=UTC` on the server that is **14 Dec**: checked with `TZ=UTC node`. The API then sends dates one day early, and `validateDates` treats an unchanged saved date as changed, so "Effective date cannot be in the past" blocks edits of running discounts. The test (`spec:393`) builds `new Date(2026, 11, 1)` (local midnight), so it passes in any TZ. Local dev is IST, so it never shows. Gemini comment #6 is about this. | Format with `Intl.DateTimeFormat('en-CA', { timeZone: 'Asia/Kolkata' })`, i.e. the DB connection zone, in one shared helper. Make the test build the Date the way mysql2 does, and run it with `TZ=UTC`. | Fixed (`7bcee68e2`): `helpers/manual-discount-dates.ts` (IST), test passes with `TZ=UTC` |
| 4 | Should fix | `services/manual-discount.ts:402-422` | `validateAllocations` rejects any id not in the current options. A saved store that is now inactive or not mapped to the user makes the whole update fail with "Some stores are not available.". This is the backend half of SPA #2: the SPA drops such ids instead. | Allow ids already saved for this discount (`listByDiscountId`) even when they are not in the options; validate only the added ones. | Fixed (`7bcee68e2`): ids already saved may stay; only added ids are checked (no lookup when none added). Live: adding hidden store 5 → 400, keeping saved → OK |
| 5 | Should fix | `config/report.ts` | 239-line formatting-only change from merge `c02a2b3db`. Unrelated, and it touches an existing config file (AGENTS.md: codeowner). | `git checkout origin/develop -- config/report.ts`. | Not needed any more: no diff vs `origin/develop` after the develop merge |
| 6 | Should fix | `test/smoke/` | New controller with 8 routes but no smoke case. AGENTS.md:132 asks for one for every new route; `reason-api` and `mop-category-api` have one. | Add `manual-discount-api.smoke.spec.ts` (list, details, create, update, status, delete; 403 without permission). | Fixed (`7bcee68e2`): `test/smoke/console-manual-discount-api.smoke.spec.ts` 10/10. **Found a bug:** `POST /update` without `id` → 200 and created a discount with only UPDATE permission (parent `@IsOptional()` on `id` is inherited). Fixed in the DTO; live: 422 |
| 7 | Should fix | PR #3018 conversation | 6 Gemini comments, none answered. | #1 (`vendor_code` vs `vendorCode`): false positive, `KnexCamelCaseMappers.postProcessResponse` camelizes (`core/helpers.ts:77`). #2 (`deleteWhere` with an array): false positive, it uses `whereIn` for arrays (`core/repositories/database.ts:508-513`). #3/#4: not needed after that. #5: test already covers it. #6: valid, see #3. Reply and resolve. | Fixed (2026-12-21): 5 Gemini threads answered (false positives: camelize mappers, `deleteWhere` → `whereIn`) and resolved. New code-quality thread (extra ctor arg in `core-billing/test/manual-discount-item-list.test.ts`) fixed in `67287398b`, answered and resolved |
| 8 | Question | `md-allocations.ts`, `tenant-repositories/manual-discount.ts`, `tenant-schemas/manual-discount.ts`, `libs/common/src/enums/permission.ts`, `module.ts`, index files | Existing files modified. AGENTS.md asks for codeowner sign-off first. | Tag the codeowners in the PR. All of it is additive except `getManualDiscountList` and `ManualDiscountDocument`. | Open |
| 9 | Question | `services/manual-discount.ts:38,517-551` | CRM groups: only page 1 of 500 (legacy parity). A tenant with more than 500 POS-taggable groups can't pick the rest, and validation rejects them. `getDetails` for CG also throws when CRM is down, although the comment at :113 promises a fallback to ids. | Loop the pages (or go up to `total`). In `getDetails`, catch the CRM error and return the ids without names. | Fixed (`7bcee68e2`): pages read until one is short (max 100); `getDetails` falls back to ids when CRM fails |
| 10 | Nit | `tenant-repositories/manual-discount.ts:268` | `nameExists(vId, …)` ignores `vId`, yet the doc says "of the vendor". The list and `findActiveRecordsByIds`/`updateManyByIds` do filter `v_id`. | Pick one (the earlier decision: one DB per tenant, no `v_id` needed) and drop the unused parameter. | Fixed (`7bcee68e2`): `nameExists` filters `v_id` |
| 11 | Nit | `md-allocations.ts:54` | Stray JSDoc "Allocations of one manual discount." sits above `discountIdsWithAllocations`, which has its own. | Move it to `listByDiscountId`. | Fixed (`7bcee68e2`) |
| 12 | Nit | `services/manual-discount.ts:181,198,298,449,457,473` | `as never` on every `updateWhere`/`create`/`deleteWhere`/`bulkInsert` switches off type checks. The schema mixes `updateAt` (old typo), `updatedAt` and `updated_by`. | Type the values as `Partial<ManualDiscountDocument>`; add `updatedBy` in camelCase (wrapIdentifier maps it). | Won't fix now: the shared schema types don't match the writes (string dates, null assortment); typing them means changing `ManualDiscountDocument` used by POS/Electron |
| 13 | Nit | `dtos/manual-discount.ts:120-163` | `SaveManualDiscountDto` and `CreateManualDiscountDto` repeat the same 6 decorators for `allocationIds`. `MANUAL_DISCOUNT_ALLOCATE_TO` duplicates `ManualDiscountAllocateTo` from data-schemas. `toDateOnly` exists twice. | Share them. | Fixed (`7bcee68e2`): `@AllocationIds()` decorator, type from data-schemas, one `toDateOnly` |
| 14 | Nit | `services/manual-discount.ts:242` | `allocated.has(row.id)`, while everywhere else uses `Number(row.id)`. | `allocated.has(Number(row.id))`. | Fixed (`7bcee68e2`) |
| 15 | Nit | `services/manual-discount.ts:130,179` | `ensureExists` runs outside the transaction, and `updateWhere({ id })` has no `deleted_at IS NULL`. A delete that happens at the same time still lets the edit "succeed" on a deleted row. | Re-check inside the transaction, or add `deleted_at` to the where. | Fixed (`7bcee68e2`): update `where deleted_at IS NULL`, 0 rows → 404 |
| 16 | Nit | `services/manual-discount.ts:617` | 'No Record Found' vs 'No record found for id(s): …' at :602. | Same casing. | Fixed (`7bcee68e2`) |
| 17 | Pre-existing | `tenant-repositories/manual-discount.ts:100-125`, `md-allocations.ts` sync | Store-scoped sync ANDs the two `updated_at`s, so a status change never reached offline stores, in legacy either. The allocation sync uses `>` while the discount sync uses `>=`. | Separate ticket (existing file, codeowner); #1/#2 work around it on our side. | Open |

Migrations and seeder: OK. `20261215…decimal_discount_factor` keeps `NULL` (legacy: `integer()->nullable()`). `20261216…updated_by` is idempotent. The seeder follows the Exchange Rate pattern (menu stays on `manualdiscount.manage`; grants copied from legacy codes). Butler still has to run both migrations and the seeder.

### PR description (#3018)

- [ ] API list is stale: `DELETE :id` is now `POST delete {ids}`; add `POST update-status {ids,status}` (bulk, max 200).
- [ ] "No table schema changes" is wrong: there are the `discount_factor` DECIMAL(10,2) and `updated_by` migrations.
- [ ] Tests: 27 → 51.
- [ ] Missing behaviours: unique name, no past effective date (unless unchanged), min bill ≥ 0.01, optional allocation on update, updatedAt/updatedBy in the list.
- [ ] Screenshots/logs empty; preview and staging checks unticked.
- [ ] The reviewer note about the `discount_factor` type is answered by the migration: say so.

### Fix verification — 2026-12-18 (`7bcee68e2`; re-run 2026-12-21 after develop merge `c4f21cc6f`: unit 60/60, smoke 18/18, tsc ✅)

Unit `manual-discount.spec.ts` 60/60 (also with `TZ=UTC`) · smoke `console-manual-discount-api.smoke.spec.ts` 10/10 · `tsc` console-service + data-schemas ✅ · eslint changed files ✅ (smoke: `IntentConfig` side-effect rule, same as carry-bags).
Live on local :5001 with test discount 115 (created, edited, deactivated, deleted): update without id → 422 and nothing created; add hidden store → 400; keep saved → 200; details after delete → 404.
