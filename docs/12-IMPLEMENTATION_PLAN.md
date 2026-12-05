# 12 — Implementation Plan (AI-Executable)

This is the **single source of truth for task execution**. Any AI agent should:
1. Read `AGENTS.md`, then `docs/00`–`03`, then this file.
2. Find the first task whose status is `[ ]`.
3. Execute only that task, following its steps.
4. Run its **Verify** commands and confirm **Acceptance**.
5. Tick the task here (status line + progress table) and commit.
6. Move to the next task.

Do **not** skip prerequisites. Do **not** rewrite already-applied migrations.

---

## Status legend

- `[ ]` not started
- `[~]` in progress
- `[x]` done
- `[!]` blocked (add a note with the blocker)

---

## Progress table

| ID | Task | Depends on | Status |
|---|---|---|---|
| T0.1 | Monorepo skeleton + tooling | — | [ ] |
| T0.2 | Supabase project + CLI + local config | T0.1 | [ ] |
| T0.3 | Core schema migrations (profiles, config, devices, usage) | T0.2 | [ ] |
| T0.4 | RLS policies + `is_admin()` | T0.3 | [ ] |
| T0.5 | Flutter scaffold (folders, router, theme, env) | T0.1 | [ ] |
| T0.6 | Admin scaffold (Next.js + Supabase SSR) | T0.1 | [ ] |
| T0.7 | Flutter CI skeleton (analyze + test) | T0.5 | [ ] |
| T0.8 | Environment variables & secrets guide | T0.2 | [ ] |
| T1.1 | Auth (email/password) in app | T0.4, T0.5 | [ ] |
| T1.2 | Profile trigger + referral code | T1.1 | [ ] |
| T1.3 | Onboarding + permissions intro | T1.1 | [ ] |
| T1.4 | `claim-referral` function + UI | T1.2 | [ ] |
| T2.1 | Permission request flow | T1.3 | [ ] |
| T2.2 | Blocked-app selection + persistence | T2.1 | [ ] |
| T2.3 | Accessibility foreground detection | T2.2 | [ ] |
| T2.4 | Full-screen block overlay | T2.3 | [ ] |
| T2.5 | Foreground service + boot receiver | T2.4 | [ ] |
| T2.6 | Usage collection + daily aggregation | T2.2 | [ ] |
| T2.7 | WorkManager sync + `sync-usage` (integrity stub) | T2.6, T0.4 | [ ] |
| T2.8 | Battery optimization guidance | T2.5 | [ ] |
| T3.1 | Points schema + config + balance view | T2.7 | [ ] |
| T3.2 | Points computation + unlock penalty | T3.1 | [ ] |
| T3.3 | Leaderboard UI (provisional) | T3.2 | [ ] |
| T3.4 | `finalize-leaderboard` job + monthly table | T3.3 | [ ] |
| T3.5 | `prize_awards` + admin issuance | T3.4, T0.6 | [ ] |
| T4.1 | Billing schema + seed plan | T0.4 | [ ] |
| T4.2 | `create-checkout` + PayStation sandbox | T4.1 | [ ] |
| T4.3 | `paystation-ipn` (verify + idempotent) | T4.2 | [ ] |
| T4.4 | `grant_entitlement` + renewal job | T4.3 | [ ] |
| T4.5 | Checkout UI + entitlement refresh | T4.4, T1.1 | [ ] |
| T4.6 | Admin billing views | T4.4, T0.6 | [ ] |
| T5.1 | Referral/wallet schema + views + RLS | T4.4 | [ ] |
| T5.2 | Commission on renewal IPN | T5.1, T4.3 | [ ] |
| T5.3 | Wallet UI | T5.2 | [ ] |
| T5.4 | `request-withdrawal` + UI | T5.3 | [ ] |
| T5.5 | Admin withdrawals workflow + audit | T5.4, T0.6 | [ ] |
| T5.6 | Fraud checks + anomaly flags | T5.5 | [ ] |
| T6.1 | Meta/WABA setup runbook | T0.8 | [ ] |
| T6.2 | Unlock schema + config | T3.1 | [ ] |
| T6.3 | `whatsapp-webhook` (verify + rules) | T6.1, T6.2 | [ ] |
| T6.4 | Outbound templates + sender helper | T6.3 | [ ] |
| T6.5 | FCM delivery + app unlock handling | T6.3, T2.4 | [ ] |
| T6.6 | In-app fallback unlock UI | T6.2 | [ ] |
| T7.1 | Play Integrity verification in `sync-usage` | T2.7 | [ ] |
| T7.2 | `anomaly-scan` job | T5.6 | [ ] |
| T7.3 | Crashlytics/FCM integration | T0.5 | [ ] |
| T7.4 | `build-release` workflow + in-app updater | T0.7 | [ ] |
| T7.5 | Scheduled jobs workflow + keep-alive | T7.4, T4.4 | [ ] |
| T7.6 | Security review checklist | T5.5, T7.1 | [ ] |
| T7.7 | Sandbox E2E + release `v0.1.0` | T7.1–T7.6 | [ ] |
| T8.1 | Play Billing adapter (later) | T7.7 | [ ] |
| T8.2 | Play Accessibility declaration + Data Safety | T7.7 | [ ] |
| T8.3 | PayStation→Play subscriber migration policy | T8.1 | [ ] |

---

## Task template (every task must contain)

```
### T?.? — Title
- Status: [ ]
- Depends on: ...
- Goal: ...
- Files: ...
- Steps: 1) ... 2) ...
- Acceptance: ...
- Verify: ...
- Notes/rollback: ...
```

---

# M0 — Foundations

### T0.1 — Monorepo skeleton + tooling
- Status: [ ]
- Depends on: —
- Goal: Create the repo layout and baseline tooling.
- Files: `apps/mobile/`, `apps/admin/`, `supabase/`, `.github/workflows/`, `docs/`, `.gitignore`, `.editorconfig`
- Steps:
  1. Create the directories shown above (keep `docs/`).
  2. Add a root `.gitignore` for Flutter, Node, Supabase, and secrets (`*.jks`, `.env*`, `key.properties`).
  3. `git init` and make an initial commit `chore: scaffold monorepo`.
  4. Add `.editorconfig` (LF, UTF-8, 2-space for TS/YAML, 4-space optional for Dart).
- Acceptance: directory tree exists; `git status` clean after commit; secrets patterns ignored.
- Verify: `git status`; `Get-ChildItem -Recurse -Depth 2`.
- Notes/rollback: do not create app code yet.

### T0.2 — Supabase project + CLI + local config
- Status: [ ]
- Depends on: T0.1
- Goal: Link a Supabase project and run locally.
- Files: `supabase/config.toml`, `supabase/migrations/`
- Steps:
  1. Install Supabase CLI; create a cloud project (free tier) and note URL/anon/service keys.
  2. `supabase init` at repo root; `supabase link --project-ref <ref>`.
  3. `supabase start`; confirm local URL/keys.
  4. Add `supabase/migrations/0001_extensions.sql` with `create extension if not exists pgcrypto;`.
- Acceptance: `supabase start` healthy; migration applies on `supabase db reset`.
- Verify: `supabase db reset`; `supabase migration list`.
- Notes/rollback: keep cloud project separate from production later.

### T0.3 — Core schema migrations
- Status: [ ]
- Depends on: T0.2
- Goal: Base tables from `docs/02` (profiles, config, devices, app_usage_daily).
- Files: `supabase/migrations/0002_profiles_config.sql`, `0003_devices_usage.sql`
- Steps:
  1. Create `profiles` (id references `auth.users(id)`), `config`, `devices`, `app_usage_daily` per `docs/02`, with constraints/unique keys.
  2. Money columns use `bigint` poisha; timestamps `timestamptz`.
  3. Add indexes: `app_usage_daily(user_id, usage_date)`, unique `(user_id, device_id, usage_date, app_package)`.
  4. Add a trigger to set `updated_at` on profiles.
- Acceptance: `supabase db reset` applies cleanly; tables + indexes exist.
- Verify: `supabase db reset`; inspect `information_schema` if needed.
- Notes/rollback: migrations are immutable once applied.

### T0.4 — RLS policies + `is_admin()`
- Status: [ ]
- Depends on: T0.3
- Goal: Enable RLS and baseline policies per `docs/02` §4.
- Files: `supabase/migrations/0010_rls.sql` (or per-table migrations)
- Steps:
  1. `alter table ... enable row level security;` for all tables.
  2. Add `is_admin()` helper (security definer? use `auth.uid()`).
  3. Policies: users read/update own profile; read own devices/usage; config public read; no direct writes to usage.
  4. Admin policies use `is_admin()`.
- Acceptance: anon cannot read others' rows; authenticated user sees only own; service role bypasses.
- Verify: run SQL as anon/auth roles (Supabase SQL editor or tests).
- Notes/rollback: never disable RLS in production.

### T0.5 — Flutter scaffold
- Status: [ ]
- Depends on: T0.1
- Goal: Run a Flutter app shell with feature folders and env config.
- Files: `apps/mobile/` (Flutter project), `lib/main_sideload.dart`, `lib/app/`, `lib/core/`, `lib/features/`
- Steps:
  1. `flutter create --org com.socialsentry --platforms=android apps/mobile` (or create then move).
  2. Add `supabase_flutter`, `shared_preferences`, `go_router` (router), `flutter_dotenv` or `--dart-define` config.
  3. Create folders: `app/`, `core/config`, `data/`, `features/*` placeholders.
  4. Create `main_sideload.dart` reading `SUPABASE_URL`/`SUPABASE_ANON_KEY` via dart-define.
  5. Add a basic home screen proving the app runs.
- Acceptance: app launches on an emulator/device; config loads; `flutter analyze` clean.
- Verify: `flutter pub get`; `flutter analyze`; `flutter run --flavor sideload -t lib/main_sideload.dart` (flavor wiring may be T0.5b if not yet).
- Notes/rollback: flavor setup may be minimal here; full flavors land in T7.4.

### T0.6 — Admin scaffold
- Status: [ ]
- Depends on: T0.1
- Goal: Next.js admin shell with Supabase SSR auth and role gate.
- Files: `apps/admin/` (Next.js App Router, TypeScript)
- Steps:
  1. `npx create-next-app@latest apps/admin --ts --app --eslint`.
  2. Add `@supabase/supabase-js`, `@supabase/ssr`, `zod`.
  3. Add env placeholders (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`).
  4. Add `/login` and a protected `/` that checks `profiles.role`.
  5. Add eslint/prettier scripts.
- Acceptance: `npm run build` succeeds; non-admin is redirected.
- Verify: `npm run lint`; `npm run build`.
- Notes/rollback: service role only in server code.

### T0.7 — Flutter CI skeleton
- Status: [ ]
- Depends on: T0.5
- Goal: GitHub Actions for analyze/test.
- Files: `.github/workflows/mobile-ci.yml`
- Steps:
  1. On push/PR: setup Flutter stable, `flutter pub get`, `flutter analyze`, `flutter test`.
  2. Cache pub.
- Acceptance: workflow passes on main.
- Verify: push a branch; check Actions.
- Notes/rollback: build-release is a separate T7.4.

### T0.8 — Environment variables & secrets guide
- Status: [ ]
- Depends on: T0.2
- Goal: Document all env vars and where they live; add `.env.example`.
- Files: `apps/mobile/.env.example` (public only), `apps/admin/.env.example`, `supabase/.env.example` (names only), `docs/09`
- Steps:
  1. List names from `AGENTS.md` §Environment variables.
  2. Add example files with blank values and comments (no secrets).
  3. Document `supabase secrets set` usage for Edge Functions.
  4. Document GitHub Actions secrets for release.
- Acceptance: no real secrets committed; `.env*` ignored; guide matches actual usage.
- Verify: `git grep -nE "service_role|PAYSTATION_PASSWORD"` finds only docs/examples, no values.
- Notes/rollback: rotate any secret accidentally committed immediately.

---

# M1 — Auth & Profile

### T1.1 — Auth (email/password) in app
- Status: [ ]
- Depends on: T0.4, T0.5
- Goal: Sign up / sign in / sign out via Supabase Auth.
- Files: `lib/features/auth/`, `lib/data/`
- Steps:
  1. Initialize Supabase in `main_sideload.dart`.
  2. Build login/signup screens; handle session persistence.
  3. Add a session guard/router redirect.
  4. Handle errors (invalid creds, network).
- Acceptance: user can sign up, sign in, sign out; session persists on restart.
- Verify: manual on device; `flutter analyze`.
- Notes/rollback: phone/SMS auth can be added later (costs).

### T1.2 — Profile trigger + referral code
- Status: [ ]
- Depends on: T1.1
- Goal: Auto-create a profile on signup with a unique referral code.
- Files: `supabase/migrations/0004_profile_trigger.sql`
- Steps:
  1. Create a trigger on `auth.users` insert → insert into `profiles`.
  2. Generate a unique `referral_code` (e.g. base32 of random + retry on conflict).
  3. Ensure `username`/`phone` defaults are safe (nullable or generated).
- Acceptance: new signup creates exactly one profile with a unique code.
- Verify: sign up two users; query `profiles`.
- Notes/rollback: keep trigger idempotent.

### T1.3 — Onboarding + permissions intro
- Status: [ ]
- Depends on: T1.1
- Goal: Explain the product and the permissions we will need (no requests yet).
- Files: `lib/features/onboarding/`
- Steps:
  1. 2–3 intro pages: value prop, blocking, rewards.
  2. A screen explaining each permission and why (Usage, Accessibility, Overlay).
  3. Persist "onboarding done" locally.
- Acceptance: new users see onboarding once; returning users skip it.
- Verify: manual.
- Notes/rollback: keep copy accurate for future Play disclosure (`docs/11`).

### T1.4 — `claim-referral` function + UI
- Status: [ ]
- Depends on: T1.2
- Goal: Let a user apply a referral code once.
- Files: `supabase/functions/claim-referral/index.ts`, `lib/features/referral/`
- Steps:
  1. Implement per `docs/03` §4 (reject self/duplicate/invalid).
  2. Add UI to enter a code; show success/error.
  3. Add a `referred_by` unique-once guard.
- Acceptance: valid code sets `referred_by`; self/duplicate/invalid rejected.
- Verify: unit test the function; manual UI; `flutter analyze`.
- Notes/rollback: commissions only on renewals (`docs/07`).

---

# M2 — Blocking & Usage

### T2.1 — Permission request flow
- Status: [ ]
- Depends on: T1.3
- Goal: Guided requests for Usage Access, Overlay, Accessibility, Notifications.
- Files: `lib/features/app_blocking/permissions/`
- Steps:
  1. Add a permissions screen with status per permission and "Grant" deep links.
  2. Check statuses on resume; reflect progress.
  3. Block the "start sentry" action until required permissions are granted.
- Acceptance: each permission can be granted and is detected; sentry cannot start otherwise.
- Verify: manual on Android 10–14.
- Notes/rollback: explain Accessibility prominently (Play requirement).

### T2.2 — Blocked-app selection + persistence
- Status: [ ]
- Depends on: T2.1
- Goal: Let users pick apps to block (defaults FB/IG/YouTube; WhatsApp excluded).
- Files: `lib/features/app_blocking/selection/`
- Steps:
  1. List installed launchable apps (via plugin).
  2. Default-select FB/IG/YouTube; disable WhatsApp.
  3. Persist selection locally + (optional) server.
- Acceptance: selection persists across restarts; WhatsApp cannot be selected.
- Verify: manual.
- Notes/rollback: minimize `QUERY_ALL_PACKAGES` usage; justify on Play.

### T2.3 — Accessibility foreground detection
- Status: [ ]
- Depends on: T2.2
- Goal: Detect when a blocked package opens.
- Files: `android/app/src/main/.../SentryAccessibilityService.kt`, `lib/features/app_blocking/service/`
- Steps:
  1. Declare the AccessibilityService in the manifest + XML config.
  2. On `TYPE_WINDOW_STATE_CHANGED`, read the foreground package.
  3. Emit an event to Flutter (MethodChannel) when it's in the blocked set.
  4. Ignore Social Sentry, system UI, and during an active unlock window.
- Acceptance: opening a blocked app emits an event within ~1s; WhatsApp/system unaffected.
- Verify: manual with logs; `flutter analyze`.
- Notes/rollback: cooperative only; no action automation.

### T2.4 — Full-screen block overlay
- Status: [ ]
- Depends on: T2.3
- Goal: Show a block screen on top of the blocked app.
- Files: `android/.../BlockOverlayService.kt`, `lib/features/app_blocking/overlay/`
- Steps:
  1. Use `SYSTEM_ALERT_WINDOW` to show a full-screen view.
  2. Buttons: Go back, Request unlock, Open app.
  3. Respect `granted_until` before showing.
- Acceptance: overlay appears and is dismissible only via allowed actions.
- Verify: manual.
- Notes/rollback: don't block the device's system UI.

### T2.5 — Foreground service + boot receiver
- Status: [ ]
- Depends on: T2.4
- Goal: Keep blocking reliable and restore after reboot.
- Files: `android/.../BootReceiver.kt`, foreground service + notification channel
- Steps:
  1. Start a foreground service with a persistent notification.
  2. Add `RECEIVE_BOOT_COMPLETED` receiver to restart the service.
  3. Handle Android 12+ exact alarm permission if using schedules.
- Acceptance: blocking survives app background and reboot.
- Verify: reboot device; blocked app still overlays.
- Notes/rollback: OEM battery savers may still kill it (T2.8).

### T2.6 — Usage collection + daily aggregation
- Status: [ ]
- Depends on: T2.2
- Goal: Collect per-app foreground minutes and aggregate by local date.
- Files: `lib/features/usage/`
- Steps:
  1. Query `UsageStatsManager` for events/aggregates.
  2. Aggregate minutes per selected app per local day.
  3. Store in a local queue for sync.
- Acceptance: usage appears for today; numbers roughly match Android Digital Wellbeing.
- Verify: manual comparison.
- Notes/rollback: only collect selected apps (data minimization).

### T2.7 — WorkManager sync + `sync-usage` (integrity stub)
- Status: [ ]
- Depends on: T2.6, T0.4
- Goal: Periodically sync usage to the server and award points (stub integrity for now).
- Files: `supabase/functions/sync-usage/index.ts`, `lib/features/usage/sync/`
- Steps:
  1. Implement `sync-usage` per `docs/03` §3 (clamp, upsert, idempotent).
  2. For now accept a placeholder integrity token (T7.1 makes it strict).
  3. Schedule WorkManager every N hours + on app open.
  4. Store `device_id` (stable) and send with each sync.
- Acceptance: rows upsert idempotently; repeated sync doesn't double count.
- Verify: call twice with same payload; confirm one row + stable points.
- Notes/rollback: keep a feature flag to disable integrity in dev only.

### T2.8 — Battery optimization guidance
- Status: [ ]
- Depends on: T2.5
- Goal: Reduce OEM kills.
- Files: `lib/features/settings/battery_help.dart`
- Steps:
  1. Detect/request ignore battery optimization.
  2. Show per-OEM instructions (Xiaomi/Oppo/Vivo/Samsung).
- Acceptance: guidance screen reachable; service stays alive longer on common devices.
- Verify: manual on at least one OEM device if available.
- Notes/rollback: don't nag excessively.

---

# M3 — Points & Leaderboard

### T3.1 — Points schema + config + balance view
- Status: [ ]
- Depends on: T2.7
- Goal: Add `point_ledger`, points config, and balance view.
- Files: `supabase/migrations/0004_points_leaderboard.sql`
- Steps:
  1. Create `point_ledger` (append-only) + `leaderboard_monthly`.
  2. Seed points config keys in `config`.
  3. Create `point_balance` view.
  4. RLS: user reads own ledger; no direct writes.
- Acceptance: balance = sum of ledger; clients cannot write directly.
- Verify: `supabase db reset`; SQL insert via service role and read as user.
- Notes/rollback: never store an editable balance column.

### T3.2 — Points computation + unlock penalty
- Status: [ ]
- Depends on: T3.1
- Goal: Award points in `sync-usage` from focus minutes, with cap/streak/goal.
- Files: `supabase/functions/sync-usage/index.ts`
- Steps:
  1. Compute focus minutes and delta from `config`.
  2. Enforce `daily_point_cap`.
  3. Append to `point_ledger` idempotently (`ref_id`).
  4. Add a helper to append unlock penalties (used in M6).
- Acceptance: points appear; cap honored; repeat sync is idempotent; penalty subtracts.
- Verify: multiple syncs; inspect `point_ledger`; check daily cap.
- Notes/rollback: tune constants in config only.

### T3.3 — Leaderboard UI (provisional)
- Status: [ ]
- Depends on: T3.2
- Goal: Show current-month leaderboard.
- Files: `lib/features/leaderboard/`, `supabase/.../leaderboard view`
- Steps:
  1. Add `leaderboard_public` view per `docs/02`.
  2. Build a list screen (rank, username, points) with the current user highlighted.
  3. Refresh on open; optional Realtime later.
- Acceptance: current month shows live points; user sees their rank.
- Verify: manual with 2–3 seeded users.
- Notes/rollback: no private data in the public view.

### T3.4 — `finalize-leaderboard` job + monthly table
- Status: [ ]
- Depends on: T3.3
- Goal: Freeze a month and assign ranks + prizes.
- Files: `supabase/functions/finalize-leaderboard/index.ts`
- Steps:
  1. Aggregate points for the target month.
  2. Upsert `leaderboard_monthly`, compute ranks (tie-break: earliest).
  3. Set `finalized=true`; create `prize_awards` for ranks 1–3.
  4. Guard with `x-job-secret`.
- Acceptance: run twice → no duplicates; ranks stable; 3 awards.
- Verify: invoke twice with the job secret; inspect tables.
- Notes/rollback: allow admin re-run for a month only while unfinalized.

### T3.5 — `prize_awards` + admin issuance
- Status: [ ]
- Depends on: T3.4, T0.6
- Goal: Admin can view and mark prizes delivered.
- Files: `apps/admin/app/prizes/`, schema migration
- Steps:
  1. Add `prize_awards` table + RLS (admin only writes).
  2. Admin page lists winners; mark delivered + note.
  3. Audit each change.
- Acceptance: admin marks delivered; user/status visible; audited.
- Verify: `npm run build`; manual.
- Notes/rollback: no public exposure of private fields.

---

# M4 — Subscription

### T4.1 — Billing schema + seed plan
- Status: [ ]
- Depends on: T0.4
- Goal: Plans, invoices, subscriptions.
- Files: `supabase/migrations/0005_billing.sql`
- Steps:
  1. Create `plans`, `invoices`, `subscriptions` per `docs/02`.
  2. Seed `monthly` plan (10000 poisha, 30 days).
  3. Add unique `invoice_number`; RLS (user reads own invoice/subscription).
- Acceptance: seed present; RLS verified.
- Verify: `supabase db reset`; query plans.
- Notes/rollback: migrations immutable.

### T4.2 — `create-checkout` + PayStation sandbox
- Status: [ ]
- Depends on: T4.1
- Goal: Create invoice and return a PayStation checkout URL.
- Files: `supabase/functions/create-checkout/index.ts`
- Steps:
  1. Implement per `docs/03` §1 and `docs/04`.
  2. Use sandbox base URL + test merchant creds from secrets.
  3. Generate a unique `invoice_number`.
  4. Return `payment_url`.
- Acceptance: returns a working sandbox checkout URL for a real user; invoice is pending.
- Verify: invoke with a test JWT; open URL; pay with a test card.
- Notes/rollback: never trust client price.

### T4.3 — `paystation-ipn` (verify + idempotent)
- Status: [ ]
- Depends on: T4.2
- Goal: Handle IPNs securely.
- Files: `supabase/functions/paystation-ipn/index.ts`
- Steps:
  1. Implement per `docs/03` §2 and `docs/04` §2.
  2. Re-verify via `/v2/transaction-status`; match amount.
  3. Idempotent paid transition; return 200 fast.
  4. Deploy with `--no-verify-jwt`; set IPN URL in merchant config.
- Acceptance: successful payment marks invoice paid; replay is a no-op; mismatch rejected.
- Verify: sandbox payment; replay curl; tamper amount.
- Notes/rollback: the IPN is unsigned — never trust it alone.

### T4.4 — `grant_entitlement` + renewal job
- Status: [ ]
- Depends on: T4.3
- Goal: One entitlement path + renewal reminders.
- Files: `supabase/functions/_shared/entitlement.ts`, `generate-invoices/index.ts`
- Steps:
  1. Implement `grantEntitlement` (extend from max(now, period_end)).
  2. Call it from the IPN handler.
  3. Add `generate-invoices` (daily): create pending invoice ~5 days before expiry; mark `past_due` after grace.
  4. Send `notifications` rows (+ push later).
  5. Guard with `x-job-secret`.
- Acceptance: paying extends access once; renewal invoice created; past_due after expiry.
- Verify: simulate dates; inspect subscriptions/invoices.
- Notes/rollback: idempotent per invoice.

### T4.5 — Checkout UI + entitlement refresh
- Status: [ ]
- Depends on: T4.4, T1.1
- Goal: In-app subscribe/renew flow.
- Files: `lib/features/subscription/`
- Steps:
  1. Show plan, price, and current entitlement.
  2. Call `create-checkout`, open `payment_url`.
  3. On return/poll, refresh subscription state; show success/failure.
  4. Gate premium features on entitlement.
- Acceptance: sandbox payment reflects as active access in-app.
- Verify: manual sandbox flow.
- Notes/rollback: keep a provider abstraction (`BillingProvider`) for Play later.

### T4.6 — Admin billing views
- Status: [ ]
- Depends on: T4.4, T0.6
- Goal: Admin can see invoices/subscriptions/transactions.
- Files: `apps/admin/app/(billing)/`
- Steps:
  1. List invoices with status; link to PayStation refs.
  2. List active/past_due subscriptions.
  3. Add a reconcile action (re-check status via status API) that still calls `grantEntitlement` (audited).
- Acceptance: data visible; reconcile works; audited.
- Verify: `npm run build`; manual.
- Notes/rollback: server-only service role.

---

# M5 — Referral & Wallet

### T5.1 — Referral/wallet schema + views + RLS
- Status: [ ]
- Depends on: T4.4
- Goal: Add `referral_events`, `wallet_ledger`, `withdrawals`, `wallet_balance` view.
- Files: `supabase/migrations/0006_referral_wallet.sql`
- Steps:
  1. Create tables per `docs/02`; unique on `referral_events(invoice_id)`.
  2. Create `wallet_balance` view (sum).
  3. RLS: user reads own; no direct writes.
- Acceptance: balances computed correctly; no client writes.
- Verify: `supabase db reset`; SQL checks.
- Notes/rollback: append-only.

### T5.2 — Commission on renewal IPN
- Status: [ ]
- Depends on: T5.1, T4.3
- Goal: Credit 20৳ to the referrer on the referee's paid renewals (month 2+).
- Files: `supabase/functions/_shared/referral.ts`, `paystation-ipn/index.ts`
- Steps:
  1. On paid invoice, count prior paid invoices for the referee.
  2. If ≥1 prior and `referred_by` set → insert `referral_events` (credited) + `wallet_ledger(+2000)`.
  3. Idempotent by `invoice_id`; skip the referee's first payment.
- Acceptance: first payment → no commission; second → one commission; retries → no duplicates.
- Verify: simulate two paid invoices; inspect ledgers.
- Notes/rollback: single-tier only.

### T5.3 — Wallet UI
- Status: [ ]
- Depends on: T5.2
- Goal: Show referral earnings and history.
- Files: `lib/features/referral/wallet/`
- Steps:
  1. Show balance, commission list, referral code/share.
  2. Show withdrawal eligibility (≥200৳).
- Acceptance: balance matches ledger; history accurate.
- Verify: manual.
- Notes/rollback: read-only for ledger.

### T5.4 — `request-withdrawal` + UI
- Status: [ ]
- Depends on: T5.3
- Goal: Let users request payouts safely.
- Files: `supabase/functions/request-withdrawal/index.ts`, `lib/features/referral/withdraw/`
- Steps:
  1. Implement per `docs/03` §5: KYC fields, min ≥200৳, balance check, no pending.
  2. Create pending withdrawal; do not debit until approval.
  3. UI form for method/account; show status.
- Acceptance: valid request creates pending; below-min/insufficient/pending-duplicate blocked.
- Verify: unit test + manual.
- Notes/rollback: decide hold model and keep it consistent.

### T5.5 — Admin withdrawals workflow + audit
- Status: [ ]
- Depends on: T5.4, T0.6
- Goal: Approve → pay → mark paid; reject with reason.
- Files: `apps/admin/app/withdrawals/`
- Steps:
  1. List pending; show balance/KYC/fraud flags.
  2. Approve → mark paid + `txn_ref` + append `wallet_ledger(-amount)` (transactional).
  3. Reject with reason (no debit).
  4. Audit every action.
- Acceptance: debits exactly once; audited; double-approval blocked.
- Verify: `npm run build`; manual.
- Notes/rollback: never edit ledger rows.

### T5.6 — Fraud checks + anomaly flags
- Status: [ ]
- Depends on: T5.5
- Goal: Reduce referral/payout abuse.
- Files: `supabase/functions/anomaly-scan/index.ts` (stub), admin flags page
- Steps:
  1. Add checks per `docs/07` §7 (self-referral, device reuse, velocity, payout reuse).
  2. Write flags for admin review; optionally hold commissions N days.
- Acceptance: synthetic abuse cases are flagged.
- Verify: seed abuse patterns; run scan.
- Notes/rollback: false positives are reviewed, not auto-banned.

---

# M6 — WhatsApp Unlock

### T6.1 — Meta/WABA setup runbook
- Status: [ ]
- Depends on: T0.8
- Goal: Prepare WhatsApp Cloud API access.
- Files: `docs/06` (follow), secrets in Supabase
- Steps:
  1. Create Meta Business + WABA; verify business.
  2. Add phone number; create system user + permanent token.
  3. Set `WHATSAPP_*` secrets; configure webhook URL and verify token.
  4. Submit message templates for approval.
- Acceptance: test message received/sent in sandbox; templates pending/approved.
- Verify: Meta dashboard + a test webhook call.
- Notes/rollback: transactional messages only.

### T6.2 — Unlock schema + config
- Status: [ ]
- Depends on: T3.1
- Goal: Add `unlock_requests`, `notifications`, and unlock config.
- Files: `supabase/migrations/0007_unlock_notifications.sql`
- Steps:
  1. Create tables per `docs/02`; seed unlock config keys.
  2. RLS: user reads own; writes via functions only.
- Acceptance: config present; RLS verified.
- Verify: `supabase db reset`.
- Notes/rollback: keep limits in config.

### T6.3 — `whatsapp-webhook` (verify + rules)
- Status: [ ]
- Depends on: T6.1, T6.2
- Goal: Handle inbound messages and grant/deny unlocks.
- Files: `supabase/functions/whatsapp-webhook/index.ts`
- Steps:
  1. Implement GET verification + POST handling per `docs/03` §6 and `docs/06`.
  2. Map phone → profile; enforce daily/cooldown rules.
  3. Insert `unlock_requests`, append penalty, trigger FCM.
  4. Reply with templates; include escalation path.
- Acceptance: eligible user granted; cooldown denied; unknown phone guided.
- Verify: deploy `--no-verify-jwt`; simulate Meta payloads; inspect tables.
- Notes/rollback: always 200 to Meta quickly.

### T6.4 — Outbound templates + sender helper
- Status: [ ]
- Depends on: T6.3
- Goal: Reusable send + template helper.
- Files: `supabase/functions/_shared/whatsapp.ts`
- Steps:
  1. Wrap the Cloud API send endpoint; support template + free-form (24h window).
  2. Centralize token/phone-id usage; log message ids.
  3. Add `renewal_reminder`, `unlock_granted`, `unlock_denied`, `how_to_link`, `support_escalation`.
- Acceptance: helper sends approved templates; failures logged.
- Verify: send to a test number.
- Notes/rollback: no secrets in logs.

### T6.5 — FCM delivery + app unlock handling
- Status: [ ]
- Depends on: T6.3, T2.4
- Goal: Deliver unlock instantly to devices.
- Files: `supabase/functions/_shared/fcm.ts`, `lib/features/unlock/`
- Steps:
  1. Store device FCM tokens (add `devices.fcm_token` or a `device_tokens` table).
  2. On grant, send a data message `{type:'unlock', until}`.
  3. App stores `granted_until` and re-checks the blocker; sync fallback.
- Acceptance: granted unlock lifts the overlay until expiry; no client-only grants.
- Verify: manual WhatsApp request → app unblocks.
- Notes/rollback: FCM is best-effort; sync is the fallback.

### T6.6 — In-app fallback unlock UI
- Status: [ ]
- Depends on: T6.2
- Goal: Same unlock flow without WhatsApp.
- Files: `lib/features/unlock/in_app/`
- Steps:
  1. Request form (reason) calling a protected `request-unlock` path (or reuse webhook logic via a function).
  2. Apply the same rules/penalty; respect `granted_until`.
- Acceptance: parity with WhatsApp rules; same table.
- Verify: manual.
- Notes/rollback: reuse rule code in `_shared`.

---

# M7 — Hardening & Release

### T7.1 — Play Integrity verification
- Status: [ ]
- Depends on: T2.7
- Goal: Make `sync-usage` reject fabricated data.
- Files: `supabase/functions/sync-usage/index.ts`, `_shared/integrity.ts`
- Steps:
  1. Integrate Play Integrity verdict API with a service account.
  2. Require a valid token; map verdicts to `integrity_score`.
  3. Define dev-only bypass flag; fail closed in production.
- Acceptance: invalid/missing token rejected in prod; valid accepted.
- Verify: good/bad token tests.
- Notes/rollback: monitor false negatives; allow config tuning.

### T7.2 — `anomaly-scan` job
- Status: [ ]
- Depends on: T5.6
- Goal: Scheduled fraud/anomaly detection.
- Files: `supabase/functions/anomaly-scan/index.ts`
- Steps:
  1. Add checks (points near cap daily, multi-account, payout reuse, referral velocity).
  2. Write flags + audit entries; notify admin dashboard.
  3. Guard with `x-job-secret`.
- Acceptance: synthetic cases flagged; runs idempotently.
- Verify: seed cases; run.
- Notes/rollback: never auto-punish without review.

### T7.3 — Crashlytics/FCM integration
- Status: [ ]
- Depends on: T0.5
- Goal: Observability + push.
- Files: `lib/core/analytics/`, `android/app/google-services.json` via CI secret
- Steps:
  1. Create a Firebase project; add Android app id.
  2. Add `firebase_core`, `firebase_crashlytics`, `firebase_messaging`.
  3. Store `google-services.json` as a CI secret (not committed if sensitive policy).
  4. Register FCM tokens to the backend.
- Acceptance: crash appears in Crashlytics; test push received.
- Verify: manual.
- Notes/rollback: Spark plan only (no Cloud Functions).

### T7.4 — `build-release` workflow + in-app updater
- Status: [ ]
- Depends on: T0.7
- Goal: Tag → APK release → app self-update.
- Files: `.github/workflows/build-release.yml`, `lib/core/update/`, Android manifest
- Steps:
  1. Implement per `docs/10` §3 (decode keystore, split-per-abi, release upload).
  2. Add `flutter_app_updater` (or `update_checker_bottom_sheet`).
  3. Add `REQUEST_INSTALL_PACKAGES` + FileProvider.
  4. Publish a signed update manifest (preferred) or use the Releases API.
  5. Add remote `min_supported_version` in config.
- Acceptance: old APK detects and installs a newer APK; min version can force update.
- Verify: build two versions; test upgrade.
- Notes/rollback: keep old releases; never change keystore.

### T7.5 — Scheduled jobs workflow + keep-alive
- Status: [ ]
- Depends on: T7.4, T4.4
- Goal: Run server jobs on a schedule.
- Files: `.github/workflows/scheduled.yml`
- Steps:
  1. Cron: `generate-invoices` (daily), `anomaly-scan` (daily), `finalize-leaderboard` (monthly), `keep-alive` (every 2–3 days).
  2. Send `x-job-secret: ${{ secrets.JOB_SECRET }}`.
- Acceptance: jobs run; keep-alive prevents pause.
- Verify: manual dispatch; check logs.
- Notes/rollback: job functions must be idempotent.

### T7.6 — Security review checklist
- Status: [ ]
- Depends on: T5.5, T7.1
- Goal: Confirm the rules in `AGENTS.md` are enforced.
- Files: `docs/11` §8
- Steps:
  1. Verify no secrets in client bundles (`flutter build apk` grep, admin bundle).
  2. Confirm RLS on all user tables.
  3. Confirm IPN verification + idempotency + amount checks.
  4. Confirm rate limits and audit logs.
  5. Confirm keystore handled via secrets.
- Acceptance: checklist all green; findings recorded.
- Verify: run the checklist; manual review.
- Notes/rollback: fix findings before release.

### T7.7 — Sandbox E2E + release `v0.1.0`
- Status: [ ]
- Depends on: T7.1–T7.6
- Goal: Full happy-path test and first release.
- Files: `docs/10` release checklist
- Steps:
  1. New user → onboarding → permissions → block apps.
  2. Generate usage → sync → points → leaderboard.
  3. Subscribe via PayStation sandbox → entitlement active.
  4. Referral: second user applies code → renewal → commission.
  5. Withdrawal request → admin pays (test) → ledger correct.
  6. WhatsApp unlock granted/denied.
  7. Tag `v0.1.0`; run `build-release`; install from GitHub.
- Acceptance: every step passes; release assets exist; update check works.
- Verify: manual E2E + Actions run.
- Notes/rollback: document issues in this file before fixing.

---

# M8 — Play Store later (placeholder)

### T8.1 — Play Billing adapter
- Status: [ ]
- Depends on: T7.7
- Goal: `play` flavor with Google Play Billing.
- Files: `lib/features/subscription/billing/play_billing_provider.dart`, server verify fn
- Steps:
  1. Implement `PlayBillingProvider`; verify purchases server-side via Play Developer API.
  2. Call the same `grantEntitlement`.
  3. Gate by build flavor/config.
- Acceptance: Play sandbox purchase grants entitlement.
- Verify: Play internal testing track.
- Notes/rollback: PayStation stays only in the sideload build.

### T8.2 — Play Accessibility declaration + Data Safety
- Status: [ ]
- Depends on: T7.7
- Goal: Meet Play policy (`docs/11`).
- Files: Play Console declarations; app disclosure screens
- Steps:
  1. Complete Permissions Declaration Form; add prominent disclosure + consent.
  2. Complete Data Safety form (usage/app inventory).
  3. Ensure no `isAccessibilityTool` flag.
- Acceptance: declarations match behavior; build passes review.
- Verify: Play Console review.
- Notes/rollback: expect iteration; keep disclosures accurate.

### T8.3 — PayStation→Play subscriber migration policy
- Status: [ ]
- Depends on: T8.1
- Goal: Handle existing sideload subscribers when listing on Play.
- Files: `docs/04`, `docs/11`
- Steps:
  1. Choose grandfather vs migrate-with-proof.
  2. Document policy and support flow; implement entitlement mapping.
- Acceptance: no active users lose access; policy documented.
- Verify: tabletop test with sample accounts.
- Notes/rollback: decide before Play launch.

---

# Milestone Definition of Done

- **M0:** `supabase db reset` clean; Flutter runs; admin builds; CI green; env guide present.
- **M1:** signup creates a profile; referral claim works; onboarding shown once.
- **M2:** blocked apps overlay reliably; usage syncs idempotently; survives reboot.
- **M3:** points accrue with a cap; leaderboard shows; monthly finalize creates prizes.
- **M4:** sandbox payment activates access; IPN is verified/idempotent; renewals generated.
- **M5:** commissions only on renewals; wallet correct; withdrawal request → admin payout audited.
- **M6:** WhatsApp unlock respects limits/cooldown; app unblocks; in-app fallback works.
- **M7:** integrity enforced; anomalies flagged; release + auto-update + scheduled jobs verified.
- **M8:** Play billing/declarations/migration ready (only when pursuing Play).

---

# Notes for the executing AI

- Never invent secrets; ask the user for credentials or use `.env.example` placeholders.
- Keep migrations immutable; add new migrations for changes.
- Run the task's **Verify** before ticking it.
- If blocked, set `[!]` and write the blocker under the task.
- Update this progress table and the task status line in the same commit.
- Follow `AGENTS.md` rules at all times (append-only ledgers, no client secrets,
  cooperative blocking, verify IPNs, official WhatsApp API, RLS everywhere).
