<p align="center">
  <picture>
    <img alt="Workwife" width="180" src="dev/communication/assets/packages/ece_crm_mobile_core/assets/logos/workwife.png">
  </picture>
</p>

<h1 align="center">Workwife apps</h1>
<p align="center">One account for your working day, from clocking in to closing the register.</p>
<p align="center"><a href="#choose-your-app">Choose your app</a> · <a href="#install">Install</a> · <a href="#verify-an-apk">Verify an APK</a> · <a href="https://github.com/eastcoast-engineering/ece-erp-downloads/releases">Release history</a></p>

Workwife brings your organisation’s people, messages, sales and stock into one workspace. The mobile apps give you the part of that workspace you need for the job at hand. Install one app or use several with the same Workwife account.

## Choose your app

**Which app do I need?** If you work at the counter, use **POS** to ring up a sale, **Employment** to request a day off and **Communication** to let your team know who’s covering your shift.

> **Development downloads** · These packages connect to the test environment. Use a test account and sample data. For everyday work, use the version your organisation provides.

| App | Who it’s for and what to do first | Android | Apple & Windows |
| :-- | :-- | :-- | :-- |
| <img src="dev/employment/icons/Icon-192.png" width="34" alt=""> **Employment** | **For employees.** Check in at your workplace, see how much leave you have left, request time off, review payslips and submit expenses. | [Download APK](https://github.com/eastcoast-engineering/ece-erp-downloads/raw/refs/heads/dev/dev/android/workwife-employment.apk) · [SHA-256](dev/android/workwife-employment.apk.sha256) | [Open Employment](https://eastcoast-engineering.github.io/ece-erp-downloads/dev/employment/) |
| <img src="dev/communication/icons/Icon-192.png" width="34" alt=""> **Communication** | **For everyone on the team.** Start a direct or group chat, reply from a connected mailbox and check your calendar for upcoming events. | [Download APK](https://github.com/eastcoast-engineering/ece-erp-downloads/raw/refs/heads/dev/dev/android/workwife-communication.apk) · [SHA-256](dev/android/workwife-communication.apk.sha256) | [Open Communication](https://eastcoast-engineering.github.io/ece-erp-downloads/dev/communication/) |
| <img src="dev/pos/icons/Icon-192.png" width="34" alt=""> **POS** | **For cashiers and outlet managers.** Choose your assigned terminal, start a cash session, take orders and find completed sales and receipts. | [Download APK](https://github.com/eastcoast-engineering/ece-erp-downloads/raw/refs/heads/dev/dev/android/workwife-pos.apk) · [SHA-256](dev/android/workwife-pos.apk.sha256) | [Open POS](https://eastcoast-engineering.github.io/ece-erp-downloads/dev/pos/) |
| <img src="dev/inventory/icons/Icon-192.png" width="34" alt=""> **Inventory** | **For stockroom and warehouse teams.** Sign in and select your organisation to explore the Inventory workspace. For stock movements, use Inventory in Workwife on the web. | [Download APK](https://github.com/eastcoast-engineering/ece-erp-downloads/raw/refs/heads/dev/dev/android/workwife-inventory.apk) · [SHA-256](dev/android/workwife-inventory.apk.sha256) | [Open Inventory](https://eastcoast-engineering.github.io/ece-erp-downloads/dev/inventory/) |

## Sign in to your workspace

1. Use the email address you use for Workwife. If you’ve received an employment invitation, accept it before looking for your workplace.
2. Check the organisation shown in **Account**. If you belong to several, choose **Switch organisation** to change workspaces.
3. Your role determines which records and actions you can use. If an outlet, mailbox or payslip is missing, check your organisation first, then ask your administrator to confirm your access.

## Install

**Android** · Download the APK for your app. Verify the checksum below, then open the file. If your device blocks installation, check your organisation’s device policy. For updates, install the newer APK over the same app. Sync offline work before removing any installation.

**iPhone and iPad** · Open your app link in Safari. Tap Share, choose **Add to Home Screen**, enable **Open as Web App** when offered and tap Add.

**Mac** · In Safari, open your app link and choose **File → Add to Dock** on supported macOS versions.

**Windows** · Open your app link in Microsoft Edge. Select the install icon in the address bar or choose **Apps → Install this site as an app** from the browser menu.

Apple and Windows use installable web apps. Browser permissions and background features vary by device.

## Working across apps

Open **Account → My Account** to update your photo or contact details. Save your changes and refresh your profile in the other apps to see them. **Notifications** controls how you receive updates. **Appearance** adjusts the display on this device.

Sync any offline work before switching organisations or signing out.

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

Published by **East Coast Engineering**
