# Google Play Data safety checklist (Qrway 1.0.0)

Based on the actual code and the dependencies in `gradle/libs.versions.toml`. Re-check before every release and whenever a dependency is added.

## Dependencies reviewed
| Dependency | Network / data behaviour |
|---|---|
| AndroidX (Compose, Activity, Lifecycle, Navigation, Room, DataStore, WorkManager, CameraX, Core) | Local only. No network. |
| kotlinx.coroutines, kotlinx.serialization | Local only. |
| ZXing core | Local QR encoding. No network. |
| **Google ML Kit Barcode Scanning 17.3.0 (bundled)** | Sends diagnostics/usage data to Google (see below). |

The app declares **no INTERNET permission of its own**, but ML Kit's manifest merges `INTERNET` and `ACCESS_NETWORK_STATE` for its telemetry. WorkManager merges `WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED` and `FOREGROUND_SERVICE` (used only for the local history-cleanup job). Verified in the merged release manifest (`app/build/intermediates/merged_manifest/release/`): CAMERA, VIBRATE, SET_ALARM, WRITE_EXTERNAL_STORAGE (maxSdk 28), INTERNET, ACCESS_NETWORK_STATE, WAKE_LOCK, RECEIVE_BOOT_COMPLETED, FOREGROUND_SERVICE.

## What Qrway itself collects or shares
Nothing leaves the device through Qrway's own code. Scans, codes, workflows and settings stay in app-private storage. Exports happen only by explicit user action to a location the user chooses (user-initiated sharing is not "sharing" under Play's definition).

## What ML Kit collects (source: developers.google.com/ml-kit/android-data-disclosure, last modified 2025-05-14)
For all ML Kit features, "used for diagnostics and usage analytics": device info (manufacturer, model, OS version/build, ML accelerators), package name and app version, per-installation identifier (bundled features), performance metrics, API configuration, input/output size, feature version, event types, error codes. Encrypted in transit (HTTPS). Not transferred to third parties. Auto-zoom extras do **not** apply (Qrway does not enable auto-zoom).

## Suggested Data safety answers (confirm in Play Console)
- **Does your app collect or share any of the required user data types?** Yes (because of the ML Kit SDK).
- **Is all user data encrypted in transit?** Yes.
- **Can users request data deletion?** Local data: yes (clear history / uninstall). ML Kit diagnostics are not linked to a user; state that per-user deletion is not available for SDK diagnostics, or mark "No" if Play requires a mechanism.
- Data types to declare as **Collected** (not shared), not linked to user identity, processed for **Analytics** / app functionality diagnostics, collection is required (cannot be turned off):
  - App info and performance → **Diagnostics** (performance metrics, error codes)
  - App info and performance → **Other app performance data** (event types, API configuration)
  - Device or other IDs → **Device or other IDs** (per-installation identifier)
- **Do not declare**: location, personal info, financial info, messages, photos/videos (camera frames are processed on device, never transmitted), audio, files and docs, calendar, contacts, web browsing, app activity.
- **Ephemeral processing**: camera images are processed only in memory on device.

## Other Play Console declarations
- Ads: **No ads** in 1.0.0.
- Target audience: 13+ / general audience; not designed for children.
- Permissions: CAMERA (scanning), VIBRATE (scan feedback), SET_ALARM (timer action), WRITE_EXTERNAL_STORAGE maxSdk 28 only. No QUERY_ALL_PACKAGES; package visibility uses a narrow `<queries>` block (launcher apps for the "Launch app" action).
- Account creation: optional, email + password or Google sign-in (Firebase Authentication). Account deletion is available in the app (Settings > Account); you must also provide a public web page for deletion requests in Play Console.
- Privacy policy URL: required; host `docs/PRIVACY_POLICY.md` after review.


## Changes for Firebase Authentication and Play Billing (verify in the Play Console form)

- Collected when an account exists: **Email address**, **User IDs** (Firebase uid), and for Google sign-in **Name**. Purpose: App functionality, Account management. Linked to the user. Not shared for advertising. Processed by Firebase (Google) as a service provider.
- Purchases: processed by Google Play; declare "Purchase history" only if you add server-side storage (none today).
- Permissions added: INTERNET is now needed by the app itself (Firebase); VIBRATE; Billing adds com.android.vending.BILLING.
- The Firebase Authentication SDK may collect diagnostics/installation identifiers. Re-check Firebase's data disclosure page before submitting; if you later add Analytics or Crashlytics, update this form.
