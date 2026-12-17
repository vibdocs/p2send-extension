---
title: Frequently Asked Questions (FAQ)
description: Answers to common questions about supported countries, Done modal hold, permanent Stats, Logs, and UK/USA RAM + AES-GCM credentials.
order: 2
draft: false
---

# Frequently Asked Questions (FAQ)

### Which PayPal accounts are supported?
**p2 send** supports **Mexico**, **Philippines**, **Australia**, **USA**, and **United Kingdom (UK)** Business accounts on `https://www.paypal.com/businessmanage/users`.

### Why is `User ID Prefix` bypassed on `USA` and `UK`?
`USA` and `UK` use PayPal's **Invite your developer** modal, which only asks for an email address and permission confirmation—there is no User ID input field like on `Mexico`, `Philippines`, and `Australia`.

### Why does PayPal's `"We've emailed an invitation to your developer"` (`Done`) popup stay open after an invite?
On `USA` and `UK`, **p2 send** intentionally keeps the `"Done"` confirmation popup visible throughout your configured **Delay (s)** wait (and leaves the final email's popup open when the batch finishes) so you can visually verify confirmation. It closes automatically before the next invite starts.

### What is the difference between `Failed` in `LIVE STATUS` and `Skipped`?
In **LIVE STATUS**, the **Failed** card counts emails that were skipped due to permanent PayPal rejections (such as `Duplicate Email` after exhausting Gmail dot retries) or stuck/timed-out invites. You can see the exact per-email **UI Error** and **Network Error** inside the **Logs** tab.

### Do my logs and Stats reset when I click `Stop`, `Resume`, or finish a batch?
No. **Sent** and **Total** progress for an active batch stay preserved across **⏯ Resume** and auto-resume reloads (`Email List` edits adjust only the remaining total without resetting `Sent` to `0`). In addition, saved **Stats** (lifetime totals, per-account counts, and up to `30` batch sessions in the **Stats** tab) stay saved across finished batches and new **Start** runs until you click **Reset Stats**, and saved logs (up to `300` entries) persist until you click **Clear Logs** in the **Logs** tab.

### Are my `PayPal Creds (Optional)` saved to disk?
By default, **PayPal Creds (Optional)** live in volatile browser RAM (`chrome.storage.session`), and when **Save Login (AES Local)** is checked, they are encrypted using 256-bit WebCrypto **AES-GCM** (`ukSavedCredsEnc` in `chrome.storage.local` — never stored as plaintext) so sessions persist across browser restarts. Uncheck **Save Login (AES Local)** anytime to keep RAM-only storage, or click **Clear** to erase both RAM and encrypted storage immediately.

### Does **p2 send** work if Chrome is minimized or PayPal logs out?
Automation runs inside the active PayPal tab. If PayPal logs out on `MX`/`PH`/`AU`, **p2 send** stops safely and preserves your queue for **⏯ Resume**. On **`UK` and `USA`** with **Auto-Login (UK / USA)** enabled, it can recover automatically or pause cleanly (`awaiting_manual_signin`) if App 2FA or a CAPTCHA appears and auto-resume once you reach your dashboard / Manage Users.

### Can I use HTTP, HTTPS, or SOCKS5 proxies with **p2 send**?
Yes. Inside **Settings → Proxy**, you can paste one or multiple proxies (`ip:port`, `http://user:pass@ip:port`, `https://user:pass@ip:port`, `ip:port:user:pass`, and IP-whitelisted `socks5://ip:port` / `socks4://ip:port`) encrypted at rest with WebCrypto **AES-GCM** while remaining visible for editing, review live **`Total / Live / Invalid / Used`** counts with invalid lines highlighted in red, test one (**Test IP**) or all (**Test All**) proxies, click any row to activate it, choose **Sticky**, **Switch on Relogin**, or **Switch on Refresh**, auto-connect & see your connected country's SVG Flag badge in the topbar + **Connected Location** details on **Save Settings**. Note that desktop Chromium refuses username/password SOCKS5 authentication (`ERR_SOCKS_CONNECTION_FAILED`), so authenticated proxies must use HTTP/HTTPS (or IP-whitelisted SOCKS5). Localhost (`127.0.0.1` CDP) and LicenX (`ivib.cc`) always bypass `DIRECT` safely.
