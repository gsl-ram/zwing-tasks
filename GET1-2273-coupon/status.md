# GET1-2273 — Coupon module (console-spa + zwing-services)

Jira: https://ginesysone.atlassian.net/browse/GET1-2273 (epic, shared with manual discount)
Phase: create/edit + details moved to sidebars (2026-12-21), not committed; browser check pending
Last updated: 2026-12-16

## Branches
| Repo | Branch |
|---|---|
| zwing-services | feature/coupon (based on feature/manual-discount) |
| zwing-console-spa | feature/coupon (based on feature/manual-discount) |

## Next step
- Menu + permissions already present on the stag tenant (vendor 105). Pending: user OK to test writes (create, edit,
  status, delete) on the shared staging DB; a no-permission user check.
- Then commit (both repos, branch feature/coupon), Jira comments, tickets to READY FOR QA.

## Blockers
- None. Note: the inherited commit 6d303a29b ("Temp: ... Change node api url. Revert it before merging") is in the SPA
  branch history (from feature/manual-discount).
