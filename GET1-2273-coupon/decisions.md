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
