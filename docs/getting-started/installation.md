---
title: Installation
description: Step-by-step instructions to load the unpacked p2 send Chrome extension and pin it to the toolbar.
order: 2
draft: false
---

# Installation

**Overview:** Install **p2 send** (`v3.0.3`) in **Google Chrome** either with the automated Windows PowerShell installer + isolated Chrome launcher (`launcher.exe`), or manually as an unpacked extension folder.

**Requirements:**
- Desktop **Google Chrome** installed on your computer.
- Either a local **p2 send** release folder containing `p2-send-v3.0.3-chrome.zip` and `launcher.exe`, OR the extracted `Extension/` folder (containing `manifest.json`).

## Option 1: Automated Windows Installer (`installer/install.ps1`)

Recommended on **Windows 10 / Windows 11 (64-bit)**: installs `p2 send` into an isolated Chrome profile (`%LOCALAPPDATA%\VibTools\p2-send\profile`) without touching your personal Chrome profile, creates a **p2 send** Desktop shortcut, and loads the extension automatically via Chrome CDP (`Extensions.loadUnpacked`).

1. Open **PowerShell** in your release/repository folder.
2. Run the local installer command:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\installer\install.ps1 -LocalReleaseDir .\release\v3.0.3 -LauncherLocalPath .\launcher\target\release\launcher.exe
   ```
3. Wait for SHA-256 verification and extraction to finish.
4. Use the new **p2 send** shortcut on your **Desktop** any time to launch Google Chrome with **p2 send** loaded and your isolated session preserved.

> [!NOTE]
> Re-running the installer to update **p2 send** replaces only `extension\` and `bin\launcher.exe` — your saved **LicenX** session and PayPal login data in `profile\` stay intact.

## Option 2: Manual Chrome Installation (Unpacked Folder)

1. If you received a `.zip` archive, extract it to a permanent folder on your computer so the folder containing `manifest.json` is accessible.
2. Open Google Chrome and go to `chrome://extensions/`.
3. Turn on **Developer mode** using the toggle in the top-right corner of the Extensions page.
4. Click **Load unpacked** in the top-left toolbar.
5. Select the folder that directly contains `manifest.json`.
6. Pin **p2 send** to your Chrome toolbar:
   - Click the **Extensions** puzzle icon in Chrome's toolbar.
   - Click the **Pin** icon next to **p2 send**.

## Expected Result
- **p2 send** opens in Google Chrome as version `3.0.3` with no manifest errors.
- Clicking the **p2 send** toolbar icon opens the **p2 send** Side Panel on the side of your browser window.

## Next Step
Continue to [License Activation](activation.md) to unlock the extension.
