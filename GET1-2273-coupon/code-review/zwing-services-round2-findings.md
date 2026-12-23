# Code Review Findings — zwing-services PR #3056 (round 2)

- PR: https://github.com/Ginesys-One/zwing-services/pull/3056 (`feature/coupon` → `feature/manual-discount`)
- Reviewed commit: `2bca7259d` (2026-12-23), 22 files, +2820
- Checklist: `_template/code-review-pr.md`
- Fixes (2026-12-23, not committed): unit 42/42 (coupon-group, coupon-assortment-products, new coupon-code), smoke 10/10, `tsc` app + test clean, eslint/prettier clean, list query run on staging vendor 105 (read only).
- Checks run on this commit: unit specs 32/32, smoke spec 10/10, `tsc --noEmit -p apps/console-service/tsconfig.app.json` clean.

| # | Severity | Area | Finding | Status |
|---|---|---|---|---|
| 1 | 🟠 Major | Architecture | Business rules live in the repository | Fixed (`ac4e37ffc`): repo returns data (`lockVendorCode`, `findLastCouponCode`, `findLastCouponSequence`, `findActiveCategoryIdByName`, `insertCategory`); code format in `helpers/coupon-code.ts` + `constants/coupon.ts`, find-or-create in the service; `tests/coupon-code.spec.ts` added |
| 2 | 🟡 Minor | Correctness | `updateStatus` / `delete` can write to a group deleted meanwhile | Fixed (`ac4e37ffc`): repo `updateLiveGroup` (v_id + `deleted_at IS NULL`), 404 on 0 rows for update/status/delete; delete writes the group before its coupons; 2 specs added |
| 3 | 🟡 Minor | Database | List name columns can be cut off by `group_concat_max_len` | Fixed (`ac4e37ffc`): `/*+ SET_VAR(group_concat_max_len = 401000) */` on the list statement; checked on staging MySQL 8.0.46-azure (hint reaches the derived tables) |
| 4 | 🟡 Minor | Types | `as never` casts turn off type checks on every write | Fixed (`ac4e37ffc`): typed `insertGroup(CouponGroupInsert)`, `insertCoupon(CouponInsert)`, `updateLiveGroup(Partial<CpGroupDocument>)`; no `as never` left in the service |
| 5 | 🔵 Suggestion | Performance | List still builds the buy-assortment names, which the SPA no longer shows | Fixed (`ac4e37ffc`): `buy_asrt` join, list column, type field and transformer key removed (details still returns `buyAssortments`) |

---

## Architecture

### 🟠 Major — 1. Business rules live in the repository

**File:** packages/data-schemas/src/tenant-repositories/coupon-group-console.ts

**Line:** 228 (`findOrCreateCategory`), 460 (`nextCouponCode`), 500 (`nextCouponSequence`)

**Issue:**
- `nextCouponCode` builds the coupon code format: `C` + application digit + vendor code + base-62 date + 5-digit sequence, using `CODE_CHARACTERS`, `CODE_APPLICATION` and `CODE_SEQUENCE_LENGTH`. It also parses the last sequence and adds 1.
- `nextCouponSequence` holds the "last + 1, start at 1" rule.
- `findOrCreateCategory` decides between reuse and create, and sets the defaults of a new category (`cpCatDiscription: 'New Category'`, ACTIVE).

**Why it matters:**
The checklist says repositories hold only query building. Here the code format and defaults sit in `packages/data-schemas`, so a change to the format means a change to the shared package. These rules also cannot be unit-tested without a Knex mock: the service spec mocks `nextCouponCode` as a whole, so the format itself has no test.

**Recommendation:**
Make the repository return data only, and move the rules to `CouponGroupService` (or a small `coupon-code` helper in console-service):
- `lockVendorCode(vId, trx)`: the `SELECT … FOR UPDATE` on the vendor, returning `vendorCode`.
- `findLastCouponCode(vId, prefix, length, trx)`.
- `findLastCouponSequence(vId, trx)`.
- `findActiveCategoryByName(vId, name, trx)` and `insertCategory(values, trx)`.

The service then builds the prefix and code and decides find-or-create. Add a unit test for the code format (for example `C7961PCJ00001`, and day/month 10+ giving letters).

---

## Correctness

### 🟡 Minor — 2. `updateStatus` / `delete` can write to a group deleted meanwhile

**File:** apps/console-service/src/services/coupon-group.ts

**Line:** 274–281 (`updateStatus`), 319–324 (`delete`)

**Issue:**
- `update()` guards its write with `{ cpGrpId, deletedAt: null }` and returns 404 when no row changes.
- `updateStatus` and `delete` check with `ensureExists` (no row lock) and then update with only `{ cpGrpId }`.

**Why it matters:**
From the code: two deletes of the same group at the same time both pass `ensureExists`. The second one then overwrites `deleted_at` / `deleted_by` with its own values. A status change that commits right after a delete also flips the status of a deleted group and returns 200. Neither case corrupts the coupons, because `updateCoupons` filters `deleted_at IS NULL`. But the audit columns end up wrong, and the behaviour does not match `update()`.

**Recommendation:**
Use the same guard as `update()`: add `deletedAt: null` to both `updateWhere` conditions, and throw `NotFoundException(COUPON_MESSAGES.NOT_FOUND)` when 0 rows change. Add one spec for each, like the existing update 404 spec.

---

## Database

### 🟡 Minor — 3. List name columns can be cut off by `group_concat_max_len`

**File:** packages/data-schemas/src/tenant-repositories/coupon-group-console.ts

**Line:** 543, 561

**Issue:**
The `buyAssortments`, `getAssortments` and `clusters` columns of the list come from `GROUP_CONCAT(... SEPARATOR ', ')`. MySQL cuts the result at `group_concat_max_len`, which is 1024 bytes by default. This repo does not raise it. The DTO allows up to 500 mappings per list.

**Why it matters:**
With names of about 30 characters, a group with roughly 30 or more assortments or clusters shows a cut-off name list in the grid, with no sign that it is cut. Search and sort on those columns also run on the cut-off text. The details sidebar is fine, because it reads the rows themselves.

**Recommendation:**
Pick one:
- (a) Accept it and say in the PR that the list shows a capped preview.
- (b) Return a count plus the first N names, for example `SUBSTRING_INDEX(GROUP_CONCAT(...), ', ', 5)` and `COUNT(*)`, and show "+N more" in the SPA.

Other repositories (`payments.ts:744`, `vendor-auth.ts:360`) use the same pattern without handling this, so (a) is consistent with the codebase.

---

## Types & Validation

### 🟡 Minor — 4. `as never` casts turn off type checks on every write

**File:** apps/console-service/src/services/coupon-group.ts

**Line:** 182, 204, 240, 245, 275, 280, 321, 322

**Issue:**
Every `create`, `insertCoupon` and `updateWhere` payload is cast `as never`.

**Why it matters:**
`never` can be assigned to anything, so TypeScript no longer checks these payloads. A misspelt column (for example `cpGrpDiscription`) or a wrong enum would compile, and the write would only fail at run time, or save nothing if Knex drops the key. These are the main write paths of the module.

**Recommendation:**
Type the payloads instead of casting them:
- `create`: build the payload as `Omit<CpGroupDocument, 'cpGrpId'>` (or the repository's `InsertOptions<CpGroupDocument>`).
- `insertCoupon`: it already takes `Omit<CouponDocument, 'cpId'>`. Drop the cast, and fix any field type that the cast is hiding.
- `updateWhere`: use `Partial<CpGroupDocument>` for the values. If `deletedAt: null` does not fit `ModelKeys<T>`, add a `findLiveGroup`-style repository method `updateLiveGroup(id, values, trx)` that does `.whereNull('deleted_at')`. This also covers finding 2.

---

## Suggestions

### 🔵 Suggestion — 5. List still builds the buy-assortment names, which the SPA no longer shows

**File:** packages/data-schemas/src/tenant-repositories/coupon-group-console.ts

**Line:** 95–101 (`buy_asrt` join), 128 (`buyAssortments` column)

**Issue:**
The SPA list dropped the "Buy Assortment" column (decided 2026-12-22). The list query still joins a `GROUP_CONCAT` subquery for `CP_BUY` on every page load.

**Why it matters:**
It adds one grouped subquery per request for a value that no screen reads.

**Recommendation:**
Remove the `buy_asrt` join and the `buyAssortments` column/transformer key, or keep it on purpose and note that in the PR. The details endpoint still returns `buyAssortments` for the sidebar, so nothing else changes.

---

## PR level

- **Description:** deploy order, the migration and seeder steps, the re-login note and the stale route names in the menu migration are all covered. Nothing is missing.
- **Comments:** only gemini-code-assist and github-actions. The Gemini points were answered on 2026-12-22. No human review yet.
- **Files:** no unrelated changes. The 9 shared-file one-liners are listed for codeowner sign-off.
- **Migration/seeder:** `database/schema/tenant/20261216120000_update_coupon_menu_url2.sql` and `database/seeders/tenant/20261216120000_coupon-group-permissions.js`. Both are additive and match the manual-discount seeder pattern (`vendor_permissions.status '0'`, resource `status '1'`).
