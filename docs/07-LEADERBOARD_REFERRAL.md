# 07 — Points, Leaderboard, Referral & Withdrawals

## 1. Points model

Points are **server-computed** from verified usage and stored in the append-only
`point_ledger`. The client never submits a point value — only raw usage.

Configurable inputs (`config`):

| Key | Default | Effect |
|---|---|---|
| `points_per_focus_minute` | 1 | Base earning rate |
| `daily_point_cap` | 600 | Hard ceiling per user/day |
| `streak_bonus_points` | 50 | Awarded on a new streak day at a threshold |
| `goal_bonus_points` | 100 | For hitting a daily focus goal |
| `unlock_penalty_points` | 50 | Deducted per emergency unlock |

Suggested formula (tune later):

```
focus_minutes = clamp(active_minutes - blocked_minutes, 0, ...)
base = focus_minutes * points_per_focus_minute
bonus = goal_bonus (if focus_minutes >= daily_goal) + streak_bonus (if streak)
delta = min(base + bonus, daily_point_cap - points_already_today)
if unlock today: subtract unlock_penalty_points
```

**Idempotency:** each sync computes a `ref_id`; never append the same delta twice.

## 2. Anti-cheat (critical because there are prizes)

Screen time is measured on-device, so trust must be earned:

1. **Play Integrity** token on every sync; reject/flag low scores (configurable).
2. **Server sanity checks:** clamp minutes; reject impossible daily totals; require
   non-decreasing daily usage within tolerance; reject future dates.
3. **Rate limits:** max N syncs per device per hour.
4. **Anomaly detection:** users near the cap every day, multi-account per device/phone,
   instant full-day uploads, referral velocity.
5. **Provisional results:** show a live leaderboard, but **finalize monthly after a
   review window**; admins can disqualify.
6. **Random audits** before prize delivery.

## 3. Monthly leaderboard & prizes

- Aggregate `point_ledger` per user for the month → `leaderboard_monthly`.
- `finalize-leaderboard` job sets ranks (tie-break: earliest to reach the score) and
  `finalized=true`, then creates `prize_awards` for ranks 1–3.
- Admin reviews flags → marks `delivered` with a note.
- Public view exposes username, points, rank (never private data).

## 4. Referral program (single-tier only)

**Rule:** a user who applied a referral code earns **20৳ for every paid renewal of the
referred user, starting from the referred user's 2nd paid invoice (month 2).**

- `profiles.referred_by` is set once (no changes).
- On a paid invoice, count the referee's prior paid invoices:
  - `0` prior (first payment) → **no commission** (just applied the code).
  - `>= 1` prior (renewal) → create `referral_events` + `wallet_ledger(+2000)`.
- Unique on `(invoice_id)` to prevent double credit.
- Single-tier: never pay commissions on a referrer's referrer (avoids MLM/pyramid risk).

## 5. Wallet

- Balance = `sum(wallet_ledger.delta_poisha)` via `wallet_balance` view.
- Credits: referral commissions, admin adjustments.
- Debits: withdrawals (on approval).
- Never store an editable balance column.

## 6. Withdrawal workflow

Minimum: `config.withdrawal_min_bdt` (default 200৳ = 20000 poisha).

```
User requests (method: bkash|nagad|bank, account, name)
  → checks: KYC complete, balance >= amount, amount >= min, no pending request
  → withdrawals(status=pending)
Admin reviews (fraud, self-referral, device reuse)
  → approve → pay externally → mark paid + txn_ref  (+ wallet_ledger debit, audited)
  → or reject → status=rejected (no debit)
```

**Double-spend guard:** account for `pending` withdrawals when checking available
balance (`balance - sum(pending)`), or reserve funds at request time with a pending
ledger hold. Pick one and keep it consistent.

## 7. Fraud checks (withdrawals & referrals)

- Self-referral, same device fingerprint, same phone, same payout account.
- Referral velocity (many referees in minutes).
- Referee churn right after a commission (pay then refund — refunds must void commission).
- Mismatched names/KYC.
- Hold new commissions for N days before they become withdrawable.
- Maintain an `admin_flags` / `admin_audit_log` trail.

## 8. Refunds & reversals

- Refunded invoice → void related `referral_events`, append a compensating
  `wallet_ledger` debit if already credited, revoke/shorten entitlement per policy, audit.
- Never edit old ledger rows; add compensations.

## 9. Acceptance checks

- [ ] Points only change through `sync-usage` / penalties; no client point writes.
- [ ] Daily cap enforced server-side.
- [ ] Leaderboard provisional → finalized with ranks; prizes created.
- [ ] First payment of a referred user pays no commission; the renewal does.
- [ ] Commission is single-tier and idempotent per invoice.
- [ ] Withdrawal requires min balance + KYC and cannot double-spend.
- [ ] Admin payout is audited and reflected in the ledger.
