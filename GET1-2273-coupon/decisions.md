# Decisions

## 2026-12-15 — Scope: PARTNER type only
Why: legacy only lets you pick PARTNER; OPEN/PERSONALISED are hidden.
Alternatives rejected: PARTNER+OPEN, all three types (needs discount/validity/preset UI and an allocation flow).

## 2026-12-15 — Actions: list, create, view, single status toggle + **Edit** (new)
Why: user asked for edit. No bulk status and no delete.

## 2026-12-15 — UI: legacy-style full pages (not manual-discount sidebars)
Why: user choice. List, create/edit and view are separate routes.

## 2026-12-15 — Legacy bugs
- Category list without a v_id filter and change-status without a v_id check: keep as is (user: not required).
- Category create and preset create move **inside** the DB transaction (fix).
- Ref coupon code is required (legacy frontend already blocks empty); also enforce it in the backend DTO.

## 2026-12-15 — Edit and delete rules, final scope
- Reference coupon code is locked in edit.
- Assortments and clusters can change even after a redemption (applies to future bills).
- Edit and Delete are in scope. Export, redemption history and expiry date are out (not in legacy).
- Assumed: delete is a soft delete, blocked if the coupon has been redeemed (cp_transaction_logs). Confirm with the user.

## 2026-12-16 — Implementation decisions
- **Permission prefix `coupon-group.*`** (manage/view/create/update/status/delete), not `coupon.*`: the legacy console
  already owns `coupon.edit` and `coupon.status`; the seeder would otherwise rewrite those resources.
  Grants copied: coupons.groupList → manage+view, coupons.view → view, coupons.add → create,
  coupon.edit → update+delete (delete is new, given to editors), coupon.status → status.
- **cp_config_preset schema not added**: partner groups never use a preset (legacy sends none); config_preset_id = 0.
- **New repository `CouponGroupConsoleRepository`** instead of changing CpGroupDbRepository and friends (POS uses them;
  AGENTS.md: no edits to existing code without a codeowner).
- **List shows every coupon type** (legacy parity); edit is refused for non-PARTNER groups (API and UI).
- **Delete** also sets the group and coupon status to INACTIVE: POS `getCouponDetailsByCode` ignores deleted_at, so
  the status is what stops redemption.
- **Reference code uniqueness** counts deleted coupons too (legacy parity; POS lookup by code would otherwise hit the old row).
- Partner defaults saved as in legacy (FIXED_DATE/FIXED_DATE, buy cond Y/UNIT, discount A/0, ALL_UNIT); empty
  strings for enum/timestamp columns became NULL (dev DB runs STRICT_TRANS_TABLES).
- Assortment/cluster/category lists exclude deleted rows (`pro_promo_assortment.deleted_at` comes from
  zwing-services migration 20260428170109; the local stag_zwing_new DB does not have it yet).

## 2026-12-21 — Audit columns and pinned status in the list
- Decision: the coupon list ends with `getAuditColumns({ hasDateFilter: true })` (Created At/By, Updated At/By); the
  list API returns `updatedAt` and `updatedBy` (name via vendor_auth), searchable by Updated By. Status column pinned right.
- Why: user rule for all migrated lists (also added to zwing-console-spa AGENTS.md, Grids section).
- Create still leaves `updated_by` empty, as legacy does; Updated By fills after an edit/status change/delete.

## 2026-12-21 — Create/edit and details move to sidebars
- Decision: replaces the 2026-12-15 "legacy-style full pages". List page only; row click opens `components/Coupon/DetailsSidebar.vue`,
  Create/Edit open `components/Coupon/FormSidebar.vue` (MD pattern). Create/details/edit routes and FormView/DetailsView removed.
- Why: the form has 7 fields and details 10 values; full pages were mostly empty. Same UX as Manual Discount.
- The menu migration still lists the old route names; harmless (SideBar uses routes[0] and includes()), and the file
  already ran on stag, so it is left unchanged.
- Bulk activate/deactivate/delete: not done (user, 2026-12-21).
- Status change now reloads the list so Updated At/By refresh.

## 2026-12-21 — Description uses InventoryDescriptionField
- Multiline, with the character count (user suggestion, as in HSN Master). Limit 500 (the component default); legacy had
  none and the column is TEXT, so a longer saved description still loads and must be shortened before a save
  (validateCouponForm). The API keeps its 65535 limit.
