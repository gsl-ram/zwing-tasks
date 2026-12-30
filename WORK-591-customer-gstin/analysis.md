# WORK-591 Analysis: customer GSTIN endpoints

Ticket: https://works.ginesys.one/team/work/WORK-591 (Ginesys Works, not Jira)
Updated 2026-12-30 after reading `zwing-mobile-kmp`.
Everything below comes from reading code and migrations. No database or running API was checked.

## Scope of the old feature
Four endpoints in `zwing-api`, used by POS clients to manage the GSTINs saved on a customer.
The legacy console has its own GSTIN screens on the same table (`CustomerGstIn` model, `API/CustomerController.php`, routes `api.php:737-744`): list, add/edit, delete, default tax, customer import. Corrected 2026-12-30; an earlier version said it had only migrations.

| Endpoint (POST) | Handler |
|---|---|
| `/customer/gst/list` | `TaxController@list` |
| `/customer/gst/create` | `TaxController@create` |
| `/customer/gst/update` | `TaxController@update` |
| `/customer/gst/remove` | `TaxController@remove` |

Routes: `zwing-api/routes/web.php` (~line 958). Controller: `app/Http/Controllers/TaxController.php`.

## API contract
Success and business failures both return HTTP 200; clients read `status` (`success` / `fail`).

| | Required input | Success | Failure |
|---|---|---|---|
| list | none validated (`v_id`, `c_id` are used) | `{status, list: [{state_id, legal_name, gstin, id, state_name}]}` | none |
| create | `v_id, c_id, legal_name, state_id, vu_id, gstin` | `{status, data: <row>, message: "GST details added successfully."}` | `"<gstin> GSTIN already exists for this customer."` |
| update | same as create | `{status, data: {id, legal_name, gstin, state_id}, message: "GST details updated successfully."}` | `"GSTIN not found."` |
| remove | `v_id, c_id, vu_id, gstin` | `{status, message: "GSTIN deleted successfully."}` | `"GSTIN not found."` |

Misleading field names:
- `state_id` in the request is the state **name**; the API looks up the ID.
- `gstin` in update and remove is the **row ID**, not the GSTIN.

## Data
**`customer_gstin`** (tenant DB)

| Column | Type / note |
|---|---|
| `id` | bigint |
| `v_id` | int |
| `c_id` | originally int; the 2024-09-25 CRM migration changes it to `VARCHAR(200)`. Indexed |
| `state_id` | int |
| `legal_name` | text, nullable |
| `gstin` | string, no unique index |
| `default_tax` | enum '0','1', default '0'; not used by these endpoints |
| `created_by` | int, from `vu_id` |
| `deleted_at` | **enum '0','1'**, default '0'; a flag, not a date |
| `updated_by` | **missing**; no migration adds it |
| `created_at`, `updated_at` | nullable, no DB default; Laravel fills them |

**`states`**: read for name <-> ID, from the master DB (`State` model uses the `mysql` connection). In the new backend that is `MasterStateDbRepository`.

## Behaviour
- **list**: active rows for `v_id` + `c_id`, newest ID first. One state query per row.
- **create**: duplicate check on `v_id` + `c_id` + `gstin` among active rows only, so a removed GSTIN can be added again (new row).
- **update**: changes `legal_name` and `state_id` only.
- **remove**: sets `deleted_at = '1'`.
- No emails, queues or Mongo writes.

## Validations and permissions
- `auth` middleware only; no permission code.
- No GSTIN format check in the API. Web POS checks it (`AddGstModal.vue`), with a looser pattern for UIN.

## Problems in the old code, and the fix for each

| # | Problem | Fix in the new API |
|---|---|---|
| 1 | Update and remove filter by row ID only, so a caller can change another customer's row | Look the row up by `id` + `vId` + `cId` + `deletedAt: '0'`; otherwise 404 |
| 2 | An unknown state crashes create and update; a missing state row crashes list | Write: 422 with a clear message. List: `stateName: null`, the rest of the row is still returned |
| 3 | Update and remove act on rows already removed | The same lookup covers it; the write repeats the condition and returns 404 when it changes 0 rows |
| 4 | Two simultaneous creates both pass the duplicate check | Unique index on active rows (below), plus a check first for the friendly message |
| 5 | No record of who last changed or removed a row | New `updated_by` column, set on create, update and remove |
| 6 | One state query per row in list | One query for all state names |
| 7 | GSTIN format and state are checked only by the clients | Checked in the API: format, and first two digits equal to the state's `tin` |

**Fix 4 in detail.** A row lock is not enough: `beginTransaction()` uses READ COMMITTED, where `FOR UPDATE` on rows that do not exist yet blocks nobody. The repo already solved the same problem in `20261210110000_reasons_unique_name_transtype_status.sql`: a generated column that is NULL for removed rows, with a unique index on it. Removed rows can repeat, active ones cannot. The service turns the MySQL duplicate error into 409 with the existing `isMysqlDuplicateEntry` helper. PHP writes are covered too, because the rule is in the database.

## Traps for the implementation, and the solution for each

| Trap | Solution |
|---|---|
| `deleted_at` is enum `'0','1'` but typed `number`. MySQL reads a number as the enum position: `= 0` matches no valid row, and writing `1` stores `'0'` | Change the type to `'0' \| '1'`, as other schemas do (`payments.ts`, `order.ts`), so TypeScript rejects numbers. No code reads this field today. Prove it with a real MySQL test |
| `SoftDeleteDatabaseRepository` looks reusable, but it expects a nullable date | Do not use it. Update the flag through the normal repository `update` |
| `create()` runs the insert and `LAST_INSERT_ID()` as two queries, possibly on different pooled connections | Run create inside `beginTransaction()` and pass `trx` |
| Knex does not fill `created_at` / `updated_at` | Set both on create, `updatedAt` on update and remove, as `GstinService` does |
| New code writes `updated_by`, which does not exist until the migration runs | Run the migration before deploying the code; state it in the PR |
| The validator does not strip unknown body fields | Pass named fields to the repository, never the whole DTO |

## Current state of zwing-services
Checked on `origin/develop` at bafdceb82.
- Exists: `CustomerGstinDbRepository` (registered in pos-service), `MasterStateDbRepository` and `VendorAuthDbRepository` (provided through core-billing).
- Missing: the four routes, DTOs, service, transformer, tests, and an `updated_by` column in the schema type and migrations.
- Closest reference: vendor GSTIN in console-service (`GstinController`, `GstinService`, `dtos/gstin.ts`, `constants/gst.ts`). It is now on develop and shows the current standard for the same kind of data.

### Tenant handling
Controllers do not check the tenant, and ours will not either. The platform does it:
1. `JwtAuthGuard` is global in pos-service. If `x-tenant-id` differs from the tenant in the token, the request gets 401.
2. The same header selects the tenant's own database connection.
3. The controller only passes on `@RequestContext() ctx`; `ctx.tenantId` and `ctx.loggedInUserId` come from the verified token.

The service still puts `vId: ctx.tenantId` in its queries, as `GstinService` and `ManualDiscountService` do. The **customer** match (`cId`) is different: nothing in the platform checks it, so the service must.

## Clients
**KMP app** (`zwing-mobile-kmp`, `main` at 2ef0da4c, `feature/customer/.../data/GstinApi.kt`)
- Calls all four PHP endpoints today, for the billing customer and for the shipping customer (same calls, that customer's ID).
- Sends every ID as a string, so numeric fields must accept `"12"` as well as `12`.
- Sends the state **name**, but already holds the state's `id` from `location/get-state`, so it can send `stateId`.
- Fills the state from the GSTIN's first two digits and locks the number while editing.
- Allows GSTIN and UIN, with a separate pattern for each.
- Its shared network code already reads our standard errors: 401, `message` on other failures, and `errors` on 422. It also reads `data.message`.
- Needs later: the Node URL, new field names, `data` instead of `list`.

**Web POS**: uses PHP for all four calls. An inactive Node handler for list reads a top-level `list`.

Client changes are out of scope; frontend developers will integrate later.

**Gap:** no states endpoint was found in zwing-services. Clients still need PHP `location/get-state` for the state list. It is not in this ticket.

## Who uses `deleted_at`
Checked 2026-12-30 in zwing-api, legacy console, zwing-services, Web POS, Electron, console SPA and KMP. Reports or tools that query the DB directly are not visible from code.

| Repo | Place | Use |
|---|---|---|
| zwing-api | `TaxController.php:31` create, `:60` list | reads `'0'` |
| zwing-api | `TaxController.php:112` remove | writes `'1'` |
| legacy console | `API/CustomerController.php` `getCustomerGstList`, `addGSt` (add and edit) | reads `'0'` |
| legacy console | `API/CustomerController.php:881` `deleteGstCustomer` | writes `'1'` |
| zwing-services | `service/customer-gstin.ts` (PR #3202) | reads `'0'`, writes `'1'` |

Clients never see the column.

**Renaming it (`is_deleted`) or making it a date breaks both PHP apps** at the places above, unless they change in the same release. Recommendation: leave it until the PHP code is retired. When and by whom a row was removed is already in `updated_at` and `updated_by` for removes made through the new API.

**Existing bug, not from this work:** some legacy reads ignore the flag, so a removed GSTIN can still be used: `POS/CustomerController.php:214` (picks the customer's latest GSTIN when none is sent), `Erp/Ginesys/InvoiceController.php:1657`, and the legacy console customer list.

## Behaviours to test for parity
- [ ] List returns only active rows of that tenant and customer, newest first, with state name
- [ ] Create saves the row with the right state, creator and timestamps
- [ ] Duplicate active GSTIN is rejected; the same GSTIN is allowed for another customer
- [ ] A removed GSTIN can be added again
- [ ] Update changes name and state, never the GSTIN
- [ ] Remove hides the row from list but keeps it in the table
- [ ] Unknown row ID gives "GSTIN not found."
- [ ] Create, update and remove record who made the change
