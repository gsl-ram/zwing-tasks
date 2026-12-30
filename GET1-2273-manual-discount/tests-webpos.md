# Manual Discount: WebPOS test cases

App: `zwing-web-pos`, billing (`#/billing`) and checkout (`#/checkout`).
Backend: `/pos/manual-discount/list` (POS service), customer group flags from CRM
(`groupDetails.allowManualDiscountPerItem` / `allowManualDiscountPerBill`),
store settings `posSettings.manualDiscount.itemLevel / billLevel` (#918).

Test customers:
- Allowed: any customer named "Ayush" (e.g. +91 8871872629), both group flags on.
- Not allowed: +91 7004140477 (Ram), both group flags off.

Do not complete a sale while testing: remove applied discounts and leave the cart as found.

Result values: PASS, FAIL (with a note), SKIP (with the reason).

## 1. Item level: list and apply (allowed customer)

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| W-01 | Open product details | Billing, click the item name in the cart | Product detail sidebar with "Item Manual Discount" field || PASS |
| W-02 | Open the list | Click "Add manual discount" | "Manual Discount (Item)" sidebar, "Select from List" tab || PASS |
| W-03 | Only item-level discounts | Look at the list | Only active item-level discounts allocated to this store / customer group, valid today || PASS (bill-level QA discount not in the item list; deleted ones gone) |
| W-04 | Option content | Look at an option | Name, description below it (when present), value badge on the right || PASS |
| W-05 | Fixed amount badge | Option with a fixed amount | "₹50.00 OFF" style || PASS |
| W-06 | Percentage badge | Option with a percentage | "14% OFF" (decimals kept, e.g. "10.5% OFF") || PASS ("10.5% OFF") |
| W-07 | Long name / description | Option with long text | Wraps, badge stays on the right || SKIP (no long-text discount in the data) |
| W-08 | List scroll | Many options | List scrolls inside the sidebar; Apply button stays visible || PASS (4-5 options; body does not need to scroll) |
| W-09 | Select and apply | Pick an option, Apply | Toast "Item level Manual Discount applied successfully.", item Discount column shows the amount, totals update || PASS (₹63 on ₹600) |
| W-10 | Applied state | Reopen product details | Field shows the applied discount with a remove option || PASS |
| W-11 | Remove | Remove the item discount | Toast "Item level Manual Discount removed successfully.", totals back || PASS |
| W-12 | Custom tab | Custom Discount tab (if enabled in settings) | Type + value, max permissible text from store settings || PASS (max allowed ₹20 from store settings) |
| W-13 | Bill discount first | Apply a bill discount, then try an item discount | "MD-applied" message: remove the bill discount first || N/A (bill discount now lives on checkout; going back to billing does not keep it, so this path is not reachable) |
| W-14 | Empty list | Store/group with no item discounts | "No discount available" style message || SKIP (no store without item discounts) |

## 2. Bill level: checkout (allowed customer)

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| W-20 | Billing button | Billing page "Apply Manual Discount" | Disabled, title "Bill manual discount is now applied on the Checkout page." || PASS |
| W-21 | Bill Discount button | Checkout | "Bill Discount" enabled, no tooltip || PASS |
| W-22 | Open the list | Click Bill Discount | "Manual Discount (Bill)" sidebar with bill-level discounts, badges || PASS |
| W-23 | Ctrl+5 | Press Ctrl+5 on checkout | Same sidebar opens || PASS |
| W-24 | Apply | Pick one, Apply | Payable updates, button becomes "Clear Discount" || PASS (₹575). Note: no "applied" alert for bill level; same on staging, not part of this PR |
| W-25 | Min bill value | Discount with a minimum bill value above the cart total | Not applicable / error as per API || SKIP (cart total cannot go under ₹100 with the test item) |
| W-26 | Clear | Clear Discount | Toast "Bill level Manual Discount removed successfully." || PASS |
| W-27 | Button row | Look at Bill Promos / Bill Discount / Coupon | Even spacing, the wrapper adds no gap || PASS |

## 3. Customer group policy (GET1-2662)

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| W-30 | Item field blocked | Tag +91 7004140477, open product details | Field greyed, not-allowed cursor, tooltip "Item level manual discount is not allowed for this customer group.", no sidebar on click || PASS |
| W-31 | Item guard | Any other path to the item modal (guard in CartTable) | Alert with the group message, no modal || PASS |
| W-32 | Bill button blocked | Checkout with that customer | "Bill Discount" disabled, tooltip "Bill level manual discount is not allowed for this customer group." || PASS |
| W-33 | Ctrl+5 blocked | Ctrl+5 on checkout | Nothing opens || PASS |
| W-34 | Switch customer | Ram → Ayush → Ram | Field/button follow the current customer, no stale tooltip || PASS |
| W-35 | Tag after discount | Apply an item discount (Ayush), then tag Ram | "Remove Discount to Tag Customer" prompt || PASS ("Remove Discount to Tag Customer", Keep Discount keeps it) |
| W-36 | Walk-in / placeholder | Untag, or tag the placeholder customer | Placeholder customer's group policy applies || PASS (placeholder group allows) |
| W-37 | Dark theme | Switch to dark theme, open the list and the blocked field | Badge and meta text readable; selected row keeps light colours || PASS (checked earlier the same day) |

## 4. Store settings (#918) together with the group policy

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| W-40 | Bill setting off | Store bill-level manual discount off | Bill Discount disabled, title "This feature is turned off for your store...", group tooltip hidden, Ctrl+5 does nothing || PASS (setting toggled in memory) |
| W-41 | Item setting off | Store item-level manual discount off | Item modal blocked with "This feature is turned off for your store..." (setting checked before the group) || PASS |
| W-42 | Setting back on | Turn the setting back on | Button/field work again || PASS |

## 5. Modes

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| W-50 | Offline | Go offline, try item and bill discount with Ram | Allowed (group check skipped offline by design) || SKIP (offline not tried) |
| W-51 | Exchange | Exchange against invoice (Ayush's invoice NIOBS0116C260001, IMPORT_1 returned, IMPORT_2 added) | No item or bill manual discount in exchange (existing rule), so the group rule never comes into play || PASS (item detail does not open for exchange carts, `showProductDetail`; at checkout Bill Promos/Bill Discount/Coupon are disabled by `isPromoRestrictedBillingMode` for an allowed customer too. Not completed, no invoice created) |
| W-52 | Order | Order mode with Ram (both flags off), then Ayush | Ram: item field not-allowed, no sidebar; Bill Discount disabled with the group tooltip, ctrl+5 does nothing. Ayush: item and bill sidebars open with the list || PASS (note: order mode lists discounts from the legacy API `manual-discount-list`, which sends no type/value, so no "% OFF" badge in order mode; not a regression) |
| W-53 | Adaptive | Adaptive POS mode | Same || SKIP (not tried) |
| W-54 | Approval above limit | Custom value above the permissible limit | Approval request flow (remark, waiting, granted/denied) || SKIP (needs an approver) |

## 2026-12-30 — walk-in item discount (local WebPOS 8081, stage API, tenant 105)
| Case | Result |
|---|---|
| Nobody tagged, placeholder group off (flag changed in browser memory only): add an item discount from the list | PASS: applied (200 -> 190), still there after reload |
| Tag Ram (group off) on a bill with a discount | PASS: "Remove Discount to Tag Customer" prompt |
| Ram tagged | PASS: field greyed, tooltip, sidebar does not open |
| Ayush tagged, discount applied, then Remove from Bill (placeholder group off in memory) | PASS: discount stays (200 -> 150), also after reload |
| Bill discount | Not opened in the browser; getter unchanged, covered by the unit tests |

Jest: 35 suites / 621 tests pass. Test discounts removed from the cart.
