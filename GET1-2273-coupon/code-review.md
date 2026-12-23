# Code review index — GET1-2273 Coupon

Findings live in `code-review/<repo>.md` (Status: Open / Fixed (`<commit>`) / Won't fix / Not a bug). Checklist: `../_template/code-review.md`.

| Repo | PR | Base | Last reviewed | File | Open (B / S / N / Q) |
|---|---|---|---|---|---|
| zwing-console-spa | #806 | feature/manual-discount | `584564f3f` (2026-12-22) | `code-review/zwing-console-spa.md` | 2 / 0 / 0 / 0 (blockers are pre-merge items; rest fixed in `af42dad77`) |
| zwing-services | #3056 | feature/manual-discount | `9ba5109bc` + staged cast fix (2026-12-22) | `code-review/zwing-services.md` | 0 / 0 / 0 / 0 (fixed in `d61fe1a05`, #5 won't fix, #6 user, #7 PR note) |
| zwing-services (round 2) | #3056 | feature/manual-discount | `2bca7259d` (2026-12-23) | `code-review/zwing-services-round2-findings.md` | 0 open: all 5 fixed in `ac4e37ffc` (template `_template/code-review-pr.md`) |

Round 1 (2026-12-22) was written by two reviewer subagents from the code. The main session checked the Should-fix items against the code: SPA 3/4/5 and services 1 (no v_id on assortments; legacy filtered by `Auth::user()->v_id`) and 2 are real.

Browser run the same day passed all flows (see `tests.md`).

## Cross-repo links
- SPA "edit fails on stale mappings" ↔ services "edits fail on already-saved mappings": the backend must accept ids already saved on the group, and the SPA should mark stale chips. Same fix as manual discount SPA #2 ↔ services #4.
- SPA "edit enabled for every coupon type" ↔ services update refuses non-PARTNER (400).

## 2026-12-23 — Himanshu's review of SPA #806
See [code-review/zwing-console-spa-himanshu-round2.md](code-review/zwing-console-spa-himanshu-round2.md): handled, uncommitted; the mappings API change is deferred.
