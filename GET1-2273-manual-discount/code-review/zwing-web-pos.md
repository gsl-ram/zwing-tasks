# Code review — zwing-web-pos — GET1-2273 Manual Discount

PR: zwing-web-pos#931 · base `staging` · branch `feature/manual-discount` · checklist: `../../_template/code-review.md`
Status per finding: Open / Fixed (`<commit>`) / Won't fix (reason) / Not a bug.
Each new review round goes on top as a new `### … reviewed at <commit>` section.

### zwing-web-pos #931 — re-review at `63200b714` (2026-12-18)

Run: PR is now `MERGEABLE` (state `BLOCKED` = waiting for an approving review) · `git merge-tree` with staging: clean ·
eslint: no errors on changed lines (all old) · checks: CodeQL ✅, deploy ✅, SonarCloud **cancelled** ·
manual-discount files unchanged since `ad6a68cc0` (only staging's `message.js` additions came in).

| # | Label | File:line | Finding | Suggestion | Status |
|---|---|---|---|---|---|
| 12 | **Blocker** | `src/components/PaymentMethods.vue:387-389` | The conflict resolution brought back `:selected-label="selectedExchangeRate && selectedExchangeRate.symbol"`. Staging removed it on purpose in #929 (`d80f3dc25`, from `6e5312529`): *"drop selected-label, which added the current currency back without its rate and made the amount NaN"*. This PR now undoes that exchange-rate fix: 3-line diff in a file this feature does not touch. | `git checkout origin/staging -- src/components/PaymentMethods.vue`. After that, `git diff origin/staging...HEAD -- src/components/PaymentMethods.vue` must be empty. | Fixed (`640296039`): restored from staging, diff 0 |

| 13 | Should fix | `CartProductDetailSidebar.vue:158`, `CustomerInfoCheckout.vue:157` | Reported by the user: after Ram Test (disallowed), the Item Manual Discount tooltip kept showing for Ayush (allowed). Cause: the title came from `:title` that turns `null` when allowed; bootstrap-vue 2.23 `updateData` skips `undefined` values (`bv-tooltip.js:318`), so the old message stays on the tooltip instance. | `v-b-tooltip.hover="{ title: MSG, disabled: allowed }"`: keep the title, toggle `disabled`. | Fixed (`8ef83daac`), browser-verified |

Status of round 1: #1 fixed (conflict gone) but see #12 · #2–#11 still open; no code change since `ad6a68cc0`, PR
description unchanged, both Gemini threads unanswered/unresolved (#1 is now outdated).

### zwing-web-pos #931 — reviewed at `ad6a68cc0` (2026-12-17)

Run: eslint on changed files: 34 errors, **all pre-existing** (none on changed lines) · unit tests: none for these
files · browser: yes, `localhost:8081` against local pos-service, staging data.
Diff vs `origin/staging`: 8 files, +264/−58 (`PaymentMethods.vue` and the workflow come from the exchange-rate branch).

| # | Label | File:line | Finding | Suggestion | Status |
|---|---|---|---|---|---|
| 1 | **Blocker** | `src/components/PaymentMethods.vue` | PR shows `CONFLICTING` / `DIRTY`. #929 (exchange rate) was squash-merged into staging (`d80f3dc25`), but this branch still has its old commits (`e7015348a` merge). `git merge-tree HEAD origin/staging` → conflict in `PaymentMethods.vue`. | Merge `origin/staging`, resolve with staging's version (`git checkout origin/staging -- src/components/PaymentMethods.vue`); afterwards this file must have no diff. | Fixed (`63200b714`), but resolution re-added a line, see #12 |
| 2 | **Blocker** | `.github/workflows/stage-preview-deployment.yaml:33` | Temp commit `a229a891b` points the preview at `pr-3018.stage-node.api`. | Revert before merge (same as SPA #1). | Deferred (user, 2026-12-18): keep the preview URL while Manual Discount is in development; revert before merge |
| 3 | Should fix (backend) | `zwing-services packages/core-billing/src/services/manual-discount.ts:99` | The item-level list API hardcodes `description: ''`, so the new description line never shows in the **item** list. Browser: 4 item discounts, all `description: ""`. The bill list sends the real description ("A Ram's Discount For Items" shown). | Return `discount.description` in core-billing. That is an existing file (codeowner), so either a follow-up there, or note it in the PR. | Fixed in zwing-services (`e9a8f1d37`, deployed to preview `pr-3018`): `description: discount.description ?? ''` + `packages/core-billing/test/manual-discount-item-list.test.ts`; browser shows all 4 descriptions |
| 4 | Should fix | PR #931 description | It only describes the list UI and says "discount code … under its name" (the code was removed in `f27f44e14`). It says nothing about the GET1-2662 group policy, related tickets, screenshots or testing; Type of change and Checklist are not ticked; Sonar analysis failed. | Rewrite: list UI + GET1-2662 (disabled item field / Bill Discount with tooltip, Ctrl+5 blocked, offline exempt), screenshots, test notes from the table below. | Fixed (2026-12-18): PR description updated (changes, GET1-2662 policy, testing notes, temporary preview URL flagged) |
| 5 | Should fix | PR #931 conversation | 2 Gemini comments, not answered. #1 (`v-if` on discountCode) is outdated: code removed, description already has `v-if`. #2 (guard `item` first in `discountValueLabel`) is valid. | Reply to #1; apply #2 (see #6). | Fixed (2026-12-18): replied on both Gemini threads and resolved them (discount code line removed in f27f44e14; guard + computed in a0122dbd0) |
| 6 | Nit | `ManualDiscount.vue:120-125, 740-750` | `discountValueLabel(item)` is called twice per row (`v-if` and text). `Number(item && item.discountFactor)` runs before the `!item` check. `typeof this.formatAmount === "function"` is always true: global mixin (`main.js:81`, `helper-mixin.js:388`). | `if (!item) return ""` first; drop the `typeof` check; compute labels once (a computed `manualDiscountOptions` that adds `valueLabel`). | Fixed (`a0122dbd0`): guard first, no `typeof` check, `discountValueLabels` computed by id (keeps `selectedManualDisc === item` working); browser-checked labels + selection |
| 7 | Nit | `CartTable.vue:1641-1647` | `return this.$store.commit(...)` returns `undefined` from a commit. It is also unreachable from the UI: the only caller is the sidebar emit, which is already guarded. | Kept as a safety net, write `commit(...); return;`. Or drop it and keep one guard. | Won't fix: the next guard in the same method (`ITEM_LEVEL_MANUAL_DISCOUNT_DISABLED`) uses the same `return commit(...)` form; kept as a safety net |
| 8 | Nit | `CartProductDetailSidebar.vue:642-645` | `.cursor-not-allowed` is placed above the SCSS variables of the scoped block. Opacity 0.6 on a white input is hard to tell from enabled (see screenshot). | Move it below the variables; consider a grey background (`bg-light`) like other disabled inputs. | Fixed (`a0122dbd0`): also found `.select-batch`/input/append set `cursor: pointer`, so the not-allowed cursor never showed. New `.cursor-not-allowed .select-batch` rule after the block: `#f8f9fa` like disabled Quantity, not-allowed cursor, grey arrow; opacity removed |
| 9 | Nit | `message.js:186-189` | Wording differs from the existing `ITEM_LEVEL_MANUAL_DISCOUNT_DISABLED` ("Item level manual discount is disabled from policy.") and from the tag popup ("The group assigned to this customer does not allow any item-level discounts."). | "Item level manual discount is not allowed for this customer group." / "Bill level …". | Fixed (`a0122dbd0`): "Item/Bill level manual discount is not allowed for this customer group." |
| 10 | Nit | `CustomerInfoCheckout.vue:154-158` | Bill Discount tooltip opens on top and covers "Bill Promos". Going back from checkout left the tooltip on screen for ~2 s at the top left. | `v-b-tooltip.hover.left` (or `.bottom`); `noninteractive`. | Fixed (`a0122dbd0`): `v-b-tooltip.hover.left.noninteractive`, no longer covers Bill Promos. The linger/orphan at (0,0) is Not a bug: the CDP window was occluded and `requestAnimationFrame` never fired; with throttling off, the tooltip is removed on route change |
| 11 | Question | `store/modules/customer.js:32-49` | Offline returns "allowed" (matches core-billing, which skips the check offline). Electron adaptive mode (online flag but local billing) not verified. | Confirm with the Electron owner. | Open |

Not findings (checked):
- No empty tooltip for allowed customers: `title` is `null`, so there is no `data-original-title` and no `.tooltip` on hover.
- Changing customer after a discount is applied is already handled by existing code: the "Remove Discount to Tag Customer" popup appears; "Keep Discount" keeps the discount and does not tag.
- The always-disabled "Apply Manual Discount" button on billing (`CategoryButtons.vue:91`) is old: its tooltip says bill discount moved to checkout.

### Browser verification — 2026-12-17 (localhost:8081, local pos-service, store data from staging)

| Case | Customer (group flags item/bill) | Result |
|---|---|---|
| Item discount field | Ram Test 7004140477 (false/false) | ✅ `cursor-not-allowed`, opacity 0.6, tooltip "Item manual discount is not allowed for this customer's group."; click does not open the list. |
| Bill Discount button | Ram Test | ✅ disabled, tooltip on the wrapper span. |
| Ctrl+5 | Ram Test | ✅ nothing opens (`openMDBox` false). |
| Item discount field | Ayush 8871876998 ("Regular Customer", true/true) | ✅ enabled, no tooltip, list opens: 4 options with "₹50.00 OFF" / "14% OFF" badges, no description (#3). |
| Ayush 8871872629 | group "lakshay" (false/false) | Not every "ayush" is allowed: this one behaves like Ram Test. |
| Untagged (dummy "John", true/true) | — | ✅ Bill Discount enabled; Ctrl+5 opens the Bill list; description shown. |
| Discount applied, then tag Ram Test | Ayush → Ram Test | ✅ existing popup "Remove Discount to Tag Customer"; Keep → not tagged, ₹10 stays. |
| Not tested | — | Electron offline/adaptive; "Remove Discount" path; applying a bill discount end to end (no session opened). |

### Fix verification — 2026-12-18 (localhost:8081, uncommitted fixes for #3, #12, #13)

| Case | Result |
|---|---|
| Ram Test → item field hover | ✅ tooltip "Item manual discount is not allowed…", `cursor-not-allowed` |
| Untag → Ayush 8871876998 → item field hover | ✅ no tooltip, `cursor-pointer`, list opens |
| Ayush → Ram Test again | ✅ tooltip back |
| Checkout, Ram Test → Bill Discount | ✅ disabled + tooltip |
| Same page, group flag flipped in the store (allowed / not allowed / allowed) | ✅ no tooltip / tooltip / no tooltip: `disabled` toggles in place |
| Item list descriptions (pos-service with the core-billing fix) | ✅ "This discount should be given to all customer", "December Fever is here now", … |
| `PaymentMethods.vue` | ✅ `git diff origin/staging` empty |

### Fix verification — 2026-12-18 (round 3: #6, #8, #9, #10), localhost:8081 → preview `pr-3018` backend

| Case | Result |
|---|---|
| Ayush 8871876998 → item list | ✅ badges "₹ 50.00 OFF" … "14% OFF", descriptions shown (backend fix deployed), first option selected, clicking another selects it |
| Ram Test → item field | ✅ grey `#f8f9fa` like Quantity, not-allowed cursor on group/input/arrow, tooltip "Item level manual discount is not allowed for this customer group." |
| Ram Test → checkout Bill Discount | ✅ disabled, tooltip on the **left** (Bill Promos/Coupon visible) |
| Hover Bill Discount, then route back without moving the mouse | ✅ 0 tooltips left (browser started with background throttling off) |
| Ayush → item field / checkout | ✅ white, pointer, no tooltip; Bill Discount enabled, no tooltip |
| eslint on changed lines | ✅ none (old errors only) |

## Himanshu's review of 2026-12-23 on #931

| Point | Status |
|---|---|
| No fixed ₹ fallback in the value badge | Fixed in `webpos-931-review-fixes.patch`, not applied |
| Prettier 3.10.3 on the new spec, `$emit` indent | Fixed in the same patch |
| Walk-in rule: POS and server | Open: see status.md and the chat; needs product |
