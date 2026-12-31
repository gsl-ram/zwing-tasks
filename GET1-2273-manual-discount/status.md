# GET1-2273 — Manual Discount migration (epic)

Jira: https://ginesysone.atlassian.net/browse/GET1-2273
Phase: testing (main work done, one open issue)
Last updated: 2026-12-23

## Branches
| Repo | Branch |
|---|---|
| zwing-services | feature/manual-discount |
| zwing-console-spa | feature/manual-discount |

## Current state
Manual Discount legacy → console-spa + zwing-services migration is complete. One issue remains (details pending from user).

## Next step

## Blockers

## 2026-12-16
- Added Updated On / Updated By to the list (services + SPA, uncommitted). updated_by is set on save, activate/deactivate and delete.
- New migration database/schema/tenant/20261216120000_manual_discount_updated_by.sql — NOT run; Butler must run it.
- GET1-2662 analysed: apply fails only when the customer's CRM group has allowManualDiscountPerItem explicitly false (core-billing cart-service check); POS list does not check it. Fix pending user decision.

## 2026-12-17 — self-review of zwing-services #3018
- Findings in `code-review/zwing-services.md`. Top items: #1 offline POS sync misses edits (kept allocations get no `updated_at` bump), #2 delete hard-deletes allocations, #3 `toDateOnly` off by one day when server TZ is UTC, #4 saved-but-hidden allocation ids rejected (backend half of SPA #2).
- Gemini #1/#2 are false positives; reply on the PR.
- Nothing fixed yet; waiting for go-ahead.

## 2026-12-17 — review of zwing-web-pos #931
- Findings in `code-review/zwing-web-pos.md`. Blockers: PR conflicts with staging in `PaymentMethods.vue` (exchange-rate squash merge), and the preview workflow points at `pr-3018`.
- GET1-2662 browser-tested OK (Ram Test blocked, Ayush 8871876998 allowed). Note: Ayush 8871872629 is in group "lakshay" with both flags off.

## 2026-12-18 — web-pos re-review at `63200b714`
- Conflict with staging resolved, but `PaymentMethods.vue` got back `:selected-label` that #929 removed (NaN amount bug) → web-pos #12, restore staging's file.
- Rest of web-pos findings (#2–#11) still open.

## 2026-12-18 — fixes after web-pos re-review (uncommitted, user commits)
- web-pos (staged): `PaymentMethods.vue` restored from staging (#12); tooltip fix in `CartProductDetailSidebar.vue` + `CustomerInfoCheckout.vue` (#13: bootstrap-vue keeps the old title when it turns null → keep title, toggle `disabled`).
- services (unstaged): `packages/core-billing/src/services/manual-discount.ts:99` returns the description; new `packages/core-billing/test/manual-discount-item-list.test.ts` (2 tests). core-billing is shared (Electron) → codeowner OK.
- Browser-verified on localhost:8081. Still open in web-pos: #2 preview workflow revert, #4 PR description, #5 Gemini replies, nits.

## 2026-12-18 — web-pos fixes round 3 (uncommitted)
- #6 discountValueLabels computed, #8 disabled look + not-allowed cursor (children forced pointer), #9 message wording, #10 tooltip left/noninteractive. #7 won't fix (matches existing pattern). #2 preview URL deferred by user until merge.
- Browser tests: start Chrome with background-throttling flags (see memory), else tooltips linger (rAF off).
- Pending: #4 PR description + #5 Gemini replies (drafts in chat; need OK to post), #11 Electron question.

## 2026-12-18 — console + services review fixes (uncommitted)
- SPA: all 24 review points handled (#10 won't fix, #1 deferred) + Applicable Level filter. Browser-tested on local SPA with local console-service (:5001).
- Services: #1 #2 #3 #4 #6 #9–#11 #13–#16 fixed, #5 gone after develop merge, #12 won't fix. New bug found by the smoke test and fixed: `/update` without id created a discount.
- Test data: discount 115 "Claude QA 18 Dec - delete me" created and soft-deleted on the local backend's DB.
- Open: Gemini replies (SPA 4, services 6), codeowner tag (services #8), Electron owner OK for #1/#2, separate ticket for the shared date filter bug, PR descriptions, Butler migrations.
- Do not stage `nodemon.json` / `tenant-options-factory.ts`.

## 2026-12-22 — Himanshu review round (Console #797 + WebPOS #931)
- Console (uncommitted): AllocationStep.vue extracted from FormSidebar (+ AllocationStep/FormSidebar specs, 11 tests), getHiddenSavedIds util, notifyUnlessHttpError on option/assortment load, CUSTOMER_BENEFITS_BREADCRUMB rename, TODO on preview URL. eslint/prettier clean, vitest 75/75. Not browser-tested yet.
- WebPOS (uncommitted): DISCOUNT_VALUE_TYPE.PERCENTAGE instead of "P"; hardcoded colours -> SCSS vars + theme-dark variants (ManualDiscount.vue, CartProductDetailSidebar.vue).
- Pending: resolve 4 conflicts with staging #918 (message.js, CustomerInfoCheckout, CartProductDetailSidebar, CartTable) — user decides; walk-in/placeholder group policy decision; draft GitHub replies (post only with OK).
- 2026-12-22 browser test: Console allocation step (select/deselect, saved store on other page kept, STORE->CG switch dialog Cancel/Yes, saved CGs preselected, hidden-CG note via intercepted response, GV breadcrumb) all OK. WebPOS item MD list "% OFF" + badge colours OK; dark theme: active row stays light, so dark colours only on non-active rows; CartProductDetailSidebar dark override dropped (inputs stay white in dark theme).
- 2026-12-22 committed+pushed: Console 2c796fc9f (rebased on Himanshu's staging merge e932f1014), WebPOS 873a94961 + 4f1cbbdf6 (prettier + TODO on preview URL). Replied to all Himanshu threads on #797 and #931, posted summary comments, updated both PR descriptions (threads not resolved; preview-URL threads stay open).
- WebPOS promised follow-ups: merge staging + resolve #918 conflicts (keep both checks), rerun build/specs, check PaymentMethods.vue; test exchange/order/adaptive; check Bill Discount span spacing on small till; ask Electron owner about group policy; walk-in policy decision with product.
- 2026-12-22 WebPOS staging merge (user ran it): conflicts resolved, NOT staged/committed. message.js keeps the 2 group messages (ITEM_LEVEL_MANUAL_DISCOUNT_DISABLED dropped, staging uses SETTING_DISABLED); CartTable: setting check then group check; CartProductDetailSidebar: mapState+mapGetters + our import; CustomerInfoCheckout: span tooltip wrapper + button uses isBillDiscountBlocked || !group, settingTooltip title; group tooltip hidden when the store setting is off; ctrl+5 guard checks both. jest 15/299 pass, build OK, PaymentMethods.vue == staging. Browser test pending (#918 changes login).
- 2026-12-22 WebPOS browser test after staging merge (Ayush = allowed, Ram 7004140477 = both flags off, bill setting toggled in memory and restored): all OK. Updated #931 summary comment (conflicts resolved, modes, span spacing) and description (#918 interplay + re-check list). Merge still NOT committed — user to commit + push (comment says "going up with the merge commit").
- 2026-12-22 full manual test run done; results in tests-console.md / tests-webpos.md, summary in tests.md
- 2026-12-22 user withdrew the "no specs in WebPOS" rule; WebPOS PR comment deleted by user, to be reposted after this round.
- WebPOS (uncommitted): restore paths now check the group (CartTable.restorePendingItemLevelDiscountSidebar, CustomerInfoCheckout.restorePendingBillLevelDiscountSidebar); prettier wrap on the ctrl+5 guard; new spec tests/unit/manualDiscountGroupPolicy.spec.js (48 tests: getters, CartTable guard + restore, checkout button/tooltip/ctrl+5/restore, product sidebar tooltip, value badge). Mutation check: removing the restore guards fails exactly the 2 restore tests. jest 16 suites / 347 pass, build OK, eslint 29 errors = same as staging (none new).
- Browser: Order mode PASS (Ram blocked item+bill incl. tooltip and ctrl+5; Ayush opens both). Exchange: manual discounts are off by design (no item detail, bill promos/discount/coupon disabled) so nothing to enforce. Small till: Bill Promos/Bill Discount/Coupon keep a 36px step at 1024x768, 1280x720, 1400x863. POS restored to Billing + Ayush + IMPORT_2 ₹200.
- Electron: answered from code — zwing-webpos-electron uses @ginesys-one/core-billing 0.0.466-develop, whose cart/order services apply the same group flags (Offline channel exempt). Not run in the desktop app.
- Still open: adaptive mode (needs adaptive setup), walk-in policy (product), "two sources" for the group (list call's customerGroupId is Himanshu's pre-existing code; walk-in sends no group to the list but the policy uses the placeholder's group — product decision).
- Cypress for console started then paused by user: untracked cypress/support/session.js and cypress/support/manual-discount/data.js in zwing-console-spa (cypress.config.js reverted by user).
- 2026-12-22 WebPOS committed+pushed 40c8c7892 (restore group check, prettier wrap, manualDiscountGroupPolicy.spec.js). Posted: reply on customer.js tests thread, new summary comment 7946373205 (done items only), PR description updated (tests checked, restore, modes, spacing, 347 tests, build). Not mentioned on PR by user's choice: adaptive, walk-in/two-sources, preview URL revert.
- 2026-12-23: zwing-services #3018 re-reviewed at f7743eb4d (code-review/zwing-services.md round 2): no Critical/Major; 3 Minor (#18 gstin import-order from merge, #19 silent CRM catch, #20 IsDateString accepts datetime), 6 Suggestions. Unit 60/60, smoke 10/10, core-billing 201/201, tsc OK. Nothing posted on GitHub.
- 2026-12-23: Fixed #18 (gstin files restored to develop), #19 (CRM warn log), #20 (date-only @Matches) in zwing-services, NOT committed (user asked). Unit 62/62 (+TZ=UTC), gstin spec OK, tsc OK.
- 2026-12-23: Browser re-test (Console :5173 → local services :5001 with uncommitted #18-20): C-97..C-104 PASS. Test records 118/119 created and deleted by Claude.

## 2026-12-23 — Console: sidebars replaced by pages (Himanshu review on #797), committed locally (17e72c9f1, 9062d62d9, 60f729991), pushed
- New/Edit: `views/ManualDiscount/ManageManualDiscount.vue` (`/new`, `/:id/edit`). Details: `views/ManualDiscount/ManualDiscountSummary.vue` (`/:id/summary`, the path Himanshu gave). Layout follows Tax Recalculation. FormSidebar, AllocationStep and DetailsSidebar removed.
- Later the same day (user's points): Discount Code is the link in the list, Name is plain text; the question before switching Allocate To is back (lost in the refactor). Tests C-119..C-123.
- Stores and customer groups use the shared `AllocatedStores` through `components/ManualDiscount/AllocationCard.vue`; its new props are opt-in.
- All other review points on #797 handled: see `code-review/zwing-console-spa.md`. Tests C-105..C-118 in `tests-console.md`; test record 121 created and deleted by Claude.
- Services: new tenant migration `20261223120000_manual_discount_menu_routes.sql` (NOT run; committed locally ac9d2ff99, pushed). Until Butler runs it, the menu icon is not highlighted on New, Edit and Summary.
- WebPOS #931: review fixes pushed in 1e747ee21, all three comments answered. Badge, blocked customer, and untag checked in the browser (2026-12-23). Untag keeps the item discount.
- Do not commit `src/stores/index.js` (user's local permission bypass).
- #797: description updated, 21 review threads answered (not resolved; the preview URL thread stays open). #797 conflicts with staging in PR_REVIEW.md only; the user merges. New screenshots in pr-797-screenshots/.
- 2026-12-23 #797 re-check: no new comments. Pushed in 0d45b408e: Discount Code is a real link (RenderRouterLink), Allocated To is plain text, two leftover constants moved. Gap found: the summary has only Created At; Created By and Updated At/By need the details API (#3018).
- Open: walk-in rule (product), export has only loaded rows (shared grid), preview URL revert before merge, `npm install` for `jszpl`.

## 2026-12-23 — audit fields on the summary page
- services `f4e4e6a0e` (#3018): the details API returns createdBy, updatedAt and updatedBy (names).
- console-spa (#797): the summary page shows all four audit fields. Spec added in tests/components/ManualDiscount/.
- Tested with a local console-service. The deploy run 51340644147 passed (image pr-3018-stage-7ccce0013), but the preview still answered with the old API 11 minutes later: check the console-service pod (`az login` needed for kubectl).

## 2026-12-24 — shared list composable (#797)
- `useRowConfirmActions` + `constants/rowActions.js`: from feature/coupon, extended with bulk actions; the Manual Discount list uses it. Pushed, reply posted on the ListView thread.
- Browser-tested on 5173 with temporary discounts (ids 122, 123 and "ClaudeRowAct C"), all deleted again.
- Next: the coupon session merges feature/manual-discount into feature/coupon and keeps #797's version of both files. Merge #797 with a merge commit (not squash), then point #806 at staging.

## 2026-12-30 — merged backend, second review of #797 and #931
- #3018 and #3056 are merged to develop. The preview URL is back on staging in #797 (`2cfb4767a`) and #931 (`00c424660`). #931's description is updated.
- #797, review of 2026-12-30: all fixes and nits are pushed in `bc85023b0`, replies posted on 8 threads. Details in code-review/zwing-console-spa.md.
- #797: `router/gift-voucher.js` is back to staging (GV Invoices is under Invoices & Customers), replied. Valid Upto before today on edit: kept allowed as in legacy, replied.
- #797: `composables/useRouteRecord.js` (shared summary load) added in 401b583f8, Manual Discount summary uses it, replied. Next: Coupon session merges this branch and switches its summary (user decides when). Browser check on real staging data skipped, as the user asked; checked with a mocked API only.
- #931: product decision (via the user, 2026-12-30): a walk-in bill (nobody tagged) may get an item manual discount; the server already allows it. Changed only the item getter in `src/store/modules/customer.js` + spec, pushed in daa53a757, description updated, replied. Bill discount unchanged (POS and server follow the placeholder's group): left as is unless product asks for it (user, 2026-12-30). Results in tests-webpos.md.
- Found while testing (older than this change): after a new login POS shows no customer, but the server cart keeps the old one, so an item discount can be refused with "Customer is not eligible for item level discount".
- Coupon session, after #797 is pushed: `constants/rowActions.js` moved to `utility/constants.js`, `manualDiscountUtils.js` to `manualDiscount/helpers.js`; use `labelColumn` from `gridCellRenderers.js`.

## 2026-12-30: #797, Himanshu's re-review nit (comment 5098506165)
- `DiscountFields.vue` no longer uses v-model on the `form` prop: it emits, and `ManageManualDiscount.vue` updates the form. New spec `tests/components/ManualDiscount/DiscountFields.spec.js`.
- Tested on stage data (C-125..C-130). Pushed as `ceec0d972`; replied on the comment.
- #823 (Stockpoints) uses the same prop names now, but conflicts with #797 in 4 files; merge #797 first.
- Coupon session told after the push (#806 is stacked on this branch).

## 2026-12-31: WebPOS loader in the Manual Discount sidebar (`054ee912e`, pushed)
- `src/components/ManualDiscount.vue` shows `Loading` in the central section while the discount list loads (item and bill). New spec `tests/unit/manualDiscountListLoader.spec.js`; 623 tests pass. Checked in the browser with a delayed mock list, not with stage data (login had expired).

## 2026-12-31: #797 pushed at `eecb23a26`
- Helpers moved to `src/utility/manualDiscountHelpers.js` (spec moved too); row number column removed from the list; `AGENTS.md` lists the shared code (needs Himanshu's approval as code owner). Description updated. 2362 tests pass.
- Coupon (#806) must take this in: its branch still has the old helpers path.

## 2026-12-31 (later): #797 pushed at `1e4aaa954`
- Assortment field after Discount Value; the summary opens the list when the record is not found; Options menu (Edit, Delete, Activate/Deactivate) on the summary. Description updated.
- Not checked in the browser by Claude (test login expired): the Options menu and the redirect.
- Coupon (#806) took in `1e4aaa954` and got the same Options menu, redirect, list column and helpers changes (`350a68174`, reported by the Coupon session).

## 2026-12-31: zwing-services follow-up (uncommitted)
- Worktree `/var/www/zwing-services-manual-discount`, branch `feature/WORK-91-manual-discount-not-found` from develop `bc2b9a07d`.
- 404 messages: "Manual discount not found", "Coupon group not found".
- New migration `20261231120000_rename_coupons_menu.sql`: sidebar menu "Coupons" -> "Coupon Group". NOT run; Butler must run it.
- Committed (`bce10e2f2` messages, `b53d07765` migration), pushed, PR zwing-services #3216 -> develop opened. Needs codeowner approval.
- #3216: develop merged in, pushed; replied to Gemini (name condition kept on purpose). Waiting for codeowner approval.

## 2026-12-31: sanity test on staging (stage-v2, tenant 105)
- #797 and #806 merged to staging and deployed. Services #3216 not merged yet.
- Manual Discount and Coupon: list, search, sort, create, edit, status change, delete, Options menu, redirect for a missing record all pass. Test records (discounts 132, 133 and one with a customer group; coupon 25) deleted.
- Noted: a new coupon group has no Updated By until its first edit; Manual Discount fills it on create.
