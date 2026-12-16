---
title: Known Limitations
description: Verified browser, PayPal scope, license connectivity, CAPTCHA, and built-in safety cap boundaries for p2 send.
order: 3
draft: false
---

# Known Limitations

1. **Desktop Chrome Only (`Manifest V3`)**: Requires a desktop Chromium browser supporting `chrome.sidePanel`, `chrome.alarms`, and `chrome.storage.session`. Mobile browsers are not supported.
2. **PayPal Manage Users Scope (`13` Host Patterns)**: Runs across PayPal's supported `13` regional host patterns (`paypal.com`, `paypal.co.uk`, `paypal.com.au`, `paypal.com.mx`, `paypal.com.ph`, `paypal.ca`, `auth.paypal.com`), executing user creation inside **Manage Users** (`https://www.paypal.com/businessmanage/users/`). If you click **▶ Start** or **⏯ Resume** from another tab, **p2 send** automatically navigates the active tab to `https://www.paypal.com/businessmanage/users/` before starting.
3. **Supported Countries Only**: Built and verified for **Mexico**, **Philippines**, **Australia**, **USA**, and **United Kingdom (UK)**. Other PayPal country wizards are not supported.
4. **License Server Connectivity Required**: **LicenX** must be able to reach `https://ivib.cc` for initial activation and manual **Verify** checks.
5. **No CAPTCHA Bypass**: If PayPal triggers a visible reCAPTCHA, hCaptcha, Turnstile, Arkose, or security challenge during login or recovery, **p2 send** pauses safely (`awaiting_manual_signin` for up to `15` minutes in-page) without clearing your remaining queue until you finish verification manually.
6. **Safety Caps**:
   - **Log History Cap**: Keeps the most recent **`300`** entries in **Logs** (older entries roll off automatically).
   - **Stats Session History Cap**: Keeps cumulative totals permanently plus up to **`30`** recent run sessions in **Stats** until **Reset Stats** is clicked.
   - **Gmail Dot Retry Cap**: Tries up to **`3`** dot variants per `@gmail.com` / `@googlemail.com` duplicate; non-Gmail domains are never modified.
   - **Consecutive Skip Circuit Breaker**: Halts safely after **`3`** consecutive stuck/skipped emails on `UK`/`USA`.
   - **UK / USA Auto-Recovery Cap**: Halts safely after **`2`** failed recovery attempts or **`15` minutes** of stale recovery state.
   - **Rate-Limit (`HTTP 429`) Cooldown Cap**: Performs up to **`2`** interruptible cooldown reload retries (`75s` then `120s`) before pausing cleanly with your email preserved.
7. **Popup View (`popup.html`) vs Side Panel (`sidepanel.html`)**: The standalone `popup.html` page omits the License Gate, **Stats** tab, **Logs** tab, **UK / USA Recovery** panel, **Gmail Dot Retry** toggle, and **Keep-Alive (1.5m)** bar; use the Side Panel (toolbar icon) for all features.
