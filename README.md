# OJT Log downloads

Attendance and daily journaling for Android and Windows, by KM STUDIO.

[Download the latest installers](https://github.com/leukem15-ux/OJT-Log-Releases/releases/latest)

Downloads are free and do not require a GitHub account. This repository contains distribution information, not the application project source.

## Install

- Windows 10/11, 64-bit: for v1.53.30, download the [standalone Setup.exe](https://github.com/leukem15-ux/OJT-Log-Releases/releases/download/v1.53.30/OJT-Log-v1.53.30-Windows-x64-Setup.exe), exit OJT Log from the tray, then run the downloaded installer. **No ZIP extraction is needed.** For later versions, use the Windows Setup.exe asset on the latest release page.
- Older Windows releases that provide only a ZIP: extract the entire folder, exit OJT Log from the tray, then run `OJT Log Setup.exe` from the extracted folder.
- Android: download the [v1.53.30 APK](https://github.com/leukem15-ux/OJT-Log-Releases/releases/download/v1.53.30/OJT-Log-v1.53.30-Android.apk) and install it over your existing app. Do not uninstall first if you want to retain local data. Android asks for installation approval. If Google sync is still pending after the update, use Connect once with the **same Google account**; do not log out or clear your data.
- Compare your downloaded files with `SHA256SUMS.txt`.

Back up important records before updating. Update all devices on the same Google account together. Older and newer clients may coexist, but concurrent mixed-version synchronization is best effort, not guaranteed lossless. Windows and Android versions can differ. Automatic Source code archives are not app installers. Never upload journal backups, tokens, passwords, or signing keys here.

## App update checks

Windows 1.53.18 and Android 1.53.17 introduce the update checker. Install this first version manually. It checks GitHub once daily while open; use Settings > App updates > Check for updates for an immediate check. Newer platform installers trigger a dismissible notice. Older versions open the download in your browser. Starting with 1.53.29, compatible future releases can be downloaded directly inside the app when the published installer and SHA-256 metadata meet verification requirements. If the release uses a legacy ZIP or the required verification metadata is unavailable, use the browser download option. Installation still requires your explicit action; it is not silent. The current version should say it is up to date until another newer release is published. GitHub rate limits and internet availability apply.

## Support

- [Website](https://ojtlog.kmblueprintstudio.com/)
- [Privacy Policy](https://ojtlog.kmblueprintstudio.com/privacy/)
- [Terms of Use](https://ojtlog.kmblueprintstudio.com/terms/)
- Email: hello@kmblueprintstudio.com

These direct downloads are not a Microsoft Store or Google Play listing. Windows is not code-signed.
