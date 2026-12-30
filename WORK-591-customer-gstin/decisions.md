# Decisions

## 2026-12-30: APIs only
Ramdayal: no frontend work; frontend developers integrate later.

## 2026-12-30: standard Node contract
Ramdayal: the APIs must follow the project standard for success, errors and bad payloads.
Why it works for KMP: its network code already reads our 401, 422 and `message` responses.
Rejected: copying the PHP contract (misleading names, HTTP 200 on failure).

## 2026-12-30: no tenant check in the controller
The global `JwtAuthGuard` and the tenant connection handle it. The customer match stays in the service.

## 2026-12-30: add `updated_by`
Ramdayal: the last editor must be recorded.

## 2026-12-30: naming and worktree
Branch `feature/WORK-591-customer-gstin`, PR title `WORK-591: ...`, own worktree so other work is not affected.

## 2026-12-30: no unique index, no new permission
Ramdayal: add neither unless it existed before. Checked: `customer_gstin` only ever had a plain index on `c_id`, and the PHP routes check login only.
Result: two simultaneous creates can still both succeed, as in legacy.

## 2026-12-30: rename `deleted_at` to `is_deleted`
Ramdayal: rename it now; he runs the migrations himself, first on one stage organization.
Claude advised doing it after the PHP code is retired, because zwing-api (`TaxController.php:31, 60, 112`) and the legacy console (`API/CustomerController.php`: `getCustomerGstList`, `deleteGstCustomer`, `addGSt` twice; and `CustomerGstIn.php` fillable) still use the old name.
Open: who changes the PHP code, and in which release.

## 2026-12-30: Web POS integration
Ramdayal approved it, with two extras: accept D and C as the 14th character of a GSTIN in the API, and fix editing a UIN in Web POS.

## 2026-12-30: PHP code stays as it is
Ramdayal: the PHP projects are deprecated and are being moved to Node; nobody will use the old GSTIN APIs. So `zwing-api` and the legacy console are not changed for `is_deleted`.
Closes the open point of the rename decision above.

## 2026-12-30: Gemini review of both PRs
Applied: `updatedBy ?? 0` (zwing-services, 00164bcb9); state code 38 accepted and 00 refused (zwing-web-pos, e95034ca6).
Not applied, with a reply: loading flag, list refresh after remove (both checked in the browser), optional chaining in two places.
State code 97 stays refused: the states master has 97 on six wrong rows (Daman and Diu, Kenmore, Narora, Natwar, Paschim Medinipur, Vaishali), and Ladakh (38) is missing. Master data needs correcting.
