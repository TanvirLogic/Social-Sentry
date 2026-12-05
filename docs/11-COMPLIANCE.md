# 11 — Compliance, Policy & Legal Notes

> This is engineering guidance, **not legal advice**. Confirm tax, payment, and
> data-protection obligations in Bangladesh (and any market you serve) with a
> professional before paying users or scaling.

## 1. Google Play policy (relevant when you list on Play later)

### 1.1 AccessibilityService
- Allowed for **parental controls / app-blocking / digital wellbeing** with:
  - a **Permissions Declaration Form** in Play Console, approved by Google;
  - a **prominent in-app disclosure** + **affirmative consent** before enabling;
  - a clear explanation in the store listing;
  - **no** `isAccessibilityTool=true` (reserved for disability tools);
  - narrow, rule-based behavior (no autonomous actions/decisions).
- Build the disclosure + consent screen now so the `play` build is ready.

### 1.2 Permissions
- `QUERY_ALL_PACKAGES`: must be justified as core functionality (app selection).
- `PACKAGE_USAGE_STATS` / overlay / foreground service: declare and explain.
- Provide a Data Safety form describing usage/app-inventory data collection.

### 1.3 Payments (the big one)
- Play-distributed apps selling **digital subscriptions/features in-app must use
  Google Play Billing**. Bangladesh is **not** in an alternative-billing region.
- Therefore **PayStation cannot be used for the in-app subscription in the Play build.**
  - `sideload` build: PayStation is fine (outside Play).
  - `play` build: use Play Billing; decide grandfathering/migration for existing
    PayStation subscribers **before** launch.
- Do not link users from a Play build to an external PayStation checkout for digital goods.

### 1.4 Device/security
- Never try to defeat OS security controls, anti-uninstall, or hide behavior. Blocking
  must remain user-consented and user-revocable.

## 2. WhatsApp policy

- Official **WhatsApp Business Cloud API** only; unofficial clients are forbidden.
- Automation must include a **prompt, clear escalation path** to a human.
- Respect the 24-hour service window; use **approved templates** outside it.
- No bulk/spam; transactional/support messages only.
- Don't train general AI models on customer chats.
- Business verification + template approval are required.

## 3. Data privacy

- Collect only what the product needs: phone, app usage for selected apps, device id,
  payment status. Do **not** collect message contents.
- Publish a **privacy policy** and an in-app consent screen for usage/accessibility.
- Provide data export/deletion paths (account deletion) as required by store policy.
- Secure storage: tokens in secure storage; least privilege; encrypted in transit.
- Retention: raw usage 90 days, logs capped (see `docs/02` §5).

## 4. Financial / referral / payouts

- Cash referral commissions + withdrawals can trigger **tax and financial-regulation**
  obligations. Keep records; issue statements; consult an accountant.
- **Single-tier only** — avoid multi-level/pyramid structures.
- Withdrawals require **KYC** (at minimum verified phone; consider NID and name match),
  fraud review, and an audit trail.
- Publish clear **terms**: earning rules, eligibility, hold periods, payout schedule,
  refund/reversal handling, and the right to void fraudulent earnings.
- Show users their commission history and withdrawal status.
- Refunds must reverse commissions; never let a pay-then-refund loop create money.

## 5. Payment gateway (PayStation)

- PayStation is licensed by Bangladesh Bank as a PSO; use it within its terms.
- Their packages and transaction fees apply; settlements are T+N per package.
- Keep merchant credentials server-side only.
- The IPN is unsigned → always verify server-side (`docs/03`, `docs/04`).
- Display pricing, refund policy, and contact/support info as required.

## 6. App-store listing hygiene (when applicable)

- Accurate description of blocking + accessibility use.
- Screenshots that match actual behavior.
- No misleading claims about "unbreakable" blocking.
- Clear subscription pricing and renewal terms.
- Support contact and privacy policy links.

## 7. iOS (later)

- FamilyControls entitlement must be **requested from Apple** and approved; requires a
  paid Apple Developer account.
- No self-update outside the App Store.
- Apple may scrutinize blocking + reward apps; expect review friction.

## 8. Security checklist

- [ ] No secrets in the mobile app or admin browser.
- [ ] RLS enabled on all user tables; service role server-only.
- [ ] PayStation IPN verified + idempotent + amount-checked.
- [ ] Play Integrity enforced for usage sync (with sensible failure handling).
- [ ] Admin mutations audited.
- [ ] Keystore immutable and backed up.
- [ ] Rate limits on auth, sync, unlock, withdrawal.
- [ ] Privacy policy + consent flows present.

## 9. Age & safeguarding

- Target students; if minors are likely, consider age gating, parental consent, and
  stricter data minimization. Avoid features that could be used for surveillance of
  others.
