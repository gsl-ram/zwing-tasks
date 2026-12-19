# GET1-2273 — Manual Discount migration (epic)

Jira: https://ginesysone.atlassian.net/browse/GET1-2273
Phase: testing (main work done, one open issue)
Last updated: 2026-12-14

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
