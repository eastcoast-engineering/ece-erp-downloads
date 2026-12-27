<p align="center">
  <picture>
    <img alt="Workwife" width="180" src="dev/communication/assets/packages/ece_crm_mobile_core/assets/logos/workwife.png">
  </picture>
</p>

<h1 align="center">Workwife downloads</h1>
<p align="center"><strong>Four apps. One account.</strong><br>Choose the tools you need for your working day.</p>
<p align="center"><a href="#choose-your-app">Downloads</a> · <a href="#install">Installation</a> · <a href="#verify-an-apk">Verification</a> · <a href="https://github.com/eastcoast-engineering/ece-erp-downloads/releases">Release history</a></p>

> [!WARNING]
> **Development preview only.** These builds use the test service. Its address was unavailable during release checks, so you may reach sign-in without being able to connect. Use synthetic test data only. Production is on hold.

## Choose your app

| App | What you can do | Android | Apple & Windows |
| :-- | :-- | :-- | :-- |
| <img src="dev/employment/icons/Icon-192.png" width="34" alt=""> **Employment** | Check in, request time off, review payslips and submit expenses. | [Download APK](https://github.com/eastcoast-engineering/ece-erp-downloads/raw/refs/heads/dev/dev/android/workwife-employment.apk) · [SHA-256](dev/android/workwife-employment.apk.sha256) | [Open Employment](https://eastcoast-engineering.github.io/ece-erp-downloads/dev/employment/) |
| <img src="dev/communication/icons/Icon-192.png" width="34" alt=""> **Communication** | Catch up on team conversations, connected inboxes and calendar events. | [Download APK](https://github.com/eastcoast-engineering/ece-erp-downloads/raw/refs/heads/dev/dev/android/workwife-communication.apk) · [SHA-256](dev/android/workwife-communication.apk.sha256) | [Open Communication](https://eastcoast-engineering.github.io/ece-erp-downloads/dev/communication/) |
| <img src="dev/pos/icons/Icon-192.png" width="34" alt=""> **POS** | Open your terminal and manage orders at the counter. | [Download APK](https://github.com/eastcoast-engineering/ece-erp-downloads/raw/refs/heads/dev/dev/android/workwife-pos.apk) · [SHA-256](dev/android/workwife-pos.apk.sha256) | [Open POS](https://eastcoast-engineering.github.io/ece-erp-downloads/dev/pos/) |
| <img src="dev/inventory/icons/Icon-192.png" width="34" alt=""> **Inventory** | Check stock and handle warehouse operations. | [Download APK](https://github.com/eastcoast-engineering/ece-erp-downloads/raw/refs/heads/dev/dev/android/workwife-inventory.apk) · [SHA-256](dev/android/workwife-inventory.apk.sha256) | [Open Inventory](https://eastcoast-engineering.github.io/ece-erp-downloads/dev/inventory/) |


The table tracks the latest development build of each app. For a previous version, choose a tagged release. Your organisation controls which features and records you can use.

## Install

**Android** · Download the APK for your app. Verify the checksum below, then open the file. If your device blocks installation, check your organisation’s device policy. For updates, install the newer APK over the same app. Sync offline work before removing any installation.

**iPhone and iPad** · Open your app link in Safari. Tap Share, choose **Add to Home Screen**, enable **Open as Web App** when offered and tap Add.

**Mac** · In Safari, open your app link and choose **File → Add to Dock** on supported macOS versions.

**Windows** · Open your app link in Microsoft Edge. Select the install icon in the address bar or choose **Apps → Install this site as an app** from the browser menu.

Apple and Windows links install the web application. Native installers are not available yet. Browser permissions and background capabilities vary by device.

## Get oriented

- Tap your **avatar** to open Account. Choose **My Account** to update your photo and contact information.
- Hold your avatar or choose **Switch organisation**. Check the selected workspace before entering any data.
- Open **Appearance** for your theme or **Notifications** for delivery preferences.
- Sync your work before choosing **Sign out**.

## Verify an APK

Open the SHA-256 link next to your download. Compare the full value with the output of the appropriate command, substituting your app’s filename.

**macOS or Linux**

```sh
shasum -a 256 workwife-employment.apk
```

**Windows PowerShell**

```powershell
Get-FileHash .\workwife-employment.apk -Algorithm SHA256
```

Android signing certificate SHA-256

```text
949d37911990e285abdb44671dfbb19572752c30b75dcd97ca0ecedabc1e7578
```

If a checksum differs, discard the download. For help, email [Workwife](mailto:hello@workwife.app) with the app name, version, device and what happened. Keep account details, credentials and customer data out of reports.

---

Published by **East Coast Engineering** · This repository distributes compiled apps, checksums and release information. Source code and signing stay private.
