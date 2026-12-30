# WORK-591 Plan  (status: implemented, PR #3202)

**Final decisions (2026-12-30):** no unique index and no duplicate cleanup, so only the `updated_by` migration was written. Login only, no permission code. Where the text below says otherwise, this note wins.

Scope: **APIs only**, in `zwing-services` / `pos-service`, plus two tenant migrations. No frontend work; frontend developers integrate later. No change to the legacy PHP code.

| | |
|---|---|
| Worktree | `/var/www/zwing-services-customer-gstin` |
| Branch | `feature/WORK-591-customer-gstin` (from `origin/develop` at bafdceb82) |
| PR title | `WORK-591: Move customer GSTIN endpoints for KMP` |
| PR base | `develop` |

Works links a PR when its title or branch contains `WORK-591`; both do.

## API
All `POST` under `/pos/customer/gst`, bearer token and `x-tenant-id` required.

| Endpoint | Body | `data` on success (HTTP 200) |
|---|---|---|
| `list` | `customerId` | `[record]`, newest first; `[]` when none |
| `create` | `customerId, gstin, legalName, stateId, type?` | `{...record, message}` |
| `update` | `customerId, id, legalName, stateId?` | `{...record, message}` |
| `remove` | `customerId, id` | `{id, message}` |

`record`: `id, gstin, legalName, stateId, stateName, createdAt, createdBy, updatedAt, updatedBy`. The two `By` fields are user names, as in Manual Discount; null when unknown.

Success envelope: `{status: 200, success: true, data}`.

### Validation
| Field | Rule |
|---|---|
| `customerId` | required string, trimmed, max 200 |
| `id`, `stateId` | integer from 1; numeric strings accepted, because KMP sends IDs as strings |
| `legalName` | required, trimmed, not blank, max 255 |
| `gstin` | required, trimmed, uppercased, checked against the pattern for `type` |
| `type` | `GSTIN` (default) or `UIN`; selects the pattern only, not stored |

- GSTIN pattern: `^\d{2}[A-Z]{5}\d{4}[A-Z][1-9A-Z]Z[0-9A-Z]$`, same as the vendor GSTIN API.
- UIN pattern: `^\d{2}[A-Z0-9]{13}$`, same as KMP and Web POS.
- The GSTIN cannot be changed by update, as today. A `gstin` sent to update is ignored.

### Errors
| Case | HTTP | Message |
|---|---|---|
| Missing, blank or wrong-type field; bad GSTIN | 422 | field-level `errors` |
| Unknown state | 422 | State not found |
| First two digits do not match the state | 422 | First two digits of GSTIN should match the selected state code |
| Same active GSTIN on this customer, including simultaneous requests | 409 | This GSTIN already exists for this customer |
| Row missing, already removed, or of another customer | 404 | GSTIN not found |
| No or invalid token, or tenant differs from the token | 401 | from the global guard |

Not checked: whether the customer exists. Customers live in CRM and the old API does not check either; it would add a CRM call to every request.

## Code
New files in `apps/pos-service/src`:
1. `http/controllers/customer-gstin.ts`: `@Controller('customer/gst')`, extends `RestController`, uses `@Validate`, `@RequestContext`, `@Serializer`. Passes `ctx` on, with no tenant code of its own.
2. `dto/customer-gstin.ts`
3. `service/customer-gstin.ts`: all rules. State names and user names are each read in one query.
4. `transformers/customer-gstin.ts`
5. `constants/customer-gstin.ts`: patterns and messages.

Existing files, small additions:
- `module.ts` and the `dto`, `service`, `transformers` index files: registration and exports.
- `packages/data-schemas/.../customer-gstin.ts` (schema type): add `updatedBy`; change `deletedAt` to `'0' | '1'`.

## Migrations (`database/schema/tenant`)
Both safe to run twice. I write them; Butler runs them.

1. **`..._customer_gstin_updated_by.sql`**: `updated_by INT UNSIGNED NULL AFTER created_by` (`vendor_auth.id`). Existing rows stay NULL, meaning unknown.
2. **`..._customer_gstin_unique_active.sql`**: generated column `active_gstin` (the GSTIN when active, else NULL) and a unique index on `(v_id, c_id, active_gstin)`. Existing duplicates must be handled first: keep the newest active row per customer and GSTIN, mark the others removed. **This changes data, so it needs approval.**

Order: run the migrations, then deploy the code. `updated_by` is required for create, update and remove to work.

`updated_by` is only set by the new API. Until clients leave PHP, a PHP edit changes `updated_at` but leaves the older `updated_by`.

## Differences from legacy
| Legacy | New |
|---|---|
| Row ID alone is enough to edit or remove | Customer must match too |
| Failures return HTTP 200 with `status: fail` | 404 / 409 / 422 |
| snake_case; `state_id` = name, `gstin` = row ID | camelCase; `stateId` and `id` mean what they say |
| No format or state check | Both checked |
| `vu_id` from the body is the creator | User from the token |
| Last editor unknown | `updated_by` |

Kept: soft delete, a removed GSTIN can be added again, login is enough (no permission code).

## Tests
- **Unit** (`test/unit/pos-service/customer-gstin.service.spec.ts`): each error above, duplicate error from MySQL becomes 409, missing state name, user and tenant taken from `ctx`, `updatedBy` on all three writes, update without `stateId`.
- **DTO unit**: lowercase and spaces, string IDs, blank name, GSTIN against UIN.
- **Smoke** (`test/smoke/customer-gstin-api.smoke.spec.ts`): four routes, envelope, 422, 404, 409, `vId` in the body ignored.
- **Integration** (real MySQL, Docker): enum flag on list and remove, re-add after remove, two simultaneous creates leave one row, both migrations run twice. `customer_gstin` must be added to the test seed.
- Then the unit lane, typecheck and `pnpm run build`.

## Steps
1. Approve this plan. (Worktree and branch already exist.)
2. Install packages in the worktree. Never commit `nodemon.json` or `tenant-options-factory.ts`.
3. Migrations and schema type, then DTOs, service, controller.
4. Tests, then a self-review of the diff.
5. Commit, push and PR only when asked.

## Decisions needed
1. **Unique index with duplicate cleanup: include it?** Recommended. Without it, simultaneous creates can still leave duplicates. It can also be a later PR.
2. **Permission:** login only (planned, as today), or `pos.customers.edit-information` for create, update and remove?
