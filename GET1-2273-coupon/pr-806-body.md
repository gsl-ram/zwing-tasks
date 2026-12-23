## Related PRs
1. Zwing Services: https://github.com/Ginesys-One/zwing-services/pull/3056 (deploy it first)
2. Base: Manual Discount https://github.com/Ginesys-One/zwing-console-spa/pull/797. This PR targets `feature/manual-discount`, so merge that one first.
3. Cluster store list API: https://github.com/Ginesys-One/zwing-services/pull/2913 (`feat/clusters-migration-backend`, another developer). The cluster chips use its `GET /console/cluster/store-list/:id`. See Known limitations.

## Description
Moves the Coupon module from the legacy console to the SPA, at `/customer-benefits/coupon/list` (Customer Benefits, next to Manual Discount). Users can list, view, create, edit, activate/deactivate and delete **Partner** coupon groups, backed by the new console-service APIs (#3056).

There is one list page. Create/edit and details open as **sidebars** over the list (same pattern as Manual Discount). Edit and delete are new: the reference code is locked after create, and the assortments and store clusters can be changed.

## Known limitations
**Cluster store list is not paginated.** Clicking a cluster chip (details or form) opens a read-only `SelectStoresSidebar` with that cluster's stores. The data comes from `GET /console/cluster/store-list/:id` in zwing-services #2913. That endpoint returns every active store of the cluster in one response: no pagination, no limit. A cluster with 1,000 stores sends all 1,000 rows at once; the grid pages them only on the client (20 per page).
- The endpoint is owned by #2913, so it is not changed here. A paginated version (or a limit) is needed there; once it exists, the sidebar can move to a server-side grid.
- The same endpoint does not filter by `v_id` either (it reads by cluster id only), and it needs `cluster.view`. A user without it sees "You do not have access to view the stores of this cluster."
- `getClusterStores` (`src/stores/modules/coupon.js`, marked `TODO(ramdayalm)`) still reads the #2913 preview, `https://pr-2913.stage-node.api.gozwing.com`. #2913 was merged into `develop` on 2026-12-22, so that preview is gone and **the cluster stores sidebar currently shows no stores**. Fix: bring `develop` into the base branches, then point it back to `${VITE_NODE_API_BASE_URL}/console/cluster/store-list/:id`.

**Assortment products** lists the assortment's include rules only (same query as Stock Audit), so a product excluded by the assortment can still be listed. See #3056.

## Type of Change
- [ ] Bug fix
- [x] New feature
- [ ] Refactoring
- [ ] Performance improvement
- [x] UI/UX update
- [ ] Dependencies update

## Changes Made
**Coupon Groups list** (`views/Coupon/ListView.vue`)
- Server-side `AgGridWrapper` with search and sort. Columns: Name, Coupon Code, Reference Coupon Code, Description, Category, Type, **Assortment**, Redemption Cluster(s), Created At, Created By, Updated At, Updated By, Status (pinned right), Actions (pinned right).
- No "Buy Assortment" column: the console never sets a purchase assortment for a Partner group. "Assortment" is the discount (get) assortment. Empty assortments and clusters show as "All Products" and "All Stores".
- Status toggle, Edit and Delete, gated by permission. Edit is disabled for non-Partner rows ("Only partner coupon groups can be edited."), as the API refuses them. Status change and delete are confirmed in a `DiscardDialog`; the delete message warns that the code stops working at POS. A 404 (deleted by someone else) reloads the list.
- A row click opens the details sidebar (not from the Status or Actions cells).

**Create / edit sidebar** (`components/Coupon/FormSidebar.vue`)
- Name, reference code (required on create, locked on edit with a hint), type "Partner Coupon", category, description (`InventoryDescriptionField`, 500 characters), "Assortment for Coupon Discount" and "Redemption Store Cluster(s)".
- Category: pick one or type a new one (`ejs-combobox` with `allowCustom`); the list opens on click. A typed name that matches a category picks it; a typed number never picks a category by id.
- No "Assortment for Purchase" field: legacy hides it for Partner (`CouponCreation.vue:157`). A purchase mapping an old group has is sent back unchanged.
- Saved rows that can no longer be picked (a deleted assortment, an inactive or deleted cluster) stay selected, labelled "(no longer available)", until the user removes them. The API accepts them on update.
- Assortment chips open the products sidebar, cluster chips the stores sidebar, without opening the dropdown.
- Discard with changes asks first. On edit, Update is disabled until something changes. A 404 closes the form and reloads the list.

**Details sidebar** (`components/Coupon/DetailsSidebar.vue`)
- Coupon Information (codes, type, category, status pill, description) and Applicability. "Assortment for Purchase" shows only when an old group has one.
- Assortment chips → `AssortmentProductsSidebar`; cluster chips → `ClusterStoresSidebar`. Rows no longer available are grey, labelled, and open nothing.
- Edit shows for Partner groups with `coupon-group.update`. A 404 closes the sidebar, toasts and reloads the list.

**Chip sidebars**
- `components/Coupon/ClusterStoresSidebar.vue`: wraps the read-only `SelectStoresSidebar` (stores of one cluster, from #2913). 403 gets its own message.
- `components/StockAudit/AssortmentProductsSidebar.vue` (shared with Stock Audit v2): new `storeName`/`action` props (defaults keep Stock Audit on its own API), loaded through the new `POST /console/coupon/assortment-products`.

**Store, routes, permissions, constants**
- `stores/modules/coupon.js`: Pinia store calling console-service through `runNodeV2Request`, each action with its full endpoint inline.
- `router/customer-benefits.js`: `/customer-benefits/coupon` → `/list` only (breadcrumb Customer Benefits / Coupon Groups / List).
- `permissions/coupon.js`: module key `coupon-group.manage`, plus view, create, update, status and delete.
- `constants/coupon.js` (statuses, types, labels, limits, messages) and `utility/couponUtils.js` (form defaults, mapping, validation, payload, display helpers).

**Shared components** (changes that existing screens see)
- `AssortmentProductsSidebar.vue` (Stock Audit v2 `ManagePlan`, `AuditPlanSummary`): new layout like `SelectStoresSidebar` (the grid scrolls, the body does not, so the search stays visible); the passed test id now reaches `SidebarWrapper` (it rendered as `sidebar-wrapper` before); badge "1 Product" / "n Products"; the header keeps the name while the panel closes; the count resets per assortment.
- `AgGridWrapper.vue`: registers the coupon store.
- `AGENTS.md`: audit-columns and pinned-status rules for list pages.
- `.github/workflows/stage-preview-deployment.yaml`: temp preview URL (see Checklist).

## Testing
- [x] Manual testing completed
- [x] Unit tests added/updated
- [x] Tested in development
- [ ] Tested in staging (if applicable)

Unit tests: 6 files, 46 tests (`npx vitest run tests/views/Coupon tests/components/Coupon tests/stores/modules/coupon.spec.js tests/utility/couponUtils.spec.js`)
- `views/Coupon/ListView.spec.js` (7): columns, Partner-only edit, row click, delete/status confirm and cancel, 404 reload.
- `components/Coupon/FormSidebar.spec.js` (12), `DetailsSidebar.spec.js` (7), `ClusterStoresSidebar.spec.js` (3): prefill, stale rows, chips, category typing, save/discard, 404.
- `utility/couponUtils.spec.js` (15), `stores/modules/coupon.spec.js` (2).

eslint and prettier are clean on the changed files. `vite build` passes (it needs `NODE_OPTIONS=--max-old-space-size=8192` on a small machine).

Manual testing (browser, localhost against the #3056 preview, vendor 105, a role with every `coupon-group.*` permission), 2026-12-22:
- List, search, details (status pill, chips), products sidebar (search, page 2, search stays visible), cluster stores sidebar from details and form (#2913 preview: CORS/auth OK).
- Edit prefill, locked reference code, Update enabled only after a change, category opens on click, discard dialog.
- Create validation (no API call), create, duplicate reference code (422 toast), edit (no `refCouponCode` sent), status change (Cancel reverts), delete.
- After the review fixes, against the #3056 code run locally (same staging DB): list columns and breadcrumb; details with `isAvailable`; products sidebar; edit prefill; category typing ("2" → new name "2", "test" → existing Test); reference code equal to another group's coupon code → 422; create, edit, status (Cancel/Yes), delete; delete of a group deleted meanwhile → 404 → list reloads; Stock Audit v2 plan summary and `ManagePlan` assortment sidebars.
- Stale rows checked by intercepting the details response in the browser (no such data on the test vendor): grey "(no longer available)" chips that open nothing; adding an inactive cluster → 400.
- Not tested: a role without `coupon-group.*` (or without `cluster.view`), stale rows with real data, a non-partner group (none on the test vendor; covered by unit tests).

## Screenshots
New screenshots (list, form sidebar, details sidebar, products and cluster stores sidebars, confirm dialogs) to be added.

<details>
<summary>Old screenshots (full pages, out of date)</summary>

<img width="1906" height="984" alt="image" src="https://github.com/user-attachments/assets/05530a1d-45fa-44bf-8c87-c64f13eb25f2" />
<img width="1906" height="984" alt="image" src="https://github.com/user-attachments/assets/abc84ab5-1c94-4259-9fca-409c14efecae" />
<img width="1906" height="984" alt="image" src="https://github.com/user-attachments/assets/69c38711-761b-448a-9d08-b63aec2a38a3" />
<img width="1906" height="984" alt="image" src="https://github.com/user-attachments/assets/9383d3d3-e392-4fd7-9432-d464729a2440" />
<img width="1906" height="984" alt="image" src="https://github.com/user-attachments/assets/a2ee3831-c770-4202-83f8-69f6f4a6a8d6" />
<img width="1906" height="984" alt="image" src="https://github.com/user-attachments/assets/a0ce9f3c-4a28-4cdd-b50b-4763674fff2e" />
<img width="1906" height="984" alt="image" src="https://github.com/user-attachments/assets/69d52e35-0308-4ecf-aac8-6e3162a6426d" />

</details>

## Related Issues
Epic: [GET1-2273](https://ginesysone.atlassian.net/browse/GET1-2273) (Coupon & Manual Discount).
- [GET1-2680](https://ginesysone.atlassian.net/browse/GET1-2680): routes, menu, permissions and store
- [GET1-2681](https://ginesysone.atlassian.net/browse/GET1-2681): coupon groups list page
- [GET1-2683](https://ginesysone.atlassian.net/browse/GET1-2683): create and edit (sidebar)
- [GET1-2682](https://ginesysone.atlassian.net/browse/GET1-2682): details (sidebar)

## Deploy Steps
Deploy zwing-services #3018, then #3056, then this PR. For every tenant (Butler runs both):

1. **Migration** `20261216120000_update_coupon_menu_url2.sql`: points the Coupons menu to `customer-benefits/coupon/list`.
2. **Seeder** `20261216120000_coupon-group-permissions.js` (runs once): adds `coupon-group.manage`, `.view`, `.create`, `.update`, `.status` and `.delete`, copied from the legacy `coupons.*` / `coupon.*` grants. The mapping table is in #3056.
3. Users must **log in again** after the seeder to get the new permissions.

Without them, the menu stays hidden and users can't open the page. The cluster chips also need #2913 deployed and `cluster.view`.

## Checklist
- [x] Code follows project style guidelines
- [x] Self-review completed (round 1 findings fixed in `af42dad77`)
- [x] No new warnings/errors
- [x] Build passes
- [x] Linting passes
- [ ] Temporary PR-2913 URL in `getClusterStores` (`src/stores/modules/coupon.js`, `TODO(ramdayalm)`) switched back to `${VITE_NODE_API_BASE_URL}` once zwing-services #2913 is deployed
- [ ] Preview `VITE_NODE_API_BASE_URL` in `stage-preview-deployment.yaml` reverted before merge (temp: pr-3018 from `feature/manual-discount`, pr-3056 here; the base was merged in `bfe120b0b`, keeping pr-3056).


[GET1-2273]: https://ginesysone.atlassian.net/browse/GET1-2273?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ


