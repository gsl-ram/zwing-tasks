# GET1-2273 — Manual Discount migration (epic)

Jira: https://ginesysone.atlassian.net/browse/GET1-2273
Phase: testing (main work done, one open issue)
Last updated: 2026-12-14

## Branches
| Repo | Branch |
|---|---|
| zwing-services | feature/manual-discount |
| zwing-console-spa | feature/manual-discount |

## Current state
Manual Discount legacy → console-spa + zwing-services migration is complete. One issue remains (details pending from user).

## Next step

## Blockers

## 2026-12-16
- Added Updated On / Updated By to the list (services + SPA, uncommitted). updated_by is set on save, activate/deactivate and delete.
- New migration database/schema/tenant/20261216120000_manual_discount_updated_by.sql — NOT run; Butler must run it.
- GET1-2662 analysed: apply fails only when the customer's CRM group has allowManualDiscountPerItem explicitly false (core-billing cart-service check); POS list does not check it. Fix pending user decision.
