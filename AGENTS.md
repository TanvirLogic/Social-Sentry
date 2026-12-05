# AGENTS.md — AI Entry Point

> Read this file first. It tells any AI agent how to work in this repository.

## What this project is

**Social Sentry** is a student-focused Android app that reduces screen time on
distracting social apps (Facebook, Instagram, YouTube — **not WhatsApp**), rewards
focus with points and a monthly leaderboard, offers a subscription with lifetime
referral earnings, and exposes controlled "emergency unlock" via a WhatsApp bot.
A web admin panel handles tracking, payouts, prizes, and fraud review.

Full product context: [`docs/00-PROJECT_CONTEXT.md`](docs/00-PROJECT_CONTEXT.md)

## Read in this order

1. `docs/00-PROJECT_CONTEXT.md` — vision, scope, locked decisions
2. `docs/01-ARCHITECTURE.md` — stack, diagram, data flow
3. `docs/02-DATA_MODEL.md` — tables, ledgers, RLS
4. `docs/03-BACKEND_FUNCTIONS.md` — every server function contract
5. `docs/12-IMPLEMENTATION_PLAN.md` — **the task list you execute**
6. Task-specific docs as needed (`04`–`11`)

## Repository map

```
social-sentry/
├─ apps/mobile/          # Flutter app (Android-first)
├─ apps/admin/           # Next.js admin panel
├─ supabase/
│  ├─ migrations/        # SQL schema + RLS (apply in order)
│  └─ functions/         # Edge Functions (Deno / TypeScript)
├─ .github/workflows/    # CI: build APK releases, scheduled jobs
└─ docs/                 # all project documentation
```

> Paths above are the target layout. Run `docs/12-IMPLEMENTATION_PLAN.md` task T0.1
> to create the skeleton. Until then this repo contains only docs.

## Non-negotiable rules

1. **Secrets never go in the client.** Supabase `service_role` key, PayStation
   merchant password, WhatsApp tokens, and Play Integrity credentials live only in
   Edge Function secrets / server env. The Flutter app gets only the anon key + URL.
2. **Money and points are append-only ledgers.** Never add an editable `balance`
   column. Balances are computed by summing ledger rows or reading a view.
3. **Never change the Android signing keystore.** Losing or rotating it breaks all
   in-app updates. Store it as an encrypted CI secret and back it up.
4. **Blocking is cooperative.** Never build features that try to defeat the user's
   device, Android security controls, or the OS. Respect Play policy (`docs/11`).
5. **Verify PayStation IPNs server-side.** The IPN is unsigned — always re-check via
   the transaction-status API, match the amount, and be idempotent.
6. **No unofficial WhatsApp clients.** Only the official WhatsApp Cloud API.
   `whatsapp-web.js`, Baileys, etc. are forbidden (ToS ban risk).
7. **All user data access goes through RLS.** Admin writes use the service role only
   on the server, never in the browser.
8. **Update the progress table** in `docs/12-IMPLEMENTATION_PLAN.md` when you finish a task.

## Engineering conventions

- Mobile: Flutter/Dart, feature-first folders, `flutter_lints`.
- Admin: Next.js (App Router) + TypeScript, server-only Supabase service role.
- Backend: Supabase Edge Functions in TypeScript (Deno).
- DB: PostgreSQL, migrations are sequential and immutable once applied.
- Commits: conventional style (`feat:`, `fix:`, `docs:`, `chore:`).
- Windows dev shell: **PowerShell 5.1**. Use full cmdlet names.
- Verify every task with the commands listed in its task entry before marking done.

## Environment variables (names only — values in a password manager)

| Name | Where used |
|---|---|
| `SUPABASE_URL` | mobile (public), edge functions |
| `SUPABASE_ANON_KEY` | mobile (public) |
| `SUPABASE_SERVICE_ROLE_KEY` | edge functions, admin server **only** |
| `PAYSTATION_MERCHANT_ID` | edge functions |
| `PAYSTATION_PASSWORD` | edge functions |
| `PAYSTATION_IPN_URL` | PayStation merchant config |
| `WHATSAPP_VERIFY_TOKEN` | edge functions |
| `WHATSAPP_ACCESS_TOKEN` | edge functions |
| `WHATSAPP_PHONE_NUMBER_ID` | edge functions |
| `JOB_SECRET` | scheduled jobs → protected functions |
| `FIREBASE_*` | mobile build config |
| `ANDROID_KEYSTORE_BASE64` + passwords | CI release build |

## Where to track work

Open `docs/12-IMPLEMENTATION_PLAN.md` → find the first non-completed task → follow
its steps → run its verification → tick it → move to the next.

## Out of scope for the first release

- iOS (see `docs/05` and `docs/11`; needs Apple FamilyControls entitlement + $99/yr).
- Google Play Store distribution (sideload first; Play later — see `docs/04`, `docs/11`).
- Automatic subscription auto-debit (PayStation has no recurring API — see `docs/04`).
