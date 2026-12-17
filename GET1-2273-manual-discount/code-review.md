# Code review — GET1-2273 Manual Discount

One file per repo in `code-review/`; checklist: `../_template/code-review.md`.

| Repo | PR | Base | Last reviewed | File | Open findings |
|---|---|---|---|---|---|
| zwing-console-spa | #797 | `staging` | `26b90d25b` (2026-12-17) | [code-review/zwing-console-spa.md](code-review/zwing-console-spa.md) | 24 — Blocker 1 · Should fix 6 · Nit 16 · Question 1 |
| zwing-services | #3018 | `develop` | `cebbe20a5` (2026-12-17) | [code-review/zwing-services.md](code-review/zwing-services.md) | 17 — Blocker 1 · Should fix 6 · Question 2 · Nit 7 · Pre-existing 1 |
| zwing-web-pos | #931 | `staging` | `ad6a68cc0` (2026-12-17) | [code-review/zwing-web-pos.md](code-review/zwing-web-pos.md) | 11 — Blocker 2 · Should fix 3 · Nit 5 · Question 1 |

Cross-repo links:
- SPA #2 ↔ services #4: hidden or inactive saved allocations (frontend drops them, backend rejects them).
- SPA #3 ↔ services #3: date-only values shifted by time zone (display in SPA, `toDateOnly` in API).
- web-pos #3 ↔ services (core-billing): item list sends `description: ''`.
- Temp preview commits to revert before merge: SPA #1 and web-pos #2 (both point at services `pr-3018`).
