Done. The flow is now `composables/useRowConfirmActions.js`: dialog config, status change, delete and the row click. After a status change it reloads in place with `refreshServerSide({ purge: false })`, so page and scroll stay.

Update: Manual Discount's list uses it too now. #797 `0a5aac0f8` extended it with bulk actions (ticked rows) and skips the row click on a link, and this branch merged that version (`952626e35`). The coupon list's call is unchanged. Coupon Code is now a `RenderRouterLink` as in Manual Discount, so Ctrl+click opens the summary in a new tab.
