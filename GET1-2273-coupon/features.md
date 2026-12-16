# Coupon module (Console): feature list for confirmation

Scope: Console only (setting up coupons). Redeeming coupons at the POS is not part of this.
Coupon type: **Partner Coupon** only (the old console also offers only this type).

A Partner Coupon is one fixed code (for example `DiscountRupees`) that a partner hands out to customers.
In Console you set up the code, the products it applies to, and the stores where it can be used.
The old console stores no discount value for partner coupons.

## Pages: 4

### 1. Coupon Groups (list)
- Table of all coupon groups, newest first
- Columns: #, Name, Coupon Code, Reference Coupon Code, Description, Category, Type, Status, Buy Assortment,
  Get Assortment, Redemption Cluster(s), Created On, Created By
- Search box, filters, and a show/hide columns option
- Click a name to open the group's details
- Turn a group Active or Inactive, after a confirmation prompt
- "Create New Group" button

### 2. Create Coupon Group
| Field | Rule |
|---|---|
| Coupon Name | Required |
| Reference Coupon Code | Required, and must be unique. This is the code the customer uses to redeem. |
| Coupon Type | Fixed to Partner Coupon |
| Coupon Category | Required. Pick an existing category, or type a new name to create one. |
| Coupon Description | Required |
| Buy Assortment | Optional, more than one allowed. Empty means all products. |
| Get Assortment | Optional, more than one allowed. Empty means all products. |
| Redemption Store Cluster(s) | Optional, more than one allowed. Empty means all stores. |

- Save stays disabled until all required fields are filled.
- On save, the system generates the Coupon Code (for example `C7961PCJ00001`) and the group starts as Active.

### 3. Coupon Group Details (view)
- Read-only view of every field above, plus the generated coupon code, creator and created date
- Assortment and cluster names are listed. When none were chosen, the page shows "All products" or "All stores".

### 4. Edit Coupon Group (new, not in the old console)
- Same form as Create, filled in with the saved values
- Rules to confirm: see Q1 and Q2 below

## Permissions (new)
View, Create, Edit, Change status. The menu entry goes under Customer Benefits, next to Manual Discount.

## Problems and limits in the old console, with proposed improvements
| # | Old console | Proposed |
|---|---|---|
| 1 | No edit: a mistake means creating a new group | Add Edit (page 4) |
| 2 | List shows "All Product / Multiple Product" instead of the assortment names | Show the names, with a tooltip when there are many |
| 3 | "Effective from" and "Valid upto" columns are broken and always empty | Remove them (partner coupons have no dates) |
| 4 | No way to delete a group created by mistake | Optional: allow delete only if the coupon was never redeemed |
| 5 | No export | Optional: export the list to Excel |
| 6 | Redemption history of a coupon cannot be seen | Optional: a "Redemptions" tab on the details page (bill no, store, date) |
| 7 | If saving fails halfway, a new category can still be created | Save everything in one step, so nothing is saved on failure |
| 8 | Status column shows raw ACTIVE/INACTIVE text | Standard status badge, like other Console 2.0 pages |
| 9 | Partner coupons have no validity dates: they stay valid until turned Inactive | Optional: allow an expiry date |

## Confirmed (2026-12-15)
1. Edit: the Reference Coupon Code is locked.
2. Assortments and clusters can still be changed after a redemption.
3. In scope: Edit, Delete. Out of scope: export, redemption history, expiry date.
