# Social Sentry

A student-focused **social media sentry** for Android that blocks distracting apps
(Facebook, Instagram, YouTube — not WhatsApp), rewards reduced screen time with
points, runs a **monthly leaderboard** with prizes, and offers a subscription with
**lifetime referral earnings**. Administrators manage users, payments, prizes, and
withdrawals from a web panel.

> **Status:** documentation-first. No application code exists yet.
> Start executing [`docs/12-IMPLEMENTATION_PLAN.md`](docs/12-IMPLEMENTATION_PLAN.md).

## Stack at a glance

| Layer | Choice |
|---|---|
| Mobile | Flutter (Android first; iOS later) |
| Backend | Supabase (Postgres, Auth, Edge Functions, Realtime, Storage — free tier) |
| Push / crash | Firebase Cloud Messaging + Crashlytics (free Spark) |
| Admin panel | Next.js + TypeScript on Vercel (free) |
| Payments | PayStation (sideload build; hosted checkout + IPN) |
| Unlock bot | Official WhatsApp Cloud API |
| App updates | GitHub Actions + Releases (Android sideload self-update) |
| Anti-cheat | Google Play Integrity + server-side sanity checks |

## Documentation index

| File | Purpose |
|---|---|
| [`AGENTS.md`](AGENTS.md) | AI agent entry point and repo rules |
| [`docs/00-PROJECT_CONTEXT.md`](docs/00-PROJECT_CONTEXT.md) | Vision, scope, locked decisions, assumptions |
| [`docs/01-ARCHITECTURE.md`](docs/01-ARCHITECTURE.md) | System design, data flow, environments |
| [`docs/02-DATA_MODEL.md`](docs/02-DATA_MODEL.md) | Tables, ledgers, RLS, retention |
| [`docs/03-BACKEND_FUNCTIONS.md`](docs/03-BACKEND_FUNCTIONS.md) | Edge Function contracts |
| [`docs/04-BILLING.md`](docs/04-BILLING.md) | PayStation, subscription lifecycle, Play migration |
| [`docs/05-SCREEN_TIME_BLOCKING.md`](docs/05-SCREEN_TIME_BLOCKING.md) | Android blocking mechanics |
| [`docs/06-WHATSAPP_UNLOCK.md`](docs/06-WHATSAPP_UNLOCK.md) | WhatsApp Cloud API emergency unlock |
| [`docs/07-LEADERBOARD_REFERRAL.md`](docs/07-LEADERBOARD_REFERRAL.md) | Points, prizes, referrals, withdrawals |
| [`docs/08-ADMIN_PANEL.md`](docs/08-ADMIN_PANEL.md) | Admin features and workflows |
| [`docs/09-HOSTING_COSTS.md`](docs/09-HOSTING_COSTS.md) | Free tiers, limits, upgrade triggers |
| [`docs/10-RELEASE_PIPELINE.md`](docs/10-RELEASE_PIPELINE.md) | Builds, signing, auto-update |
| [`docs/11-COMPLIANCE.md`](docs/11-COMPLIANCE.md) | Play policy, privacy, WhatsApp, payouts |
| [`docs/12-IMPLEMENTATION_PLAN.md`](docs/12-IMPLEMENTATION_PLAN.md) | Step-by-step executable tasks |

## Quick start (after M0 is implemented)

```powershell
# Mobile
cd apps\mobile
flutter pub get
flutter run --flavor sideload -t lib/main_sideload.dart

# Admin
cd apps\admin
npm install
npm run dev

# Supabase (local + migrations)
supabase start
supabase db reset
```

## License / disclaimer

See `docs/11-COMPLIANCE.md`. This project handles payments and cash payouts; the
compliance notes are guidance, not legal advice. Confirm tax/regulatory obligations
in your jurisdiction before paying users.
