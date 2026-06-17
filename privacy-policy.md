---
layout: default
title: Monetrac — Privacy Policy
---

# Privacy Policy — Monetrac

**Effective date:** 2026-06-10
**Last updated:** 2026-06-10

## 1. Who we are

Monetrac ("the app", "we", "us") is operated by **Tan Zheng Wei**
("the operator"). Questions about this policy can be sent to
**jtapps.studio@gmail.com**.

## 2. Summary

Monetrac is an offline-first personal-finance app. **We do not collect,
transmit, store on our servers, or share any personal data.** All data you
enter — ledgers, expenses, members, settlements, notes — stays on your device.

## 3. What data the app handles

The app processes the following data **locally on your device only**:

- Expense and income records you enter (amount, category, date, note, account)
- Ledger and member information for shared/group ledgers
- Settlement records and split allocations
- App preferences (active ledger, sort order, last-used selections)

We do not receive copies of any of this data. There is no cloud sync, account
system, or login.

## 4. Network activity

The app makes **no network calls**. The Android build does not request the
`INTERNET` permission. The iOS build declares `NSPrivacyTracking = false` in
its privacy manifest (`PrivacyInfo.xcprivacy`) and does not contact any of our
servers (we operate none for this app).

## 5. Third-party services

The app does **not** integrate with any third-party analytics, crash
reporting, advertising, marketing, or attribution SDK. It uses only the
following open-source libraries, none of which transmit your data:

- Kotlin standard library (JetBrains)
- Compose Multiplatform (JetBrains)
- SQLDelight (Cash App / Block)
- AndroidX Core, Activity, Lifecycle, Core-Splashscreen (Google)
- Kotlin Coroutines (JetBrains)

The full list with licenses is available inside the app under
**Settings → Open Source Licenses**.

## 6. Permissions the app requests

- **Android:** none beyond defaults provided by the platform. The app does
  not request `INTERNET`, `READ_CONTACTS`, location, camera, microphone,
  or any sensitive permission.
- **iOS:** none beyond defaults provided by the platform.

## 7. Device storage

Your data is stored in an encrypted-at-rest sandboxed app database (SQLite,
platform-managed). When you uninstall the app, the operating system deletes
this database. We have no copy to delete on our side because we never had one.

`android:allowBackup="false"` and the `data_extraction_rules.xml` policy
exclude all app data from both cloud backup and device-to-device transfer.

## 8. Children's privacy

The app is not directed at children under 13 (or the equivalent minimum age
in your jurisdiction). Because we collect no personal data from anyone, we
also collect none from children.

## 9. Changes to this policy

If we change this policy, we will update the "Last updated" date above and
publish the new version at the same URL. Continued use of the app after the
new effective date constitutes acceptance.

## 10. Contact

For questions about this policy or your data:

- Email: **jtapps.studio@gmail.com**
