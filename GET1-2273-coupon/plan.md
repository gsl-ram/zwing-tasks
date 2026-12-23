# Plan (status: DRAFT, awaiting approval)

Scope: PARTNER coupon groups. List, create, view, edit, status toggle, delete. Legacy-style full pages.
Tickets: see tickets.md (B1–B6, F1–F4).

## Backend (zwing-services, console-service)
Pattern copied from manual discount: controller → service → repository, `RestController`, `@Validate(Dto)`, transformer.

- data-schemas: add schemas and repositories for `cp_category` and `cp_config_preset` (missing); repositories for cp_group,
  cp_coupons, cp_grp_assortment_mapping, cp_redemption_cluster (schemas exist).
- Endpoints (`/coupons`):
  | Method | Path | Legacy equivalent |
  |---|---|---|
  | GET | `/coupons` (paged, search, sort) | `coupons/list` |
  | GET | `/coupons/:id` | `getGroupDetails/{id}` (assortment/cluster lists returned as arrays instead of GROUP_CONCAT) |
  | POST | `/coupons` | `createGroup` |
  | PUT | `/coupons/:id` | new (edit) |
  | PATCH | `/coupons/:id/status` | `change-status` (group + its cp_coupons) |
  | DELETE | `/coupons/:id` | new: soft delete, 422 if redeemed (cp_transaction_logs) |
  | GET | `/coupons/categories` | `get-category-list` (no v_id filter, parity) |
  | GET | `/coupons/assortments` | `getAssortmentList` (CP_BUY + CP_GET) |
  | GET | `/coupons/clusters` | `getClusterList` |
- Create: whole flow in one transaction (category find-or-create, group, mappings, 1 cp_coupons row).
  cp_code = 'C' + '7' + vendor.vendor_code + base62(yy, mm, dd) + 5-digit counter (resets daily; read from the last cp_code of the vendor at offset 5, assuming a 3-char vendor code, like legacy). Generate it inside the transaction with a row lock to avoid duplicates; coupons_sequence = last + 1. discount_factor = 0.
  Duplicate ref_cp_code per v_id → 422 "Reference Coupons Code Already Exist!".
- Edit: in one transaction, update the group, replace buy/get assortment and cluster mappings, update ref_cp_code on cp_coupons
  (duplicate check excludes itself).
- Permissions: seeder `coupon.manage` / `.view` / `.create` / `.update` / `.status` + menu-URL migration (like manual discount).
  Additive files only.

## Frontend (zwing-console-spa)
- Routes `/customer-benefits/coupon/list`, `/add`, `/:id/edit`, `/:id` (view).
- `views/Coupon/ListView.vue`: AgGridWrapper, the legacy columns from the screenshot, status toggle with a confirm, "Create New Group".
- `views/Coupon/FormView.vue` (create + edit): name*, ref code*, category* (select or add new), description*,
  buy assortment, get assortment, redemption clusters (multi-selects). DiscardDialog on leave.
- `views/Coupon/DetailsView.vue`: read-only, Edit button.
- Pinia store `coupon.js`, `permissions/coupon.js`, all calls through `runNodeV2Request`.

## Differences from legacy
Edit is new; transaction fix; ref code required in the backend; detail API returns arrays.

## Tests
- services: spec in `apps/console-service/tests/coupon.spec.ts`: create (dup ref code, new category, mappings, cp_code),
  edit, status, list scoping, rollback on failure.
- spa: vitest for utils/payload builder and the form validation.

## Edit rules (confirmed 2026-12-15)
- Reference code locked. Assortments and clusters can change after a redemption.

## Round 2 — Himanshu's review of #806 (2026-12-23) — approved and done (uncommitted), except D (API, later) and Manual Discount adoption
Review: https://github.com/Ginesys-One/zwing-console-spa/pull/806#pullrequestreview-6477866943 (+ r5031476430 on pages).
Work only in `zwing-console-coupon` / `zwing-services-coupon`, branch `feature/coupon`. `feature/manual-discount` is not touched.
Reference: Tax Recalculation (`views/TaxRecalculation/*`, `router/settings/taxRecalculation.js`) for routes/pages, Cash Points (`CashPointSummary.vue`, `ManageCashPoint.vue`) for Summary + Manage.

### A. Pages instead of side panels (SPA)
- Routes in `router/customer-benefits.js` (`COUPON_ROUTE`): `list`, `new`, `:id(\d+)/summary`, `:id(\d+)/edit`, each with `permissionKeys` and a breadcrumb (… / Coupon Groups / New | Summary | Edit). The menu migration's `routes` list already names `-create`, `-details`, `-edit`; route names will match it (`customer-benefits-coupon-create`, `-details`, `-edit`), so no new migration.
- `views/Coupon/CouponGroupSummary.vue`: `InventoryHeader` (back to list; Edit for Partner groups with update permission), Coupon Information + Applicability with `HeaderField`, chips as today; chips open the assortment-products and cluster-stores panels over the page.
- `views/Coupon/ManageCouponGroup.vue` (create + edit by route): today's form fields, footer Save/Update + Discard, unsaved-changes guard on leaving (`useUnsavedChangesGuard`), the update confirmation dialog (done today, uncommitted), field checks on blur (name, reference code, category, description) plus the full check on save.
- List: row click / name link → summary route; "New Coupon Group" button → new route; Edit action → edit route. `FormSidebar.vue` and `DetailsSidebar.vue` go.
- Coupon Type field removed from the form (done today, uncommitted).

### B. Shared code
- `composables/useRowConfirmActions.js` (dialog config, status change, delete, row click) for the coupon list. Status change reloads in place (`refreshServerSide({ purge: false })`). Manual Discount can adopt it later (see question 1).
- Cluster stores panel: move to `components/Cluster/ClusterStoresSidebar.vue` (open(cluster), loads through `useClusterStore().getClusterStores`, shows an error state after a failed load / 403), used by Coupons and by the Cluster list (`views/Settings/Cluster/ListView.vue`); `Coupon/ClusterStoresSidebar.vue` and `couponStore.getClusterStores` go (see question 3).
- One `MappedRowChip` component for the four chip copies.
- `getCouponGroupList` via `fetchNodeGridList`.
- `useSidebarDiscard` is no longer needed once the form is a page (the page uses the unsaved-changes guard).

### C. List and UI points
- Empty state: "No coupon groups found" / "There are no coupon groups, or none match your search."
- Pin Coupon Code left; Assortment and Redemption Cluster(s) columns with `NamesListCell` (+N) and a `maxWidth`.
- Button "New Coupon Group".
- Locked reference code looks locked (grey background, like Edit Batch).
- Empty multiselects: same height as other inputs, placeholder centred.
- Summary label "Reference Coupon Code" (no "(can be used to redeem)").
- `AssortmentProductsSidebar` grid test id from `sidebarDataTestId`.
- One exported Customer Benefits breadcrumb item (customer-benefits.js + gift-voucher.js).
- Constants (`ACTION`, `ACTION_LABEL`, `ROW_CLICK_IGNORED_COLUMNS`, cluster panel messages) in `constants/coupon.js`.
- AGENTS.md change out of this PR (revert it here; separate PR if wanted).

### D. Saves must not overwrite mappings (question 4; needs #3056) — done 2026-12-23, not committed
- Services: update DTO lists optional; a list not sent is kept (no `[]` default on update); create keeps `[]` = all.
- SPA: send only the lists that changed vs the loaded values (like `omitUnchangedAllocation`).

### E. PR #806 description
- Known limitations / checklist / deploy steps: cluster stores now use the normal base URL (`f1c9c8bef`); remove the #2913 preview text.

### Tests
- New specs for the summary page, manage page (create, edit, confirm, cancel, blur checks, unsaved guard), composable, shared cluster panel (also the Cluster list), chip; update the list spec; services spec for "list not sent = kept".
- Browser run on 5174 in a separate Chrome (own profile/port), never the 5173 tab.
