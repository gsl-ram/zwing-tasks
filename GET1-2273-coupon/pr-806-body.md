## Related PRs
1. Zwing Services: https://github.com/Ginesys-One/zwing-services/pull/3056 (merged; deploy it first)
2. Manual Discount https://github.com/Ginesys-One/zwing-console-spa/pull/797 (merged). This PR now targets `staging`.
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
**Cluster store list is not paginated.** A cluster chip opens a read-only store list from `GET /console/cluster/store-list/:id` (#2913). That endpoint returns every active store of the cluster in one response, with no pagination and no limit; the grid pages them only on the client (20 per page). The endpoint is owned by #2913 and is not changed here.

**Cluster stores need Cluster view.** That endpoint needs `cluster.view`, which the coupon seeder does not grant. So a cluster (a chip on the form, a row on the summary) opens the stores panel only for a user with `cluster.view`; without it the cluster is still named, does not open, and its tooltip says "Additional permission required to view cluster stores". Legacy never showed a cluster's stores, so nothing is lost against legacy, and no API change is needed.

**Assortment products** lists the assortment's include rules only (same query as Stock Audit), so a product excluded by the assortment can still be listed. See #3056.

**Edit sends only the mapping lists that changed.** An update leaves out an assortment or cluster list that equals the loaded one (order ignored), and the API (#3056) keeps those mappings. So a save that only renames the group no longer puts back lists someone else changed meanwhile. Two people changing the **same** list still last-write-wins. Deploy #3056 before (or with) this page: an older API treats a missing list as empty and would clear it.

**Names with a comma.** The list API joins assortment and cluster names with commas, so one named "Delhi, North" shows as "Delhi +1" in the list. This needs a list from the API (follow-up in zwing-services).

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
- Columns: Coupon Code (pinned left, `maxWidth` 260; a `RenderRouterLink` to the summary, so Ctrl+click opens a new tab), Coupon Name, Reference Coupon Code, Coupon Description, Coupon Category, Coupon Type, Assortment for Coupon Discount, Redemption Store Cluster(s), Created At, Created By, Updated At, Updated By, Status (pinned right), Actions (pinned right). No row number column, as the Manual Discount list.
- Each field has one name on the list, the form and the summary (`COUPON_LABEL`).
- The assortment and cluster columns use `NamesListCell`: the first name and "+N". A group with none shows "All Products" / "All Stores".
- The type, assortment and cluster columns have no column filter (`suppressFilter: true`; `filter: false` is ignored once a column has a `cellDataType`).
- "New Coupon Group" opens the new page, and the row edit icon opens the edit page. Edit is Partner-only, with the tooltip "Only partner coupon groups can be edited." A row click, or Enter on a cell, opens the summary, except from the Status and Actions cells.
- Status change and delete are confirmed first through `composables/useRowConfirmActions.js`, shared with the Manual Discount list (#797). `ROW_ACTION` comes from `utility/constants.js`, where #797 moved it. After a status change the list reloads in place, keeping the page and scroll position. A 404 (deleted by someone else) reloads the list.
- Empty state: "No coupon groups found / There are no coupon groups, or none match your search or filters." A failed load says "Unable to load coupon groups" with Try again.

**Summary page** (`views/Coupon/SummaryView.vue`)
- One open "Coupon Information" accordion, like the Manual Discount summary and the Coupon form, with `HeaderField`: the group fields, Status, Created At, Created By, Updated At and Updated By (the names come from #3056's details), and the description. "Assortment for Purchase" shows only when an old group has one.
- The group is loaded by `composables/useRouteRecord.js`, shared with the Manual Discount summary (#797): it reloads when Back/Forward moves to another group, ignores a late answer for the group shown before, and opens the list when the group is not found (a 404 or an empty answer, through its `onNotFound`). Any other failed load shows "Unable to load coupon group" on the page.
- Below it, two grids side by side (`components/Coupon/MappedRowsCard.vue`): the assortments (ID, Name, Code) and the redemption clusters (ID, Name). They have the height of the Sessions & Settlement grids. A row click, or Enter, opens the products or the stores panel over the page. A row that is no longer available is grey and opens nothing; the Name tooltip says what a click does, or why nothing opens. A group without rows says "All Products" / "All Stores".
- An **Options** menu in `InventoryHeader`, as the Manual Discount summary: Edit, Delete, and Activate or Deactivate (by the group's status). Each option is disabled without its permission (`coupon-group.update` / `.delete` / `.status`), with the reason as its tooltip. Edit is also Partner-only ("Only partner coupon groups can be edited."); Delete and status work for any type, as on the list. The menu is disabled until the group has loaded.
- Delete and status change ask first through `useRowConfirmActions` (no grid) and a `DiscardDialog`, with the list's messages. A delete opens the list, unless the user has left the page by then; a status change stays on the page and refreshes Updated At / Updated By.

**New / Edit page** (`views/Coupon/ManageCouponGroup.vue`)
- Fields: Coupon Name, Reference Coupon Code, Coupon Category, Coupon Description (500 characters), "Assortment for Coupon Discount" and "Redemption Store Cluster(s)".
- Reference Coupon Code is required on create. On edit it is locked and greyed out, with the same shared `.locked-input` style as Edit Batch. Edit also shows the group's own Coupon Code, locked.
- Category: pick one or type a new name. A typed name that matches an existing category picks it; a typed number never picks a category by id. A typed name stops at 200 characters, the API limit (`maxlength` on the input), and a longer one gets an error under the field.
- A saved category that is no longer active is marked "(no longer available)" with its error as soon as Edit opens: the API accepts only an active category.
- A field shows its error once the user leaves it, and the error hides again while typing. Save checks every field, and a disabled Save shows the first problem as its tooltip.
- Save and Discard are in `InventoryHeader`. `useUnsavedChangesGuard` asks before unsaved changes are lost (Discard, back arrow, breadcrumb, menu, browser Back).
- **Update asks first** ("Update Coupon Group", a `DialogComponent`: the confirmation is not destructive): a change applies to a code customers may already hold. The group name is rendered by the template, not as HTML.
- After Save (create or update) the group's summary opens, as Cash Points does; create returns the new id.
- On edit, Update stays disabled until something changes. Create saves without a question.
- **On edit, only the mapping lists that changed are sent** (`buildCouponPayload` compares with the loaded values, order ignored, like `omitUnchangedAllocation`); #3056 keeps a list that is not sent. Create sends every list.
- Saved rows that can no longer be picked (a deleted assortment, an inactive or deleted cluster) stay selected and are labelled "(no longer available)" until the user removes them.
- The fields are locked (`inert`) while a save runs.
- A non-Partner group sent to the edit route goes to its summary instead.

**Shared pieces**
- `components/Cluster/StoresSidebar.vue` (new): `open(cluster)`, loads through `useClusterStore().getClusterStores`. It shows an error state in the panel after a 403 or a failed load, instead of "no stores". Used by Coupons and by the **Cluster list** (`views/Settings/Cluster/ListView.vue`, which had its own copy).
- `components/Coupon/MappedRowChip.vue`: one chip for the form, and for an old group's purchase assortments on the summary. Tooltip through `TooltipWrapper`, closed when the panel opens. It opens with a click, Enter or Space. One that can't open keeps the focus with `aria-disabled`, so its tooltip can say why; a cluster opens only with `cluster.view` (see Known limitations).
- `composables/useMappedRowAccess.js`: whether an assortment or cluster can open, for the chip and the grids.
- `components/Coupon/MappedRowPanels.vue`: owns the products and stores panels.
- `components/StockAudit/AssortmentProductsSidebar.vue` (shared with Stock Audit v2):
  - new `storeName` / `action` props (the defaults keep Stock Audit on its own API)
  - the grid test id now comes from `sidebarDataTestId` (Stock Audit's id is unchanged)
  - layout like `SelectStoresSidebar`, a "1 Product" / "n Products" badge, and the header keeps the name while the panel closes
  - Brand, Department and Category are escaped, and a failed load has its own text with Try again
- `components/SelectStoresSidebar.vue`: the store columns are escaped.
- `components/TooltipWrapper.vue`: exposes `close`.
- `components/Inventory/InventoryDescriptionField.vue`: a multiline field is named by its label, and a label click focuses it.
- `composables/useRowConfirmActions.js`: `onReload` gets the rows the action was for.
- `utility/gridCellRenderers.js`: `getAuditFields(record)` next to `getAuditColumns`, used by the Coupon and Manual Discount summaries.
- `router/index.js`: the guard also reads an optional `requiredPermissionKeys` (all are needed; `permissionKeys` needs any one).
- `constants/rowActions.js`, `constants/coupon.js`, `constants/cluster.js`: list actions, empty and error texts.
- `stores/modules/coupon.js`: list through `fetchNodeGridList`; other calls through `runNodeV2Request`.
- `router/customer-benefits.js`: the four routes, each with its permission (New and Edit also need `coupon-group.view`) and a breadcrumb ending in List / New / Edit / Summary. The summary route is named `customer-benefits-coupon-details`, the name the menu migration lists.
- `src/sass/styles.scss`: one `.e-outline.locked-input` style, used by Edit Batch (`TrackingCodeFields.vue`, was `.tracking-code-locked-input`) and coupons. Empty Box multiselects (`.custom-dropdown-list`) are now the same height as other inputs. This is shared: it applies to every Box-mode multiselect with that class (every `SearchableMultiselect` by default, Stock Audit's Manage Plan, report sharing, the variant generator), not only coupons. Checked with nothing picked: Stock Audit New Plan and the Coupon form are 40px, the same as their inputs; CheckBox-mode ones (Policies, Carry Bags) are not affected. No coupon-only stylesheet.
- `utility/couponHelpers.js`: payload, snapshot and mapping helpers (one file, so no folder, as `utility/manualDiscountHelpers.js`). `constants/coupon.js` also holds `COUPON_OPTION_FIELDS`; `COUPON_FORM_ROUTE_NAMES` sits next to `COUPON_ROUTE`.
- `AgGridWrapper.vue`: registers the coupon store.

## Testing
- [x] Manual testing completed
- [x] Unit tests added/updated
- [x] Tested in development
- [ ] Tested in staging (if applicable)

Unit tests: full suite 214 files / 2489 passed, 3 skipped (on `59b496101`, with `staging` merged); `vite build` OK. The per-spec counts below are from earlier runs. Coupon, Cluster, Manual Discount and composable specs after the #797 merge and the link / audit changes (`cd29985ed`): 12 files / 106 passed.
- `views/Coupon/ManageCouponGroup.spec.js` (17): create without a question, then the new group's summary; field errors on leave; edit prefill with the locked code; update confirm and cancel; update sends no unchanged list, and only the changed cluster list (a reorder is no change); chips; category typing; the category length cap; long description; 404 and non-Partner redirects; double click; unsaved-changes guard.
- `views/Coupon/SummaryView.spec.js` (17, incl. the one accordion item, the audit fields, "Not specified", the Options menu and its permissions and Partner-only Edit, status change and delete after asking, and the list on a 404 or no data)
- `views/Coupon/ListView.spec.js` (11, incl. the code link, no row navigation from a link click, and no filter on Type and the names columns)
- `components/Cluster/StoresSidebar.spec.js` (3)
- `components/Coupon/MappedRowChip.spec.js` (6, incl. Enter/Space, and a cluster without Cluster view)
- `utility/couponHelpers.spec.js` (19, incl. the typed category limit, leaving out equal lists on update and sending all on create), `stores/modules/coupon.spec.js`

After the mapping change (`b1b072edf`): Coupon views, `couponUtils` (now `utility/couponHelpers`) and all `tests/stores` specs, 23 files / 167 passed.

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

Re-review fixes (local SPA against `stage-node-aks`), 2026-12-30:
- List: Type, Assortment and Redemption Cluster(s) have `filter: false` in the grid; Name and Category keep their text filter; the code column's `maxWidth` is 260.
- Summary: one accordion (it was a card in this run; back to the accordion in `d70eef428`, checked again: it collapses and expands, and Enter/Space on a chip opens its panel without toggling it). Enter on a cluster chip opens its stores; Space on an assortment chip opens its products without scrolling the page.
- Without `cluster.view` (simulated by a temporary local change, reverted): cluster chips have no button role or tab stop, show the permission tooltip, and a click opens nothing and sends no request. Assortment chips still open. Same on the edit form.
- Edit: the locked reference code uses `.locked-input`. New: an empty multiselect is as tall as the other inputs.
- A test group was created (summary opened at once), renamed to a name with HTML (the Update dialog showed it as text; no request before Yes; summary opened after), then deleted.

`useRouteRecord` switch (local SPA against `stage-node-aks`), 2026-12-30: a group's summary opens from the list; a deleted group and an unknown id showed "Coupon group not found" (they now open the list, see below); Back/Forward between two summaries shows the right group each time; a chip and Edit still work, and opening Edit does not reload the summary.

Category limit and shared multiselect height (same setup), 2026-12-30: 210 characters typed or pasted into Coupon Category stop at 200, with no error; the unsaved-changes guard still asks. Empty Box multiselects: Stock Audit New Plan and the Coupon form are 40px, as their inputs.

Summary Options menu (same setup), 2026-12-31, on a test group I created and then deleted: the menu shows Edit, Delete, Deactivate; Deactivate asks, then the status is Inactive, Updated By refreshes, the page stays and the menu shows Activate; Activate refreshes Updated At; Edit opens the edit page; Delete with Cancel stays, with Yes says "Coupon group deleted successfully" and opens the list; the deleted group's summary opens the list. The list has no row number column, and the list, summary and edit pages load after the helpers move.

Second re-review and the summary grids (local SPA against `stage-node-aks`), 2026-12-31; no stage data was changed:
- List: a failing request shows the load error, and Try again loads the rows. Enter on a cell opens the summary; Enter on the status cell does not.
- Summary: a row click and Enter open the products and the stores; no tooltip stays next to the panel. Both grids are as high as the Sessions & Settlement ones.
- Form: the coupon code is shown and locked, each label names and focuses its field, a 200-character name wraps in the Update dialog. While an update was held back nothing could be typed; after it failed the form was free again. A category taken out of the active list (in memory) shows as no longer available.
- Fewer permissions (removed in memory): without view, New, Edit and the list open Access Denied; with view only, New, Edit, Delete and status are disabled. Without `cluster.view` the cluster name can be focused and its tooltip says why it does not open.
- List, summary and edit at 768 px wide. Stock Audit's products panel still loads its products.
- Not tested in the browser: a non-Partner group (specs only).

Simplification pass (`59b496101`, same setup), 2026-12-31; no stage data was changed: grid tooltips, a row click and an unavailable row on the summary; the products request; on the form, Update and Discard follow the changes, also after an undo; the discard dialog.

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

Without these steps the menu stays hidden and users can't open the page. A cluster chip opens its stores only for users with `cluster.view`.

## Checklist
- [x] Code follows project style guidelines
- [x] Self-review completed
- [x] No new warnings/errors
- [x] Build passes
- [x] Linting passes
- [x] Preview `VITE_NODE_API_BASE_URL` in `stage-preview-deployment.yaml` reverted (`4ffa9d7fc`)

[GET1-2273]: https://ginesysone.atlassian.net/browse/GET1-2273?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ

🤖 Generated with [Claude Code](https://claude.com/claude-code)
