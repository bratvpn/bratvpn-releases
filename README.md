# BratVPN Releases

Official macOS, Windows and Android release files for [BratVPN](https://bratvpn.app).

This repository hosts only release artifacts (installers, DMGs, APKs). It contains no source code.

## Downloads

- **macOS**: [download BratVPN.dmg](https://github.com/bratvpn/bratvpn-releases/releases/latest/download/BratVPN.dmg) (macOS 14 Sonoma and later)
- **Windows**: open the [Windows releases](https://github.com/bratvpn/bratvpn-releases/releases?q=windows&expanded=true) and download `BratVPN-Setup.exe` from the newest one (Windows 10 and later)
- **Android**: open the [Android releases](https://github.com/bratvpn/bratvpn-releases/releases?q=android&expanded=true) and download `BratVPN.apk` from the newest one (Android 8.0 and later)
- **Linux**: coming soon

You can also install from [bratvpn.app/downloads](https://bratvpn.app/downloads/), the [App Store](https://apps.apple.com/us/app/bratvpn/id6759875957) or [Google Play](https://play.google.com/store/apps/details?id=com.obscura.bratvpn).

## Verifying downloads

GitHub shows a SHA-256 checksum next to each file in a release's **Assets** list. Compare it with the checksum of the file you downloaded.

macOS, in Terminal:

```bash
shasum -a 256 BratVPN.dmg
```

Windows, in PowerShell:

```powershell
Get-FileHash .\BratVPN-Setup.exe -Algorithm SHA256
```

## Auto-updates

Both desktop apps check for new versions on launch and offer to install them automatically. You only need to download from this page for first-time installation or if auto-update is disabled.

## Support

- Website: https://bratvpn.app
- Email: support@bratvpn.app
- Privacy: https://bratvpn.app/legal/privacy-policy/
- Terms: https://bratvpn.app/legal/terms-of-service/

---

© ObscuraCode Ltd. All rights reserved.
