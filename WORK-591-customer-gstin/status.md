# WORK-591: customer GSTIN endpoints

Ticket: https://works.ginesys.one/team/work/WORK-591
Phase: in review
PR: https://github.com/Ginesys-One/zwing-services/pull/3202 (base `develop`)
Web POS PR: https://github.com/Ginesys-One/zwing-web-pos/pull/955 (base `staging`)
Last updated: 2026-12-30

Reviewer: Chetan Bohra. Verify: Lakshay Sharma. Suggested target: 2027-01-05.

## Branches
| Repo | Branch | Worktree |
|---|---|---|
| zwing-services | `feature/WORK-591-customer-gstin` (from `origin/develop`, bafdceb82) | `/var/www/zwing-services-customer-gstin` |
| zwing-web-pos | `feature/WORK-591-customer-gstin` (from `origin/staging`, 2eaca952d) | `/var/www/zwing-web-pos-customer-gstin` |

## Current state
PR #3202 is open. A second commit (rename `deleted_at` to `is_deleted`, plus the Gemini comment fix) is pushed, and the PR description covers both migrations and the PHP impact.

Both migrations have run on tenant 153 (Integration Staging Test Org).
Pushed: D and C GSTINs in the API (zwing-services), and the Web POS integration (zwing-web-pos).

Local test setup: Web POS on 8081, pos-service on 5001, and a small proxy on 5050 (`/pos/*` to local, the rest to stage), because login and token refresh live in common-service. `VUE_APP_NODE_API_BASE_URL` in the Web POS worktree points to the proxy.
Chrome profile for tenant 153: `~/.cache/claude-webpos-chrome-153`.

## Next step
- **Before merging the Web POS PR**: set `VUE_APP_NODE_API_BASE_URL` in `.github/workflows/stage-preview-deployment.yaml` back to `https://stage-node-aks.api.gozwing.com` (now points to the PR 3202 preview, marked TODO).
- Test on the preview: https://pr-955.stage-v2.pos.gozwing.com, tenant 153.
- Review of both PRs. Release order: migrations, pos-service, Web POS.
- Not checked yet: desktop app, printed invoice, pos-service boot smoke test, full unit lane.

## Blockers
None. PHP code will not be changed (deprecated, see decisions.md). Clients still on PHP for GSTINs (the KMP app) break on a tenant once the rename runs there.

## 2026-12-31
- PR #955 conflict with staging (#948) resolved in 725c4eb9b; format fix from the review in f42435372. Both pushed after the Playwright run (see tests.md).
- Open: Himanshu asks to drop the `is_deleted` rename from #3202 (Ramdayal to decide).
