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
