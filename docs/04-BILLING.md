# 04 — Billing & Subscription

## 1. Model

- Plan: **monthly, 100৳ (10000 poisha), 30 days** (configurable in `plans`).
- Billing is **manual renewal** — PayStation exposes no recurring/subscription API.
- Provider abstraction lets a future `play` build use Google Play Billing without
  rewriting entitlement logic.

```
BillingProvider
├─ PayStationProvider   (sideload build)
│   createCheckout(invoice) -> payment_url
└─ PlayBillingProvider  (future play build)
    createCheckout(invoice) -> play billing flow -> server verify

Both -> grant_entitlement(user, plan, period) on the server
```

Entitlement is derived from `subscriptions.status='active' and now() < period_end`.

## 2. PayStation API facts (verified)

| Item | Value |
|---|---|
| Sandbox base | `https://sandbox.paystation.com.bd` |
| Production base | `https://api.paystation.com.bd` |
| Initiate | `POST /initiate-payment` (body: merchantId, password, invoice_number, currency=BDT, payment_amount, cust_*, callback_url, ...) |
| Status v1 | `POST /transaction-status` (header `merchantId`, body `invoice_number`) |
| Status v2 | `POST /v2/transaction-status` (headers `merchantId`, `Content-Type: application/json`, body `trxId`) |
| IPN | PayStation POSTs flat JSON to your configured IPN URL; **unsigned**; only on success |
| Sandbox test creds | merchantId `104-1653730183`, password `gamecoderstorepass` (docs) |
| Test cards | See PayStation docs (Mastercard `5123 4500 0000 0008`, etc., expiry 12/30, CVV 123) |

**Important:** the IPN is not signed. Treat it as untrusted input and re-verify with
`/v2/transaction-status` + amount match + idempotency (`docs/03`).

## 3. Subscription lifecycle

```
[no subscription]
   │ user taps Subscribe
   ▼
create-checkout → invoice(pending) → PayStation checkout
   │ user pays
   ▼
IPN → verify → invoice(paid) → grant_entitlement(period_start=now, period_end=+30d)
   │
   ▼
[active] ──(daily generate-invoices job creates next invoice + reminder ~T-5d)──► [renewal pending]
   │                                                                                  │ paid → extend
   │ period_end passes & unpaid                                                       │
   ▼                                                                                  │
[past_due]  (paid features gated) ──────────────────────────────────────────────────►┘
```

- Early renewal extends from `max(now, period_end)`.
- Grace period: configurable (e.g. 3 days) before gating features.
- Cancel: set `status='cancelled'`; access remains until `period_end`.

## 4. Grant entitlement (single path)

```ts
async function grantEntitlement(userId, plan, invoice) {
  const start = existingActiveEnd(userId) ?? now();
  const end = addDays(start, plan.duration_days);
  await upsertSubscription(userId, plan, start, end, 'active');
  await markInvoicePaid(invoice);
  await maybeCreateReferralCommission(userId, invoice); // docs/07
}
```

Idempotent: do not extend twice for the same invoice (`invoices.status='paid'` guard).

## 5. Referral commission trigger

- Requires `profiles.referred_by` set **and** the paid invoice is a **renewal** (the
  referred user's first paid invoice does not pay the referrer).
- Determine "month": count of paid invoices for that referee **before** this one.
  If `paidInvoicesCount >= 1` (i.e. this is the 2nd or later), create commission.
- Insert `referral_events` (pending → credited) + `wallet_ledger(+2000)`.
- Guard against duplicates by `invoice_id` (unique).

## 6. Reminders

- Daily `generate-invoices` job:
  - For active subs, at `period_end - 5 days`, ensure a pending invoice exists.
  - Send push (`notifications`) + optional WhatsApp template.
- On `past_due`, send one nudge per day (cap).

## 7. PayStation sandbox testing

1. Deploy functions to a public URL; set IPN URL in the PayStation merchant dashboard
   (or sandbox config) to `https://<project>.supabase.co/functions/v1/paystation-ipn`.
2. Call `create-checkout` from the app (or curl with a test JWT).
3. Open the returned `payment_url`, pay with a test card.
4. Confirm IPN handled, invoice `paid`, subscription active.
5. Test idempotency: replay the IPN curl → still 200, no double extension.
6. Test amount mismatch (tamper `trx_amount`) → rejected.

If IPN can't reach localhost, deploy the function first; use a tunnel only for
temporary testing.

## 8. Play Billing migration (later, `play` build)

When you publish to Play:
- The in-app subscription **must** use Google Play Billing (Bangladesh is not an
  alternative-billing region). PayStation cannot sell the in-app subscription there.
- Implement `PlayBillingProvider` (purchase → send token to server → server calls
  Google Play Developer API to verify → `grantEntitlement`).
- Decide policy for existing PayStation subscribers before Play launch (grandfather
  access, or migrate with proof). Document it in `docs/11`.
- Sideload build may keep PayStation; keep both providers behind config/flavor.

## 9. Configuration & secrets

- Prices/durations in `plans` (DB), not code.
- `PAYSTATION_BASE_URL`, `PAYSTATION_MERCHANT_ID`, `PAYSTATION_PASSWORD` only in Edge
  Function secrets.
- Never log full card data; PayStation hosts the checkout (no card data touches you).

## 10. Failure handling

| Case | Behavior |
|---|---|
| IPN amount mismatch | 422, log, flag anomaly, do not extend |
| IPN for unknown invoice | 404, log |
| Duplicate IPN | 200, no-op |
| PayStation status API down | retry with backoff; if still down, return 5xx so IPN is retried |
| User paid but IPN lost | `generate-invoices`/a `reconcile-payments` job queries pending invoices via status API |
| Refund | mark `refunded`, revoke/shorten entitlement per policy, audit |
