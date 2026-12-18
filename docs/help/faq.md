---
title: Frequently Asked Questions (FAQ)
description: Answers to common questions about supported countries, Done modal hold, permanent Stats, Logs, and UK/USA RAM + AES-GCM credentials.
order: 2
draft: false
---

# Frequently Asked Questions (FAQ)

### Which PayPal accounts are supported?
**p2 send** supports **Mexico**, **Philippines**, **Australia**, **New Zealand (NZ)**, **Canada (CA)**, **USA**, and **United Kingdom (UK)** Business accounts across PayPal's `15` supported regional host patterns (`paypal.com`, `paypal.co.nz`, `paypal.ca`, `paypal.co.uk`, etc.).

### Why is `User ID Prefix` bypassed on `USA` and `UK`?
`USA` and `UK` use PayPal's **Invite your developer** modal, which only asks for an email address and permission confirmation—there is no User ID input field like on `Mexico`, `Philippines`, `Australia`, `New Zealand`, and `Canada`.

### Why does PayPal's `"We've emailed an invitation to your developer"` (`Done`) popup stay open after an invite?
On `USA` and `UK`, **p2 send** intentionally keeps the `"Done"` confirmation popup visible throughout your configured **Delay (s)** wait (and leaves the final email's popup open when the batch finishes) so you can visually verify confirmation. It closes automatically before the next invite starts.

### What is the difference between `Failed` in `LIVE STATUS` and `Skipped`?
In **LIVE STATUS**, the **Failed** card counts emails that were skipped due to permanent PayPal rejections (such as `Duplicate Email` after exhausting Gmail dot retries) or stuck/timed-out invites. You can see the exact per-email **UI Error** and **Network Error** inside the **Logs** tab.

### Do my logs and Stats reset when I click `Stop`, `Resume`, or finish a batch?
No. **Sent** and **Total** progress for an active batch stay preserved across **⏯ Resume** and auto-resume reloads (`Email List` edits adjust only the remaining total without resetting `Sent` to `0`). In addition, saved **Stats** (lifetime totals, per-account counts, and up to `30` batch sessions in the **Stats** tab) stay saved across finished batches and new **Start** runs until you click **Reset Stats**, and saved logs (up to `300` entries) persist until you click **Clear Logs** in the **Logs** tab.

### Are my `PayPal Creds (Optional)` saved to disk?
By default, **PayPal Creds (Optional)** live in volatile browser RAM (`chrome.storage.session`), and when **Save Login (AES Local)** is checked, they are encrypted using 256-bit WebCrypto **AES-GCM** (`ukSavedCredsEnc` in `chrome.storage.local` — never stored as plaintext) so sessions persist across browser restarts. Uncheck **Save Login (AES Local)** anytime to keep RAM-only storage, or click **Clear** to erase both RAM and encrypted storage immediately.

### Does **p2 send** work if Chrome is minimized or PayPal logs out?
Automation runs inside the active PayPal tab (kept unthrottled when launched via the Windows CLI `launcher.exe`). If PayPal logs out on `MX`/`PH`/`AU`, **p2 send** stops safely and preserves your queue for **⏯ Resume**. On **`UK`, `USA`, `New Zealand (NZ)`, and `Canada (CA)`** with **Auto-Login (UK / USA / NZ / CA)** enabled, it automatically pauses (`awaiting_manual_signin`), recovers your session while preserving your exact active country (`newzealand`/`canada`/`usa`/`uk`), and resumes seamlessly once your dashboard / Manage Users loads.

### Can I use HTTP, HTTPS, or SOCKS5 proxies with **p2 send**?
Yes. Inside **Settings → Proxy** (`AUTO · HTTP · SOCKS5`), you can simply paste proxies in **`ip:port`**, **`ip:port:user:pass`**, **`http://user:pass@ip:port`**, **`https://user:pass@ip:port`**, **`socks5://user:pass@ip:port`**, or **`socks4://...`**. Credentials are encrypted at rest with WebCrypto **AES-GCM** while remaining visible in **Proxy List** for easy editing. Bare lines (`ip:port:user:pass`) default to **`auto`** and automatically detect HTTP vs authenticated SOCKS5 (`socks5h` remote DNS) when running via the **p2 send** Windows launcher's RAM-only loopback bridge (`chrome.storage.session` 256-bit token, zero plaintext on disk). Without `launcher.exe`, direct `HTTP`/`HTTPS` proxies (`https://` auto-normalizing to `HTTP CONNECT` when needed) and IP-whitelisted `SOCKS5`/`SOCKS4` continue working. You get live **`Total / Live / Invalid / Used`** counts, red invalid highlights, **Test IP** / **Test All**, clickable row switching, automatic failover on **Save Settings**, and the connected country's SVG Flag badge + **Connected Location** card. Localhost (`127.0.0.1` CDP/bridge) and LicenX (`ivib.cc`) always bypass `DIRECT` safely.

### Why does `LauncherOnly` mode not leave an `extension\` folder on disk, and does it change my regular Chrome?
In hardened **`LauncherOnly`** installations (`installer.ps1 -InstallMode LauncherOnly`), **p2 send** embeds its minified, **AES-256-GCM** encrypted extension bundle directly inside `bin\launcher.exe` (while downloadable packages become a lightweight `Start-p2-send.cmd` + `README.txt` Wrapper ZIP). When you launch **p2 send**, `launcher.exe` decrypts the runtime strictly into a deterministic hidden `%LOCALAPPDATA%\VibTools\p2-send\.rt` folder locked with Win32 `FILE_SHARE_READ` anti-tamper handles (preserving your persistent **LicenX** extension ID across sessions), enforces `"developer_mode": false` inside the isolated `profile\Default\Preferences`, blocks inspection tabs (`DevTools`, `chrome://extensions`, `chrome://inspect`, `view-source:`), and deletes `.rt` automatically when Chrome closes — while leaving your personal desktop Google Chrome profile (`User Data`) and global registry completely untouched. Legacy `v3.0.1–v3.0.9` releases remain supported under `ArchiveWithLauncher`.
