# Jira tickets: Coupon (epic GET1-2273) — created 2026-12-16

Every ticket includes its own tests.

| # | Summary | Estimate | Depends on |
|---|---|---|---|
| B1 GET1-2674 (16 Dec) | Backend \| Coupon \| Schemas, repositories, permissions and menu | 4h | – |
| B2 GET1-2675 (17 Dec) | Backend \| Coupon \| Lookup APIs: categories, assortments, store clusters | 3h | B1 |
| B3 GET1-2676 (17 Dec) | Backend \| Coupon \| Coupon group list API | 4h | B1 |
| B4 GET1-2677 (18 Dec) | Backend \| Coupon \| Create coupon group API | 6h | B1 |
| B5 GET1-2678 (21 Dec) | Backend \| Coupon \| Coupon group details and edit APIs | 4h | B4 |
| B6 GET1-2679 (21 Dec) | Backend \| Coupon \| Status change and delete APIs | 3h | B1 |
| F1 GET1-2680 (18 Dec) | Front end \| Coupon \| Routes, menu, permissions and store | 2h | B1 |
| F2 GET1-2681 (22 Dec) | Front end \| Coupon \| Coupon groups list page | 5h | B3, B6 |
| F3 GET1-2683 (23 Dec) | Front end \| Coupon \| Create and edit coupon group page | 6h | B2, B4, B5 |
| F4 GET1-2682 (22 Dec) | Front end \| Coupon \| Coupon group details page | 3h | B5 |
| | **Total** | **40h (5 days)** | |

## Scope of each ticket

**B1 Schemas, repositories, permissions and menu**
- Add the missing `cp_category` and `cp_config_preset` schemas; repositories for cp_group, cp_coupons, assortment and cluster mappings
- Permission seeder: coupon view / create / update / status / delete; menu URL migration (Customer Benefits → Coupon)

**B2 Lookup APIs**
- Active categories; assortments of type CP_BUY and CP_GET; active store clusters

**B3 List API**
- Paging, search and sort; deleted groups excluded
- Returns coupon code, reference code, category, status, assortment and cluster names, created on/by

**B4 Create API**
- Required fields; reference code required and unique per vendor ("Reference Coupons Code Already Exist!")
- Category: use an existing one or create one by name
- Group, buy/get assortment mappings, cluster mappings, and 1 coupon row with a generated coupon code (same format as legacy)
- Everything in one transaction: nothing is saved if any step fails

**B5 Details and edit APIs**
- Details: all fields with assortment and cluster names
- Edit: name, category, description, assortments and clusters; the reference code cannot be changed; mappings are replaced in one transaction

**B6 Status change and delete APIs**
- Active ⇄ Inactive for the group and its coupon
- Delete: soft delete; blocked if the coupon has been redeemed

**F1 Routes, menu, permissions and store**
- Routes for list / add / view / edit; permission keys; Pinia store; API calls through `runNodeV2Request`

**F2 List page**
- Grid with the legacy columns (assortment/cluster names instead of "Multiple Product"; broken date columns dropped)
- Search, filters, column chooser; Active/Inactive toggle and delete, each with a confirmation; "Create New Group" button

**F3 Create and edit page**
- Form fields and validation (Save disabled until valid); select a category or add a new one
- Multi-selects for buy/get assortment and clusters; reference code read-only in edit; unsaved-changes prompt on leave

**F4 Details page**
- Read-only view of every field; "All products" / "All stores" when none were chosen; Edit and Back buttons
