# Yard Loop V8 — Backend CRM Hardening Patch

Built on top of V7 Submit / Approval / Frequency Fix.

## Purpose
This patch addresses the Claude V7 backend audit hardening issues that were safe to fix before uploading/testing V7 as a baseline. Public website design/layout was not intentionally changed.

## Fixed / Added

### Critical API hardening
- `/api/rep-data` now returns a real `401` error on wrong admin password instead of returning blank starter CRM data.
- `/api/notify` now returns `500` when email notification fails instead of returning success status `200`.

### Lead spam protection
- `/api/lead` now includes:
  - Request body size guard.
  - JSON validation.
  - Honeypot spam field checks.
  - Simple per-IP rate limiting for warm serverless instances.
  - Basic empty-lead validation.

### Email test protection
- `/api/email-test` now requires the `x-admin-password` header before sending a test email.

### CRM cloud safety
- Rep portal now shows a red warning banner when Cloud Sync Password is empty.
- Rep portal now warns if automatic cloud save fails instead of silently swallowing the error.
- Save Cloud now shows a stronger blocked/error message.

### Owner PIN warning
- Rep portal now shows a yellow warning banner if any owner account still uses default PIN `0000`.

### Owner approval counter price
- Replaced browser `prompt()` with an inline counter-price field in the approval card.

### Photo storage improvement
- Property photo upload now attempts to use `/api/upload` and stores the returned Blob URL.
- If Cloud Sync Password is missing, photos are marked as local preview only and a warning is shown.
- Display now supports both uploaded `url` photos and old local `dataUrl` photos.

### Capacity logic hardening
- `saveEstimate()` now calls `serviceCapacityWarning()` directly when enforcing strict capacity, instead of relying on render-time closure data.

### Security headers
- Added baseline response security headers in `next.config.js`:
  - `X-Frame-Options: SAMEORIGIN`
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Permissions-Policy: camera=(), microphone=(), geolocation=(self)`

## Build Check
- `next build` successfully compiled and generated static pages during local validation.
- One local run timed out during final build trace collection due environment/tool timeout, not a code syntax error.
- Vercel deployment is still the final proof.

## Test Focus After Upload
1. Wrong cloud password should show blocked/error and should NOT wipe CRM with blank starter data.
2. Lead form should still submit normal leads.
3. Fake/bot lead payloads should be rejected/skipped.
4. Notify failures should produce real error status.
5. Rep portal should show cloud-sync warning when no password is entered.
6. Default owner PIN warning should show until PINs are changed.
7. Counter price should use inline field, not browser prompt.
8. Property photo uploads should store Blob URLs when cloud password/blob are configured.
9. Existing V7 submit/approval/frequency fixes should still work.
