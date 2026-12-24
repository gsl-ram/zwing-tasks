## Related PRs
1. Zwing Services: https://github.com/Ginesys-One/zwing-services/pull/3056 (deploy it first)
2. Base: Manual Discount https://github.com/Ginesys-One/zwing-console-spa/pull/797. This PR targets `feature/manual-discount`, so merge that one first.
3. Cluster store list: `GET /console/cluster/store-list/:id` from zwing-services #2913, merged into `develop`. The cluster chips use it through `useClusterStore().getClusterStores`.

## Description
Moves the Coupon module from the legacy console to the SPA, under Customer Benefits next to Manual Discount. Users can list, view, create, edit, activate/deactivate and delete **Partner** coupon groups, backed by the new console-service APIs (#3056).

The module goes List → Summary page → Edit page, like Cash Points and Manual Discount (#797):
- `/customer-benefits/coupon/list`
- `/customer-benefits/coupon/new`
- `/customer-benefits/coupon/:id/summary`
- `/customer-benefits/coupon/:id/edit`

Edit and delete are new compared with legacy. The reference code is locked after create, and the assortments and store clusters can be changed.

## Known limitations
**Cluster store list is not paginated.** A cluster chip opens a read-only store list from `GET /console/cluster/store-list/:id` (#2913). That endpoint returns every active store of the cluster in one response, with no pagination and no limit; the grid pages them only on the client (20 per page). The endpoint is owned by #2913 and is not changed here. It also needs `cluster.view`: a user without it sees "No access to these stores" in the panel.

**Assortment products** lists the assortment's include rules only (same query as Stock Audit), so a product excluded by the assortment can still be listed. See #3056.

**Edit sends only the mapping lists that changed.** An update leaves out an assortment or cluster list that equals the loaded one (order ignored), and the API (#3056) keeps those mappings. So a save that only renames the group no longer puts back lists someone else changed meanwhile. Two people changing the **same** list still last-write-wins. Deploy #3056 before (or with) this page: an older API treats a missing list as empty and would clear it.

## Type of Change
- [ ] Bug fix
- [x] New feature
- [ ] Refactoring
- [ ] Performance improvement
- [x] UI/UX update
- [ ] Dependencies update

## Changes Made
**Coupon Groups list** (`views/Coupon/ListView.vue`)
- Server-side `AgGridWrapper` with search and sort.
- Columns: Coupon Code (pinned left; a `RenderRouterLink` to the summary, so Ctrl+click opens a new tab), Name, Reference Coupon Code, Description, Category, Type, Assortment, Redemption Cluster(s), Created At, Created By, Updated At, Updated By, Status (pinned right), Actions (pinned right).
- Assortment and Redemption Cluster(s) use `NamesListCell`: the first name and "+N". A group with none shows "All Products" / "All Stores".
- "New Coupon Group" opens the new page, and the row edit icon opens the edit page. Edit is Partner-only, with the tooltip "Only partner coupon groups can be edited." A row click opens the summary, except from the Status and Actions cells.
- Status change and delete are confirmed first through `composables/useRowConfirmActions.js`, shared with the Manual Discount list (#797 `0a5aac0f8` added bulk actions to it; merged here in `952626e35`, the coupon call is unchanged). After a status change the list reloads in place, keeping the page and scroll position. A 404 (deleted by someone else) reloads the list.
- Empty state: "No coupon groups found / There are no coupon groups, or none match your search."

**Summary page** (`views/Coupon/CouponGroupSummary.vue`)
- One Coupon Information section with `HeaderField`: the group fields, Status, Created At, Created By, Updated At and Updated By (the names come from #3056's details), the description, then the assortments and clusters. "Assortment for Purchase" shows only when an old group has one.
- Assortment chips open the products panel, and cluster chips the stores panel, over the page.
- Edit is in `InventoryHeader`. It is enabled only for Partner groups and users with `coupon-group.update`.
- A deleted group shows "Coupon group not found".

**New / Edit page** (`views/Coupon/ManageCouponGroup.vue`)
- Fields: Name, Reference Coupon Code, Category, Description (500 characters), "Assortment for Coupon Discount" and "Redemption Store Cluster(s)".
- Reference Coupon Code is required on create. On edit it is locked and greyed out, like Edit Batch.
- Category: pick one or type a new name. A typed name that matches an existing category picks it; a typed number never picks a category by id.
- A field shows its error once the user leaves it, and the error hides again while typing. Save checks every field, and a disabled Save shows the first problem as its tooltip.
- Save and Discard are in `InventoryHeader`. `useUnsavedChangesGuard` asks before unsaved changes are lost (Discard, back arrow, breadcrumb, menu, browser Back).
- **Update asks first** ("Update Coupon Group"): a change applies to a code customers may already hold.
- On edit, Update stays disabled until something changes. Create saves without a question.
- **On edit, only the mapping lists that changed are sent** (`buildCouponPayload` compares with the loaded values, order ignored, like `omitUnchangedAllocation`); #3056 keeps a list that is not sent. Create sends every list.
- Saved rows that can no longer be picked (a deleted assortment, an inactive or deleted cluster) stay selected and are labelled "(no longer available)" until the user removes them.
- A non-Partner group sent to the edit route goes to its summary instead.

**Shared pieces**
- `components/Cluster/ClusterStoresSidebar.vue` (new): `open(cluster)`, loads through `useClusterStore().getClusterStores`. It shows an error state in the panel after a 403 or a failed load, instead of "no stores". Used by Coupons and by the **Cluster list** (`views/Settings/Cluster/ListView.vue`, which had its own copy).
- `components/Coupon/MappedRowChip.vue`: one chip for the form and the summary.
- `components/Coupon/MappedRowPanels.vue`: owns the products and stores panels.
- `components/StockAudit/AssortmentProductsSidebar.vue` (shared with Stock Audit v2):
  - new `storeName` / `action` props (the defaults keep Stock Audit on its own API)
  - the grid test id now comes from `sidebarDataTestId` (Stock Audit's id is unchanged)
  - layout like `SelectStoresSidebar`, a "1 Product" / "n Products" badge, and the header keeps the name while the panel closes
- `constants/rowActions.js`, `constants/coupon.js`, `constants/cluster.js`: list actions, empty and error texts.
- `stores/modules/coupon.js`: list through `fetchNodeGridList`; other calls through `runNodeV2Request`.
- `router/customer-benefits.js`: the four routes, each with its permission and a breadcrumb ending in List / New / Edit / Summary. The summary route is named `customer-benefits-coupon-details`, the name the menu migration lists.
- `src/sass/coupon.scss`: locked input style. Empty multiselects are now the same height as other inputs, with the placeholder centred.
- `AgGridWrapper.vue`: registers the coupon store.
- `.github/workflows/stage-preview-deployment.yaml`: temporary preview URL (see Checklist).

## Testing
- [x] Manual testing completed
- [x] Unit tests added/updated
- [x] Tested in development
- [ ] Tested in staging (if applicable)

Unit tests: full suite 190 files / 2190 passed, 3 skipped (on `318a57c55`). Coupon, Cluster, Manual Discount and composable specs after the #797 merge and the link / audit changes (`cd29985ed`): 12 files / 106 passed.
- `views/Coupon/ManageCouponGroup.spec.js` (16): create without a question; field errors on leave; edit prefill with the locked code; update confirm and cancel; update sends no unchanged list, and only the changed cluster list (a reorder is no change); chips; category typing; long description; 404 and non-Partner redirects; double click; unsaved-changes guard.
- `views/Coupon/CouponGroupSummary.spec.js` (9, incl. the audit fields and "Not specified")
- `views/Coupon/ListView.spec.js` (10, incl. the code link and no row navigation from a link click)
- `components/Cluster/ClusterStoresSidebar.spec.js` (3)
- `components/Coupon/MappedRowChip.spec.js` (3)
- `utility/couponUtils.spec.js` (18, incl. leaving out equal lists on update and sending all on create), `stores/modules/coupon.spec.js`

After the mapping change (`b1b072edf`): Coupon views, `couponUtils` and all `tests/stores` specs, 23 files / 167 passed.

eslint and prettier are clean on the changed files.

Manual testing (localhost 5174 against the #3056 code run locally, staging DB, vendor 105), 2026-12-23:
- List: pinned code, "+N" names, "All Stores" text, search with no match.
- New page: field errors on leave; create without a question.
- Summary: chips; cluster stores panel with 10 stores.
- Edit page: locked reference code; Update asks first; Cancel keeps the page; Yes saves; Discard and the back arrow ask first.
- Status change: list reloads in place. Delete works.
- Cluster list stores panel.

The test group (id 18) was created and deleted during the run.

Mapping lists (`b1b072edf` with #3056 `c3705549f` run locally), 2026-12-23, test group 19:
- Rename only, while another save changed the clusters: the request had no id lists, and the other save's clusters and the assortments were kept.
- Clusters changed on a page opened before another save changed the assortments: only `clusterIds` was sent, and the other save's assortments were kept.
- Clusters cleared: `clusterIds: []` sent; list and summary show "All Stores".

Group 19 was deleted after the run.

Link and audit fields (`cd29985ed` with #3056 `dfe7ed0b8`), 2026-12-24: the codes are `<a href=".../:id/summary">`; Ctrl+click opens a new tab and the list stays; a plain click and a Name cell click open the summary in the same tab without a reload; a Status cell click opens the confirm only; the summary shows Created At/By and Updated At/By with the same names as the list. No data changed.

## Screenshots
New screenshots (list, summary, new/edit pages, panels, dialogs) to be added.

## Related Issues
Epic: [GET1-2273](https://ginesysone.atlassian.net/browse/GET1-2273) (Coupon & Manual Discount).
- [GET1-2680](https://ginesysone.atlassian.net/browse/GET1-2680): routes, menu, permissions and store
- [GET1-2681](https://ginesysone.atlassian.net/browse/GET1-2681): coupon groups list page
- [GET1-2683](https://ginesysone.atlassian.net/browse/GET1-2683): create and edit
- [GET1-2682](https://ginesysone.atlassian.net/browse/GET1-2682): summary

## Deploy Steps
Deploy zwing-services #3018, then #3056, then this PR. For every tenant (Butler runs both):

1. **Migration** `20261216120000_update_coupon_menu_url2.sql`: points the Coupons menu to `customer-benefits/coupon/list` and lists the coupon route names.
2. **Seeder** `20261216120000_coupon-group-permissions.js` (runs once): adds `coupon-group.manage`, `.view`, `.create`, `.update`, `.status` and `.delete`, copied from the legacy `coupons.*` / `coupon.*` grants. The mapping table is in #3056.
3. Users must **log in again** after the seeder to get the new permissions.

Without these steps the menu stays hidden and users can't open the page. The cluster chips need `cluster.view`.

## Checklist
- [x] Code follows project style guidelines
- [x] Self-review completed
- [x] No new warnings/errors
- [x] Build passes
- [x] Linting passes
- [ ] Preview `VITE_NODE_API_BASE_URL` in `stage-preview-deployment.yaml` reverted before merge (temp: pr-3056)

[GET1-2273]: https://ginesysone.atlassian.net/browse/GET1-2273?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ

🤖 Generated with [Claude Code](https://claude.com/claude-code)

