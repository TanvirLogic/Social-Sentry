# 01 — Architecture

## 1. High-level diagram

```
┌──────────────────────────── Flutter app (Android, sideload build) ────────────────────────────┐
│  UI (feature-first)                                                                             │
│  ┌────────────┐ ┌──────────────┐ ┌───────────┐ ┌────────────┐ ┌────────────┐ ┌──────────────┐ │
│  │  Auth      │ │ App blocking │ │  Usage    │ │  Points /  │ │ Subscription│ │ Referral /   │ │
│  │            │ │ (Access. +   │ │ collector │ │ Leaderboard│ │ + checkout  │ │ wallet       │ │
│  │            │ │  overlay)    │ │           │ │            │ │             │ │              │ │
│  └────────────┘ └──────────────┘ └───────────┘ └────────────┘ └────────────┘ └──────────────┘ │
│  Supabase SDK (anon key)   Firebase Messaging/Crashlytics   WorkManager   GitHub updater       │
└───────────────────────────────────────────────┬─────────────────────────────────────────────────┘
                                                │ HTTPS (JWT)
                                                ▼
┌────────────────────────────────── Supabase project ───────────────────────────────────────────┐
│  Auth (email/phone)   Postgres + RLS   Realtime   Storage                                     │
│  Edge Functions (Deno/TS): create-checkout, paystation-ipn, sync-usage, claim-referral,       │
│                           request-withdrawal, whatsapp-webhook, finalize-leaderboard, ...     │
└───────────────┬───────────────────────────────────────┬───────────────────────────────────────┘
                │ server-to-server                      │
                ▼                                       ▼
        PayStation API                         WhatsApp Cloud API
   (initiate-payment, status, IPN)          (webhook in, messages out)
                ▲
                │
┌───────────────┴──────────────── Next.js admin (Vercel) ───────────────────────────────────────┐
│  Server-only service role: users, billing, withdrawals, leaderboard, prizes, fraud, config,    │
│  unlock logs, audit. Browser never holds the service role key.                                 │
└────────────────────────────────────────────────────────────────────────────────────────────────┘
                                         ▲
                                         │ GitHub Actions (build APK, scheduled jobs)
                                         └────────────── GitHub Releases (APK + update manifest)
```

## 2. Components and responsibilities

| Component | Responsibility | Never does |
|---|---|---|
| Flutter app | UI, local blocking, usage collection, calls Edge Functions, FCM handling | Hold service-role/PayStation/WhatsApp secrets |
| Supabase Postgres | Source of truth, RLS, ledgers, views | Trust client-reported balances |
| Edge Functions | Payments, IPN, sync validation, withdrawals, webhook, jobs | Expose secrets to client |
| Admin (Next.js) | Server-rendered ops UI, admin actions, payouts | Ship service role to browser |
| PayStation | Hosted checkout, transaction status, IPN | Provide recurring billing |
| WhatsApp Cloud API | Inbound unlock requests, outbound templates | Be replaced by unofficial libs |
| Firebase | FCM push + Crashlytics/Analytics | Store business data |
| GitHub | CI builds, Releases, scheduled jobs | Update Play-installed apps |

## 3. Build flavors

| Flavor | Distribution | Payments | Updates | Notes |
|---|---|---|---|---|
| `sideload` | GitHub APK | PayStation hosted checkout | GitHub self-update | First release. |
| `play` (later) | Google Play | Google Play Billing | Play in-app update | Requires policy declarations; see `docs/11`. |

All payment/entitlement logic is provider-agnostic: a `BillingProvider` interface
feeds a single server-side `grant_entitlement()` path (see `docs/04`).

## 4. Key data flows

### 4.1 Usage sync & points
```
App (WorkManager, every N hours)
  → collect per-app foreground minutes (UsageStats)
  → attach Play Integrity token + device id + date
  → call sync-usage (JWT)
      → verify integrity, clamp values, detect anomalies
      → upsert app_usage_daily (idempotent per user/device/date/app)
      → compute point delta (config-driven, capped)
      → append point_ledger
  ← response { accepted, pointsAwarded, dailyTotal }
```

### 4.2 Subscription payment
```
App → create-checkout(plan)  → Edge Function
      → insert invoice (unique invoice_number, pending)
      → POST PayStation /initiate-payment (server secret)
      ← payment_url
App opens hosted checkout (web view / browser)
User pays
PayStation → POST paystation-ipn (unsigned JSON)
      → look up invoice, verify trx_status = Success
      → re-check via /v2/transaction-status, match amount
      → idempotent guard: already paid? return 200
      → mark paid → grant_entitlement() → create referral_events
      ← 200 {"status":"success"}
App polls get-subscription (or FCM) to refresh entitlement
```

### 4.3 Emergency unlock (WhatsApp)
```
User WhatsApps business number
  → whatsapp-webhook (verify token) receives message
  → map WhatsApp phone → profile
  → enforce unlock_per_day / cooldown / reason
  → insert unlock_requests (granted_until)
  → send FCM data message to user's devices
  → reply via Cloud API template/free-form
App receives FCM / syncs → reads granted_until → unblocks locally → applies point penalty
```

### 4.4 Withdrawal
```
App → request-withdrawal(amount, method, account) (JWT)
  → wallet balance (sum ledger) >= max(amount, withdrawal_min)
  → insert withdrawals(status=pending)
Admin panel → approve → pay via bKash/Nagad/Bank → mark paid + txn_ref (audited)
```

## 5. Environments

| Env | Supabase | PayStation | WhatsApp | App |
|---|---|---|---|---|
| Local | Supabase CLI (`supabase start`) | Sandbox URLs | Test WABA | `flutter run` flavor sideload |
| Staging | Separate free project | Sandbox | Test number | Internal APK |
| Production | Free project (upgrade when limits hit) | Live merchant | Live WABA | GitHub Release |

PayStation base URLs: sandbox `https://sandbox.paystation.com.bd`, production
`https://api.paystation.com.bd`. Sandbox test credentials are in `docs/04`.

## 6. Security model (summary)

- Flutter holds only `SUPABASE_URL` + `SUPABASE_ANON_KEY`.
- RLS on every table; clients read own data + public leaderboard/config only.
- All privileged writes via Edge Functions or admin server (service role, server-only).
- PayStation IPN is treated as untrusted: verify via status API + amount + idempotency.
- Play Integrity gates usage sync to reduce fabricated points.
- Admin actions are audit-logged.
- Keystore is immutable and stored as an encrypted CI secret.

## 7. Alternatives considered

| Option | Why not chosen (for now) |
|---|---|
| Firebase-first | Cloud Functions need Blaze; per-read/write billing; weak relational ledger model. |
| Custom Node/VPS backend | More ops work; "free" hosting is unreliable; more security surface. |
| Appwrite | Smaller ecosystem for this exact use case; Supabase RLS/SQL reporting is stronger. |
| Native Android (Kotlin) instead of Flutter | Flutter is fast enough; platform-channel code still used for blocking. |
| Unofficial WhatsApp libs | ToS ban risk — explicitly forbidden. |

## 8. Performance & scale notes

- Usage rows grow fastest: keep raw 90 days, roll up monthly afterward (500 MB free DB).
- Realtime is used only for leaderboard/entitlement refresh; heavy reads use views.
- Edge Functions stay fast (<2s CPU): no large batch work; move heavy jobs to scheduled functions.
- Free Supabase pauses after ~7 days inactivity → keep-alive job (`docs/09`).
