# 05 — Screen Time Blocking (Android)

## 1. Goal & philosophy

Block distracting apps (Facebook, Instagram, YouTube — **never WhatsApp**) and measure
focus, with **user consent**. This is a **cooperative** sentry: it must never try to
defeat Android security, hide permissions, or prevent uninstall. Rewards and limits do
the motivating; the OS permissions do the enforcing.

## 2. Android permissions required

| Permission | Purpose | Granted via |
|---|---|---|
| `PACKAGE_USAGE_STATS` | Detect foreground app / collect usage | Settings → Special access → Usage access |
| `SYSTEM_ALERT_WINDOW` | Draw full-screen block overlay | Settings → Display over other apps |
| `BIND_ACCESSIBILITY_SERVICE` | Instant detection of app launch | Settings → Accessibility (declared in manifest) |
| `FOREGROUND_SERVICE` + type | Keep blocker running | runtime |
| `POST_NOTIFICATIONS` | Foreground service notification | runtime (Android 13+) |
| `RECEIVE_BOOT_COMPLETED` | Restore blocking after reboot | manifest |
| `SCHEDULE_EXACT_ALARM` (optional) | Time-based schedules | runtime (Android 12+) |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Prevent OEM kill | prompt → system settings |
| `QUERY_ALL_PACKAGES` | List apps to choose blocked ones | manifest (Play: declare use) |

> Play Store later requires a **Permissions Declaration** + prominent disclosure +
> consent for Accessibility, and `QUERY_ALL_PACKAGES` justification (`docs/11`).
> Sideload builds skip Play review but Play Protect may warn.

## 3. Recommended Flutter plugins

Pick one and wrap it behind an internal interface so it can be swapped:

| Plugin | Notes |
|---|---|
| `app_limiter` | Typed API, Android block/schedule + iOS Screen Time; active. |
| `screen_time_blocker` | Accessibility-based blocking, schedules, boot receiver. |
| `app_blocker` | Custom block screen Android + iOS shield. |
| `flutter_screentime` / `flutter_screen_time_api` | Simpler APIs; overlay-based on Android. |

**Decision:** use `app_limiter` (or `screen_time_blocker`) for MVP; keep our own
`BlockerService` abstraction so the UI/backend never depend on plugin specifics.

## 4. Blocking flow

```
App start
 → check permissions (usage, accessibility, overlay, notifications)
 → if missing: guided onboarding screens (explain each, deep-link to settings)
 → user selects blocked apps (default FB/IG/YouTube; WhatsApp not selectable)
 → start foreground service
     → AccessibilityService on TYPE_WINDOW_STATE_CHANGED:
         if foreground package ∈ blockedSet AND not within unlock window
           → show overlay (full-screen, "Blocked by Social Sentry")
           → offer "Request emergency unlock" (deeplink to app / WhatsApp)
     → UsageStats poll (fallback, ~1s) to confirm foreground app
 → WorkManager periodic: aggregate minutes → sync-usage
```

## 5. Overlay UX

- Full-screen, can't be dismissed by back button.
- Buttons: **Go back**, **Request emergency unlock**, **Open Social Sentry**.
- Show today's points / time saved to reinforce the reward loop.
- Never block system UI, the phone app, or Social Sentry itself.

## 6. Unlock handling

- Local unlock window is **server-authorized**: app reads `granted_until` from the
  backend (via FCM data + periodic sync), stores it in secure local storage, and the
  blocker checks `now < granted_until`.
- Never allow the block screen to be bypassed client-side; the server is the source of
  truth for whether an unlock was granted.
- Apply the configured point penalty server-side when the unlock is granted.

## 7. Usage collection

- Use `UsageStatsManager.queryEvents`/`queryUsageStats` for per-app foreground time.
- Bucket by **device-local date** → send `usage_date`.
- Aggregate on-device, sync via `sync-usage` (WorkManager, e.g. hourly + on app open).
- Only collect the apps needed for the product; document data use (`docs/11`).

## 8. Background reliability

- Foreground service with persistent notification.
- Boot receiver restores blocking + schedules.
- Prompt users to disable battery optimization for the app (OEM killers: Xiaomi,
  Oppo, Vivo, Samsung). Provide per-OEM instructions.
- Fallback: if Accessibility is disabled, the app shows a "sentry inactive" warning and
  cannot award points (prevents fake focus).

## 9. Known bypasses & limitations (be honest)

- Users can disable Accessibility / uninstall → cooperative model, not adversarial.
- Browsers can open social sites → optionally add web/domain filtering later
  (local `VpnService`/DNS is allowed for parental-control/usage-tracking use cases).
- Instagram Reels vs DMs are the same activity → UsageStats/accessibility see the app,
  not the exact feature.
- OEM battery managers may stop the service.

## 10. iOS (later, not first release)

- Requires **FamilyControls** entitlement (Apple approval) + paid developer account.
- Use `flutter_family_controls` / `app_limiter` iOS side (ManagedSettings shield).
- Cannot self-update outside the App Store.
- Not part of M0–M7; see `docs/11`.

## 11. Acceptance checks for the blocking module

- [ ] Onboarding requests each permission and explains why.
- [ ] Opening a blocked app shows the overlay within ~1s.
- [ ] WhatsApp is never blocked.
- [ ] Blocking survives reboot and app update.
- [ ] Emergency unlock (when granted) allows the app only until `granted_until`.
- [ ] Usage syncs and points appear on the server.
