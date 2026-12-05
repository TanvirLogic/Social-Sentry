# 02 — Data Model

PostgreSQL in Supabase. All tables live in `public` unless noted. Migrations are
sequential and immutable once applied (`supabase/migrations/NNNN_name.sql`).

## 1. Conventions

- Primary keys: `uuid default gen_random_uuid()`.
- Timestamps: `timestamptz default now()`; use `created_at`/`updated_at`.
- **Append-only ledgers:** `point_ledger`, `wallet_ledger`, `referral_events` never
  update/delete rows; corrections are new rows with a `reason`.
- Balances are **views** (sums), never stored columns.
- Money: store integer **poisha** (1৳ = 100 poisha) in a bigint to avoid float error,
  or `numeric(12,2)`; pick one and use it consistently. This doc assumes **integer BDT
  where noted** and recommends `amount_poisha bigint` for money precision.
- Every table that stores user data has RLS enabled.
- Soft-delete via `status` columns, not row deletion (for audit).

## 2. Tables

### 2.1 `profiles`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | = `auth.uid()` |
| username | text unique | display name |
| phone | text unique | E.164; used to match WhatsApp |
| role | text | `user` / `admin` / `support` |
| referral_code | text unique | generated at signup |
| referred_by | uuid FK profiles(id) | null until claimed |
| status | text | `active` / `suspended` |
| created_at / updated_at | timestamptz | |

### 2.2 `devices`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK profiles | |
| platform | text | `android` (later `ios`) |
| fingerprint | text | app-generated stable id; not a hardware serial |
| last_integrity_ok | boolean | from Play Integrity |
| last_seen | timestamptz | |
| created_at | timestamptz | |

Unique `(user_id, fingerprint)`.

### 2.3 `app_usage_daily`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | |
| device_id | uuid FK devices | |
| usage_date | date | device-local date reported |
| app_package | text | e.g. `com.instagram.android` |
| minutes | int | clamped server-side |
| integrity_score | int | 0–100 from attestation checks |
| synced_at | timestamptz | |

Unique `(user_id, device_id, usage_date, app_package)`. Upsert on conflict.

### 2.4 `point_ledger` (append-only)
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | |
| delta | int | can be negative (penalties) |
| reason | text | `focus` / `goal` / `streak` / `unlock_penalty` / `admin_adjust` |
| ref_id | text | usage/sync id or unlock id |
| created_at | timestamptz | |

### 2.5 `leaderboard_monthly`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| month | text | `YYYY-MM` |
| user_id | uuid FK | |
| points | int | snapshot at finalize |
| rank | int | null until finalized |
| finalized | boolean | |
| created_at | timestamptz | |

Unique `(month, user_id)`.

### 2.6 `plans`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| code | text unique | `monthly` |
| name | text | |
| price_poisha | bigint | default 10000 (100৳) |
| duration_days | int | 30 |
| active | boolean | |

### 2.7 `subscriptions`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | |
| plan_id | uuid FK plans | |
| status | text | `active` / `past_due` / `cancelled` |
| period_start | timestamptz | |
| period_end | timestamptz | |
| created_at / updated_at | timestamptz | |

Entitlement = `status='active' and now() < period_end`.

### 2.8 `invoices`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| invoice_number | text unique | sent to PayStation (must be unique) |
| user_id | uuid FK | |
| subscription_id | uuid FK subscriptions | |
| plan_id | uuid FK | |
| amount_poisha | bigint | |
| status | text | `pending` / `paid` / `failed` / `refunded` |
| provider | text | `paystation` (later `play`) |
| paystation_trx_id | text | |
| paid_at | timestamptz | |
| period_start / period_end | timestamptz | |
| created_at | timestamptz | |

### 2.9 `referral_events`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| referrer_id | uuid FK profiles | |
| referee_id | uuid FK profiles | |
| invoice_id | uuid FK invoices | the paid renewal that triggered commission |
| commission_poisha | bigint | default 2000 (20৳) |
| status | text | `pending` / `credited` / `void` |
| created_at | timestamptz | |

Rule: only created for a **paid renewal** where the referee had `referred_by` set
before that payment, and this is **month 2 or later** (see `docs/07`).

### 2.10 `wallet_ledger` (append-only)
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | |
| delta_poisha | bigint | +commission, -withdrawal |
| reason | text | `referral_commission` / `withdrawal` / `adjustment` |
| ref_id | text | referral_event id / withdrawal id |
| created_at | timestamptz | |

### 2.11 `withdrawals`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | |
| amount_poisha | bigint | |
| method | text | `bkash` / `nagad` / `bank` |
| account_number | text | |
| account_name | text | |
| status | text | `pending` / `approved` / `paid` / `rejected` |
| admin_id | uuid | |
| txn_ref | text | payout reference |
| requested_at / processed_at | timestamptz | |

### 2.12 `unlock_requests`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | |
| channel | text | `whatsapp` / `in_app` |
| app_package | text | which app to unblock (null = all blocked) |
| reason | text | user-provided |
| status | text | `granted` / `denied` / `expired` |
| granted_until | timestamptz | |
| created_at | timestamptz | |

### 2.13 `prize_awards`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| month | text | |
| rank | int | 1, 2, 3 |
| user_id | uuid FK | |
| status | text | `pending` / `delivered` / `void` |
| note | text | gift description |
| created_at / delivered_at | timestamptz | |

### 2.14 `config`
| Column | Type | Notes |
|---|---|---|
| key | text PK | see `docs/00` §6 |
| value | jsonb | |
| updated_at | timestamptz | |

### 2.15 `notifications`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | |
| title / body | text | |
| channel | text | `push` / `whatsapp` / `in_app` |
| read | boolean | |
| created_at | timestamptz | |

### 2.16 `admin_audit_log`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| admin_id | uuid FK profiles | |
| action | text | e.g. `withdrawal.paid` |
| target_table / target_id | text / uuid | |
| meta | jsonb | |
| created_at | timestamptz | |

## 3. Views

```sql
-- Point balance (sum of ledger)
create view point_balance as
select user_id, coalesce(sum(delta),0) as balance
from point_ledger group by user_id;

-- Wallet balance in poisha
create view wallet_balance as
select user_id, coalesce(sum(delta_poisha),0) as balance_poisha
from wallet_ledger group by user_id;

-- Current entitlement
create view active_entitlements as
select s.user_id, s.id as subscription_id, s.period_end
from subscriptions s
where s.status = 'active' and now() < s.period_end;

-- Public leaderboard for a month (provisional + finalized)
create view leaderboard_public as
select l.month, p.username, l.points, l.rank, l.finalized
from leaderboard_monthly l
join profiles p on p.id = l.user_id
where l.finalized = true or l.month = to_char(now(),'YYYY-MM');
```

## 4. RLS matrix (summary)

| Table | user read | user write | admin read/write |
|---|---|---|---|
| profiles | own (public username via view) | own profile fields only | all |
| devices | own | insert/update own via function | all |
| app_usage_daily | own | **no direct** (function only) | all |
| point_ledger | own | **no direct** | all |
| leaderboard_monthly | public view | **no direct** | all |
| plans | public read | no | all |
| subscriptions | own | no direct | all |
| invoices | own | no direct | all |
| referral_events | own (as referrer) | no direct | all |
| wallet_ledger | own | no direct | all |
| withdrawals | own (limited) | insert via function only | all |
| unlock_requests | own | via function only | all |
| prize_awards | own / public winners view | no direct | all |
| config | public read (non-secret keys) | no | all |
| notifications | own | mark read own | all |
| admin_audit_log | no | no | all |

Helper:

```sql
create or replace function is_admin() returns boolean
language sql stable as $$
  select exists(select 1 from profiles p where p.id = auth.uid() and p.role = 'admin');
$$;
```

Admin policies use `using (is_admin())`. **Service role bypasses RLS** and is only
used server-side.

## 5. Retention & growth

- `app_usage_daily`: keep 90 days raw; nightly job aggregates older rows into
  `app_usage_monthly` (add if needed) and deletes raw.
- Logs (`admin_audit_log`, notification history): cap to 180 days.
- Free DB is 500 MB — monitor via Supabase dashboard; upgrade to Pro at threshold.

## 6. Migration order (expected files)

```
0001_extensions.sql
0002_profiles.sql
0003_devices_usage.sql
0004_points_leaderboard.sql
0005_billing.sql
0006_referral_wallet.sql
0007_unlock_notifications.sql
0008_config_audit.sql
0009_views.sql
0010_rls_policies.sql
0011_seed_plans_config.sql
```
