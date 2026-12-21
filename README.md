# EzyCenterPro WhatsApp Helper for Windows

[**Download the Windows installer**](https://github.com/kitk615/EzyCenterPro-WhatsApp-Helper/releases/latest/download/WhatsAppHelper-Setup.exe) · [Release history and checksums](https://github.com/kitk615/EzyCenterPro-WhatsApp-Helper/releases)

This repository distributes the Windows helper for preparing receipt drafts in WhatsApp Desktop. It contains public downloads only. No GitHub account or full EzyCenterPro desktop installation is required.

## Install once per Windows user

1. Sign in to WhatsApp Desktop. If an older helper is running, choose **Exit helper** from its system tray menu.
2. Download **WhatsAppHelper-Setup.exe** and verify its SHA-256 against the release notes. The installer uses a self-signed certificate. Windows may show an unknown publisher warning. Follow your organization's software policy and keep Windows protections enabled.
3. Run the installer. It starts the helper in your system tray and adds a Windows sign-in shortcut.
4. In a supported EzyCenterPro web app, choose **Fees → Invoices & Receipts → WhatsApp PDF**. Allow local network access for your trusted app if prompted. Keep the intended chat in front while the receipt is prepared.
5. Check the contact, file and caption before pressing **Send** yourself. The helper uses your clipboard and does not press Send.

## Updates and removal

From version 1.0.1 the installed helper checks GitHub for signed updates after startup and daily while running. You can also choose **Check for updates** in the tray menu. Updates wait for receipt activity to finish. The helper checks the release signature and file digest before applying a newer version. The updater does not upload receipts or contacts to GitHub.

Use **Exit helper** to close the helper, then remove it through **Settings → Apps → Installed apps**. To stop automatic startup only, disable the helper in Windows Startup Apps.

This is an independent utility for EzyCenterPro users. It is not affiliated with WhatsApp or Meta.
