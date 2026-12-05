# 08 — Admin Panel

## 1. Tech

- **Next.js (App Router) + TypeScript** deployed on **Vercel** (free).
- Supabase SDK; **service role key only in server code** (route handlers / server
  actions). The browser gets only the anon key and never the service role.
- Admin auth via Supabase email/password + `profiles.role in ('admin','support')`.
  Add TOTP/MFA for admin accounts.
- Every mutation writes `admin_audit_log`.

## 2. Routes / screens

| Route | Purpose |
|---|---|
| `/login` | Admin login |
| `/` | Dashboard: active users, MRR, renewals due, withdrawals pending, fraud flags |
| `/users` | Search/list users; view profile, devices, subscription, wallet, points |
| `/users/[id]` | User detail; suspend, adjust, inspect ledgers |
| `/devices` | Devices + integrity status |
| `/subscriptions` | Subscriptions, statuses, renewal dates |
| `/invoices` | Invoices; reconcile with PayStation status |
| `/transactions` | PayStation payments / IPN log |
| `/withdrawals` | Pending/approved/paid/rejected; approve → pay → mark paid |
| `/leaderboard` | Monthly results; finalize; view flags; disqualify |
| `/prizes` | Create/mark-delivered prize awards (top 1/2/3) |
| `/referrals` | Referral graph, commissions, fraud review |
| `/unlocks` | Unlock request log; override if needed |
| `/config` | Edit points/billing/unlock settings (validated) |
| `/notifications` | Send push/WhatsApp messages |
| `/audit` | Admin audit log |

## 3. Key workflows

### 3.1 Withdrawal payout
1. Open `/withdrawals` → filter `pending`.
2. Review KYC, balance, fraud flags.
3. **Approve** → pay externally (bKash/Nagad/Bank) → enter `txn_ref` → mark `paid`.
   This appends the `wallet_ledger` debit and writes an audit entry (transactional).
4. Or **Reject** with a reason (no debit).

### 3.2 Leaderboard finalize
1. `finalize-leaderboard` job produces ranks (or admin triggers it).
2. Admin reviews anomaly flags; disqualifies users if needed.
3. Prize awards created for ranks 1–3; mark delivered after gifting.

### 3.3 Invoice reconciliation
- If a user paid but no IPN arrived, admin re-checks PayStation status and marks paid
  through a controlled action that still calls `grant_entitlement` (audited).

## 4. Security

- Server-only service role; never bundle in client JS.
- CSRF protection on mutations; strict input validation (zod).
- Role checks on every server action (`is_admin`).
- Rate-limit sensitive actions.
- No secrets in the UI; PayStation/WhatsApp calls go through server/Edge only.
- Audit log is append-only and visible to admins.

## 5. Suggested libraries

- `@supabase/supabase-js`, `@supabase/ssr` for auth cookies.
- `zod` for validation.
- A component kit (e.g. shadcn/ui) — optional.
- Charts for dashboard (recharts) — optional.

## 6. Free-tier notes

- Vercel free is enough for an early-stage admin panel.
- Avoid heavy serverless fan-out; batch queries.
- Protect admin routes with middleware that verifies role server-side.

## 7. Acceptance checks

- [ ] Non-admin cannot access any admin route.
- [ ] Service role key never appears in client bundles.
- [ ] Approving a withdrawal debits the wallet exactly once and is audited.
- [ ] Finalizing a month creates exactly one prize award per rank.
- [ ] Config edits validate types and ranges.
