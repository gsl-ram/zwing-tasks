## Related PRs
- Console: https://github.com/Ginesys-One/zwing-console-spa/pull/797
- Services: https://github.com/Ginesys-One/zwing-services/pull/3018

## Related Issues
- Epic GET1-2273 (Manual Discount migration)
- GET1-2662 (customer group policy for manual discounts)

## Description
Manual discount in Web POS now uses the new Node manual-discount API and respects the customer group's manual-discount policy.

## Type of Change
- [ ] Bug fix
- [x] New feature
- [ ] Refactoring
- [ ] Performance improvement
- [x] UI/UX update
- [ ] Dependencies update

## Changes Made
**Manual discount list (`ManualDiscount.vue`)**
- Each option shows the discount code and description under its name.
- Value badge on the right: "₹10.00 OFF" for a fixed amount, "10% OFF" for a percentage (worked out once per list).
- Uses the fields `/pos/manual-discount/list` already returns. Item-level list now also returns `description` (services PR #3018).

**Customer group policy (GET1-2662)**
- `store/modules/customer.js`: getters `isItemManualDiscountAllowedForGroup` / `isBillManualDiscountAllowedForGroup` from the tagged customer's group. Untagged (walk-in) customer is allowed.
- Item level (`CartProductDetailSidebar.vue`): the manual discount field is greyed out with a not-allowed cursor, does not open the modal, and shows a tooltip.
- Bill level (`CustomerInfoCheckout.vue`): Bill Discount button is disabled with a tooltip on the left (does not cover Bill Promos). Ctrl+5 is blocked too.
- Tagging a disallowed customer after a discount is applied keeps the existing "Remove Discount to Tag Customer" prompt.
- Messages in `message.js`.

**Other**
- `PaymentMethods.vue` matches `staging` (a merge had brought back an old version).
- `.github/workflows/stage-preview-deployment.yaml` points the preview at the services PR #3018 preview API. **Temporary: revert before merge.**

## Testing
- [x] Manual testing completed
- [ ] Unit tests added/updated
- [x] Tested in development (local Web POS against the PR #3018 preview API)
- [ ] Tested in staging (if applicable)

Manual checks:
- Customer with both flags off: item field greyed, no modal, tooltip; Bill Discount disabled with tooltip; Ctrl+5 does nothing.
- Customer with both flags on, and walk-in: field and button work as before, no tooltip.
- Switch disallowed → allowed → disallowed customer: tooltip follows the current customer (no stale tooltip).
- List shows description and correct ₹ / % badge; selecting and applying a discount works.
- Route change while a tooltip is open: no orphan tooltip.

## Screenshots
<!-- Add: disabled item field with tooltip, disabled Bill Discount with tooltip, discount list with badges -->

## Checklist
- [x] Code follows project style guidelines
- [x] Self-review completed
- [x] No new warnings/errors (lint errors on these files are pre-existing)
- [ ] Build passes
- [ ] Linting passes
