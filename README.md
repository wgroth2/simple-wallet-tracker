# Simple Wallet Tracker

Local-first Android app that captures Google Wallet transaction notifications via Android's `NotificationListenerService`, displays them in a scrollable table, and exports them to an Excel-compatible CSV file.

- **Author:** Bill Roth (with Antigravity)
- **Date:** 2026-12-28
- **License:** BSD 3-Clause (Copyright (c) 2026 Bill Roth)
- **Application ID:** `com.digiroth.simplewallettracker`

## Features

1. **Android `NotificationListenerService`:** Captures Google Wallet (`com.google.android.apps.walletnfcrel`) and filtered Google Play Services Tap & Pay (`com.google.android.gms`) NFC transaction notifications locally into Room SQLite, storing both raw notification text and best-effort parsed merchant/amount/currency fields with deduplication. Automatically rebinds in the background on device boot (`RECEIVE_BOOT_COMPLETED`) and app updates (`MY_PACKAGE_REPLACED`).
2. **Scrollable Table UI:** Jetpack Compose Material 3 table displaying Date/Time, Merchant, Amount, and Details (newest-first), with row detail inspection, row deletion, and clear-all confirmation.
3. **Excel-Compatible CSV Export:** Exports via Storage Access Framework (`ACTION_CREATE_DOCUMENT`) or Share Sheet (`FileProvider`) with a timestamped filename (`wallet-transactions-YYYYMMDD-HHMMSS.csv`), RFC 4180 escaping, and UTF-8 BOM.
4. **i18n-Ready:** All user-facing strings live in `app/src/main/res/values/strings.xml`.
5. **Google Play Ready:** Signed `.aab` release configuration, R8 minification, zero `INTERNET` / `QUERY_ALL_PACKAGES` permissions, debug-only `POST_NOTIFICATIONS` permission (`app/src/debug/AndroidManifest.xml`), release-hidden debug tools (`SHOW_TEST_BUTTON`), and prominent in-app Notification Access disclosure.
6. **About Dialog:** Top-bar Info button opens a Material 3 About dialog showing the app icon, version, developer attribution, auto-incrementing build number (`build_number.properties`) & build timestamp, BSD 3-Clause license, and a clickable Privacy Policy link (`https://digiroth.com/simple-wallet-tracker/#privacy-policy`).

## Opening & Testing in Android Studio

1. Open Android Studio and choose **File → Open** → `~/code/simple-wallet-tracker`.
2. Let Gradle sync complete.
3. Run the `app` configuration on an Android Emulator or physical Android device (API 26+).
4. Tap **Enable Access**, review the disclosure, and enable **Simple Wallet Tracker** under Notification Access.
5. In Debug builds only (`BuildConfig.DEBUG && BuildConfig.SHOW_TEST_BUTTON`), use **Send Test Notification** to test the full `NotificationListenerService` → Room → Table → CSV flow, and tap **Inspect (N)** to view the last 30 observed notifications with their exact Android package names, channel IDs, and capture/skip reasons on-device. Both debug buttons, the in-memory inspector log, and the `POST_NOTIFICATIONS` permission are omitted/disabled in Release/Production builds.

## CLI Build & Test Commands

```bash
# Run local JVM unit tests (parser + CSV exporter)
./gradlew testDebugUnitTest

# Build debug APK
./gradlew assembleDebug

# Run instrumented tests on a connected emulator or device (Room DAO + Compose UI)
./gradlew connectedDebugAndroidTest

# Run Android Lint (including i18n HardcodedText checks)
./gradlew lintDebug

# Build signed release Android App Bundle (.aab) for Google Play
./gradlew bundleRelease
```

## Release Signing (Google Play)

Create an untracked `keystore.properties` in the project root (or set `KEYSTORE_PATH`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` environment variables):

```properties
storeFile=/path/to/upload-keystore.jks
storePassword=...
keyAlias=...
keyPassword=...
```

## Android 15+ Note ("Sensitive notification content hidden")

Android 15 introduced automatic OTP/sensitive-notification redaction for third-party `NotificationListenerService` apps when a notification contains a 4-digit number (such as a card's last 4 digits). If real Google Wallet notifications appear as `"Sensitive notification content hidden"`:

- **Device setting:** Turn off **Settings → Notifications → Enhanced notifications**.
- **ADB (for testing/personal devices):**
  ```bash
  adb shell cmd appops set --user 0 com.digiroth.simplewallettracker RECEIVE_SENSITIVE_NOTIFICATIONS allow
  ```
