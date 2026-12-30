# Code Review Findings

Coupon module, `feature/coupon`, checked against `_template/code-review-pr.md` on 2026-12-28.

- zwing-services #3056: HEAD `62f344fe1`, diff `origin/feature/manual-discount...HEAD` (25 files).
- zwing-console-spa #806: HEAD `318a57c55`, diff `origin/feature/manual-discount...HEAD` (25 files).

There are no Critical or Major findings. All findings below were checked in the code.

## Checklist summary

| # | Section | Services | SPA |
|---|---|---|---|
| 1 | Correctness | Partly (S1) | Partly (C1) |
| 2 | Performance | Follows | Follows |
| 3 | Database | Follows | N/A |
| 4 | Architecture | Follows | Follows |
| 5 | Security | Follows | Follows |
| 6 | Code Quality | Partly (S2) | Partly (C3) |
| 7 | Constants & Configuration | Follows | Follows |
| 8 | Types & Validation | Partly (S3, S4) | Follows (TS items N/A) |
| 9 | Async & Error Handling | Follows | Follows |
| 10 | Resource Management | Follows | Follows |
| 11 | Logging | Follows | Follows |
| 12 | Dependencies | Partly (S2) | Follows |
| 13 | Readability & Maintainability | Follows | Partly (C2) |

Notes on the sections that follow the checklist:

- **Services**
  - All 4 write transactions (create, update, status, delete) commit or roll back on every path. `beginTransaction` sits outside the `try`.
  - Raw SQL uses only constants or bound parameters.
  - There is no N+1. Details load with `Promise.all`.
  - The controller → service → repository split matches Manual Discount.
- **SPA**
  - Every HTML path escapes its text: the code link, the Type cell and the update dialog.
  - Every API call has a try/catch.
  - Late answers are ignored by request-id guards.
  - Existing components are reused, and no new libraries were added.

---

## Correctness

### 🟡 Minor (S1)

**File:** zwing-services `packages/data-schemas/src/tenant-repositories/coupon-group-console.ts`

**Line:** 132-139

**Issue:**
In the list, `createdBy` and `updatedBy` are built with `CONCAT_WS(' ', first_name, last_name)`. `CONCAT_WS` skips NULLs and returns `''` when every argument is NULL. Create leaves `updated_by` NULL. So a group that was never edited, or whose user is gone, comes back as `updatedBy: ''`.

**Why it matters:**
- The declared type is `string | null`, and `''` breaks it.
- The details endpoint returns `null` for the same group (`services/coupon-group.ts` `getAuditUserNames`).
- `cluster.ts:239-240` already guards against this with `NULLIF`.

**Recommendation:**
Wrap both expressions in `NULLIF(CONCAT_WS(...), '')`, as `cluster.ts` does.

---

### 🟡 Minor (C1)

**File:** zwing-console-spa `src/views/Coupon/ListView.vue` (Assortment and Redemption Cluster(s) columns)

**Line:** 134-144, 180-181

**Issue:**
The list API joins names with `GROUP_CONCAT(... SEPARATOR ', ')` (`coupon-group-console.ts:558,576`). `NamesListCell.vue:61` then splits them on `/,\s*/`. Assortment and cluster names may contain commas. So an assortment named "Shirts, Tops" shows as "Shirts" plus "+1 Tops".

**Why it matters:**
The "+N" count and the tooltip show the wrong number of mappings.

**Recommendation:**
Pick one:
- Return the names as an array from the API (or join them with a separator a name cannot contain), and let `NamesListCell` accept an array.
- Accept the limitation and document it. `UserList` has the same contract.

---

### 🔵 Suggestion (S5)

**File:** zwing-services `apps/console-service/src/services/coupon-group.ts`

**Line:** 257 (`update` → `resolveCategory`)

**Issue:**
`create` locks the vendor row before it resolves a typed category name. `update` does not. Two saves at the same moment that type the same new category name can both insert it.

**Why it matters:**
The category dropdown would show a duplicate entry. This needs truly simultaneous saves with the same new name, so it is rare.

**Recommendation:**
In `update`, call `lockVendorCode` first, but only when `categoryName` is sent without a `categoryId`.

---

### 🔵 Suggestion (C4)

**File:** zwing-console-spa `src/views/Coupon/ManageCouponGroup.vue`

**Line:** 445-454

**Issue:**
When the saved category is not among the options, the form adds it back so it still shows. The options list holds only active, non-deleted categories, so this happens only for an inactive or deleted category. The comment says "another vendor", which is not what happens. Update always sends `categoryId`, and the API rejects an inactive category with "Invalid coupon category.". Nothing on screen marks it.

**Why it matters:**
The user only finds out on Update. Neither console can deactivate a category today, so reaching this case needs a direct DB change.

**Recommendation:**
- Either label the option "(no longer available)", as is done for assortments and clusters, or send `categoryId` only when it changed.
- In both cases, fix the comment.

---

## Code Quality

### 🟡 Minor (S2)

**File:** zwing-services `apps/console-service/src/services/coupon-assortment-products.ts`

**Line:** 52-85

**Issue:**
This block is a line-for-line copy of `services/audit/audit-plan.ts:148-181`: the settings lookup, the empty check and the `fetchByAssortment` options. Only the id list and the error text differ.

**Why it matters:**
This is the shared product query. A fix to one copy, such as the known exclude/price-rule gap, would miss the other.

**Recommendation:**
Add one shared method, for example on `AssortmentsService`, and call it from the coupon service. Moving audit-plan over to it changes an existing file, so do that with codeowner sign-off. Until then, note the copy in the PR.

---

### 🟡 Minor (C3)

**File:** zwing-console-spa `src/utility/couponUtils.js`

**Line:** 109-113

**Issue:**
Nothing in `src/` uses `formatNameList`. Only `tests/utility/couponUtils.spec.js` does. It was left over when the details sidebar was removed.

**Why it matters:**
It is dead code, and the spec makes it look used.

**Recommendation:**
Remove the function and its spec cases.

---

### 🟡 Minor (C2), readability

**File:** zwing-console-spa `src/views/Coupon/ManageCouponGroup.vue`

**Line:** 35-39

**Issue:**
The comment says an old group's purchase assortment "is sent back unchanged". Since the 2026-12-23 decision, `buildCouponPayload` leaves out any list that equals the loaded one. The form never changes `buyAssortmentIds`, so update never sends them, and the API keeps them.

**Why it matters:**
A reader may "fix" the payload to always send the list. That would bring back the concurrent-overwrite problem.

**Recommendation:**
Reword the comment to: "it is not sent on update, so the API keeps it."

---

## Types & Validation

### 🟡 Minor (S3)

**File:** zwing-services `packages/data-schemas/src/tenant-repositories/coupon-group-console.ts`

**Line:** 530-531, 550

**Issue:**
`private db<R extends object = any>(table)` casts the connection with `as unknown as Knex`. It has 24 call sites, and most give no type argument, so their rows are `any` and their declared return types go unchecked. Line 550 repeats the same cast.

**Why it matters:**
The checklist says to limit `any` and `unknown`. As it stands, a wrong column alias is not caught at compile time.

**Recommendation:**
- Drop the `= any` default and pass the row type at each call (`this.db<CouponAssortmentRow>(...)`).
- Call the connection without the cast, as `manual-discount.ts:325,350` does.

---

### 🟡 Minor (S4)

**File:** zwing-services `apps/console-service/src/services/coupon-group.ts`:164, `packages/data-schemas/src/tenant-repositories/coupon-group-console.ts`:487

**Issue:**
Some return types are declared inline in method signatures: `Promise<{ id: number; couponCode: string }>` and `Promise<{ vendorCode: string | null } | undefined>`. The checklist asks to avoid this.

**Why it matters:**
These shapes are contracts. The create result is used by the controller and the specs.

**Recommendation:**
Name them, for example `CouponGroupCreateResult` and `VendorCodeRow` in `types/coupon-group.ts`. The DTO transforms use the inline `({ value }: { value: unknown })` form, but that is the repo convention (manual-discount, carry-bags, udf), so leave it.

---

## Suggestions

### 🔵 Suggestion (S6)

**File:** zwing-services `apps/console-service/src/services/coupon-group.ts`

**Line:** 54-99

**Issue:**
`COUPON_MESSAGES` and 5 types live in the service file, and the transformer imports `CouponGroupDetails` from it. Manual Discount does the same, so this is consistent with the repo, but the checklist asks for types and constants in their own files.

**Recommendation:**
Optional:
- Move `COUPON_MESSAGES` to `constants/coupon.ts`, as `CARRY_BAG_MESSAGES` is in its own constants file.
- Move `CouponGroupDetails` to `types/`.

---

## Already known (not counted)

- The preview URL in the SPA `.github/workflows/stage-preview-deployment.yaml` is temporary (pr-3056) and must be reverted before merge.
- No earlier finding has come back (services #1-14, SPA #4-16).
