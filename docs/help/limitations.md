---
title: Known Limitations
description: Verified browser, PayPal scope, license connectivity, CAPTCHA, and built-in safety cap boundaries for p2 send.
order: 3
draft: false
---

# Known Limitations

1. **Desktop Chrome Only (`Manifest V3`)**: Requires a desktop Chromium browser supporting `chrome.sidePanel`, `chrome.alarms`, and `chrome.storage.session`. Mobile browsers are not supported.
2. **PayPal Manage Users Scope (`15` Host Patterns)**: Runs across PayPal's supported `15` regional host patterns (`paypal.com`, `paypal.co.uk`, `paypal.co.nz`, `paypal.com.au`, `paypal.com.mx`, `paypal.com.ph`, `paypal.ca`, `auth.paypal.com`), executing user creation inside **Manage Users** (`https://www.paypal.com/businessmanage/users/`). If you click **▶ Start** or **⏯ Resume** from another tab, **p2 send** automatically navigates the active tab to `https://www.paypal.com/businessmanage/users/` before starting.
3. **Supported Countries Only**: Built and verified for **Mexico**, **Philippines**, **Australia**, **New Zealand (NZ)**, **Canada (CA)**, **USA**, and **United Kingdom (UK)**. Other PayPal country wizards are not supported.
4. **License Server Connectivity Required**: **LicenX** must be able to reach `https://ivib.cc` for initial activation and manual **Verify** checks.
5. **No CAPTCHA Bypass**: If PayPal triggers a visible reCAPTCHA, hCaptcha, Turnstile, Arkose, or security challenge during login or recovery, **p2 send** pauses safely (`awaiting_manual_signin` up to **Manual Recovery Timeout**, default `15` minutes / configurable `5–30` minutes in **Settings**) without clearing your remaining queue until you finish verification manually.
6. **Safety Caps** (User-Configurable with Hard Bounds inside **Settings**):
   - **Log History Cap**: Keeps the most recent **`300`** entries in **Logs** (older entries roll off automatically).
   - **Stats Session History Cap**: Keeps cumulative totals permanently plus up to **`30`** recent run sessions in **Stats** until **Reset Stats** is clicked.
   - **Gmail Dot Retry Cap**: Default **`3`** variants per `@gmail.com` / `@googlemail.com` duplicate (configurable **`0–5`**; non-Gmail domains are never modified).
   - **Circuit Breaker Skips Cap**: Default **`3`** consecutive stuck/skipped emails on `UK`/`USA` (configurable **`1–10`**).
   - **Session Auto-Recovery Cap (`UK / USA / NZ / CA`)**: Halts safely after **`2`** failed recovery attempts or **Manual Recovery Timeout** (default **`15` minutes**, configurable **`5–30` minutes**); throttle `/signout -> /signin` resets default to **`3`** per batch (configurable **`0–5`**).
   - **Rate-Limit (`HTTP 429`) Cooldown Cap**: Default **`2`** interruptible cooldown reload retries (`75s` / `120s`, configurable **`1–4`**) before pausing cleanly with your email preserved; stuck-spinner detection defaults to **`15s`** (configurable **`10–30s`** with `Outcome timeout >= Spinner + 5s`).
7. **Popup View (`popup.html`) vs Side Panel (`sidepanel.html`)**: The standalone `popup.html` page omits the License Gate, **Stats** tab, **Logs** tab, **Settings** tab, **Network & Proxy** panel, **UK / USA Recovery** panel, **Gmail Dot Retry** toggle, and **Keep-Alive (1.5m)** controls; use the Side Panel (toolbar icon) for all features.
8. **Authenticated `SOCKS5` / `SOCKS4` Proxies Require Launcher Bridge**: Desktop Chromium itself only handles native `407` proxy authentication for `HTTP` and `HTTPS` proxies; authenticated `SOCKS5` / `SOCKS4` (`username:password`) proxies and bare `ip:port:user:pass` SOCKS5 detection require launching Chrome via the **p2 send** Windows launcher (`launcher.exe` Always-Live daemon RAM bridge). In manual unpacked Chrome installs without `launcher.exe`, use `HTTP`/`HTTPS` authentication or IP-whitelisted `SOCKS5`/`SOCKS4`. PayPal traffic routed through **Use Proxy** always fails closed (no silent `; DIRECT` fallback on proxy drop), while `127.0.0.1` (launcher CDP & bridge), local LAN, `ivib.cc`, and `vib.tools` always bypass `DIRECT`.
9. **Isolated Profile DevTools & Inspection Guard (`launcher.exe`)**: Inside the isolated `%LOCALAPPDATA%\VibTools\p2-send\profile` session, `launcher.exe` enforces `"developer_mode": false`, binds CDP strictly to `127.0.0.1`, and automatically closes `devtools://`, `chrome://extensions`, `chrome://inspect`, `chrome://settings/extensions`, `view-source:`, or raw extension source tabs (`>= 3` inspection attempts within `30` seconds trigger automatic Chrome shutdown and `.rt` cleanup). Normal PayPal tabs and the **p2 send** Side Panel remain unhindered, and your personal Chrome profile is never modified.
