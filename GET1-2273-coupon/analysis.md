# GET1-2273 — Coupon module: legacy analysis

Source: `html/zwing-console-legacy`
- Web routes `routes/web.php:1074` → `CouponsController` (blade shells): `/coupons/group-list`, `/coupons/add`, `/coupons/view/{id}`
- API routes `routes/api.php:780` → `API/CouponsController.php`
- Vue: `resources/assets/js/components/Coupons/{GroupList,CouponCreation,CouponGroupView}.vue`
  (other files in that folder are Gift Voucher, out of scope)
- zwing-api is not involved: everything runs in the legacy console's own Laravel API.

## Screens
1. **Group list** (`GroupList.vue`), server-side datatable on `/api/v1/coupons/list`.
   Columns: #, Name (link to view), Coupon Code, Ref Coupon Code, Description, Category, Type, Status (toggle),
   Buy Assortment / Get Assortment / Redemption Cluster (flag 0/1 shown as "All Product"/"Multiple Product", "All Store"),
   Created On, Created By. Effective from / Valid upto columns point at `gv_group.*` (legacy bug, not shown).
   "Create New Group" opens add. An edit link exists in a commented-out template, so there is **no edit**.
2. **Create** (`CouponCreation.vue`). Only the **PARTNER** type is selectable (OPEN and PERSONALISED are `v-if="false"`).
   For PARTNER the effective/expiry, buy condition, discount, apply-on and redemption preference sections are hidden.
   In practice the form has: name*, ref coupon code, category* (select or create a new one inline), description*,
   buy assortment, get assortment, redemption clusters.
3. **View** (`CouponGroupView.vue`), read-only details from `getGroupDetails/{id}` plus a redemption-preferences modal.

## APIs (all scoped by `Auth::user()->v_id`)
| Legacy endpoint | Does |
|---|---|
| ANY `coupons/list` | cp_group ⟕ cp_coupons ⟕ vendor_auth(created_by) ⟕ cp_category, group by grp id, order created_at desc, datatable |
| GET `coupons/get-category-list` | cp_category where status ACTIVE (**no v_id filter**: legacy bug) |
| GET `coupons/getAssortmentList` | pro_promo_assortment TYPE `CP_GET` and `CP_BUY`, returned as 2 lists |
| GET `coupons/getClusterList` | cluster status 1, not deleted |
| GET `coupons/get-cp-configuration` | cp_config_master status 1 as a tree (config_parent); `discount_limit` and `reset_redemption_limit` disabled |
| GET `coupons/get-config-preset-list` | cp_config_preset for v_id + count |
| GET `coupons/get-presetDetails/{id}` | preset mapping ⟕ config_master |
| GET `coupons/getGroupDetails/{id}` | group + category, creator, preset, coupon codes; GROUP_CONCAT names of buy assortments (TYPE CP_BUY), get assortments (CP_GET) and clusters, or "No Assortment…" / "No Store Cluster…" text; preset values |
| POST `coupons/createGroup` | see below |
| POST `coupons/change-status` | update cp_group.status and cp_coupons.status for the group (**no v_id check**) |

## createGroup logic
1. `ref_cp_code` trimmed; if it already exists in cp_coupons for v_id → 422 "Reference Coupons Code Already Exist!"
   (an empty ref code also collides after the first empty one).
2. Category required (422). If there is no cp_cat_id, find an ACTIVE category by name for v_id or create one.
3. If `configPresetId` is sent but empty, create a cp_config_preset with `presetName` (not sent for PARTNER).
4. PARTNER: discount_factor = 0.
5. In a transaction: insert cp_group (status ACTIVE; buy_assortment/get_assortment/is_cluster = 0/1 flags;
   buy_cond_behaviour only when is_buy_cond_applicable = Y; get_unit_esp_type only when FIXED_UNIT).
6. Insert cp_grp_assortment_mapping rows for buy and get assortments (same table, told apart by the assortment's TYPE).
7. Insert cp_redemption_cluster rows.
8. On a new preset: insert cp_config_preset_mapping for the 3-level config tree (checkbox → display_info, otherwise allowed_value).
9. If the type is not PERSONALISED: insert 1 cp_coupons row: cp_code = `voucher_code_generate(grp,v_id,'CP')`,
   coupons_sequence = last + 1, coupons_status Available, status ACTIVE, effective_from/valid_upto.
   Note: the category create and preset create happen **before** `DB::beginTransaction`, and catch uses `Exception` with no import, so rollback is unreliable.

## Tables
cp_group, cp_coupons, cp_category, cp_grp_assortment_mapping, cp_redemption_cluster, cp_config_master,
cp_config_preset, cp_config_preset_mapping, pro_promo_assortment (CP_BUY/CP_GET), cluster, vendor_auth.

## Already in zwing-services (`packages/data-schemas/src/tenant-schemas`)
coupon, cp-group, cp-group-assortment-mapping, cp-redemption-cluster, cp-config-master, cp-config-preset-mapping,
cp-transaction-logs, cluster, pro-promo-assortment. **Missing: cp_category, cp_config_preset.**
console-service has no coupon endpoints yet. The SPA has no coupon screens.

## Open questions
- Is scope PARTNER only (as in legacy) or do we enable OPEN/PERSONALISED now?
- Edit / delete: legacy has neither. Add them like manual discount?
- What does "integrate on top of manual discount" mean: reuse its list/sidebar pattern, or a functional link?
- `voucher_code_generate` helper: the code format must be ported exactly (need to read it).
