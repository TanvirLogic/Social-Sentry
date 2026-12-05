# 06 — WhatsApp Emergency Unlock (Official Cloud API)

## 1. Why the official API

Unofficial clients (`whatsapp-web.js`, Baileys, Evolution Web mode) violate WhatsApp's
Terms and can permanently ban the number. Social Sentry uses **WhatsApp Business Cloud
API** only. Business customer-support automation is allowed, provided there is a clear
path to a human and messaging-policy rules are followed.

## 2. One-time setup (Meta)

1. Create a **Meta Business account** and a **WhatsApp Business Account (WABA)**.
2. Add a phone number dedicated to the app (not your personal number).
3. Complete **business verification** (required for scale and templates).
4. Create a **system user** + permanent **access token**.
5. Record: `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_ACCESS_TOKEN`, and choose a
   `WHATSAPP_VERIFY_TOKEN` (random string you invent).
6. Configure the webhook URL:
   `https://<project>.supabase.co/functions/v1/whatsapp-webhook`
   Subscribe to `messages` (and `message_status` if desired).
7. Create + submit **message templates** for outbound notifications (approval takes time).

## 3. Webhook verification

Meta calls `GET <url>?hub.mode=subscribe&hub.verify_token=...&hub.challenge=...`.
Return `hub.challenge` (200) only if the token matches `WHATSAPP_VERIFY_TOKEN`; else 403.

Inbound events arrive as `POST` JSON; always acknowledge with 200 quickly.

## 4. Identity mapping

- Match the sender's WhatsApp phone (`wa_id`, E.164) to `profiles.phone`.
- If no match → reply with a template asking them to register/link their number in the app.
- Never trust a name in the message; identity is the verified phone number.

## 5. Unlock rules (config-driven)

Stored in `config` (see `docs/00` §6):

| Key | Default | Meaning |
|---|---|---|
| `unlock_per_day` | 1 | Max granted unlocks per user per day |
| `unlock_cooldown_minutes` | 720 | Min gap between grants |
| `unlock_duration_minutes` | 15 | How long the app stays unblocked |
| `unlock_penalty_points` | 50 | Points deducted per unlock |
| `unlock_reasons_enabled` | true | Require a reason text |

**Decision flow**
1. Rate-limit per phone (e.g. max 5 messages/min).
2. If user has no active subscription → reply "subscription required" (or allow a
   limited free unlock policy — decide per product).
3. Count today's `granted` unlocks; check cooldown from the latest grant.
4. If allowed: require a reason, insert `unlock_requests(granted_until=now+duration)`,
   append `point_ledger(-penalty)`, push FCM to the user's devices, reply success.
5. If denied: reply the reason + how to reach human support.

## 6. Delivering the unlock to the app

The blocker runs locally, so the server must reach the device:

- **FCM data message** `{ type: "unlock", until: "<iso>" }` → app stores `granted_until`
  and re-evaluates the blocker immediately.
- **Periodic sync** calls a `get-entitlements`/`sync-state` function to fetch the latest
  `granted_until` in case FCM was missed.
- The app **must not** grant an unlock the server didn't authorize.

## 7. Message templates to prepare

| Template | When |
|---|---|
| `unlock_granted` | Unlock approved (shows expiry + penalty) |
| `unlock_denied` | Rules blocked the request + reason |
| `subscription_required` | No active entitlement |
| `renewal_reminder` | Subscription about to expire |
| `how_to_link` | Phone not matched to a profile |
| `support_escalation` | Human support contact / hours |

Within the 24-hour customer-service window, free-form replies are allowed; outside it,
use approved templates. **Always offer an escalation path** (in-chat human transfer,
phone, email, web support, or support form).

## 8. In-app fallback

If WhatsApp is unavailable or the user opts out, provide the same unlock flow in-app
(same rules, same `unlock_requests` table, `channel='in_app'`). The WhatsApp bot is a
convenience, not the only path.

## 9. Security & abuse

- Verify Meta webhook signature when configured; verify token strictly.
- Rate-limit and log every request.
- Reject if the sender phone is not linked to a profile.
- Cap unlocks; apply point penalties; flag repeated abuse in `anomaly-scan`.
- Never include secrets or internal IDs in replies.

## 10. Compliance reminders

- Automation must include a human escalation path (WhatsApp Business Messaging Policy).
- No bulk/spam messaging; only transactional/support messages.
- Do not use WhatsApp chat data to train general AI models.
- Keep templates and app behavior consistent with the approved use case.

## 11. Acceptance checks

- [ ] Webhook verification works with the configured token.
- [ ] Unknown phone receives `how_to_link`.
- [ ] Eligible user gets an unlock, app unblocks until `granted_until`, penalty applied.
- [ ] Second request within cooldown is denied with a clear message.
- [ ] Escalation path is visible.
- [ ] No unofficial WhatsApp library exists in dependencies.
