# 10 — Release Pipeline & App Updates

First release = **Android sideload** with GitHub-based auto-update. Play Store later
(`docs/04`, `docs/11`).

## 1. Build flavors

| Flavor | Entry point | Payments | Updater | Application ID |
|---|---|---|---|---|
| `sideload` | `lib/main_sideload.dart` | PayStation | GitHub updater | e.g. `com.socialsentry.app` |
| `play` (later) | `lib/main_play.dart` | Play Billing | Play in-app update | same id (Play requires) |

Use Dart defines / flavor config for `BILLING_PROVIDER` and `UPDATE_CHANNEL`.

## 2. Signing (critical)

- Create **one** Android keystore and never change it. Losing it breaks all updates
  (Android rejects an APK signed with a different key).
- Store in CI secrets:
  - `ANDROID_KEYSTORE_BASE64` (base64 of the `.jks`)
  - `ANDROID_KEYSTORE_PASSWORD`
  - `ANDROID_KEY_ALIAS`
  - `ANDROID_KEY_PASSWORD`
- Keep an encrypted backup offline (password manager + physical backup).
- `android/key.properties` is generated in CI from secrets; never commit it.

## 3. GitHub Actions — build & release

`.github/workflows/build-release.yml`

Triggers on tag `v*` (e.g. `v0.1.0`).

Steps:
1. Checkout; setup Java 17; setup Flutter (stable, cached).
2. Decode keystore from `ANDROID_KEYSTORE_BASE64`.
3. `flutter pub get`.
4. `flutter build apk --release --flavor sideload -t lib/main_sideload.dart --split-per-abi`.
5. Rename outputs to stable ABI names:
   - `app-arm64-v8a-release.apk`
   - `app-armeabi-v7a-release.apk`
   - `app-x86_64-release.apk`
6. Create a GitHub Release for the tag and upload all APKs.
7. (Optional) Generate/publish the signed update manifest for `flutter_app_updater`.

Pseudo-workflow:

```yaml
name: build-release
on:
  push:
    tags: ['v*']
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'zulu', java-version: '17' }
      - uses: subosito/flutter-action@v2
        with: { channel: 'stable', cache: true }
      - name: Decode keystore
        run: echo "${{ secrets.ANDROID_KEYSTORE_BASE64 }}" | base64 -d > android/app/upload.jks
      - run: flutter pub get
      - run: flutter build apk --release --flavor sideload -t lib/main_sideload.dart --split-per-abi
      - name: Publish release
        uses: softprops/action-gh-release@v2
        with:
          files: |
            build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
            build/app/outputs/flutter-apk/app-armeabi-v7a-release.apk
            build/app/outputs/flutter-apk/app-x86_64-release.apk
```

## 4. In-app updater

- Use **`flutter_app_updater`** (supports a **signed manifest**, safer than parsing a
  Release blindly) or `update_checker_bottom_sheet` (simpler, GitHub Releases API).
- Flow: app launch → fetch latest release/manifest → compare semver → prompt →
  download APK → Android installer (user confirms).
- Android requires `REQUEST_INSTALL_PACKAGES` + `FileProvider` config.
- Updates are **not silent**; the user confirms each install.
- Keep a remote **minimum supported version** in `config` and block older builds when
  necessary (security/API breaks).

## 5. GitHub Actions — scheduled jobs

`.github/workflows/scheduled.yml` every few hours/days:
- `generate-invoices` (daily)
- `finalize-leaderboard` (monthly)
- `anomaly-scan` (daily)
- `keep-alive` (every 2–3 days)

All call protected Edge Functions with header `x-job-secret: ${{ secrets.JOB_SECRET }}`.

## 6. Versioning

- SemVer in `pubspec.yaml` (`version: 0.1.0+1`); tag `v0.1.0`.
- Increment `build number` on every release (Android requires monotonic versionCode).
- Release notes = what the user sees; keep them short.

## 7. Play Store later (do not confuse the two)

- Play-distributed apps update via **Play**, not GitHub. Use `in_app_update`.
- Publishing uses an **AAB** (not APK) and Play Billing.
- You can still use GitHub Actions to build the AAB and optionally upload via the Play
  Developer API, but that is CI/CD to Play — not self-update.
- iOS cannot self-update at all (App Store only).

## 8. Release checklist

- [ ] `flutter analyze` clean; tests pass.
- [ ] Version/build number bumped.
- [ ] Keystore from secrets (never a local stray key).
- [ ] APK installs and blocks apps on a clean device.
- [ ] Update path tested: old APK → new APK via in-app updater.
- [ ] Min supported version updated if needed.
- [ ] Release notes written.

## 9. Rollback

- GitHub Releases are immutable-ish; **do not delete** old APKs (users may need them).
- If a bad build ships, publish a new higher version with a fix; optionally set a higher
  `min_supported_version` to force the update.
