# zwing-console-spa#824 — feat(alteration)

### zwing-console-spa — reviewed at `0b0d776a8` (2026-12-28)

**Posted 2026-12-28** on head `3457c2144` (rechecked there): [review](https://github.com/Ginesys-One/zwing-console-spa/pull/824#pullrequestreview-6528310516). `3457c2144` also fixed the discard check on item edit and void.

Base `staging` at `04f39856e`, no merge conflicts. Compared with zwing-services#3169 at `5c44c3dd8`.
All 32 changed files covered; component styles only skimmed.

Run: ESLint ✅ · Prettier ✅ · alteration and grid specs 70/70 ✅ · build not confirmed (`jszpl` is not installed locally, unrelated to this PR) · browser no (app not run).
Every finding below is traced in the code, not reproduced in the app. Suggested fixes were not tried.

**This table has only new findings.** Himanshu's points are in a separate section below, marked "Already reported". Two rows touch his threads: #1 (his localhost point was fixed, this is a new URL) and #2 (he asked it as a question, the backend rule is new evidence).

| # | Label | File | Finding | Evidence | Suggestion | Status |
|---|---|---|---|---|---|---|
| 1 | **Blocker** | `stores/modules/alteration.js:12-13` | Every alteration and print call goes to the PR preview server. | `nodeApiBaseURL = 'https://pr-3169.stage-node.api.gozwing.com'`, with the env line commented out. The localhost URL was fixed in `88ef1088a`; the next commit, `0b0d776a8`, hardcoded this one. On any deployed build the module depends on a temporary preview. | Restore `import.meta.env.VITE_NODE_API_BASE_URL` before merge. | Posted |
| 2 | **Blocker** (SPA + backend) | `AlterationMoveSidebar.vue:46`, console-service `alteration.service.move` | The console can deliver a slip whose payment is pending, and the POS then has no way to collect it. | The POS API refuses this ("Collect the alteration payment before delivering it"), and migration `20261224120100` says a slip cannot move into such a stage unpaid. The console API calls the move task with no such check. The POS offers Collect payment only on a next or final step, and a delivered slip has neither. The detail API already sends `collectsPayment` on each step; the console ignores it. | Move the POS payment check into the shared `AlterationMoveTask`, so both apps follow it. In the panel, disable full delivery while a charge is due and say to collect it at the POS. Partial delivery can stay, as on the POS. The thread on this file was answered "deliberate"; please confirm with product given the rule above. | Posted as a [reply](https://github.com/Ginesys-One/zwing-console-spa/pull/824#discussion_r5072240480) in his thread |
| 3 | **Should fix** (SPA + backend) | `AlterationRemoveItemSidebar.vue:16` | Removing an unpaid item does not reduce the charge, though the panel says "the charges, tax and ready-by date are worked out again". | `AlterationItemRemoveTask` updates only status, delivery date and item count ("Billed totals are not touched"). `total` keeps the removed item, and that is the amount the POS collects. | Recalculate subtotal, tax and total in the task when the slip is unpaid. Until then, correct the text. | Posted |
| 4 | **Should fix** | `AlterationItemEditSidebar.vue:109`, `AlterationAttachments.vue:134` | Attachments uploaded while the user switches item tab or closes the panel are saved but not shown. | Tabs, Save and Cancel stay enabled during an upload. Both actions unmount `AlterationAttachments` (`:key="currentItem.id"`), and Vue drops an `emit` from an unmounted component, so `changed` never arrives. The page keeps the old list and count, and the user may upload the file again. | Report the uploading state to the panel and disable tabs and footer meanwhile, or run the upload in the panel. | Posted |
| 5 | **Should fix** | `AlterationItemEditSidebar.vue:289` | Changing only the delivery date can undo a tailor or service changed by someone else. | `services: next.services` is sent on every save, and the API writes whatever differs from the database. Example: panel opened with "Not assigned", the POS assigns a tailor, the console saves a new date: the tailor is cleared. `PR_REVIEW.md`: an edit sends only the changed fields. | Send `services` only when they changed, and then only the changed ones, as is already done for `deliveryDate`. | Posted |
| 6 | **Should fix** (security) | `AlterationServiceTypeSidebar.vue:95`, `ServicesView.vue:148`, `AlterationAttachments.vue:82` | User-entered names are rendered as HTML in the confirm dialogs. | `DiscardDialog` shows `message` with `v-html`. The service name, measurement name and attachment file name are not escaped. A file name with markup runs in the console user's browser when they click Remove. | Wrap the names in `escapeHtml()`, as `BarcodeLabels/LabelList.vue:34` does. | Posted |
| 7 | **Should fix** (SPA or backend) | `utility/alterationDetail.js:36-42` | Photos with a capital extension, such as `IMG_0001.JPG`, cannot be uploaded. | The console lowercases the extension and accepts the file. The upload-URL API compares image extensions without lowercasing (it does lowercase documents) and rejects it. | Lowercase it in `generic-media.ts` for images too, or in `alterationUploadNames`. Add a spec with `.JPG`. | Posted |
| 8 | **Should fix** (SPA + backend) | `ListView.vue:78, 243, 309` | Searching in the Status or Payment column with the text shown on screen finds nothing. | The single-column search runs `LIKE` on the stored code: "Ready for pickup" does not match `READY_FOR_PICKUP`, nor "In progress" `IN_PROGRESS`, nor "No Charge" `NO_CHARGE`. "All Columns" works for status because it also searches the stage name. | Search `stageName` for the Status column, and map or leave out Payment in the column list. | Posted |
| 9 | **Nit** | `ListView.vue:42`, `TailorsView.vue`, `ServicesView.vue` | A failed load looks like something else. | When the summary fails, `summary` is null and the cards show the loading skeleton forever. When tailors or services fail to load, the page says "No tailors yet" / "No services yet". | Separate error state with a retry. | Posted (in summary) |
| 10 | **Nit** | `ListView.vue:77, 198` | The cards and the Void toggle do not work together. | The counts always leave out void slips. With Void on, picking any card gives an empty list. | Hide or disable the cards while Void is on; `AgGridWrapper` has to report the toggle. | Posted (in summary) |
| 11 | **Nit** | `alterationDetail.js:114` | "Paid in full when the alteration was created" is wrong for slips paid later. | The POS can collect the payment at any later step. | "Paid in full". | Posted (in summary) |
| 12 | **Nit** | `save` in the item edit, service type and measurement panels; `runAction` in `DetailView` | No early return while a request runs. | They rely on the disabled button only. The tailor panel already has `if (!canSave.value) return`. | Add the same guard. | Posted (in summary) |
| 13 | **Nit** | `ServicesView.vue:70`, `AlterationServiceTypeSidebar.vue:93` | Two dialogs on one page share the id `discardDialog`, and their Delete / Remove buttons are not red. | Neither passes `dialog-id` or `variant="danger"`. The attachment dialog does pass the variant. | Set both props. | Posted (in summary) |
| 14 | **Nit** | `DetailView.vue:158` | A late response can show the wrong slip. | `load(id)` assigns the result without checking that `id` is still the current route id. | Ignore the result if the id changed, as `loadSummary` does on the list. | Posted (in summary) |

### Already reported by Himanshu (not new, do not post again)

For reference only: these are his threads on the PR, with their state in the code at `0b0d776a8`. They are not counted in the findings above.

| Point | Reported | State in the code |
|---|---|---|
| localhost URL | Already reported | Fixed. The preview URL added later is new: see #1 |
| Escaping in grid cells, double toasts, `SingleDatePicker`, route titles, invoice route by name, date range on tab switch, attachment confirm, paid item Remove, dead exports, same-name uploads, `fetchNodeGridList`, panels kept open on failure | Already reported | Fixed |
| **Permissions (Blocker)**: only view keys exist, in the UI and the backend | Already reported | **Open** |
| Discard check on forms | Already reported | **Open** (`useSidebarDiscard` already does this) |
| Screenshots missing | Already reported | **Open** |
| Payment pending on Deliver (Question) | Already reported | Answered as deliberate. New evidence in #2 |
| UI pass and reuse pass (decimal item count, raw due date, missing spaces, `HeaderField`, `EmptyState`, `PosMediaUpload`, …) | Already reported | Open |
| Design pass (header, colours, `-`, audit columns, timezone, duplication) | Already reported | Deferred by the author, no tracking issue linked |

### PR description

- [ ] Screenshots (already reported by Himanshu)
- [ ] "Build passes" is unticked (already reported by Himanshu)
- [ ] Deploy order with zwing-services#3169, and its migrations
- [ ] Tracking issue for the deferred items (already reported by Himanshu)

Local note: `src/stores/index.js` has an uncommitted `return true` in `getPermissionsByModule`. It is not in the PR, but permissions cannot be tested on this checkout while it is there.
