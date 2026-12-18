---
title: Troubleshooting
description: Solutions for Country Mismatch, validation halts, Duplicate Email, hung invites, UK recovery stops, and LicenX errors.
order: 1
draft: false
---

# Troubleshooting

Use the **Logs** tab (**Dashboard | Stats | Logs | Settings**) to inspect exact **UI Error** and **Network Error** details for any failed or skipped invitation, or click **Copy All Logs** to share diagnostics with support.

---

## Automation Stops with `Country mismatch`
- **What happened**: PayPal's **Add a user** modal shows one country (for example `Australia`), while **Account** in the Side Panel is set to a different country (for example `Philippines`).
- **What the extension did**: Stopped immediately before filling wrong-country address/state data or entering the wrong permission wizard.
- **How to resolve**: Switch **Account** (or update **User ID Prefix**, **Delay (s)**, or **Refresh** inside the **Settings** tab) in the Side Panel to match PayPal's country, edit **Email List** if needed, then click **⏯ Resume**. Your updated settings are applied directly and your existing **Sent** counter stays preserved.

## Starting or Resuming Outside Manage Users (`Open PayPal Manage Users page first.` / Auto-Navigation)
- **Normal behavior**: When you click **▶ Start** or **⏯ Resume** from another PayPal page (such as `/mep/dashboard` or `/activities`) or any unrelated browser tab, **p2 send** saves your batch settings, navigates that active tab automatically to `https://www.paypal.com/businessmanage/users/`, and starts sending automatically as soon as Manage Users finishes loading.
- **If `Open PayPal Manage Users page first.` still appears**: That tab was already on `/businessmanage/users` before the page script attached (or the tab could not be updated). Reload the PayPal tab once (or click **Open Users Page**) and click **▶ Start** or **⏯ Resume** again.

## Automation Stops on User Info Step (`Form incomplete/invalid` or `PayPal validation error after Continue`)
- **What happened**: One or more fields on PayPal's **Add a user** modal failed validation (for example, `State/territory: Required Information.`) or PayPal rejected **Continue** without opening the Permissions screen.
- **What the extension did**: Stopped safely at Step 1 without jumping to **Developer options** or removing the email from **Email List**.
- **How to resolve**: Check the highlighted field in the PayPal modal (or check **Logs** for the captured **UI Error**), verify the dropdown has valid options for that country, and click **⏯ Resume**.

## Automation Stops on Permissions Step (`Developer options could not be expanded`, `Access APIs could not be selected`, or `Permissions validation error after Next: Required Information.`)
- **What happened**: PayPal's Permissions section did not expand **Developer options**, the **Access APIs and developer support site** checkbox did not register as selected (`Developer options (1/1)`), or PayPal displayed a `Required Information.` alert banner after clicking **Next**.
- **How to resolve**: Confirm **Developer options** is visible and your PayPal Business account supports Developer API user permissions matching **Account**, then click **⏯ Resume**.

## Automation Stops on Final Confirmation (`User N not confirmed added`)
- **What happened**: PayPal showed a red alert banner inside the Add User modal after clicking **Add user** / **Next** (or timed out without confirmation).
- **What the extension did**: Stopped immediately and kept the unconfirmed email in **Email List**.
- **How to resolve**: Open the **Logs** tab to review the captured **UI Error** and **Network Error**, resolve the account/input issue if needed, and click **⏯ Resume**.

## Invalid `PayPal Creds (Optional)` Format (`UK` / `USA` / `NZ` / `CA`)
- **What happened**: You selected **United Kingdom (UK)**, **USA**, **New Zealand (NZ)**, or **Canada (CA)** and entered a non-empty value in **PayPal Creds (Optional)** that does not match `email:password` or `email:password:2FA_TOTP`.
- **What the extension did**: Blocked starting before toggling **RUNNING** and did not store the invalid string.
- **How to resolve**: Click **Clear** in **Settings** -> **Session & Developer Recovery** to purge stored credentials (using passive capture, Chrome Autofill, or manual re-login auto-resume instead), or enter `email:password` (or `email:password:2FA_TOTP` with a valid Base32 secret). Active session credentials live in volatile RAM (`chrome.storage.session`), with optional **Save Login (AES Local)** 256-bit WebCrypto AES-GCM persistence across restarts.

## UK Automation Stops (`Flow mismatch`, `protocol checkbox remained unchecked`, or `UK PayPal alert`)
- **What happened**: While running **United Kingdom (UK)**, PayPal opened a different country form instead of the UK Developer radio, rejected protocol checkbox verification, or displayed a PayPal alert.
- **How to resolve**: Switch **Account** if your PayPal account uses a different country wizard, confirm you are logged in on `https://www.paypal.com/businessmanage/users`, and click **⏯ Resume**. (If you clicked **■ Stop** while the modal was waiting on the protocol checkbox, the extension stops quietly without logging a false checkbox error.)

## `UK` or `USA` Developer Invite Shows `Duplicate Email`
- **What happened**: PayPal returned **`Duplicate Email`** inside **Invite your developer** (usually because that address is already pending or active on the account).
- **What the extension did**:
  1. If **Gmail Dot Retry** is checked and the email is `@gmail.com` or `@googlemail.com`, tried up to your configured **Gmail Dot Retries** limit (default **`3`**, `0–5` in **Settings**) inside the open modal (leaving non-Gmail domains untouched).
  2. If a dot variant succeeded, removed the original entry from **Email List** and incremented **Sent**.
  3. If the email is non-Gmail, **Gmail Dot Retry** is unchecked (`0` retries), or all variants returned `Duplicate Email`, dismissed the modal without reloading, incremented **Failed** (`Skipped`), logged the exact reason in **Logs**, and moved to the next email (stopping safely after **Circuit Breaker Skips**, default `3`, `1–10` in **Settings**).
- **How to resolve**: Verify whether skipped non-Gmail addresses are already listed under PayPal Users, or uncheck **Gmail Dot Retry** if you do not want Gmail dot variants attempted.

## `UK` or `USA` Developer Invite Hangs in Processing (`>15s` / `>20s`)
- **What happened**: PayPal kept **Invite** spinning past your configured **Stuck Spinner Wait** (`15s` default, configurable `10–30s` in **Settings**) or failed to confirm within the derived outcome timeout (`>= Spinner + 5s`, default `20s`) while your session remained logged in (common after sending `10–15` rapid invites).
- **What the extension did**:
  1. Logged UI + Network diagnostics in **Logs** and performed **`1` clean browser tab reload** while **keeping the current email in your queue** (`0` skips burned).
  2. If throttling persisted after that reload while **Auto-Login (UK / USA)** was enabled (within **Throttle Re-Logins**, default `3`, `0–5` in **Settings**, with a `45s` loop guard), preserved your entire remaining **Email List**, navigated `https://www.paypal.com/signout` -> `https://www.paypal.com/signin`, and re-authenticated / resumed cleanly.
  3. Only if **Auto-Login (UK / USA)** was disabled or the configured throttle relogin budget was exhausted did it skip the hung item cleanly (`Failed` / `Skipped` counter, dismissing the dialog without reload loops) and enforce the **Circuit Breaker Skips** safety stop (default `3`, `1–10`).
- **How to resolve**: Enable **Auto-Login (UK / USA)** in **Settings** (or increase **Delay (s)** to `12`–`20`s or adjust **Stuck Spinner Wait** / **Throttle Re-Logins** in **Settings**) so PayPal's burst throttle triggers an automatic session reset instead of skipping emails; check **Logs** for API/network errors and click **⏯ Resume** if stopped.

## `UK` or `USA` Developer Invite Shows `We’re unable to process this request. Please try again later.` (`HTTP 429`)
- **What happened**: PayPal's Developer invite endpoint (`POST /businessmanage/users/api/v1/developer`) or Manage Users page hit a rate limit after sending multiple invites in a short window — either inside the invite modal or as a full-page Manage Users error banner where the **Add User** button is hidden.
- **What the extension did**:
  1. Logged exact UI + `HTTP 429` diagnostics in **Logs** (detecting the `"unable to process"` banner both inside dialogs and on the blank Manage Users page without stopping with `Add user button not found`) and ran `1` clean page reload retry preserving the target email.
  2. On persistent throttle: if **Auto-Login (UK / USA)** is active (and within the `3`-cycle limit), reset the session via `/signout` -> `/signin` with the full email list preserved; otherwise fell back to an automatic interruptible cooldown (`75s` -> clean reload `1/2`, then `120s` -> clean reload `2/2`, `0` Skipped added).
- **How to resolve**: Keep **Auto-Login (UK / USA)** enabled or let the built-in cooldown finish (or wait `2–3` minutes before clicking **⏯ Resume** if retries stopped), and consider setting **Delay (s)** to `15`–`25` seconds for larger batches.

## Session Auto-Recovery Pauses or Stops (`App 2FA`, `CAPTCHA`, `One Touch`, or Rejected Creds)
- **What happened**: During **UK**, **USA**, **New Zealand (NZ)**, or **Canada (CA)** recovery, PayPal requested **Open the PayPal app** push approval, an OTP code without a TOTP secret configured, a CAPTCHA/security challenge, rejected stored login credentials, or hit the `2`-attempt credential retry limit.
- **How the extension behaves**:
  - **App Approval / Missing-TOTP 2FA / CAPTCHA (`awaiting_manual_signin`)**: **p2 send** pauses safely without erasing your queue (`jobAutoResume` remains armed up to your configured **Manual Recovery Timeout**, default `15` minutes / configurable `5–30` minutes in **Settings**). As soon as you complete sign-in manually and PayPal loads `/mep/dashboard`, **p2 send** automatically navigates back to `/businessmanage/users/` and resumes your queue (or you can click **⏯ Resume** anytime).
  - **Rejected Password / Invalid Base32 Secret (`fatal`)**: Disarms Auto-Login cleanly with your remaining **Email List** intact; update or click **Clear** on **PayPal Creds (Optional)**, sign in manually, and click **⏯ Resume**.

## Unexpected PayPal Page Reload Mid-Batch (`UnexpectedReloadRescue` / `Paused • Run Guard`)
- **What happened**: PayPal reloaded or navigated back to **Manage Users** unexpectedly between **Developer Next** and **Invite** while your batch was still active (`jobRunActive`).
- **What the extension did**:
  1. Kept your queue protected under **Active-Run Lease** (**Keep-Alive** shows `Paused • Run Guard` so `1.5m` idle Keep-Alive refreshes never overwrite your run).
  2. Automatically waited for **Manage Users** + **Add User** readiness and resumed up to **`2` consecutive unexpected reloads** in the current Chrome session (`🔄 Detected unexpected PayPal page reload while running (1/2)...`).
  3. If more than `2` consecutive unexpected reloads happened while **Auto-Login (`UK / USA / NZ / CA`)** was enabled (within attempt limits), handed off to PayPal session recovery preserving your exact active country (`newzealand`/`canada`/`usa`/`uk`); otherwise stopped cleanly (`Stopped after 2 unexpected PayPal reloads`), preserved your remaining **Email List**, and reset the badge honestly to **IDLE MODE**. (Restarting Chrome clears the temporary active-run session so abandoned queues never auto-start on boot.)
- **How to resolve**: Let the automatic rescue (`1/2`, `2/2`) finish without clicking **■ Stop**, or click **⏯ Resume** if **p2 send** stopped at the `2`-reload safety limit.

## License Activation or Clipboard Paste Issues
- **`Clipboard access blocked — press Ctrl+V to paste.`**: Click inside **License Key** and paste with `Ctrl+V`.
- **`Invalid or unauthorized license key.` / `Cannot reach license server.`**: Verify your key, check internet access to `https://ivib.cc`, or contact support (`WhatsApp: +880 1795-470603`, `Telegram: @xtrem100`, `Website: https://vib.tools/`).

## Proxy Errors (`SOCKS5 user:pass`, `407`, or `Failed to fetch`)
- **`SOCKS5/SOCKS4 with username/password requires launching Chrome via the p2 send launcher app`**: You loaded the unpacked Chrome profile directly without `launcher.exe`. Launch **p2 send** via its Desktop shortcut / `launcher.exe` so the Always-Live loopback bridge is running in RAM, or switch to an `HTTP`/`HTTPS` proxy or IP-whitelisted `SOCKS5`.
- **`Proxy authentication failed — verify username and password` / `407`**: Confirm the proxy `ip:port:user:pass` credentials (or IP whitelist expiry) with your provider and click **Save Settings** or **Test IP**. Dead probes no longer inflate your `USED` counter.
- **Standard `https://` proxy fails direct TLS handshake**: Re-run **Save Settings** or **Test IP**; **p2 send** automatically normalizes HTTP-CONNECT proxies pasted with `https://` (`PROXY` / bridge `auto`) and probes `ipinfo.io`, `ipwho.is`, `get.geojs.io`, `free.freeipapi.com`, and IP fallbacks (`api.ipify.org`, `checkip.amazonaws.com`) reliably.

## `DevTools`, `chrome://extensions`, or `view-source:` Closes Automatically Inside `p2 send` Chrome
- **What happened**: You opened Chrome DevTools (`F12`), `devtools://`, `chrome://extensions`, `chrome://inspect`, `view-source:`, or navigated a regular browser tab directly to an extension asset inside the isolated `p2 send` profile.
- **What the launcher did**: Closed the inspection tab automatically (`0` impact on the **p2 send** Side Panel or PayPal tabs), and after `3` repeated inspection attempts within `30` seconds closed the isolated Chrome session and wiped the runtime `.rt` folder cleanly.
- **How to resolve**: Re-open **p2 send** via your **p2 send** Desktop shortcut (or run `irm "https://get.vib.tools/p2-send" | iex` if upgrading cleanly) and avoid opening Chrome developer/inspection pages inside the isolated automation browser. Your personal Google Chrome browser remains completely unaffected.
