# Manual Discount: Console test cases

App: `zwing-console-spa`, route `/customer-benefits/manual-discount/list`.
Backend: console-service `/console/manual-discount/*` (services PR #3018).

How to run: log in to the console, open the page, and follow each case.
Cases that change data use only records created by the tester (prefix `QA-MD-`),
and those records are deleted at the end (C-96).

Result values: PASS, FAIL (with a note), SKIP (with the reason).

## 1. Navigation and permissions

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-01 | Menu entry | Open the left menu, Customer Benefits | "Manual Discount" is listed under Customer Benefits || PASS |
| C-02 | Open from menu | Click Customer Benefits > Manual Discount | URL is `/customer-benefits/manual-discount/list`, page title "Manual Discount", no "Access Restricted" || PASS |
| C-03 | Breadcrumb | Look at the header | "Customer Benefits / Manual Discount / List" || PASS |
| C-04 | Base route redirect | Open `/customer-benefits/manual-discount` | Redirects to `.../list` || PASS (menu link opens the base route, lands on /list) |
| C-05 | Direct URL after reload | Reload the list page | Page loads again with the list || PASS |
| C-06 | Gift Voucher breadcrumb (changed in this PR) | Open Customer Benefits > Gift Voucher | Breadcrumb starts with "Customer Benefits" || PASS |
| C-07 | No permission | User without `manual-discount.*` permissions opens the URL | "Access Restricted" || SKIP (needs a user without the permissions) |
| C-08 | Create permission off | User without create permission | "New Manual Discount" disabled with a tooltip || SKIP (same) |
| C-09 | Update/delete/status permission off | User without those permissions | Edit/Delete icons and status switch disabled with tooltips; no row checkboxes when neither status nor delete is allowed || SKIP (same) |

## 2. Listing

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-10 | Columns | Open the list | #, Discount Code, Name, Description, Applicable Level, Assortment, Discount Type, Discount Value, Minimum Bill Value, Allocated To, Effective Date, Valid Upto, Created/Updated columns, Status, Actions || PASS |
| C-11 | Default sort | Open the list | Newest first (ID descending) || PASS |
| C-12 | Labels | Look at rows | "Bill level"/"Item level", "Fixed amount"/"Percentage", "₹ 100" / "10%", "N Stores"/"N Customer Groups" || PASS |
| C-13 | Empty values | Row with no minimum bill value / assortment | Shows "Not specified" || PASS |
| C-14 | Dates | Effective Date / Valid Upto | Calendar date as saved (no timezone shift), e.g. "01 Dec 2026" || PASS |
| C-15 | Pinned columns | Scroll the grid horizontally | Status and Actions stay pinned on the right || PASS |
| C-16 | Vertical scroll | Scroll down the grid | Rows scroll inside the grid; header stays || PASS (page scrolls; grid grows with page size by design) |
| C-17 | Row count text | Look above the grid | "1 to 20 of N. Page 1 of M" || PASS |
| C-18 | Empty state | Filter or search to no rows | "No manual discounts available" empty state (or no-match message) || PASS (no-match shows the generic "No manual discounts available": shared AgGridWrapper shows the "no match" text only for client-side grids) |

## 3. Pagination

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-20 | Next / previous page | Click next, then previous | Rows change, "21 to 40", then back to "1 to 20" || PASS |
| C-21 | First / last page | Click last, then first | Last page shows the remaining rows; first returns to page 1 || PASS (last page 81-88, 8 rows) |
| C-22 | Page size | Change page size (e.g. 50) | Up to 50 rows, page count updates || PASS (50: "1 to 50 of 88. Page 1 of 2") |
| C-23 | Row numbers | Go to page 2 | # column continues (21, 22, ...) || PASS |

## 4. Search, filters, sort, date range, export

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-30 | Search by name | Type part of a discount name in search | Only matching rows; count updates || PASS |
| C-31 | Search by code | Type a discount code | The matching row || PASS |
| C-32 | Search no match | Type random text | No-match empty state || PASS (see C-18 note) |
| C-33 | Clear search | Clear the search box | Full list again || PASS |
| C-34 | Text column filter | Filter Name "contains" a value | Only matching rows || PASS |
| C-35 | Applicable Level filter | Filter Applicable Level by "Bill level" / "Item level" | Only rows of that level || PASS (44 + 44) |
| C-36 | Number filter | Filter Discount Value "greater than" a value | Only matching rows || PASS |
| C-37 | Date filter | Filter Effective Date "equals" a date | Only rows with that date || FAIL (known shared bug: date "equals" returns 0 rows; ">" and "<" work. Separate ticket pending) |
| C-38 | Clear filter | Reset the filter | Full list again || PASS |
| C-39 | Sort | Click a sortable header (Name) twice | Ascending, then descending || PASS |
| C-40 | Not sortable | Allocated To / Actions headers | No sort || PASS |
| C-41 | All Time / date range | Look at the "All Time" chip; filter Created At by a range | Chip is a label only; Created At filter returns rows in the range || PASS ("All Time" is a label; date range done with the Created At advanced filter, which works. Note: "Created At > 15 Dec" includes 15 Dec rows, shared behaviour) |
| C-42 | Export | Use the export option | File `Manual-Discounts-<timestamp>` downloads with the visible columns || PASS (content checked with getDataAsCsv; file name Manual-Discounts-<timestamp>.csv, no Actions column. Notes: empty first column from the checkbox column, only the loaded page is exported; both shared) |

## 5. Details sidebar

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-50 | Open by row click | Click a row (not status/actions/checkbox) | Details sidebar opens with the discount name as title || PASS |
| C-51 | Clicks that must not open | Click the status switch, an action icon, the checkbox | Details sidebar does not open || PASS |
| C-52 | Fields | Look at the details | Discount code, Description, Status, Applicable level, Discount type, Discount value, Assortment, Minimum bill value (bill level only), Effective date, Valid upto || PASS |
| C-53 | Store allocation grid | Open a store-allocated discount | "Allocated to N Stores", grid of store code/name/location || PASS (5 stores) |
| C-54 | CG allocation grid | Open a CG-allocated discount | "Allocated to N Customer Groups", names from CRM || PASS |
| C-55 | Edit from details | Click Edit in the details sidebar | Form sidebar opens in edit mode for that discount || PASS |
| C-56 | Close | Click ✕ | Sidebar closes || PASS |

## 6. Create (New Manual Discount)

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-60 | Open | Click "New Manual Discount" | "New Manual Discount" sidebar, empty form, "Select Stores or Customer Groups" disabled until Allocate to is picked || PASS |
| C-61 | Required fields | Pick Allocate to, click next with an empty form | Errors: Name, Description, Discount value, Effective date; toast "Kindly fix the validation errors." || PASS |
| C-62 | Item level needs assortment | Item level, no assortment, next | "Assortment is required for an item level discount." || PASS |
| C-63 | Bill level assortment optional | Bill level, pick then "Remove assortment" | Assortment cleared, no error || PASS |
| C-64 | Min bill only for bill level | Switch Bill ↔ Item level | Minimum bill value shows only for bill level || PASS |
| C-65 | Discount value rules | Enter 0, -1, abc, 1.234 | "must be a number greater than 0, with at most 2 decimals" || PASS |
| C-66 | Percentage max | Percentage, enter 101; then 10.5 | 101: "cannot be more than 100."; 10.5 accepted || PASS (100 and 10.5 OK, 101 error) |
| C-67 | Amount max | Fixed amount, enter 10000000 | "cannot be more than 9999999." || PASS |
| C-68 | Type switch clears value | Enter a value, switch Fixed ↔ Percentage | Value cleared, label changes amount/percentage || PASS |
| C-69 | Min bill value rules | Enter 0 / 1.234 | "Minimum bill value must be at least 0.01, with at most 2 decimals." || PASS |
| C-70 | Dates | Effective date before today not pickable; Valid upto disabled until effective date set; valid upto before effective | Past dates disabled; "Valid upto date cannot be before the effective date." || PASS |
| C-71 | Text length | Paste > 191 chars into Name | Stops at 191 || PASS (typing stops at 191) |
| C-72 | Allocation step (stores) | Fill a valid form, Stores, next | "Select Stores" grid, search, pagination, "0 selected"; Save disabled || PASS |
| C-73 | Select / deselect | Tick rows, untick | Count updates; Save enabled only with at least one || PASS |
| C-74 | Select all | Header checkbox | All rows of the list selected; count matches || PASS (81 selected) |
| C-75 | Search in allocation | Type a store name | Grid filters; earlier ticks are kept || PASS |
| C-76 | Back to Form | Click Back to Form | Form keeps the values; summary "N Stores selected" || PASS |
| C-77 | Switch allocation kind | With stores selected, pick Customer Groups | Dialog "Switching to Customer Groups clears the N Stores you selected"; Cancel keeps; Yes clears and switches || PASS (checked earlier the same day) |
| C-78 | CG allocation step | Customer Groups, next | "Select Customer Groups" grid with groups from CRM || PASS |
| C-79 | Save | Select one, Save | Toast "Manual discount created successfully.", sidebar closes, new row on top as Active || PASS (QA-MD-Bill-25, QA-MD-Item-10.5) |
| C-80 | Duplicate name | Create another with the same name | API error toast, nothing created || PASS ("A manual discount with this name already exists.", sidebar stays open) |
| C-81 | Discard (no changes) | Open New, Discard | Closes without asking || PASS |
| C-82 | Discard (changes) | Type a name, Discard / ✕ | "Do you wish to discard the changes?"; "Do not Discard" keeps; "Yes, Discard" closes || PASS |
| C-83 | Sidebar scroll | Small window height, long form | Form scrolls inside the sidebar; footer buttons stay visible || PASS |

## 7. Edit

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-84 | Open edit | Edit icon on a row | "Edit Manual Discount", fields filled, assortment label shown || PASS |
| C-85 | Update from form | Change description only | "Update" enabled (disabled before a change); saves without opening the allocation step || PASS (Update disabled again when the change is undone) |
| C-86 | Saved selection ticked | Edit, "Change Stores" | Saved stores ticked, "N selected"; one on another page still counted || PASS (checked earlier the same day) |
| C-87 | Hidden saved ids | Saved CG no longer in CRM | Note "N customer group already allocated is not listed here ... will stay allocated", kept on save || PASS (simulated a CG missing from CRM by intercepting the response) |
| C-88 | Running discount past date | Edit a discount whose effective date is in the past | Past saved date accepted; other past dates rejected || PASS (saved 15 Dec accepted, 14 Dec rejected; not saved) |
| C-89 | Update | Change something, Update | Toast "Manual discount updated successfully.", Updated At/By change in the list || PASS |

## 8. Status, delete, bulk actions

| ID | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-90 | Status toggle cancel | Click the switch, Cancel | Switch goes back, no change || PASS |
| C-91 | Status toggle confirm | Click the switch, "Yes, Deactivate" | Toast, row shows Inactive, Updated At changes || PASS |
| C-92 | Delete one | Delete icon, confirm | "Are you sure you want to delete the manual discount X? ... cannot be undone."; toast; row gone || PASS |
| C-93 | Bulk buttons | Tick 2 rows | Header shows Activate (2), Deactivate (2), Delete (2) || PASS |
| C-94 | Bulk activate/deactivate | Bulk Deactivate, confirm | "2 manual discounts deactivated successfully.", selection cleared || PASS |
| C-95 | Bulk delete | Bulk Delete, confirm | "2 manual discounts deleted successfully.", rows gone || PASS (bulk delete run with 1 row; bulk activate/deactivate with 2) |
| C-96 | Cleanup | Delete every `QA-MD-` record left | None left || PASS (both QA records deleted) |

### Re-run 2026-12-23: services fixes #18-20 (uncommitted), Console :5173 → local console-service :5001

| # | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-97 | Create bill level, stores | Fixed ₹75.5, min ₹500, 24–31 Dec, 2 stores | 200; dates sent as `YYYY-MM-DD`; row M9612312260001 (id 118) | PASS |
| C-98 | Create item level, CG, today's date | 12.5%, assortment 45_disc_lak, 23–30 Dec, 2 groups | 200; id 119, M9612312260002 | PASS |
| C-99 | Details of a CG discount (#19 path, CRM up) | Open 119 | Group code and name from CRM (CG00101 lakshay, CG00100 special customer) | PASS |
| C-100 | Edit | 119: 15%, valid upto 31 Dec | 200; list shows 15%, 31 Dec | PASS |
| C-101 | Datetime date refused (#20) | `validUpto` rewritten to `2026-12-31T20:00:00Z` in the update request | 422 "Valid Upto must be a date in YYYY-MM-DD format"; toast; form stays open; record still 15% | PASS |
| C-102 | Status toggle | 118 deactivate, then activate | 200 both; `updated:[118]` | PASS |
| C-103 | Bulk delete (cleanup) | 118 + 119, Delete (2) | "2 manual discounts deleted successfully."; list back to 88 | PASS |
| C-104 | GSTIN after restore to develop (#18) | GSTIN list; Edit row 2, discard | List 22 rows; `GET /console/gstin/38` 200; nothing saved | PASS |

Not testable in the browser: the #19 warn log (needs CRM down; unit test covers it).

### 2026-12-23: New/Edit/Summary pages (uncommitted), Console :5173 → preview pr-3018

| # | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-105 | New page | Open New; leave Name empty; amount 0 then 12.5; Effective Date after Valid Upto | Error only after leaving the field; Save tooltip names the first problem | PASS |
| C-106 | Create, stores | ₹12.5, min ₹100, 30-31 Dec, 2 stores | 200; id 121; back to the list without a prompt | PASS |
| C-107 | Switch kind | Tick 1 group, 2 stores, switch back and forth | Each kind keeps its ticks; only the open one is saved | PASS; replaced by C-119..C-121 |
| C-108 | Select all | Header checkbox | 80 selected, then 0 with an error | PASS |
| C-109 | Unsaved changes | Back arrow on a changed form | Discard prompt; staying keeps the form | PASS |
| C-110 | Edit unchanged | Open 121 | 2 selected; Update disabled, "No changes to update." | PASS |
| C-111 | Edit description only | Save | 200; no allocation in the request | PASS |
| C-112 | Edit to item level, %, 2 groups | Save | 200; assortment and groups saved; no min bill value | PASS |
| C-113 | Direct links | /new, /121/edit, unknown id | First two open; unknown edit id goes to the list | PASS |
| C-114 | Search with ticked rows | Tick 2, search | Ticks and bulk buttons cleared; new empty text | PASS |
| C-115 | Toggle one row | Deactivate 121 with 2 rows ticked | Reload in place; ticks stay | PASS |
| C-116 | Level filter, expired badge, pinned code | List | Filter sends ITEM_LEVEL; past Valid Upto shows Expired; Discount Code stays left | PASS |
| C-117 | Summary page | Open a store and a customer group discount; Edit; Back; unknown id | Fields and allocation shown; Edit opens; Back returns; unknown id shows an error | PASS |
| C-118 | Delete (cleanup) | Delete 121 | 200; list back to 88 | PASS |
| C-119 | Switch with ticks, Cancel | Edit 114 (2 groups), pick Stores, Cancel | "Change Allocation" asks; Cancel puts the radio back and keeps 2 selected | PASS |
| C-120 | Switch with ticks, confirm | Same, "Yes, Change", then pick Customer Groups | Stores 0 selected; going back shows the 2 saved groups, Update disabled | PASS |
| C-121 | Switch on New | Nothing ticked; then 1 group ticked | No question; then asks; both lists are empty after the switch | PASS |
| C-122 | Code is the link | List; click the code, then a name cell | Only the code looks like a link; both open `/:id/summary`; Back returns | PASS |
| C-123 | Export | Download CSV, 88 discounts, first page loaded | Columns and values right, no HTML | PASS for the format; only the 20 loaded rows are in the file (shared grid) |
| C-124 | Audit fields on the summary | Open 82, 83, 84, 85, 111, 114; compare with the list | Created At/By and Updated At/By match the list | PASS on 5173 with a local console-service (5011) for the details call; the pr-3018 preview still served the old API |

Not tested in the browser: roles (permissions are bypassed locally), the 200-row bulk limit and a store the user cannot see (specs cover the last two). Cashpoint and Cluster summaries opened fine; their edit forms were not checked.

### 2026-12-30: DiscountFields without v-model on a prop (#797, `ceec0d972`), Console :5173 → stage, tenant 105

| # | Case | Steps | Expected | Result |
|---|---|---|---|---|
| C-125 | Discount Type filter | List; Percent, then Fixed | Only P rows (27), only A rows (61) | PASS |
| C-126 | Typing in the form | "abc"; 12.55 + backspace; 150%; switch type | Value errors shown; 12.5; switching the type clears the value | PASS |
| C-127 | Create | Item level, assortment 45_disc_lak, 10.5%, 31 Dec, store samuu | 200; id 125; back to the list | PASS |
| C-128 | Edit | Deactivate 125, open Edit, 25.75% and a new name, Update | Saved values load; Update disabled until a change; summary shows the new values | PASS |
| C-129 | Delete (cleanup) | Delete 125 | 200; list 89 → 88 | PASS |
| C-130 | Cashpoint forms (shared store grid) | Open New; open Edit of "New One" without saving | 82 stores; Edit has 9 ticked | PASS |

Specs: 199 files / 2268 tests pass (3 skipped); ESLint, Prettier and the build pass.
