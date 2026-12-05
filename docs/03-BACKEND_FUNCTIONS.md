# 03 — Backend Functions (Supabase Edge Functions)

Runtime: Deno / TypeScript. Path: `supabase/functions/<name>/index.ts`.
Deploy: `supabase functions deploy <name> --no-verify-jwt` (only public webhooks).
Secrets: `supabase secrets set NAME=value` — never in the client.

## 0. Shared conventions

- **Auth:** protected functions require `Authorization: Bearer <user JWT>`; verify
  with `supabase.auth.getUser(jwt)`. Public functions are limited to
  `paystation-ipn` and `whatsapp-webhook`.
- **Service role:** used inside functions for privileged writes; never returned.
- **Idempotency:** every mutating function must be safe to retry.
- **Errors:** JSON `{ "error": { "code": "...", "message": "..." } }` with an HTTP
  status (400 validation, 401 auth, 403 forbidden, 409 conflict, 429 rate limit,
  500 unexpected).
- **Rate limiting:** per user + IP (simple counter table or in-memory per worker;
  use Postgres counter for durable limits).
- **Jobs:** `finalize-leaderboard`, `generate-invoices`, `anomaly-scan`, `keep-alive`
  require header `x-job-secret: $JOB_SECRET`.
- **Time:** store UTC; accept device-local `usage_date` only for the date bucket.

---

## 1. `create-checkout` (JWT)

Creates an invoice and a PayStation checkout URL.

**Request**
```json
{ "plan_code": "monthly", "provider": "paystation" }
```
**Steps**
1. Auth user; load active plan from `plans`.
2. Create `invoice_number` (e.g. `SS-<userShort>-<epochMs>`), insert `invoices` (pending).
3. Call PayStation `POST /initiate-payment` with server credentials, `invoice_number`,
   `payment_amount` (BDT), customer fields, and `callback_url`.
4. Save nothing sensitive; return `{ invoice_id, payment_url }`.

**Response** `200 { "invoice_id": "...", "payment_url": "https://..." }`

**Notes:** If the user already has an active entitlement, still allow early renewal
(extend from `max(now, period_end)`). Amount is derived from the plan server-side;
never trust a client-supplied price.

---

## 2. `paystation-ipn` (PUBLIC webhook — no JWT)

PayStation POSTs a flat JSON body on successful payment.

**Request (from PayStation)**
```json
{ "invoice_number":"...", "trx_status":"Success", "trx_id":"...",
  "trx_amount":100, "order_date_time":"2026-08-01 15:52:28",
  "payment_method":"bKash", "reference":"..." }
```
**Steps (security order matters)**
1. Parse body. Find invoice by `invoice_number`. If none → 404 (no info leak beyond generic).
2. If `trx_status != "Success"` → 422.
3. **Re-verify** with PayStation `POST /v2/transaction-status` using the trusted server
   credential + `trx_id`. Confirm `trx_status = success`.
4. Confirm `trx_amount` matches `invoices.amount_poisha` (BDT units) within tolerance 0.
5. Idempotency: if invoice already `paid` → return 200 immediately.
6. Mark invoice `paid`, set `paystation_trx_id`, `paid_at`, `period_start/end`.
7. Call `grant_entitlement(user, plan, period)`.
8. Create `referral_events` if eligible (referred user, paid renewal, month ≥ 2) and
   append `wallet_ledger` (`+commission`) — see `docs/07`.
9. Insert a `notifications` row + optional push/WhatsApp reminder.
10. Return **200 fast**, `{ "status": "success" }`. Do heavy work before returning only
    if <2s; otherwise enqueue via a table the cron job drains.

**Idempotency key:** `invoice_number` (and `trx_id`). Protect with a unique constraint
or `update ... where status <> 'paid' returning *`.

**Never** downgrade a paid invoice from a retried IPN.

---

## 3. `sync-usage` (JWT + Play Integrity)

Upserts daily usage and awards points.

**Request**
```json
{
  "device_id":"uuid",
  "usage_date":"2026-12-05",
  "integrity_token":"<play-integrity-token>",
  "apps":[{"package":"com.instagram.android","minutes":42}, ...]
}
```
**Steps**
1. Auth user; assert `devices.user_id = user`.
2. Verify Play Integrity token (server API). Set `integrity_score` (0–100).
3. Clamp each `minutes` to `[0, 1440]`; reject unknown/absurd packages.
4. Upsert `app_usage_daily` on `(user, device, usage_date, app)`.
5. Compute `focus_minutes = clamp(active_minutes - sum(blocked_app_minutes), 0, cap)`.
6. Compute point delta from `config`; enforce `daily_point_cap` using today's ledger sum.
7. Append `point_ledger` only if delta != 0 (idempotent: check `ref_id`).
8. Update `devices.last_seen`, `last_integrity_ok`.
9. Return `{ accepted:true, points_awarded, daily_points }`.

**Anti-abuse:** reject if no/invalid integrity token (configurable soft-fail in dev);
rate-limit to e.g. 1 call/hour/device; flag impossible deltas for `anomaly-scan`.

---

## 4. `claim-referral` (JWT)

**Request** `{ "code": "ABC123" }`
**Steps**
1. Auth; load profile.
2. Reject if `referred_by` already set (one referrer, forever).
3. Reject self-referral (code belongs to self).
4. Find referrer by `referral_code`; reject if not active.
5. Set `referred_by`; optionally insert a `pending` referral marker.
**Response** `{ "ok": true, "referrer_username": "..." }`

---

## 5. `request-withdrawal` (JWT)

**Request**
```json
{ "amount_poisha":20000, "method":"bkash", "account_number":"01XXXXXXXXX", "account_name":"..." }
```
**Steps**
1. Auth; check KYC completeness (phone verified; capture NID later if required).
2. Compute wallet balance from `wallet_balance` view.
3. Require `amount >= config.withdrawal_min_bdt*100` and `amount <= balance`.
4. Enforce no existing `pending` withdrawal for the user.
5. Insert `withdrawals(status=pending)` — **do not** append a negative wallet entry yet.
6. Append `wallet_ledger(-amount, reason='withdrawal', ref_id=withdrawal.id)` at
   **approval** time (or insert a pending hold row — choose one model and document it).
   Recommended: append the negative entry on **admin approval** to avoid double-spend.
**Response** `{ "withdrawal_id": "...", "status": "pending" }`

---

## 6. `whatsapp-webhook` (PUBLIC; Meta verify + events)

**GET** (verification): if `hub.mode=subscribe` and `hub.verify_token == env.WHATSAPP_VERIFY_TOKEN`,
return `hub.challenge` (200); else 403.

**POST** (messages/statuses): parse Meta payload.
1. Extract sender phone (`E.164`), message text / button id.
2. Map phone → `profiles.phone`. If unknown, reply with a registration-help template.
3. On an unlock request:
   - Load `config`: `unlock_per_day`, `unlock_cooldown_minutes`, `unlock_penalty_points`.
   - Count today's granted requests; check cooldown since last grant.
   - If allowed: insert `unlock_requests(granted_until = now() + duration)`,
     append `point_ledger(-penalty, reason='unlock_penalty')`, send FCM data message
     (`type=unlock`, `until=...`), reply success template.
   - Else reply with reason + escalation path.
4. Always acknowledge quickly (200) and log; do not block on outbound API latency.
**Escalation:** include a human support contact per WhatsApp policy (`docs/06`).

**Security:** verify Meta `X-Hub-Signature-256` if configured; rate-limit per phone.

---

## 7. `finalize-leaderboard` (job secret)

**POST** `{ "month": "YYYY-MM" }` or defaults to previous month.
1. Aggregate `point_ledger` per user for the month.
2. Upsert `leaderboard_monthly` rows; compute `rank` (ties → earliest achieved points).
3. Set `finalized=true`.
4. Create `prize_awards` for ranks 1–3 (`status=pending`).
5. Notify winners.

---

## 8. `generate-invoices` (job secret)

Runs daily/monthly. For each `subscriptions` row with `period_end` within N days:
1. If no pending invoice for the next period, create one.
2. Send renewal reminder (push + optional WhatsApp template).
3. If `period_end` passed and unpaid → set `status='past_due'` (app features gated).
Runs with `x-job-secret`.

---

## 9. `anomaly-scan` (job secret)

Flags:
- usage minutes inconsistent with device activity / impossible deltas,
- many accounts per device fingerprint/phone,
- referral velocity / same-payout account reuse,
- repeated failed IPN amount mismatches.
Writes to an `admin_flags` table (add if needed) and/or `admin_audit_log`.

---

## 10. `keep-alive` (job secret)

Simple `select 1` + tiny write to prevent Supabase free-tier pause; called by GitHub
Actions cron (`docs/09`, `docs/10`).

---

## 11. Admin operations (via Next.js server, not Edge)

Admin mutations (approve withdrawal, issue prize, adjust config, suspend user) are
performed by the Next.js server using the service role, then write `admin_audit_log`.
If you prefer Edge Functions, add `admin-*` functions guarded by `is_admin()`.

---

## 12. Environment/secrets checklist

| Secret | Used by |
|---|---|
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | app + functions |
| `SUPABASE_SERVICE_ROLE_KEY` | functions + admin server |
| `PAYSTATION_BASE_URL`, `PAYSTATION_MERCHANT_ID`, `PAYSTATION_PASSWORD` | create-checkout, ipn |
| `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID` | whatsapp-webhook |
| `PLAY_INTEGRITY_PROJECT_ID` + service account JSON | sync-usage |
| `JOB_SECRET` | job functions |
| `FCM_SERVICE_ACCOUNT` | push sending |
