# Privacy Policy — Simple Wallet Tracker

**Effective Date:** 2026-12-29
**Developer:** Bill Roth (DigiRoth)
**Developer Contact:** [bill@digiroth.com](mailto:bill@digiroth.com)
**Public URL:** https://digiroth.com/simple-wallet-tracker/

Simple Wallet Tracker is a strictly offline, local-first Android application.

## Data Access & Storage
- **Notification Access:** With your explicit permission, the app reads transaction notifications posted by Google Wallet (`com.google.android.apps.walletnfcrel`) and filtered Google Play Services Tap & Pay notifications (`com.google.android.gms`) on your device to record transaction timestamps, titles, text, and best-effort parsed merchant/amount details.
- **On-Device Storage Only:** All recorded notifications are stored exclusively in a local SQLite database on your device. Cloud backups and device-to-device data transfers are disabled (`android:allowBackup="false"`, `data_extraction_rules.xml`, and `backup_rules.xml`).
- **No Network Transmission:** The app does not request the `INTERNET` permission, includes no analytics or advertising SDKs, and does not transmit, share, sell, or upload any data to any developer server or third party.
- **User-Initiated Export:** Data leaves the app only when you explicitly tap **Export CSV** or **Share CSV** and choose a destination.

## Data Deletion
You can delete individual entries or clear all stored notifications at any time inside the app, or uninstall the app to remove all local data.

## Google Play Data Safety Summary
- **Data collected:** None
- **Data shared with third parties:** None
- **Offline only:** Yes

## Affiliation Disclaimer
Simple Wallet Tracker is an independent application developed by Bill Roth / DigiRoth and is not affiliated with, endorsed by, or sponsored by Google LLC or Google Wallet.

## Contact
If you have questions about this privacy policy or need support, email **bill@digiroth.com** or visit [digiroth.com/contact](https://digiroth.com/contact/).
