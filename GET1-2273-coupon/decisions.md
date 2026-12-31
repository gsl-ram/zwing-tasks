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

## 2026-12-21 — Assortment chips open the product list
- Form (buy/get multiselect chips, valueTemplate) and details (badges) open the shared
  `components/StockAudit/AssortmentProductsSidebar.vue`, now with `storeName`/`action` props (Stock Audit defaults unchanged).
- New API `POST /console/coupon/assortment-products` (`coupon-group.view`), `CouponAssortmentProductsService`: same product
  query as `/console/audit-plan/products` (getAggregatedAssortmentRows + skuFlatRepo.fetchByAssortment), but only for
  coupon assortments (CP_BUY/CP_GET, not deleted; else 404).
- Why not the audit API: it needs AUDIT_PLAN_VIEW_PRODUCTS, which coupon users may not have.
- Known: price rules of an assortment are not applied to the product list (shared query), same as Stock Audit.

## 2026-12-21 — Cluster chips now, store list later
- Details show clusters as plain chips (no click). The cluster → stores sidebar waits until the cluster module
  (zwing-services PR #2913, `GET /console/cluster/store-list/:id`) is deployed.
- Rejected for now: hardcoding the PR-2913 preview URL (needs `cluster.view`, breaks when the preview goes away,
  auth/CORS unknown). Noted for the PR-2913 author: its store-list query has no v_id filter.
- Option kept: a coupon-own `GET /console/coupon/cluster-stores/:id` (coupon-group.view, vendor check).

## 2026-12-21 — No "Assortment for Purchase" in the coupon form
- Decision: the form edits only the discount (CP_GET) assortments. Details shows a purchase assortment only when an old group has one. On update, the loaded `buyAssortmentIds` are sent back unchanged, so old mappings are kept.
- Why: legacy `CouponCreation.vue:157` hides the whole purchase section for PARTNER (`v-if="couponType!='PARTNER'"`), and only PARTNER can be created. No CP_BUY assortment can be made (legacy commented it out; the new module maps CPN to CP_GET). POS ignores buy vs get anyway.
- Rejected: keeping the field (always empty); dropping old buy mappings on update.
- Also: Coupon Category opens its list on click (as Product UOM does); "Coupon Type" uses a label like the other fields.

## 2026-12-21 — Cluster chips open the cluster's stores
- Decision: cluster chips (details and form) open a read-only `SelectStoresSidebar` through a small `Coupon/ClusterStoresSidebar.vue` wrapper. This is the same thing the cluster list in SPA PR #762 does. Data comes from `GET /console/cluster/store-list/:id` (services PR #2913).
- TEMP: PR #2913 is not deployed, so `CLUSTER_STORE_LIST_URL` in `src/stores/modules/coupon.js` points at `https://pr-2913.stage-node.api.gozwing.com`. Revert before merge to `${nodeApiBaseURL}/console/cluster/store-list`, or use `clusterStore.getClusterStores` once PR #762 is merged.
- Rejected: `AllocatedStores.vue`. It is an allocate/edit grid (checkboxes, cash limit), and PR #762 moves and changes it, so copying it now would conflict.
- Caveats: the endpoint needs `cluster.view` (403 shows "You do not have access…"). It has no v_id filter; tell the PR #2913 author.

## 2026-12-21 — Store URLs inline; products sidebar scroll
- `COUPON_URL` constant removed. Every coupon store action writes its full endpoint inline (easier to search). The TEMP PR-2913 URL is inline in `getClusterStores`.
- `AssortmentProductsSidebar` (shared with Stock Audit v2) now uses the SelectStoresSidebar layout: the grid gets a viewport height (`useSidebarGridHeight(140)`) and the sidebar body does not scroll, so the search stays visible. Before, `adj-height="80"` made the grid taller than the body, so the whole body scrolled.

## 2026-12-22 — Review round 1 decisions
- Legacy coupon page is switched off for migrated tenants, so a delete is not made independent of `status` (services #5 Won't fix).
- List: no "Buy Assortment" column (the console never sets one); "Get Assortment" renamed "Assortment". Form/details labels unchanged.
- Saved mappings that are no longer available (deleted assortment, inactive/deleted cluster) stay on the group: update validates only added ids; details return `isAvailable`; the SPA labels them "(no longer available)", greys them and opens nothing for them. Rejected: dropping them on load (silent data change).
- The 9 shared files may be changed (user takes codeowner sign-off); in the end none needed a change (eslint import reorder of `module.ts` reverted to keep the shared diff small).
- Coupon constants moved to `src/constants/coupon.js` (AGENTS.md); `couponUtils.js` keeps helpers only.

## 2026-12-23 — Review round 2 on #806 (Himanshu)
- Pages, not sidebars (same as #797): Manage page for New/Edit, Summary page for details. The summary route keeps the name `customer-benefits-coupon-details` (in the menu migration's `routes`), path `/:id/summary` — so no new migration.
- After a save the page goes to the list (as Manual Discount does), not to the summary.
- A non-Partner group opened on the edit route goes to its summary with a warning toast (the list and summary never offer it; the API refuses it).
- `useRowConfirmActions` is single-row only; Manual Discount has bulk actions now, so it is not switched in this PR (would touch #797's files). Can adopt it later.
- Shared `Cluster/ClusterStoresSidebar` loads through `clusterStore.getClusterStores` (global error toast on HTTP errors) and shows an error state in the panel; the coupon-only silent request is gone.
- "All Products"/"All Stores" in the list: NamesListCell `allKey` (row flags set in the store's `mapRow`), so they read as values, not as an empty grey cell.
- Deferred by the user: API keeps mapping lists that are not sent (question 4).
- AGENTS.md rules moved out of this PR (`agents-md-rules.patch`).

## 2026-12-23 — Mapping lists on update (question 4, done)
- Update: an id list not sent (or `null`) keeps its saved mappings and its flag; `[]` clears it. Create unchanged (`[]`/missing = all).
- Buy and get assortments share `cp_grp_assortment_mapping`; when only one list is sent the other is rebuilt from the saved rows (rows whose assortment no longer exists are dropped then, as before). Neither sent: the table is not touched.
- SPA sends a list only when it differs from the loaded one (order ignored), like Manual Discount's `omitUnchangedAllocation`. The form never edits purchase assortments, so they are never sent on update now (before: sent back unchanged).
- Rejected: diff-based add/remove per id (more repo code, same result for the console); always sending all lists (overwrites concurrent edits).

## 2026-12-30 — cluster stores without Cluster access (Himanshu #806 re-review)
- Decision: option A. The coupon cluster chip opens the stores panel only when the user has `cluster.view`; without it the chip shows the name, does not open, and the tooltip says "Additional permission required to view cluster stores".
- Why: the stores come from `GET /console/cluster/store-list/:id` (`cluster.view`); the coupon seeder does not grant it. Legacy never showed a cluster's stores, so nothing is lost against legacy, and no backend change or codeowner sign-off is needed.
- Rejected: (B) add `coupon-group.view` to `store-list` (existing controller, services PR + sign-off); (C) a coupon-scoped stores endpoint plus a loader prop on the panel (most work).
- 2026-12-30: Coupon summary back to one open accordion (d70eef428). Why: reviewer corrected his card comment (MD + most summaries use an accordion); user chose B. Rejected: keep the card.
- 2026-12-31: Coupon helpers moved to utility/couponHelpers.js and the list's row number column removed, as #797 did. Why: user asked for both ("dono kar do"). Note: utility/coupon/helpers.js had been Himanshu's suggested name; changed to match the MD move.
- 2026-12-31: One name per field on list, form and summary (`COUPON_LABEL`): the form's names win, so the list's "Assortment" is now "Assortment for Coupon Discount" (replaces the 2026-12-22 list label). Why: review comment on #806. To be confirmed by the user.
- 2026-12-31: A saved category that is inactive or deleted is marked "(no longer available)" and its error shows when Edit opens. Rejected: the API accepting an unchanged one (services change, not in this PR).
- 2026-12-31: Route meta `requiredPermissionKeys` (all needed) next to `permissionKeys` (any one is enough), for coupon New/Edit = create/update + view. Rejected: adding view to `permissionKeys`, which would have opened the form to view-only users.
- 2026-12-31: Summary grids use the Sessions & Settlement grid height (`adj-height` 250). Why: user asked for that reference.
- 2026-12-31: List keeps the `allProducts` / `allStores` flags (dark text) instead of NamesListCell's grey `emptyText`. Why: the group applies to everything, the cell is not empty; the reviewer left the choice open.
