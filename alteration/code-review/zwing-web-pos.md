# zwing-web-pos#945 — feat(alteration)

### zwing-web-pos — reviewed at `2b33ec248` (2026-12-28)

**Posted 2026-12-28** on head `a71ccc8bb` (rechecked there): [review](https://github.com/Ginesys-One/zwing-web-pos/pull/945#pullrequestreview-6528309719). Line numbers in the tables are from `2b33ec248`. #6 was reworded: "Add more from invoice" is gone, but the same mix-up happens when an item is added again from the catalogue.

Base `staging`, no merge conflicts. Compared with zwing-services#3169 at `5c44c3dd8`.

Run: ESLint ✅ (56 errors on base and head) · Prettier ✅ on new files · Jest 406/406 ✅ · browser no (app not run).
"Repro" = run in a throwaway spec. "Code" = traced in the code, not run.

| # | Label | File | Finding | Evidence | Suggestion | Status |
|---|---|---|---|---|---|---|
| 1 | **Blocker** | `store/modules/billing.js` `applyVoucher`, `savePaymentV2` | Paying the alteration charge by store credit does not mark the slip paid. `alterationId` is added only in `savePaymentV2`. A `credit_note_received` payment goes through `applyVoucher`, which posts to the same `/pos/payment/save` without it. | Code: `savePayment` switches to `/cndn/apply-voucher` → `savePaymentHandler` → `billing/applyVoucher`. When that payment completes the bill, the API makes the invoice but skips `markPaid`, and Checkout clears `pendingPayment`. The slip stays Pending and asks for the money again on delivery. The invoice also misses the Alteration channel. | Move the "add alterationId/alterationStage" step to one helper, as `attachPaymentPanFields` is, and call it from both actions. Add a spec for `applyVoucher`. | Posted |
| 2 | **Should fix** | `components/CatalogSearch.vue` `isProductAddBlocked` | Scanning or searching a product in Alteration mode adds it to the sales cart, which this mode hides. Only the catalogue tiles go to the slip. | Code: `isProductAddBlocked` does not know Alteration, and `transformBillingMode` sends it as `sales`. The cashier sees nothing happen, the hidden line stays in the cart, and Collect payment then refuses with "Finish or clear the bill in progress". | Send scan and search results through the same `alteration-item` path as the catalogue, or block entry in this mode with a tooltip. | Posted |
| 3 | **Should fix** | `views/Checkout.vue` `beforeRouteLeave`, `finishCheckoutLeave` | Leaving checkout by the side menu or browser Back keeps the alteration charge in the cart and the pending payment set. Only the page's own back arrow cleans up. | Code: `beforeRouteLeave` lets the route change. The API reuses the order id for the same cart session, so if the cashier adds a shirt and checks out, the whole bill is sent with `alterationId` and goes on the Alteration channel (no return, exchange or void). From the slip, Collect payment is refused because the cart is not empty. | Clean up in `beforeRouteLeave` for every exit. Let `collectPayment` resume its own leftover charge. | Posted |
| 4 | **Should fix** | `store/modules/alteration.js` `collectPayment`, `startPaymentCollection` | The payment is billed to whoever is tagged on the till, not to the slip's customer. | Code: nothing tags the slip's customer, and the detail API returns no customer id. The tax invoice goes to the walk-in customer, or to one left tagged. With mandatory tagging on and nobody tagged, the payment is refused, and this page has no way to tag. | Return `customerId` from `/pos/alteration/detail` (backend) and tag that customer first, replacing any other. | Posted |
| 5 | **Should fix** | same | Stores with a mandatory salesperson cannot collect an alteration payment. | Code: the charge line never gets a salesperson, and `createOrder` fails with "Sales Person is mandatory". There is no salesperson control on this path. | Carry over the slip's salesperson, or ask for one. `salespersonId` is also never passed on create, so the detail shows "-". | Posted |
| 6 | **Should fix** | `utility/alteration.js` `expandSelectionToUnits`, `components/CartTable.vue` `openAlterationAddMore` | Removing the first unit of a line with qty 2 loses the details of the second when the slip is reopened. | Repro: units `5-1` and `5-2`; remove `5-1`; "Add more from invoice" rebuilds the line as `5-1`, so the draft saved under `5-2` is not found and its notes, services and files are gone. | Renumber units and drafts after a removal, or reuse the remaining keys when rebuilding. | Posted |
| 7 | **Should fix** | `components/Alteration/AlterationDetailsSidebar.vue` `open` | Cancel does not discard edits. | Repro: the panel edits the slip's own draft objects in the store. A charge changed to 999 stays 999 on the slip without "Add to slip". It also changes store state outside a mutation. | Copy the drafts in `open()` (keep the `File` objects by reference). | Posted |
| 8 | **Should fix** | `views/AlterationDetail.vue` `moveSlip` | A successful move can be reported as failed. | Repro: when the move succeeds but the reload fails, `load()` sets `slip` to null, `this.slip.requestNo` throws, and the popup says "Could not update the alteration. Please try again." The delivery receipt is skipped too. | Keep `requestNo` before the reload and treat a failed reload separately. | Posted |
| 9 | **Should fix** | `components/CartTable.vue` `onAlterationUnitRemoved` | A cancelled invoice change leaves the wrong invoice's lines on the slip. | Code: slip on invoice A → Change → pick B → Next → Cancel. `alterationFlow.lines` still holds B, because `cancel` is not handled. Removing a unit then saves A with B's lines, so the catalogue blocks A's own items. | Clear `alterationFlow` on `cancel`, and pass `invoiceLines` only from the picker. | Posted |
| 10 | **Should fix** | `store/modules/alteration.js` `tagInvoiceCustomer`, `createAlteration` | A slip can be saved under the previously tagged customer. | Code: on the billing page the invoice's customer is tagged in the background, and a failure is only logged. If it fails, or Create is pressed first, the old customer is sent, and the API prefers it over the invoice's customer. | Wait for tagging before create. If it failed, send no customer so the API uses the invoice's. | Posted |
| 11 | **Nit** | `AlterationItemEditSidebar.vue` and `AlterationSlipEditSidebar.vue` `save`, `AlterationDetail.vue` `collectPayment` | The double message Himanshu raised on the detail page is still in the two edit panels. | Code: the interceptor already alerts on `success: false`. `collectPayment` also lacks the `isUnconfirmedTransactionError` check. | Show the popup only without `error.response`, as `moveSlip` now does. | Posted (in summary) |
| 12 | **Nit** | `AlterationDetail.vue` void modal, `CartTable.vue` "Alter this item" modal | Enter shortcuts are left on, so a scanner's Enter can confirm them. | Code: `enable-shortkeys` defaults to true. The Deliver and Move modals turn it off. | `:enable-shortkeys="false"` on both. | Posted (in summary) |
| 13 | **Nit** | `components/ActionBtns.vue` `cancelBillShortKey` | Clear All is enabled for a slip, but Ctrl+X does nothing. | Code: the shortcut still checks only `isCartEmpty`. | Use `isClearAllDisabled` in the handler and the tooltip. | Posted (in summary) |
| 14 | **Nit** | `store/modules/alteration.js`, `AlterationDetail.vue`, `apiRouting.js` | Dead or stale code. | `voidAlteration` and `voidSlip` handle a credit note, but the API now refuses to void a paid slip. `assignTailor` in the store and `ALTERATION_TAILOR` are unused. Three doc comments are stacked above `voidReasonText`. | Remove them and fix the comments, including the one in `errorHandling.js`. | Posted (in summary) |
| 15 | **Question** | `views/Checkout.vue` `finishAlterationPayment`, `views/OrderCompleted.vue` | How does the customer get the tax invoice? Checkout skips the Payment Done screen, and Invoice Options is disabled on alteration invoices. | Code; the Alteration channel also sets `print: false`. | Confirm with product that the slip print is enough. | Posted |
| 16 | **Question** (backend) | `alteration-create.ts` `total: plan.subtotal` | Is the service charge inclusive or exclusive of GST? The POS says "before tax", then shows and collects `total`, which is the subtotal. | Code: tax is a TODO in the API. If the service item is tax-exclusive, checkout would ask for more than the slip shows as due. | Decide, then make the slip, detail and checkout agree. | Not posted: Himanshu already raised the tax difference |

### Second pass: repo practices (same commit, compared with `staging` at `4895a5559`)

All from the code, not run. The fixes are suggestions and were not tried.

| # | Label | File | Finding | Evidence | Suggestion | Status |
|---|---|---|---|---|---|---|
| 17 | **Should fix** | `store/modules/alteration.js:62-137` | The pending payment is saved with direct `localStorage` calls inside the Vuex module. Surviving a refresh is a real need (the order is persisted too), but this way of doing it is not. | No other store module calls `localStorage`; persistence is set up in `store/index.js` with `vuex-persist`. This also skips `mainWindowStorage`, puts side effects in mutations, and is not reset by `clearState` (used by the login page and the licence reset). | Persist only `pendingPayment` with a `VuexPersistence` entry on `mainWindowStorage` and a `reducer`, as `system` does. Not the whole module: `slip` holds `File` objects. Reset it in `clearState` too. | Not posted: Himanshu already raised the direct localStorage use |
| 18 | **Should fix** | `store/modules/alteration.js` `startPaymentCollection` | Collect payment does not work in the desktop app's adaptive mode. | `addToCartHandler` is called directly and always goes to Node, but `billing/cartDetails` goes through `apiCallHandler`, which reads the desktop's local cart in adaptive Billing mode. The new line is not found, so it fails with "Could not add the alteration charge to the bill", and the line stays in the Node cart. AGENTS.md asks for `apiCallHandler` for cart calls. | Use the `billing/...` actions that go through `apiCallHandler`, or block this in adaptive mode. Test on the desktop app. | Posted |
| 19 | **Nit** | `store/modules/alteration.js:291` | `await import("../../customerUtility")` is not needed. The comment blames a circular import. | `billing.js` and `customer.js` import the same file statically. No other store module uses a dynamic import. | Normal import at the top. | Posted (in summary) |
| 20 | **Nit** | `store/modules/alteration.js` `rootStore`, `utility/processOrder.js` | A stand-in store object is built to call a helper. | `processOrder.js` already reaches the real store through `getCustomerBillingShippingDetails`. | Make it an action in the `billing` module that both callers dispatch. | Posted (in summary) |
| 21 | **Nit** | `store/modules/alteration.js:32-73` | User messages and constants are exported from the store module. | No other store module exports them. AGENTS.md puts them in `message.js` and `constants.js`. | Move them there. | Posted (in summary) |
| 22 | **Nit** | `AlterationDetail.vue`, `AlterationDeliverModal.vue`, `utility/alteration.js` | `"PAID"`, `"NO_CHARGE"`, `"COMPLETE"` and `"Not assigned"` are typed as strings. Logic compares the display text "Not assigned". | Only stage codes have constants. | Constants for payment status and stage type; decide "no tailor" from data, not from the label. | Posted (in summary) |
| 23 | **Nit** | `store/modules/alteration.js` `fetchDetail`, `fetchListFilters` | Responses reach the page without a transformer, and defaults sit in the store. | Masters and invoice items do use `transformers/online/alteration.js`. | Add the detail and filters there. | Posted (in summary) |
| 24 | **Nit** | 7 components | `isAlterationMode` is written 7 times, and the new files use `$store.getters[...]` with no `mapGetters`. | `ActionBtns`, `CartTable`, `CartTotal`, `CategoryButtons`, `ProductCatalog`, `ProductInformation`, `Billing`. | One getter, read with `mapGetters`. | Posted (in summary) |
| 25 | **Nit** | Edit panels, `AlterationDetail`, `ActionBtns`, `CartTable` | `$bvModal.msgBoxOk` / `msgBoxConfirm` for popups. | `msgBoxOk` is not used on `staging`. AGENTS.md names `ConfirmationModal`. | `ConfirmationModal` to confirm, `notifications/showAlert` for errors. | Posted (in summary) |
| 26 | **Nit** | `AlterationSlipSummary`, both edit panels | Native `<input type="date">`. | Not used on `staging`, which uses `vuejs-datepicker` for single dates. | Use the same picker. | Posted (in summary) |
| 27 | **Nit** | new `.vue` / `.scss` files | No `theme-dark` styles, and `#6610f2` is typed 18 times. | 51 files on `staging` handle `theme-dark`; `$primary-v2` is that colour. | Use the variables and check the dark theme. | Posted (in summary) |
| 28 | **Nit** | `store/modules/alteration.js` `startPaymentCollection` | `pendingPayment` keeps `requestNo`, `amount` and `storeId`, which nothing reads. | Only `id`, `orderId` and `toStatus` are used. | Drop them, or check `storeId` before using the entry. | Posted (in summary) |

Acceptable here: plain `fetch` for the blob upload (it must not carry our auth headers), direct axios for `/pos/alteration/*` (online only), `b-form-select`, scoped styles, kebab-case events, `escapeHtml` in grid cells.

### Himanshu's comments, checked in the code

| Comment | State at `2b33ec248` |
|---|---|
| Mode, menu and buttons on for every store | Fixed: gated on `policy.enabled` |
| `TRANSACTION_PATHS` for create, move, void | Fixed |
| Second popup on a failed move | Fixed there; same issue in #11 |
| Pending payment and masters kept after logout | Fixed for `sessions/logout`, but still direct `localStorage`: see #17 |
| Order id compared with `===` | Fixed |
| Duplicate `escapeHtml` | Fixed |
| Stray comments | Partly: see #14 |
| Own permission key; `moduleKey` / `permissionKeys` on routes | **Open**, deferred by the author. `/alterations` also opens by URL when the policy is off |
| SCSS partials, scissors icon, splitting `alteration.js` and `AlterationDetail.vue` | **Open**, no reply yet |
| Missing specs, `console.error`, hex colours | **Open**, no reply |
| Description points (void wording, release order, screenshots) | **Open** |

All Gemini comments have a reply.

### PR description

- [ ] Release order with zwing-services#3169, its migrations and the void-reason seeder
- [ ] Setup needed per store: Alteration policy on, service barcode set
- [ ] Screenshots
- [ ] Staging test, including payment by store credit, split payment, and the desktop app
- [ ] Jira ticket
