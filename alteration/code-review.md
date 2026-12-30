# Code review — Alteration (no Jira ticket linked)

| Repo | PR | Base | Last reviewed | Findings | Open |
|---|---|---|---|---|---|
| zwing-web-pos | [#945](https://github.com/Ginesys-One/zwing-web-pos/pull/945) | staging | `2b33ec248` (2026-12-28) | [zwing-web-pos.md](code-review/zwing-web-pos.md) | 1 Blocker, 11 Should fix, 14 Nit, 2 Question |
| zwing-console-spa | [#824](https://github.com/Ginesys-One/zwing-console-spa/pull/824) | staging | `0b0d776a8` (2026-12-28) | [zwing-console-spa.md](code-review/zwing-console-spa.md) | 2 Blocker, 6 Should fix, 6 Nit (all new; Himanshu's points are listed separately and not counted) |
| zwing-services | [#3169](https://github.com/Ginesys-One/zwing-services/pull/3169) | develop | not reviewed (read for the contract only) | - | - |

Cross-repo: web-pos #4 needs `customerId` in the services detail API; web-pos #16 depends on the tax TODO in `alteration-create.ts`. SPA #2, #3, #7 and #8 need or may need services changes; SPA permissions need new keys in services.
