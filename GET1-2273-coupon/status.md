# GET1-2273 — Coupon module (console-spa + zwing-services)

Jira: https://ginesysone.atlassian.net/browse/GET1-2273 (epic, shared with manual discount)
Phase: all work committed and pushed (SPA 584564f3f, services 9ba5109bc); browser check pending
Last updated: 2026-12-22

## Branches
| Repo | Branch |
|---|---|
| zwing-services | feature/coupon (based on feature/manual-discount) — worktree `/var/www/zwing-services-coupon` |
| zwing-console-spa | feature/coupon (based on feature/manual-discount) — worktree `/var/www/zwing-console-coupon` |

From 2026-12-22 coupon work happens only in the worktrees above. The main checkouts (`zwing-console-spa`, `zwing-services`) are free for other modules.

## Next step
- Later: cluster chip → stores sidebar once the cluster module (PR #2913) is deployed.
- Menu + permissions already present on the stag tenant (vendor 105). Pending: user OK to test writes (create, edit,
  status, delete) on the shared staging DB; a no-permission user check.
- Then commit (both repos, branch feature/coupon), Jira comments, tickets to READY FOR QA.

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
