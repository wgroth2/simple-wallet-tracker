# Google Play Launch TODO — Simple Wallet Tracker

- **Author:** Bill Roth (with Antigravity)
- **Date:** 2026-12-28
- **License:** BSD 3-Clause (Copyright (c) 2026 Bill Roth)
- **Application ID:** `com.digiroth.simplewallettracker`

Actionable checklist generated from a full scan of the codebase to take **Simple Wallet Tracker** from its current working Android Studio project to a published Google Play Store release.

---

## Already Completed in Code

- [x] **Unique Application ID:** `com.digiroth.simplewallettracker` (`app/build.gradle.kts`)
- [x] **Release Minification & Shrinking:** `isMinifyEnabled = true`, `isShrinkResources = true`, with Room/service keep rules in `app/proguard-rules.pro`
- [x] **Minimal Permissions:** No `INTERNET`, no `QUERY_ALL_PACKAGES`, no `AD_ID`, and `android:allowBackup="false"` in `app/src/main/AndroidManifest.xml`
- [x] **Debug-Only Test Button & Permission:** "Send Test Notification" button is gated by `BuildConfig.DEBUG && BuildConfig.SHOW_TEST_BUTTON` (`false` in release) and `POST_NOTIFICATIONS` is scoped exclusively to `app/src/debug/AndroidManifest.xml`
- [x] **Prominent In-App Disclosure:** Alert dialog (`disclosure_title` / `disclosure_body` in `strings.xml`) explains Notification Access before opening Android Settings
- [x] **Adaptive Launcher Icons:** Vector adaptive icons present in `app/src/main/res/mipmap-anydpi-v26/`
- [x] **Externalized Strings (i18n):** All user-facing copy in `app/src/main/res/values/strings.xml` with Lint checks enabled
- [x] **Git Hygiene:** `.gitignore` already excludes `/keystore.properties`, `*.jks`, `*.keystore`, `*.apk`, and `*.aab`

---

## 1. Code & Technical Fixes Before First Play Upload

- [ ] **Raise `targetSdk` from `35` to `36` (`app/build.gradle.kts`):**
  - `compileSdk` is already `36`, while `targetSdk` is currently `35`. Google Play requires new apps/updates (as of Aug 31, 2026) to target **Android 16 (API 36)**.
  - After bumping `targetSdk = 36`, verify layout behavior, orientation/resizability on large screens/tablets, and predictive back gestures.
- [ ] **Enable Edge-to-Edge Properly (`MainActivity.kt`):**
  - Call `enableEdgeToEdge()` before `setContent` in `MainActivity.onCreate` so status bar and navigation bar icon contrast renders cleanly on Android 15/16 (API 35/36) in both Light and Dark themes.
- [ ] **Add In-App Privacy Policy Link:**
  - Add a clickable **Privacy Policy** link inside the About dialog (`WalletTrackerScreen.kt`) pointing to the live hosted privacy policy URL (recommended best practice for apps requesting Notification Access).
- [ ] **Add In-App Help Note for Android 15+ Notification Redaction:**
  - On Android 15+, Android's *Enhanced notifications* feature may redact Google Wallet notifications containing card last-4 digits as `"Sensitive notification content hidden"`. Add a concise help tip or troubleshooting note in the empty state / status card or About dialog so Play Store users know how to resolve it.
- [ ] **Plan `versionCode` Management (`app/build.gradle.kts`):**
  - Currently `versionCode = 1` is hardcoded while `BUILD_NUMBER` increments on every local build. Remember to strictly increment `versionCode` (e.g., `1` → `2` → `3`) for every `.aab` uploaded to Google Play (even on Internal/Closed Testing tracks).
- [ ] **Add Monochrome Adaptive Icon Layer (Optional Polish):**
  - Add a `<monochrome android:drawable="..." />` entry to `ic_launcher.xml` and `ic_launcher_round.xml` so Android 13+ Material You themed icons display properly.
- [ ] **Enable Room Schema Export Before Any DB Changes (`WalletTrackerDatabase.kt`):**
  - Currently `exportSchema = false` (`version = 1`). Before shipping any database schema change (`version = 2`), enable `exportSchema = true` with a KSP `room.schemaLocation` directory and add explicit Room `Migration`s so Play updates never wipe user transaction history.
- [ ] **Tighten `isNotificationAccessEnabled` Check (`WalletNotificationListenerService.kt`):**
  - Replace the broad `entry.contains(context.packageName)` fallback with exact `ComponentName.unflattenFromString(entry)?.packageName == context.packageName` matching.

---

## 2. Release Signing & `.aab` Build

- [ ] **Generate an Upload Keystore (keep outside git and back up securely):**
  ```bash
  keytool -genkeypair -v \
    -keystore ~/keystores/simple-wallet-tracker-upload.jks \
    -keyalg RSA -keysize 2048 -validity 10000 \
    -alias upload
  ```
- [ ] **Configure Local Signing (`keystore.properties` in project root — untracked):**
  ```properties
  storeFile=/Users/bill/keystores/simple-wallet-tracker-upload.jks
  storePassword=<your-store-password>
  keyAlias=upload
  keyPassword=<your-key-password>
  ```
- [ ] **Back Up the Upload Keystore & Passwords:**
  - Store a secure encrypted backup (e.g., password manager + offline backup). Note that with Play App Signing, Google holds the final app signing key and can reset a lost upload key, but keeping the original upload key avoids delays.
- [ ] **Build Signed Release App Bundle (`.aab`):**
  ```bash
  ./gradlew lintRelease testDebugUnitTest bundleRelease
  ```
  - Output bundle: `app/build/outputs/bundle/release/app-release.aab`.
- [ ] **Verify Merged Release Manifest & Permissions:**
  - Inspect `app/build/intermediates/merged_manifest/release/processReleaseMainManifest/AndroidManifest.xml` (or open `app-release.aab` in Android Studio **Build → Analyze APK...**) and confirm:
    - `POST_NOTIFICATIONS` is **NOT** present.
    - `INTERNET` is **NOT** present.
    - Only `RECEIVE_BOOT_COMPLETED` and `BIND_NOTIFICATION_LISTENER_SERVICE` are declared.
- [ ] **Smoke-Test the Minified Release Build on a Physical Android Device:**
  - Install from the signed `.aab` using `bundletool` (or Google Play **Internal Testing** track) and verify:
    - "Send Test Notification" button is **hidden**.
    - Prominent disclosure dialog opens and leads to Android Notification Access Settings.
    - A real Google Wallet tap-to-pay notification is captured and survives R8 minification.
    - Listener stays active / rebinds after reboot (`BootCompletedReceiver`).
    - Row detail modal, delete, clear-all, Export CSV (SAF), Share CSV (`FileProvider`), and About dialog (including app icon bitmap rendering) all work without crashes.
    - Exported CSV opens cleanly in Microsoft Excel and Google Sheets.

---

## 3. Privacy Policy & Support Presence

- [ ] **Add Support / Contact Email to `PRIVACY_POLICY.md`:**
  - Google Play requires a valid developer contact email both inside the hosted privacy policy and on the Play Store listing.
- [ ] **Publish Privacy Policy at a Public HTTPS URL:**
  - Host `PRIVACY_POLICY.md` publicly (e.g., on `https://digiroth.com/simple-wallet-tracker/privacy-policy` or GitHub Pages) so Google Play reviewers and users can open it without login.
- [ ] **Confirm Trademark-Safe Copy:**
  - Include a brief note in the Play Store description and privacy policy stating that *Simple Wallet Tracker* is an independent app and is not affiliated with, endorsed by, or sponsored by Google LLC or Google Wallet.

---

## 4. Play Console Account & Store Listing Setup

- [ ] **Google Play Console Developer Account:**
  - Verify your Google Play Developer account is active and identity-verified (Personal account or Organization account with D-U-N-S number).
  - *Note:* New personal accounts created after Nov 2023 require **12 opted-in testers continuously for 14 days** on a Closed Testing track before applying for Production access.
- [ ] **Create App in Play Console & Enroll in Play App Signing:**
  - App name: `Simple Wallet Tracker`
  - Default language: `English (United States)`
  - App or game: `App` | Free or paid: `Free`
  - Enable **Play App Signing** (required for new apps).
- [ ] **Prepare Store Listing Graphics (captured from a clean/release build with no test button):**
  - [ ] **App Icon:** `512 × 512 px`, 32-bit PNG (max 1024 KB)
  - [ ] **Feature Graphic:** `1024 × 500 px`, PNG or JPEG (no transparency)
  - [ ] **Phone Screenshots:** 2–8 screenshots (`16:9` or `9:16`, min 320 px, max 3840 px) showing:
    1. Populated transaction table with active listener banner
    2. Notification Access prominent disclosure dialog
    3. Row detail modal
    4. Export / Share CSV flow
  - [ ] **Tablet Screenshots (Recommended):** 7-inch and 10-inch screenshots if supporting tablets
- [ ] **Write Store Listing Copy:**
  - **Short Description** (≤ 80 chars)
  - **Full Description** (≤ 4,000 chars) — clearly explain local-only operation, Google Wallet notification capture, Excel-ready CSV export, Android 15+ Enhanced Notifications note, and non-affiliation disclaimer
  - **Category:** `Finance` (or `Tools`) + relevant tags
  - **Contact Details:** Support email (required), website URL (optional), phone (optional)

---

## 5. Play Console App Content & Policy Declarations

Complete every section under **Policy and programmes → App content** in Google Play Console:

- [ ] **Privacy Policy:** Paste the live HTTPS URL.
- [ ] **App Access:** Select *"All functionality in my app is available without any access restrictions"* (no account/login required). Optionally add reviewer instructions explaining how to grant Notification Access.
- [ ] **Ads:** Select *"No, my app does not contain ads."*
- [ ] **Content Rating (IARC):** Complete questionnaire (expected rating: Everyone / PEGI 3).
- [ ] **Target Audience & Content:** Select `18 and over` (or `13+`, not targeting children under 13) to avoid Families Policy requirements.
- [ ] **News Apps:** Select *No*.
- [ ] **Data Safety Form:**
  - *Does your app collect or share any of the required user data types?* → **No** (strictly on-device SQLite storage, no `INTERNET` permission, no analytics/crash SDKs, user-initiated CSV export only).
- [ ] **Government Apps:** Select *No*.
- [ ] **Financial Features:** Declare accurately that the app is a local personal transaction log and does **not** provide loans, banking, money transfer, payment processing, crypto, or investment services (*"My app doesn't provide any financial features"*).
- [ ] **Health Apps:** Select *No*.
- [ ] **Advertising ID:** Select *No* (app does not use `AD_ID`).
- [ ] **Notification Listener Review Readiness:**
  - Prepare a short screen-recording video (30–60s) showing the prominent disclosure dialog, enabling Notification Access in Android Settings, capturing a notification, and exporting CSV, in case Play Review requests a demonstration of core functionality.

---

## 6. Testing Tracks & Production Launch

- [ ] **Upload First `.aab` to Internal Testing Track:**
  - Verify Play Console accepts the signed bundle, check the **App bundle explorer** (ABI/density/permissions/R8 `mapping.txt` symbol upload), and install on your physical device via the Play Store opt-in link.
- [ ] **Review Play Console Pre-Launch Report:**
  - Check Firebase Test Lab crawl results in Play Console for any crashes, ANRs, accessibility warnings, or layout issues across device sizes.
- [ ] **Run Closed Testing Track (Required for Personal Accounts):**
  - Recruit at least 12 opted-in testers (friends/family/testers) and keep them opted in for 14 continuous days, gathering feedback and addressing any issues.
- [ ] **Submit to Production:**
  - Select target countries/regions, review release notes, verify `versionCode` and `versionName`, and submit for Google Play review (typically 1–7 days for a first release).
