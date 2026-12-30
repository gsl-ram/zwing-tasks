# WORK-591 Web POS integration  (status: approved and coded 2026-12-30, browser test passed, desktop app not checked)

Checked on `zwing-web-pos` `origin/staging` at 2eaca952d, 2026-12-30. From reading code; nothing was run in a browser.
Base: `staging`. Planned worktree: `/var/www/zwing-web-pos-customer-gstin`, branch `feature/WORK-591-customer-gstin`, PR title `WORK-591: ...`.

## Where the four APIs are used
| API | File | How |
|---|---|---|
| list | `Customer/TagCustomer.vue:690`, `Customer/ManageCustomer.vue:592`, `Customer/ShippingDetails.vue:289`, `CustomerDashboard.vue:1141` | `customer/fetchGSTList` -> `apiCallHandler` |
| create, update | `AddGstModal.vue:584` | direct axios |
| remove | `AddGstModal.vue:672` | direct axios |

`AddGstModal` is shared by those four screens, for billing and shipping customers.

## Changes
1. **`apiRouting.js`**: turn the Node route on for `GST_LIST`. `forceCallNodeApi: true` alone is not enough: orders are not in `NODE_API_BILLING_MODES`, and adaptive mode in the desktop app would still call PHP. Use the same flags as `GET_RFID_INVOICE_SUMMARY`: `forceOnline`, `callNodeInAdaptiveMode`, `forceCallNodeApi`, `ignoreBillingMode`. Offline still returns the empty list. Add the URLs of the other three.
2. **`transformers/offline/customer.js`**: the list request sends `cId`, the API needs `customerId`; the response reads `list`, the API sends `data`. Keep returning `{status, list}` with `id, gstin, legal_name, state_id, state_name`, so the four list screens need no change.
3. **`store/modules/customer.js`**: actions for create, update and remove.
4. **`AddGstModal.vue`**: use the actions.
   - Send `stateId` (from the loaded `states`), not the state name. Send the row id as `id`.
   - Send `type: "UIN"` when UIN is chosen.
   - Give the screens the same five fields plus `c_id`. The record is saved in the cart, so audit fields and `message` must stay out.
   - Failures now arrive as 404, 409 and 422 in `catch`. The interceptor already shows the message, so do not add a second toast.
5. **Specs** in `tests/unit`: transformers, routing in each mode, create / update / remove payloads, duplicate error.

No change needed: Electron repo, invoice and tax payloads (`getBusinessDetails` reads the same fields), state list (stays on PHP `location/get-state`; it has the state `id`).

## Problems found
1. **GSTIN pattern differs (needs a decision).** Web POS accepts any letter or digit as the 14th character; the new API needs `Z`. `27AAPFU0939F1DV` and `...1CV` pass in Web POS and PHP today and would get 422. GSTINs of tax deductors and collectors use D and C there. The legacy console and KMP already need `Z`.
2. **Existing bug:** a UIN cannot be edited. Edit opens with type GST, so the number fails the GST pattern.
3. **Existing bug:** when remove fails with `status: fail`, the screen still says "GSTIN removed successfully". The new error codes fix this.

## Release order
1. Migrations on the tenant.
2. pos-service with PR #3202.
3. Web POS.

The rename needs more than this. Old Web POS builds, the KMP app and the legacy console all still use PHP on `deleted_at`, so they break when it runs. Web POS moving to Node fixes only Web POS.

## To check by hand
Billing and shipping customer; list, create, edit, remove; GSTIN and UIN; duplicate; wrong state; sale, return, exchange, order; browser, desktop online, desktop adaptive, offline; invoice prints the chosen GSTIN.
