# Code review — GET1-2273 Manual Discount

One file per repo in `code-review/`; checklist: `../_template/code-review.md`.

| Repo | PR | Base | Last reviewed | File | Open findings |
|---|---|---|---|---|---|
| zwing-console-spa | #797 | `staging` | `26b90d25b` + uncommitted fixes (2026-12-18) | [code-review/zwing-console-spa.md](code-review/zwing-console-spa.md) | 24 — 22 fixed · Won't fix 1 (#10) · Deferred 1 (#1 preview URL) · Gemini replies to post (#24) |
| zwing-services | #3018 | `develop` | `f7743eb4d` (2026-12-23) | [code-review/zwing-services.md](code-review/zwing-services.md) | Round 2: 9 new, no Critical/Major · 🟡 #18-20 fixed (uncommitted) · 🔵 #21-26 open · still open from round 1: #8 codeowners, #17 separate ticket |
| zwing-web-pos | #931 | `staging` | `a0122dbd0` (pushed 2026-12-18) | [code-review/zwing-web-pos.md](code-review/zwing-web-pos.md) | 1 open, 1 deferred — Question 1 (#11 Electron) · Deferred 1 (#2 preview URL, revert before merge) |

Cross-repo links:
- SPA #2 ↔ services #4: hidden or inactive saved allocations (frontend drops them, backend rejects them).
- SPA #3 ↔ services #3: date-only values shifted by time zone (display in SPA, `toDateOnly` in API).
- web-pos #3 ↔ services (core-billing): item list sent `description: ''`; fixed in core-billing (`e9a8f1d37`, deployed to preview pr-3018).
- Temp preview commits to revert before merge: SPA #1 and web-pos #2 (both point at services `pr-3018`).
