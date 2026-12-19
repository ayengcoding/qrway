# Qrway Privacy Policy (draft)

_Draft prepared for review before publication. Replace the bracketed items, have it reviewed, and host it at a public URL of your choice before submitting to Google Play. No hosted URL has been created._

**Developer:** [Your name / company]  
**Contact:** [support email]  
**Effective date:** [date]

## Summary
Qrway is an offline QR code scanner, generator and workflow tool. Accounts are optional. It has no backend server of its own, no analytics SDK and no advertising. Qrway does not upload your scans, generated codes or workflows.

## Data processed on your device
| Data | Why | Where it stays |
|---|---|---|
| Camera frames | Reading QR codes and barcodes while the Scan screen is open | Processed in memory by the bundled Google ML Kit model. Never stored or uploaded by Qrway. |
| Scan history (content, type, time) | Lets you revisit scans. Can be turned off or auto-deleted in Settings. | App-private database on the device |
| Generated codes and style settings, saved items, favorites | Your library | App-private database |
| Workflows you create or import | Running and sharing workflows | App-private database |
| Activity feed (e.g. "Scanned website: example.com") | Dashboard | App-private database, cleared with history |
| Settings (theme, scanning options, retention) | Preferences | App-private DataStore |
| Images you pick (to scan or use as a logo) | Read once for that purpose | Not copied |
| PNG / JSON / CSV files you export | Only when you tap Save, Export or Share | Pictures/Qrway or the location you choose |

App data is excluded from Android cloud backup and device-to-device transfer. Uninstalling Qrway deletes it. You can clear scan history at any time in Settings or Library.

## Third-party SDK: Google ML Kit Barcode Scanning
Qrway uses the bundled (on-device) ML Kit barcode model. According to Google's ML Kit data disclosure (https://developers.google.com/ml-kit/android-data-disclosure), the SDK sends Google limited diagnostics and usage data: device information (manufacturer, model, OS version), app package name and version, a per-installation identifier not intended to identify a user or device, performance metrics, API configuration, feature input/output size, feature version, event types and error codes. Google states this is encrypted in transit and not transferred to third parties. Qrway does not enable ML Kit's auto-zoom feature. Images and barcode contents are not part of this data.

## Opening links and other apps
Qrway shows the destination and asks for confirmation before opening a website or another app. Only http/https links are opened. Phone calls, SMS and email are only prepared in your own apps; Qrway never sends them. Wi-Fi networks are never joined automatically. When you open another app, that app's own privacy policy applies.

## Permissions
- **Camera**: requested when you open the scanner; used only for scanning.
- **Set alarm** (`com.android.alarm.permission.SET_ALARM`, install-time): lets a workflow ask your clock app to start a timer. Qrway cannot read your alarms.
- **Storage** (Android 9 and older only): to save PNG files to Pictures.

Qrway does not request location, contacts, SMS, call log, microphone or broad file access.

## Children
Qrway is a general-audience utility and is not directed at children under 13.

## Changes
If Qrway adds features that change data handling (for example optional advertising or webhooks), this policy and the Play Data safety form will be updated before release.

## Contact
[support email]


## Optional account and Premium (added with Firebase and Google Play Billing)

- **Account (optional).** If you create one, Firebase Authentication (Google LLC) processes your email address, user ID, sign-in method, and, for Google sign-in, your name and Google account ID, plus technical data such as IP address needed to run the service. It is used only to sign you in. Delete the account in Settings > Account; this deletes it from Firebase.
- **Premium.** Subscriptions are processed by Google Play. Qrway receives only the entitlement (active or not) and caches it on the phone for up to 7 days for offline use. When signed in, a SHA-256 hash of your user ID is passed to Google Play as the obfuscated account ID.
- Scans, generated codes, workflows and history stay on the device and are not uploaded.
- *Before publishing:* host this policy at a public URL you own and enter it in Play Console and Firebase; add your contact email. Do not claim "no data collected": email and identifiers are collected when an account exists.
