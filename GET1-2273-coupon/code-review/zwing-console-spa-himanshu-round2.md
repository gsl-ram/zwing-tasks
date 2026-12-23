# Himanshu's review of SPA #806 (2026-12-23) — handled 2026-12-23, NOT committed

Review: https://github.com/Ginesys-One/zwing-console-spa/pull/806#pullrequestreview-6477866943
Worktree `/var/www/zwing-console-coupon`, branch `feature/coupon`. Base merged first: `9f245b1f4` (local merge of
`origin/feature/manual-discount`, not pushed; one conflict in `src/router/customer-benefits.js`).

| Thread | Point | Status |
|---|---|---|
| review body | Description out of date about `getClusterStores` (#2913 preview text, open checklist box) | Draft in `pr-806-body.md`, not posted |
| 5031341052 | Preview URL in the workflow | Open: before merge |
| 5031452416 | Confirm/status/delete flow is a copy of #797; reload in place after a toggle | Fixed: `composables/useRowConfirmActions.js` (dialog config, status, delete, row click); status reloads with `refreshServerSide({ purge: false })`. Manual Discount not switched (its list now has bulk actions; can adopt it in #797) |
| 5031452431 | Empty state also shown for a search with no match | Fixed: `COUPON_EMPTY_STATE` "No coupon groups found / There are no coupon groups, or none match your search." |
| 5031452442 + 5031466557 + 5031476430 | New/Edit and details as pages (List → Summary → Edit, like Cash Points / #797) | Fixed: `views/Coupon/ManageCouponGroup.vue` (`/new`, `/:id/edit`), `views/Coupon/CouponGroupSummary.vue` (`/:id/summary`, route name `customer-benefits-coupon-details` as in the menu's `routes`). Save/Discard in `InventoryHeader`, `useUnsavedChangesGuard`. `FormSidebar.vue`, `DetailsSidebar.vue` deleted |
| 5031452464 | Question: saves send back all mapping lists | Deferred: needs #3056 (API keeps a list that is not sent). User: API changes after this round |
| 5031452475 | `NamesListCell` for Assortment / Redemption Cluster(s), with `maxWidth` | Fixed (`maxWidth: 260`, emptyText All Products / All Stores) |
| 5031452486 + 5031466788 | Pin Coupon Code left | Fixed: first column, pinned left, it is the link to the summary |
| 5031452495 | "Create New Group" → "New Coupon Group" | Fixed |
| 5031452507 | `useSidebarDiscard` | Gone with the sidebar: the page uses `useUnsavedChangesGuard` |
| 5031452531 | Errors only on Save; check on blur | Fixed: name, reference code, category, description show their error once left (hidden while typing); Save checks all; disabled Save says the first problem |
| 5031452540 | `HeaderField` on the details | Fixed on the summary page |
| 5031452548 | `fetchNodeGridList` | Fixed |
| 5031452556 | Products grid test id from `sidebarDataTestId` | Fixed: `…-sidebar` → `…-grid`; Stock Audit's id unchanged |
| 5031452560 | One Customer Benefits breadcrumb; constants out of components | Fixed: `CUSTOMER_BENEFITS_BREADCRUMB` (came with the base); `ROW_ACTION` / `ROW_ACTION_LABEL` in `constants/rowActions.js`, `COUPON_ROW_CLICK_IGNORED_COLUMNS`, `COUPON_EMPTY_STATE`, `COUPON_SUMMARY_ERROR`, `MAPPED_ROW_*` in `constants/coupon.js`, cluster panel texts in `constants/cluster.js` |
| 5031452568 | AGENTS.md rules in their own PR | Reverted here; the diff is saved in `agents-md-rules.patch` |
| 5031452578 | Cluster stores panel repeats the Cluster list's | Fixed: `components/Cluster/ClusterStoresSidebar.vue` (`open(cluster)`, `useClusterStore().getClusterStores`, error state for 403 / failed load); used by Coupons and `views/Settings/Cluster/ListView.vue`. `Coupon/ClusterStoresSidebar.vue` and `couponStore.getClusterStores` deleted |
| 5031452587 | Chip written four times; one owner of the two panels | Fixed: `Coupon/MappedRowChip.vue` + `Coupon/MappedRowPanels.vue` |
| 5031452596 | Locked reference code looks editable | Fixed: `coupon-locked-input` (same look as Edit Batch's locked number), `src/sass/coupon.scss` |
| 5031452607 | Empty multiselects taller, placeholder at the bottom | Fixed: the empty chip row had 8px padding (56px box); now 40px like the other inputs, placeholder centred (`coupon.scss`). On a page the cluster list opens downwards with its search |
| 5031452613 | "(can be used to redeem)" on the details | Fixed: summary says "Reference Coupon Code"; the form keeps the hint |

Earlier, also uncommitted: Coupon Type removed from the form; Update asks first ("Update Coupon Group" dialog). Both are on the Manage page now.
