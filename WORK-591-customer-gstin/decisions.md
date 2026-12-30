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
