# Plan (status: DRAFT, awaiting approval)

Scope: PARTNER coupon groups. List, create, view, edit, status toggle. Legacy-style full pages.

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
  | GET | `/coupons/categories` | `get-category-list` (no v_id filter, parity) |
  | GET | `/coupons/assortments` | `getAssortmentList` (CP_BUY + CP_GET) |
  | GET | `/coupons/clusters` | `getClusterList` |
- Create: whole flow in one transaction (category find-or-create, group, mappings, 1 cp_coupons row).
  cp_code uses a port of `voucher_code_generate(grp, v_id, 'CP')`; coupons_sequence = last + 1. discount_factor = 0.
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

## Open questions (edit)
1. Can ref coupon code be changed in edit? (it is the redeem code; changing it after distribution breaks old codes)
2. Can category / assortments / clusters be edited once the coupon has been redeemed (cp_transaction_logs)?
