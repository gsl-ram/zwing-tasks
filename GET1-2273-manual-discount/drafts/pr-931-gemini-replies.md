### Thread 1 — discountCode v-if (comment 4911190866)
Thanks. The discount code line was removed from the list in f27f44e14, so no empty element is rendered. The description line below it already has a `v-if="item.description"` guard.

### Thread 2 — discountValueLabel guard (comment 4911190892)
Done in a0122dbd0. `discountValueLabel` now returns early when `item` is missing and calls `formatAmount` directly (it comes from the global helper mixin, so the `typeof` fallback is not needed). The labels are also built once per list in a `discountValueLabels` computed, so the template no longer calls the method twice per row.
