# 09 — Hosting, Limits & Costs

Goal: near-zero cost initially. Only the payment gateway (and later iOS) are real costs.

## 1. Free-tier map

| Service | Plan | Key limits | Used for |
|---|---|---|---|
| **Supabase** | Free | 500 MB DB, 50k MAU, 500k Edge Function invocations, 1 GB storage, 5 GB egress, 200 realtime connections, 2M realtime messages/mo; **pauses after ~7 days inactivity**; no daily backups | DB, Auth, Functions, Realtime, Storage |
| **Vercel** | Hobby | Personal/commercial nuance; bandwidth & function limits | Admin panel |
| **Firebase** | Spark | FCM/Crashlytics/Analytics free; Cloud Functions & Cloud Storage need Blaze (we don't need them) | Push, crash, analytics |
| **GitHub** | Free | Actions minutes (public unlimited-ish; private quota), Releases storage | CI builds, APK hosting, cron jobs |
| **Play Integrity** | Free (quota) | Per-project quota | Anti-cheat attestation |
| **WhatsApp Cloud API** | Paid per conversation/message | Business verification; template approval; 24h window | Unlock bot, notifications |
| **PayStation** | **Paid** | Starter package from ৳1,999 + ~1.8–2.25% per txn | Payments |
| **Domain** | Optional | ~$10/yr | Nice-to-have |

## 2. Free-tier risks & mitigations

### 2.1 Supabase pauses after inactivity
- Mitigation: `keep-alive` GitHub Actions cron (e.g. every 2 days) calling a protected
  function. See `docs/10`.
- For a live app with daily users this rarely triggers, but early stage it can.

### 2.2 500 MB database
- `app_usage_daily` is the biggest table. Keep raw 90 days; roll up older data; delete
  old logs. Monitor in the Supabase dashboard.
- Add retention jobs before you hit the limit.

### 2.3 Edge Function limits
- 2s CPU / 150s wall time (free). Keep functions light; move heavy work to scheduled
  functions or the DB.
- 500k invocations/month is ample early on.

### 2.4 Realtime
- 200 concurrent connections. Use Realtime sparingly (leaderboard/entitlement refresh).
  Fall back to polling if needed.

### 2.5 No daily backups on free
- Export regularly: `supabase db dump -f backup.sql`. Keep off-site.
- Move to Pro ($25/mo) when you have real paying users (adds backups, more resources).

### 2.6 GitHub Actions
- Public repo: generous free minutes. Private repo: watch the monthly minutes quota;
  cache Flutter/pub and build only on tags.

## 3. Non-free costs to plan for

| Item | Approx | Notes |
|---|---|---|
| PayStation onboarding | ৳1,999 (Starter) + per-txn % | Required to accept payments |
| Domain | ~$10/yr | Optional |
| WhatsApp messages | per-conversation/message | Keep transactional only |
| Supabase Pro (later) | $25/mo | Backups + headroom |
| Apple Developer (later) | $99/yr | Only if iOS |
| Google Play (later) | $25 one-time | Only if Play |

## 4. Keep-alive design

- A `keep-alive` Edge Function guarded by `JOB_SECRET`.
- GitHub Actions cron (every 2–3 days) does `curl -H "x-job-secret: $JOB_SECRET" <url>`.
- It performs a trivial read/write so the project is not paused.

## 5. Upgrade triggers

- DB > ~350 MB or egress/MAU near limits → Supabase Pro.
- Realtime > 200 concurrent → Pro.
- Admin needs team seats/analytics → Vercel Pro (or stay Hobby if acceptable).
- Crash volume/analytics beyond Spark → Blaze (careful with budget alerts).

## 6. Budget alerts

- Set Google Cloud/Firebase budget alerts before enabling Blaze.
- Supabase has a spend cap on Pro (on by default) — keep it on.
- Monitor PayStation settlements (T+2 weekly depending on package).
