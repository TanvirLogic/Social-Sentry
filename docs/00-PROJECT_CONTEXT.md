# 00 — Project Context

## 1. Vision

Students lose hours to short-form feeds (Facebook, Instagram, YouTube). Social Sentry
makes focus **rewarding** instead of painful: it blocks distracting apps, measures
genuine focus time, turns that into points, and pays back the best performers through
a monthly leaderboard and a referral income program — all funded by a small
subscription.

## 2. Problem

- Social feeds are engineered to maximize session length; willpower alone loses.
- Existing blockers are punitive and easy to abandon.
- Students respond better to **rewards, competition, and social proof** than to locks.

## 3. Target users

- Primary: students (school/college/university) in Bangladesh.
- Secondary: young professionals who want to cut doomscrolling.
- Language: English first (Bangla later). Currency: BDT (৳).

## 4. Core features (MVP)

1. **App blocking** — user selects Facebook, Instagram, YouTube (default list;
   **WhatsApp is never blocked**). Blocking uses Android Usage Stats + Accessibility +
   full-screen overlay. Cooperative, not adversarial.
2. **Focus tracking** — daily per-app usage is collected on-device and synced (with
   Play Integrity attestation) to the backend.
3. **Points** — server-computed from verified focus time / goals / streaks.
4. **Monthly leaderboard** — top 1, 2, 3 receive gifts; leaderboard is provisional
   until the monthly finalize job + admin review.
5. **Subscription** — 100৳/month, manual renewal via PayStation hosted checkout.
6. **Referral income** — a user who applied a referral code earns 20৳ for every
   *renewal* of the referred user (starting month 2). Withdrawal allowed at 200৳,
   paid manually by an admin via bKash / Nagad / Bank.
7. **Emergency unlock** — limited, rules-based temporary unlock requested through the
   official WhatsApp Cloud API bot (or in-app fallback).
8. **Admin panel** — users, devices, subscriptions/invoices, transactions, withdrawals,
   leaderboard finalization, prizes, referral fraud review, unlock logs, config, audit.

## 5. Locked decisions

| Decision | Choice | Why |
|---|---|---|
| First platform | **Android only** | Free, full blocking APIs; iOS needs Apple entitlement + $99/yr. |
| Distribution | **Sideload via GitHub now, Play later** | PayStation + GitHub auto-update work outside Play; Play needs Play Billing. |
| Backend | **Supabase** (Postgres/Auth/Edge Functions/Realtime) | Relational ledgers, RLS, free tier, easy admin reporting. |
| Push/crash | **Firebase** (Spark) | Free FCM + Crashlytics; no Cloud Functions needed. |
| Admin | **Next.js on Vercel** | Free, server-only service role. |
| Payments | **PayStation** in the sideload build | Local bKash/Nagad/card support; no recurring API. |
| Unlock channel | **Official WhatsApp Cloud API** | Legal/ToS-safe automation; unofficial libs risk bans. |
| Withdrawals | **Manual admin payout** (bKash/Nagad/Bank) | Avoids unsupported payout automation; allows KYC/fraud review. |

## 6. Configurable business defaults (stored in `config`, not hard-coded)

| Key | Default | Notes |
|---|---|---|
| `subscription_price_bdt` | 100 | Per month. |
| `referral_commission_bdt` | 20 | Per paid renewal, from month 2. |
| `withdrawal_min_bdt` | 200 | Minimum wallet balance to request payout. |
| `points_per_focus_minute` | 1 | Tune after launch. |
| `daily_point_cap` | 600 | Anti-cheat ceiling. |
| `unlock_per_day` | 1 | Emergency unlocks per user per day. |
| `unlock_cooldown_minutes` | 720 | Minimum gap between unlocks. |
| `unlock_penalty_points` | 50 | Points lost per emergency unlock. |
| `blocked_apps_default` | FB, Instagram, YouTube | WhatsApp excluded. |

## 7. User roles

- **Student (user):** blocks apps, earns points, subscribes, refers, withdraws.
- **Admin:** full admin panel; approves withdrawals; reviews fraud; configures rules.
- **Support (optional later):** read-only + unlock overrides.

## 8. Success metrics (initial)

- Day-7 retention, average daily focus minutes, blocker permission completion rate.
- Subscription conversion and renewal rate.
- Leaderboard participation rate; fraud flag rate.
- Referral K-factor and withdrawal dispute rate.

## 9. Non-goals (first release)

- iOS support (planned later; see `docs/05`, `docs/11`).
- Google Play distribution (planned later; see `docs/04`, `docs/10`, `docs/11`).
- Automatic recurring card charges (PayStation has no recurring API).
- Multi-tier / MLM referrals (single-tier only).
- Blocking WhatsApp.
- Defeating OS security or anti-uninstall mechanisms.

## 10. Glossary

- **Focus minutes:** time a blocked app is *not* used while the sentry is active.
- **Ledger:** append-only table of deltas; balances are sums.
- **Entitlement:** a user's right to use paid features for a date range.
- **IPN:** PayStation's server-to-server payment notification (unsigned).
- **Emergency unlock:** temporary, limited unblock granted via bot/in-app.
- **Sideload build:** APK installed outside Google Play; uses PayStation + GitHub updates.
- **Play build:** future Google Play build; must use Google Play Billing.
