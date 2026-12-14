# Decorate!

[Download the Windows installer](https://github.com/eterniastudio/decorate-releases/releases/latest/download/Decorate-Setup.exe) · [Portable ZIP](https://github.com/eterniastudio/decorate-releases/releases/latest/download/Decorate-Windows-x64.zip) · [All releases](https://github.com/eterniastudio/decorate-releases/releases)

Design a home, furnish the rooms, and tune the daylight. Start with an editable cottage or choose an empty plot. Press **F5** for a guided build that saves separately. Point at a pillow or cabinet handle and tap **Alt** to style that part. Hold **Alt** to see the name and highlight, then release to open **Style**. **Alt-click** and **F** also work. To remap the shortcut, use **F2 → Keys → Editing**.

## Windows x64

1. Download **Decorate-Setup.exe** for automatic updates. Open **Decorate!** from Start after installing. No GitHub account or administrator access is required.
2. The launcher checks on startup and the installed game checks every 30 minutes. You can keep playing during an update. The new version opens the next time you launch. Use **Decorate! Updates** in Start to pause, check now, or restore the previous version when available.
3. For a portable copy, extract **Decorate-Windows-x64.zip** and run **Decorate!.exe**. Download a newer ZIP when you want to update. Keep the notices and guide with the game.

Use 64-bit Windows 10 or 11 with a current Vulkan graphics driver. Player data stays under `%APPDATA%\Godot\app_userdata\Decorate!\`. Close the game before backing up this folder.

## Verify a download

The launcher verifies an RSA-3072 signature and SHA-256 file hashes before activating an update. The installer and ZIP have detached signatures. The signed 0.2.1 installer, launcher, and game also have timestamped Authenticode signatures. To check an executable in Windows, right-click it and open **Properties → Digital Signatures → Details**. SmartScreen may still warn about a new download.

Download the matching **.sig** and **Decorate-Publisher.pem** from the [release](https://github.com/eterniastudio/decorate-releases/releases/latest). The SHA-256 fingerprint of the exact public key file is `952de3f9d29c0a24d5c7520d3926e9d57f1c9b9ed0bee727ede81ebdb0b2a9f3`. With OpenSSL available, verify the key and your chosen file locally.

```text
openssl dgst -sha256 Decorate-Publisher.pem
openssl dgst -sha256 -verify Decorate-Publisher.pem -signature Decorate-Setup.exe.sig Decorate-Setup.exe
openssl dgst -sha256 -verify Decorate-Publisher.pem -signature Decorate-Windows-x64.zip.sig Decorate-Windows-x64.zip
```

Expect **Verified OK** for the chosen file. This repository holds the download guide and published builds. GitHub's automatic source archives contain the guide only.
