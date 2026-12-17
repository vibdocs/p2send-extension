---
title: Installation
description: Install p2 send in Google Chrome via the one-command Windows CLI installer or manually as an unpacked Chrome extension.
order: 2
draft: false
---

# Installation

**Overview:** Install **p2 send** (`v3.0.9`) in **Google Chrome** either using the **one-command Windows CLI installer** (recommended — auto-installs Google Chrome if missing, sets up an isolated Chrome profile, and launches an Always-Live Rust CDP helper from Cloudflare R2) or manually as an unpacked extension folder.

**Requirements:**
- Desktop **Google Chrome** (auto-installed silently from official `dl.google.com` if missing on Windows via Option 1, or pre-installed for Option 2).
- For **Option 1 (Windows CLI)**: **Windows 10 / Windows 11 (64-bit)**, **PowerShell 5.1+**, and internet access to `https://get.vib.tools` and `https://dl.vib.tools`.
- For **Option 2 (Manual Unpacked)**: An extracted `p2 send` extension folder (`Extension/` or extracted `p2-send-v3.0.9-chrome.zip`) containing `manifest.json`.

---

## Option 1: One-Command Windows CLI Installer (Recommended)

Installs `p2 send` cleanly into `%LOCALAPPDATA%\VibTools\p2-send` using SHA-256 verified release artifacts (`p2-send-v3.0.9-chrome.zip` and `launcher.exe`) without modifying your personal Chrome profile, creates a **p2 send** Desktop shortcut with the extension icon, and opens Google Chrome with anti-throttling flags, extension preloading (`Extensions.loadUnpacked`), and an automatic zero-console Always-Live background helper (`launcher.exe --daemon`) that keeps automation active even when Chrome is minimized and exits cleanly when Chrome closes.

1. Open **Windows PowerShell**.
2. Run the one-line installer command:
   ```powershell
   irm "https://get.vib.tools/p2-send" | iex
   ```
3. Wait for SHA-256 verification, ZIP extraction, Desktop shortcut creation, and Chrome auto-launch to complete.
4. Next time, double-click the **p2 send** shortcut on your **Desktop** to open the isolated Chrome profile with **p2 send** preloaded.

> [!NOTE]
> **Profile-Safe Upgrades:** Re-running `irm "https://get.vib.tools/p2-send" | iex` replaces only `extension\` and `bin\launcher.exe` — your saved **LicenX** activation, permanent **Stats**, **Logs**, and PayPal browser session inside `profile\` stay intact.

### Optional CLI Script Parameters
If you save or run `installer.ps1` directly from PowerShell, the installer also accepts:
- `-Version 3.0.9` — Pin a specific trusted version (`3.0.1`, `3.0.2`, `3.0.3`, `3.0.4`, `3.0.5`, `3.0.6`, `3.0.7`, `3.0.8`, or `3.0.9`).
- `-InstallRoot <path>` — Override the `%LOCALAPPDATA%\VibTools\p2-send` install folder.
- `-NoLaunch` — Skip launching Chrome immediately after installation.
- `-NoShortcut` — Skip creating the Desktop shortcut (`p2 send.lnk`).
- **Developers (Local Repository Build)**:
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\installer\install.ps1 -LocalReleaseDir .\release\v3.0.9 -LauncherLocalPath .\launcher\target\release\launcher.exe
  ```

---

## Option 2: Manual Chrome Installation (Unpacked Folder)

Use this option on **macOS**, **Linux**, or if you prefer loading `p2 send` manually inside your regular Chrome profile:

1. If you downloaded `p2-send-v3.0.9-chrome.zip`, extract it into a permanent folder containing `manifest.json`.
2. Open Google Chrome and go to `chrome://extensions/`.
3. Turn on **Developer mode** using the toggle in the top-right corner of the Extensions page.
4. Click **Load unpacked** in the top-left toolbar.
5. Select the folder that directly contains `manifest.json`.
6. Pin **p2 send** to your Chrome toolbar:
   - Click the **Extensions** puzzle icon in Chrome's toolbar.
   - Click the **Pin** icon next to **p2 send**.

---

## Expected Result
- **p2 send** opens in Google Chrome as version `3.0.9` with no manifest errors.
- Clicking the **p2 send** toolbar icon opens the **p2 send** Side Panel on the side of your browser window.

## Next Step
Continue to [License Activation](activation.md) to unlock the extension.
