# Code review — <JIRA-KEY> <short name>

Modelled on Himanshu's reviews (e.g. zwing-console-spa#784). Review one repo at a time.

**Layout in the task folder:**
- `code-review.md` — index only: one row per repo (PR, base, last reviewed commit, link, open counts)
  plus cross-repo links between findings (e.g. "SPA #2 ↔ services #4").
- `code-review/<repo>.md` — one file per repo (`zwing-console-spa.md`, `zwing-services.md`,
  `zwing-web-pos.md`, …) with the Findings section below. A new review round goes on top as a new
  `### <repo> — reviewed at <commit>` section; older rounds stay for history.
- Keep the **Status** column up to date: Open / Fixed (`<commit>`) / Won't fix (reason) / Not a bug,
  and refresh the open counts in the index.

## How to review

- **Scope:** `git diff origin/<base>...HEAD` per repo (SPA → `staging`, services → `develop`,
  web-pos → its base). Read every changed file in full, not just the hunks.
- **Check the contract across repos:** open the backend PR next to the frontend one
  (field names, camelCase keys, nullable fields, decimals returned as strings, error codes).
- **Run it:** lint, prettier and the specs for the changed files; then the browser against
  the matching backend. Say in the summary what was and was not run.
- **Every finding gets a label:**
  - **Blocker** — must not merge (breaks other envs, data loss, security).
  - **Should fix** — wrong behaviour a user or QA will hit.
  - **Nit** — style, reuse, naming, a11y, small UX.
  - **Question** — needs a product/backend decision.
  - Add `(backend)`, `(follow-up, not for this PR)`, `(UI)` where it helps.
- **Every finding gets evidence:** the inputs and what happened (a small table of values works
  well), or say "from the code, not tested".
- **Every finding gets a fix:** a concrete suggestion, ideally the shared helper or file that
  already does it, and a ```suggestion block when it is a one-liner.
- Flag unrelated changes that slipped into the branch, and bot comments (Gemini) left unanswered.

## PR level (all repos)

- [ ] Description: related PRs (services / SPA / web-pos), deploy order, every migration and
      seeder to run (Butler), "log in again" if permissions change.
- [ ] Screenshots section filled (list, form, dialogs, details).
- [ ] Manual testing says what was checked: roles (incl. one without permission), timezones,
      failed API, empty list.
- [ ] Temp commits reverted (e.g. preview `VITE_NODE_API_BASE_URL` in
      `.github/workflows/stage-preview-deployment.yaml`).
- [ ] No unrelated changes; no never-commit files (`tenant-options-factory.ts`, `nodemon.json`, `.env`).
- [ ] Jira tickets referenced; checklist items (build, staging) honestly ticked.

## zwing-console-spa (Vue 3) — read `AGENTS.md`

- [ ] Reuse shared pieces: `AgGridWrapper`, `SidebarWrapper`, `DiscardDialog`, `SingleDatePicker`
      (`cssClass`, `clear()`), `dateTimeCellRenderer`, `escapedTextCellRenderer`,
      `mapNodeListResponseForGrid` (not `mapNodeListRowsForGrid(body, row => row)`),
      `src/sass/_status-toggle.scss` (no copied styles).
- [ ] User-entered text in grids uses `escapedTextCellRenderer`; HTML strings built by hand escape values.
- [ ] Toasts: `createNotification('TOAST', msg, 'success' | 'warning' | 'danger')` — no `'error'`, no `'MESSAGE'`.
- [ ] Errors: `notifyUnlessHttpError` in catch; 404 (deleted by someone else) refreshes the list /
      closes the form.
- [ ] Save/confirm handlers guard against double submit (`if (isLoading) return`).
- [ ] Grid columns: audit columns named and ordered **Created At, Created By, Updated At, Updated By**;
      column "Actions"; key column pinned left, Status + Actions pinned right.
- [ ] Date columns: no `cellDataType: 'date'` together with a `valueFormatter` (filter builder breaks);
      date-only values (`YYYY-MM-DD`) not shown with a time or shifted by timezone.
- [ ] After status change / save, the grid reloads so Updated At/By show the change.
- [ ] Empty-state text suits view-only users ("… will appear here once they are added").
- [ ] Route `meta`: `requireAuth`, `title`, `moduleKey`, `permissionKeys`, breadcrumb ending in
      "List" (last item `disabled: true`).
- [ ] Permissions checked on route **and** on each action/button.
- [ ] Constants in `src/constants/<module>.js`; utils keep only logic.
- [ ] Forms: `<label for>` / `id` pairs; each `DiscardDialog` on a page has its own `dialog-id`;
      no undefined classes (`fs-medium` does not exist — use `fw-medium`); error red via `e-error`,
      not `--bs-danger` + `!important`; no reaching into child `$refs`.
- [ ] Specs in `tests/` mirroring `src/`, `@/` imports.
- [ ] Timezones: "today" and dates sent to the API agree with the backend (IST).

## zwing-services (NestJS) — read `AGENTS.md`

- [ ] Existing files/controllers/migrations not modified without codeowner sign-off; additive only.
- [ ] Controller → service → repository; `RestController`, `@Validate(Dto)`, `ResponseSerializer`.
- [ ] DTOs: class-validator on every field, limits (max ids, decimals, lengths), camelCase.
- [ ] Transformers `pick` every field the frontend needs (new columns added to the transformer too).
- [ ] List APIs: numeric sort on VARCHAR numbers; date filters through `filter-query-builder.ts`
      (`new Date('YYYY-MM-DD')` is UTC midnight, not IST); searchable fields exist in the column map.
- [ ] Writes in a transaction; all-or-nothing for bulk; `updated_at` / `updated_by` set on every write
      (status change and delete included).
- [ ] 404 for missing ids, 400 with a clear message for rule failures; tenant-scoped lookups.
- [ ] Migrations: tenant folder, idempotent (`information_schema` check), header with `created_by`;
      seeders for new permissions/menus. Never run them locally — Butler does.
- [ ] Jest specs for rules and edge cases; `tsc` and eslint clean on changed files.
- [ ] POS impact: sync queries (`updatedAt`), core-billing checks, decimals as strings.

## zwing-web-pos (Vue 2)

- [ ] Run the repo's own prettier (`node_modules/.bin/prettier`); do not reformat whole files.
- [ ] ESLint: compare errors before/after — many files already have errors; only new ones count.
- [ ] Modes: online, offline (`system/isOffline`), Electron adaptive; behaviour matches the backend
      in each.
- [ ] Customer data: tagged CRM customer and the dummy/placeholder customer both handled.
- [ ] Every entry point covered (buttons, shortcuts like Ctrl+5, sidebars, modals).
- [ ] Disabled buttons: tooltip/`title` on a wrapper (disabled elements get no mouse events).

## Findings (goes in `code-review/<repo>.md`)

### <repo> — reviewed at `<commit>`

Run: lint ✅/❌ · prettier ✅/❌ · specs N/N · browser yes/no (against which backend)

| # | Label | File:line | Finding | Evidence | Suggestion | Status |
|---|---|---|---|---|---|---|
| 1 | | | | | | Open |

### PR description

- [ ]
