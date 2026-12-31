# GET1-2273 — Coupon module (console-spa + zwing-services)

Jira: https://ginesysone.atlassian.net/browse/GET1-2273 (epic, shared with manual discount)
Phase: SPA #806, fixes for Himanshu's 21 comments + summary grids pushed (28c12ab8e, then 59b496101, 2026-12-31), base is now `staging`; services #3056 merged into develop.
Last updated: 2026-12-31

## Branches
| Repo | Branch |
|---|---|
| zwing-services | feature/coupon (based on feature/manual-discount) — worktree `/var/www/zwing-services-coupon` |
| zwing-console-spa | feature/coupon (based on feature/manual-discount) — worktree `/var/www/zwing-console-coupon` |

From 2026-12-22 coupon work happens only in the worktrees above. The main checkouts (`zwing-console-spa`, `zwing-services`) are free for other modules.

## Next step (as of 2026-12-31)
- Himanshu's simplification pass (11 comments) pushed as 59b496101, all replied; `allKey` flags kept (dark "All Products" text). Wait for his re-review.
- Local checks passed: vitest 215 files / 2489 tests, build, eslint, prettier; browser on stage (list, load error + retry, form, update dialog, save lock, chips, summary grids at default height without column filters, fewer permissions, 768 px, Stock Audit products panel).
- Not tested: a non-partner group in the browser (none on stage; specs only).
- Follow-ups: products panel stays open when browser Back goes straight to another coupon; names with commas in the list (API must send a list); Manual Discount summary can also jump to its list when a delete answers late.
- The worktree `.env` has no active `VITE_NODE_API_BASE_URL`: pass it in the command for dev server, vitest and build.
- Screenshots in the #806 description (still "to be added").
- Optional, not requested: Minor items in `code-review-findings.md` (S1–S4, C1–C4).
- Jira comment on GET1-2273 + status change: ask the user first.
- Parked by user: status/delete on the summary page.

## Blockers
- None. Note: the inherited commit 6d303a29b ("Temp: ... Change node api url. Revert it before merging") is in the SPA
  branch history (from feature/manual-discount).

## 2026-12-21 update
- Cluster chips → stores sidebar done (details + form), with the TEMP PR-2913 URL in `src/stores/modules/coupon.js` (`CLUSTER_STORE_LIST_URL`).
- Before merge: revert the TEMP URL (inline in `getClusterStores`, src/stores/modules/coupon.js) and temp commit 6d303a29b. Not browser-tested yet (CORS/auth against the PR-2913 host unverified).

## 2026-12-22 — moved to worktrees; what is left
- Worktrees are clean and level with origin. Neither has `.env` or `node_modules` yet (copy `.env`; `npm install` / `pnpm install` before running).
- SPA PR #806 conflicts with feature/manual-discount (24 commits behind) only in `.github/workflows/stage-preview-deployment.yaml` (the temp preview URL). Services PR #3056 is mergeable.
- Left: browser test (sidebars, assortment/cluster chips, products sidebar scroll, PR-2913 CORS/auth, 403 message); staging write tests (need user OK); no-permission user check; Jira comments + status (ask first).
- Before merge: TEMP PR-2913 URL in `getClusterStores`; revert temp commit 6d303a29b; tell the PR #2913 author about the missing v_id filter in `store-list/:id`.

## 2026-12-22 — PR comments
- Only gemini-code-assist bot comments (2026-12-16) on both PRs; no human review yet.
- Services: `loggedInUserId` now cast with `Number()` in create/update/status (coupon-group.ts:179, 242, 274). Uncommitted in zwing-services-coupon; coupon tests 23 pass, tsc clean. `pnpm install` done in the worktree.
- Not changed (not valid now): SPA list `[object Object]` (list API returns name strings), `<strong>` in the confirm (DiscardDialog uses v-html), FormView/DetailsView (deleted). Manual-discount comments belong to PR #3018.
- Self review: not done yet (no `code-review.md` for coupon).

## 2026-12-22 — cluster store list, worktree env
- PR #2913 `GET /console/cluster/store-list/:id` (`listStoreRowsByClusterId`): no pagination, no limit, no v_id filter. Added "Known limitations", a related-PR line and a checklist item to SPA PR #806.
- `zwing-console-coupon/.env` copied from zwing-console-spa, with `VITE_NODE_API_BASE_URL=https://pr-3056.stage-node.api.gozwing.com` (gitignored). `npm install` not run yet in the SPA worktree.

## 2026-12-22 — browser run + self review
- Browser: all flows pass (tests.md). Test group id 11 created, edited, deactivated, deleted.
- Self review round 1 written: `code-review.md` (index), `code-review/zwing-console-spa.md`, `code-review/zwing-services.md`. Nothing fixed yet.

## 2026-12-22 — review round 1 fixed (uncommitted)
- User: legacy coupon page goes off for migrated tenants (services #5 Won't fix); the 9 shared files may be changed, user takes codeowner sign-off; list has no Buy Assortment column and "Get Assortment" is now "Assortment".
- Services (zwing-services-coupon, uncommitted + user's staged cast): vendor filter on assortments, saved stale ids accepted on update + `isAvailable` in details, update `deletedAt: null` + 0 rows → 404, delete `updatedBy`, active category only, ref code vs `cp_code`, vendor row required for the code, live-group filter on the list subqueries, `findFirstCoupon`, description 5000, `@Min(1)`, "Coupon group created/updated successfully", eslint --fix, smoke spec. Unit 32/32, smoke 10/10, tsc (app + tests) clean. No shared file changed in the end (`module.ts` eslint reorder reverted).
- SPA (zwing-console-coupon, uncommitted): constants → `src/constants/coupon.js`; list columns (no Buy, "Assortment", "Actions"), non-partner edit disabled, 404 reloads, empty text, dialog-id, breadcrumb List, no scoped toggle CSS, `mapNodeListResponseForGrid`, `TODO(ramdayalm)`; stale chips labelled and inert (form + details); category typed-number fix; `AssortmentProductsSidebar` test id, badge plural, header keeps name on close, count reset. Vitest 46/46; eslint + prettier clean.
- Browser (pr-3056, before backend changes deploy): list columns + breadcrumb OK; products sidebar test id, "1 Product", header kept on close; Stock Audit v2 plan summary sidebar OK. ManagePlan not opened (CDP Chrome gone after session restart).
- PR descriptions updated on GitHub (copies: pr-806-body.md, pr-3056-body.md); they already describe the uncommitted fixes.
- Left: user commits + pushes both repos (messages suggested in chat); new SPA screenshots; pre-merge items (TEMP PR-2913 URL, temp commits 94aa717cc/6d303a29b, #806 conflict); Gemini replies (draft); no-permission user check.

## 2026-12-22 — local backend browser run
- All flows pass against the worktree backend on :5001 (tests.md). Fix during the run: stale chip class `e-badge-secondary` → `e-badge-gray` (looked like a normal chip).
- PR #2913 (cluster CRUD + `store-list/:id`) merged into develop today (`f45fc777e`); its preview is gone, so the TEMP URL in `getClusterStores` fails. Needs: develop → feature/manual-discount → feature/coupon, then point `getClusterStores` at `${nodeApiBaseURL}/console/cluster/store-list/${clusterId}` (decision pending with user).
- Local-only, never commit: `zwing-services-coupon` `nodemon.json`, `packages/data-schemas/src/core/tenant-options-factory.ts`; SPA `.env` points at localhost:5001 (gitignored; was pr-3056).

## 2026-12-22 — committed + pushed, PR comments answered
- Services `d61fe1a05` (never-commit files left out). SPA `af42dad77`, then `bfe120b0b` merges `feature/manual-discount` (24 commits; conflict in the preview URL line resolved keeping pr-3056). #806 now MERGEABLE. Coupon + manual discount + Stock Audit specs: 96 passed after the merge.
- Gemini threads on #806 answered (4 replies: list strings, DetailsView/FormView gone, DiscardDialog v-html). #3056: comment that the cast is in d61fe1a05; the manual-discount.ts points are still open on #3018 (not fixed there yet).
- PR descriptions updated (local-backend run, #2913 merged → cluster stores sidebar empty until develop is merged in and the TEMP URL reverted).
- Next: decision on develop merge + TEMP URL revert; no-permission role test; new screenshots; Jira (ask first).

## 2026-12-23 — services round 2 + cluster URL
- Services review round 2: `code-review/zwing-services-round2-findings.md`, all 5 fixed in `zwing-services-coupon`, uncommitted. New files: `apps/console-service/src/constants/coupon.ts`, `src/helpers/coupon-code.ts`, `tests/coupon-code.spec.ts`. The list API no longer returns `buyAssortments` (SPA list does not use it).
- SPA `getClusterStores` points to `${nodeApiBaseURL}/console/cluster/store-list/:id` again (TEMP pr-2913 URL gone), uncommitted. `.env` now uses pr-3056 (gitignored).
- develop (#2913 cluster) was merged into feature/manual-discount (`f7743eb4d`) and feature/coupon (`2bca7259d`); pr-3056 has the cluster route.
- Next: user says when to commit; PR #3056 needs a redeploy for the round-2 changes before preview testing.

## 2026-12-23 — base merged into feature/coupon (not pushed)
- SPA: `e958887aa` merges origin/feature/manual-discount (clean; brings cluster #762, batch/serial #802). Not pushed.
- Services: `2bd76e2e3` merges origin/feature/manual-discount; conflict in `libs/common/src/enums/permission.ts` (CouponPermissions vs Batch/SerialPermissions), both kept. Not pushed. Round-2 fixes still uncommitted on top.
- Base's own batch test files fail `tsc -p apps/console-service/tsconfig.app.json` (TS2554 arg counts; files identical to base; jest passes). Not ours.
- Full test run passed (see tests.md). SPA `.env` still points to localhost:5001.

## 2026-12-23 — pushed
- Services `ac4e37ffc` (round-2 fixes) + merge `2bd76e2e3` pushed to feature/coupon; SPA merge `e958887aa` pushed. feature/manual-discount untouched (user: do not change it).
- #3056 description updated (repository/helper split, round-2 test run); copy in `pr-3056-body.md`. #3056 MERGEABLE.

## 2026-12-23 — Himanshu's review of #806 handled (SPA, NOT committed)
- Base merged first: `9f245b1f4` merges origin/feature/manual-discount into feature/coupon (local only, not pushed; conflict in `src/router/customer-benefits.js`, user OK'd a merge commit).
- Pages instead of sidebars: `views/Coupon/ManageCouponGroup.vue` (`/new`, `/:id/edit`), `views/Coupon/CouponGroupSummary.vue` (`/:id/summary`, route name `customer-benefits-coupon-details` = menu `routes`). FormSidebar, DetailsSidebar, Coupon/ClusterStoresSidebar and their specs deleted (user OK).
- Shared: `composables/useRowConfirmActions.js`, `components/Cluster/ClusterStoresSidebar.vue` (also used by the Cluster list now), `Coupon/MappedRowChip.vue`, `Coupon/MappedRowPanels.vue`, `constants/rowActions.js`, `src/sass/coupon.scss`.
- Every point and its status: `code-review/zwing-console-spa-himanshu-round2.md`. AGENTS.md reverted here; the diff is in `agents-md-rules.patch` for its own PR.
- Not done (user: API changes later): mappings overwrite (#3056 update keeps a list not sent + SPA sends changed lists only). Manual Discount not switched to the composable.
- Tests: full vitest 188 files / 2174 passed; coupon/cluster/MD/stock-audit 27 files / 193; eslint + prettier clean; `vite build` OK. Browser on 5174 all pass (tests.md).
- PR #806 description: new draft in `pr-806-body.md`, NOT posted. GitHub replies to the threads not drafted/posted.
- Local env: coupon SPA `.env` now `VITE_SSO_CONSUMER_URL=http://localhost:5174` (was 5173, so 5174 logins went to 5173) and `VITE_NODE_API_BASE_URL=http://localhost:5001` (gitignored). Claude started console-service from `zwing-services-coupon` on :5001 (at `ac4e37ffc`; origin/feature/coupon has a newer merge `93cea95cd` whose #3056 preview deploy failed). Coupon Chrome: port 9334, profile `~/.cache/claude-coupon-chrome`.
- Next: user reviews + commits; then push, post the description and thread replies; then the API change for mappings.

## 2026-12-23 — round 2 committed, pushed, posted
- SPA feature/coupon pushed `1189e733b..0efe629c9`: 17e1ad87e (products grid id), e26f0790a (shared cluster panel), 711da93d3 (useRowConfirmActions), fdd437126 (pages), d1de26314 (AGENTS.md out), 0efe629c9 merges Himanshu's remote 1189e733b (PR_REVIEW.md only). Specs 27/193 on the head.
- #806 description posted (copy `pr-806-body.md`); 19 thread replies posted; summary comment 7997633027. Not replied: preview URL thread (still open).
- Next: #3056 API change for mapping lists (update keeps a list not sent) + SPA sends only changed lists; preview URL revert before merge; new screenshots.

## 2026-12-23 — mappings: update keeps lists not sent (NOT committed, user: "commit mat karna")
- Services (`zwing-services-coupon`, feature/coupon, uncommitted): `dtos/coupon-group.ts` id lists moved off the shared base; create keeps `[]` defaults, update has optional lists (`null`/missing = unset) via an `IdList()` decorator. `services/coupon-group.ts` update loads saved mappings once, validates only sent lists, sets only the flags of sent lists, rebuilds buy+get from saved rows when only one is sent. Repository `replaceMappings` leaves a table alone when its list is `undefined`.
- SPA (`zwing-console-coupon`, feature/coupon, uncommitted): `buildCouponPayload(form, id, original)` leaves out id lists equal to the loaded ones (sorted); ManageCouponGroup keeps `loadedForm`.
- Tests: services coupon unit 47/47, smoke 11/11, tsc app + test clean, eslint/prettier clean. SPA Coupon views + couponUtils + stores 23 files / 167 passed; eslint/prettier clean. Browser on 5174 all pass (tests.md; group 19 created and deleted by Claude).
- Deploy order: #3056 before/with #806 (old API would clear a list the SPA leaves out).
- Drafts updated (not posted): `pr-806-body.md` Known limitations, `pr-3056-body.md` update/DTO/tests.
- Next: user reviews + commits; post the updated descriptions; preview URL revert before merge; screenshots.

## 2026-12-23 — mappings change committed, pushed, posted
- Services feature/coupon pushed `93cea95cd..c3705549f` (feat(coupon): keep the mapping lists an update does not send). nodemon.json + tenant-options-factory.ts left uncommitted.
- SPA feature/coupon pushed `0efe629c9..b1b072edf` (feat(coupon): send only the mapping lists that changed on update).
- #806 and #3056 descriptions updated (copies `pr-806-body.md`, `pr-3056-body.md`). Reply on the #806 mappings thread (5031452464): discussion_r5035413526. #3056 has no open review threads.
- Next: preview URL revert before merge; new screenshots for #806; codeowner sign-off (user); Jira comment (ask first). Idea parked by user: status/delete on the summary page.
- 2026-12-23: SPA `e4adf4bd3` pushed — summary page shows Applicability inside the Coupon Information accordion (user trial, liked it; divider tried and dropped). #806 description line "Coupon Information and Applicability with `HeaderField`" not updated yet.

## 2026-12-24 — #797 composable merged + link + audit fields (NOT committed; user asks before commit/push/post)
- SPA (`zwing-console-coupon`): merge of origin/feature/manual-discount staged (conflict only in `useRowConfirmActions.js`, took #797's; `rowActions.js` identical). Unstaged on top: Coupon Code `RenderRouterLink` (ListView), summary audit fields (CouponGroupSummary), ListView spec (real DOM row click + link check), summary spec (+2).
- Services (`zwing-services-coupon`): details return `createdBy` / `updatedBy` names via `VendorAuthDbRepository` (as MD `f4e4e6a0e`); transformer + 2 unit tests. Services feature/coupon does not have MD's `f4e4e6a0e` merged (not needed for coupon).
- Tests + browser pass (tests.md). Draft reply for discussion_r5031452416 (edit comment 5034418712): `reply-composable-update.md`.
- Next on OK: commit merge, commit SPA changes, commit services, push both, edit the reply, update #806/#3056 descriptions.
- 2026-12-24 committed + pushed: SPA `e4adf4bd3..cd29985ed` (merge `952626e35` of #797's composable; `cd29985ed` code link + summary audit fields). Services `a309224a5..dfe7ed0b8` (origin had a new MD merge `a309224a5` by Ram; my commit replayed on top, coupon + MD unit 113/113, smoke 11/11). Reply 5034418712 on the composable thread edited. #806 and #3056 descriptions updated (also fixed the outdated "sidebars" note in #3056's deploy step).
- Next: preview URL revert before merge; screenshots for #806; codeowner sign-off; Jira comment (ask first).

## 2026-12-24 — form in one section
- SPA `feature/coupon` pushed `cd29985ed..318a57c55`: the New/Edit form's Applicability accordion was merged into Coupon Information (the summary already was, `e4adf4bd3`).
- #806 description: only the full-suite count (190 / 2190 on `318a57c55`) and the `tests/stores` wording were fixed.

## 2026-12-30 — staging merge + preview URL revert
- zwing-services #3056 merged (user).
- SPA `feature/coupon` pushed `318a57c55..4ffa9d7fc`:
  - `32f1fc689` merge of origin/staging (`9db381de6`). Conflicts with #824 (Alteration) in `dateFormatters.js` / `taxRecalculationHelpers.js`: kept staging's `formatDateOnlyWithTimezone`, renamed MD and Tax Recalculation callers + spec, dropped `formatTaxRecalDateTime`. #797 will hit the same conflict.
  - `4ffa9d7fc` preview workflow back to `https://stage-node-aks.api.gozwing.com`.
- Checks: full vitest 203 files / 2309 passed (3 skipped); `vite build` OK; eslint/prettier clean on changed files.
- Note: while #806 targets `feature/manual-discount`, its diff also shows staging changes.

## 2026-12-30 — Himanshu re-review of #806 (11 inline comments), committed in 70f65ecc1
Done in zwing-console-coupon (not committed):
- `suppressFilter: true` on Type / Assortment / Redemption Cluster(s); `maxWidth` on the Coupon Code link column (`COUPON_LIST_COLUMN_MAX_WIDTH`).
- Constants: `COUPON_OPTION_FIELDS` (constants/coupon.js), `COUPON_FORM_ROUTE_NAMES` (router/customer-benefits.js).
- Shared `.e-outline.locked-input` in styles.scss (Edit Batch `TrackingCodeFields.vue` + coupon); empty-chip padding moved to `.custom-dropdown-list.e-multiselect`; `src/sass/coupon.scss` removed.
- Update confirm uses `DialogComponent` (name rendered by the template, no escapeHtml).
- MappedRowChip: `TooltipWrapper`, `role=button`, `tabindex=0`, Enter/Space while available.
- Save opens the group's summary (create: `response.data.id`; update: route id), as Cash Points.
- Summary: card + header instead of the accordion.
- Renames: `views/Coupon/SummaryView.vue`, `components/Cluster/StoresSidebar.vue`, `utility/coupon/helpers.js` (+ specs). Component names kept.
- Checks: vitest 203 files / 2311 passed (3 skipped); eslint/prettier clean; vite build OK. Browser not run (5174 and 5001 down).
Open:
- Cluster stores permission: user chose option A (2026-12-30). Done: `MappedRowChip` opens a cluster only with `cluster.view` (CLUSTER_MODULE_KEY); otherwise the chip names the cluster, has no role/tabindex, and the tooltip says `getTooltipText('view', 'cluster stores')`. Assortments unaffected. vitest 203 / 2313 passed. PR #806 "Known limitations" text about the 403 must be updated when pushing.
- Shared summary-load composable: follow-up with #797 (Himanshu agreed).

## 2026-12-30 — #806 re-review pushed
- Pushed to origin/feature/coupon: `70f65ecc1` (Himanshu re-review fixes, option A for the cluster permission) and `0571ff2ad` (merge of origin/feature/manual-discount `bc85023b0`; took MD's versions of the 2 conflicted MD files; Coupon ListView imports `ROW_ACTION` from `utility/constants`).
- Tests on `0571ff2ad`: vitest 204 files / 2320 passed, 3 skipped; vite build OK.
- #806 description updated; replies posted on all 11 re-review threads.
- Shared summary load: #797 added `composables/useRouteRecord.js` (401b583f8). Merged into feature/coupon (269f40bc3); Coupon SummaryView switched in c92904c6c (empty answer → NOT_FOUND, as MD). Suite 205 files / 2328 passed, build OK, browser-checked on stage. Pushed; #806 description + thread 5095139107 updated.
- Next: Himanshu re-review; #797 merge; screenshots.
- Missed review correction on thread 5095155735: Himanshu said the summary accordion can stay (MD and most summaries use one). User chose to revert: d70eef428 puts the summary back in one open accordion. Suite 205/2328 passed, build OK, browser-checked. Pushed; description fixed; follow-up reply posted.
- Himanshu re-review on d70eef428 (review 6560806224): all 11 threads resolved; 2 new points. 72f300c2f caps a typed category at 200 (input maxlength + CATEGORY_TOO_LONG); shared empty-multiselect height checked (Stock Audit New Plan, Coupon form 40px; CheckBox ones unaffected). Merged #797 head ceec0d972 (200c2d0bb). Suite 206 / 2335 passed, build OK. Pushed; description + 2 replies posted.
- Follow-up (not this PR): Cash Points `.cash-point-inbound-locked-input` could use `.locked-input`.

## 2026-12-31 — same summary changes as #797
- Merged #797 head 1e4aaa954 (e7db790e2). 823347d2c: summary Options menu (Edit partner-only, Delete, Activate/Deactivate; per-permission disable + tooltip; useRowConfirmActions without grid + DiscardDialog; delete → list; status stays + refreshes Updated At/By) and not found → list (useRouteRecord onNotFound). fc19b46e3: no row number column in the list. 350a68174: utility/coupon/helpers.js → utility/couponHelpers.js (spec too).
- Suite 211 files / 2446 passed, build OK. Browser on stage: test group 21 (C7961QCV00001) created by me, deactivated/activated, deleted.
- Pushed; #806 description updated. No review thread for these (asked via the MD session for the user).
- 2026-12-31, NOT committed (user: don't commit): summary shows two grids side by side (about 60:40) instead of chips: assortments (ID, Name, Code) and clusters (ID, Name). A row click opens the same panels. New: `components/Coupon/MappedRowsCard.vue`, `MappedRowCell.vue`, `composables/useMappedRowAccess.js` (rules shared with MappedRowChip). Suite 212 files / 2452 passed, build OK, checked on stage with group 10. After commit: the #806 description still describes chips on the summary.
