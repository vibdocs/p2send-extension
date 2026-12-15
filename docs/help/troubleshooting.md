---
title: Troubleshooting
description: Solutions for Country Mismatch, validation halts, Duplicate Email, hung invites, UK recovery stops, and LicenX errors.
order: 1
draft: false
---

# Troubleshooting

Use the **Logs** tab (**Dashboard | Logs**) to inspect exact **UI Error** and **Network Error** details for any failed or skipped invitation, or click **Copy All Logs** to share diagnostics with support.

---

## Automation Stops with `Country mismatch`
- **What happened**: PayPal's **Add a user** modal shows one country (for example `Australia`), while **Account** in the Side Panel is set to a different country (for example `Philippines`).
- **What the extension did**: Stopped immediately before filling wrong-country address/state data or entering the wrong permission wizard.
- **How to resolve**: Switch **Account** (and optionally **User ID Prefix**, **Delay (s)**, **Refresh**, or **Email List**) in the Side Panel to match PayPal's country, then click **⏯ Resume**. Your updated settings are applied directly and your existing **Sent** counter stays preserved.

## Badge Resets to `IDLE MODE` Outside PayPal (`Open PayPal Manage Users page first.`)
- **What happened**: You clicked **▶ Start** or **⏯ Resume** while the active tab was not on `https://www.paypal.com/businessmanage/users`.
- **What the extension did**: Automatically returned the badge to **IDLE MODE** without losing saved progress.
- **How to resolve**: Click **Open Users Page** (or switch to your logged-in PayPal Manage Users tab) and click **▶ Start** or **⏯ Resume** again.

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

## Invalid `UK Creds (Optional)` Format
- **What happened**: You selected **United Kingdom (UK)** and entered a non-empty value in **UK Creds (Optional)** that does not match `email:password` or `email:password:2FA_TOTP`.
- **What the extension did**: Blocked starting before toggling **RUNNING** and did not store the invalid string.
- **How to resolve**: Click **Clear** to use manual re-login auto-resume, or enter `email:password` (or `email:password:2FA_TOTP` with a valid Base32 secret). Credentials are stored in RAM only (`chrome.storage.session`) and clear when Chrome closes.

## UK Automation Stops (`Flow mismatch`, `protocol checkbox remained unchecked`, or `UK PayPal alert`)
- **What happened**: While running **United Kingdom (UK)**, PayPal opened a different country form instead of the UK Developer radio, rejected protocol checkbox verification, or displayed a PayPal alert.
- **How to resolve**: Switch **Account** if your PayPal account uses a different country wizard, confirm you are logged in on `https://www.paypal.com/businessmanage/users`, and click **⏯ Resume**.

## `UK` or `USA` Developer Invite Shows `Duplicate Email`
- **What happened**: PayPal returned **`Duplicate Email`** inside **Invite your developer** (usually because that address is already pending or active on the account).
- **What the extension did**:
  1. If **Gmail Dot Retry** is checked and the email is `@gmail.com` or `@googlemail.com`, tried up to **`3`** dot-inserted variants inside the open modal (leaving non-Gmail domains untouched).
  2. If a dot variant succeeded, removed the original entry from **Email List** and incremented **Sent**.
  3. If the email is non-Gmail, **Gmail Dot Retry** is unchecked, or all `3` variants returned `Duplicate Email`, dismissed the modal without reloading, incremented **Failed** (`Skipped`), logged the exact reason in **Logs**, and moved to the next email (stopping safely after `3` consecutive skips).
- **How to resolve**: Verify whether skipped non-Gmail addresses are already listed under PayPal Users, or uncheck **Gmail Dot Retry** if you do not want Gmail dot variants attempted.

## `UK` or `USA` Developer Invite Hangs in Processing (`>15s` / `>20s`)
- **What happened**: PayPal kept **Invite** spinning for over `15s` or failed to confirm within `20s` while your session remained logged in.
- **What the extension did**:
  1. Logged UI + Network diagnostics in **Logs**, incremented **Failed** (`Skipped`), and removed only the stuck email.
  2. Dismissed the hung modal inside the page (`0` reload loops) and moved immediately to the next email (only performing `1` clean reload if React froze the dialog).
  3. If **`3` emails in a row** skip consecutively, triggered the safety circuit breaker and stopped cleanly.
- **How to resolve**: Check **Logs** for PayPal API/network errors; if the `3`-consecutive-skip safety stop triggered, verify your PayPal connection and click **⏯ Resume**.

## `UK` or `USA` Developer Invite Shows `We’re unable to process this request. Please try again later.` (`HTTP 429`)
- **What happened**: PayPal's Developer invite endpoint (`POST /businessmanage/users/api/v1/developer`) hit a temporary rate limit after sending multiple invites in a short window.
- **What the extension did**:
  1. Logged exact UI + `HTTP 429` diagnostics in **Logs**, closed the stale open dialog cleanly, and started an automatic interruptible cooldown (`75s` -> clean page reload retry `1/2`, then `120s` -> clean page reload retry `2/2`).
  2. Preserved the target email and counters (`0` Skipped added). If both cooldown retries still hit `HTTP 429`, stopped safely with the email preserved.
- **How to resolve**: Let the built-in cooldown finish (or wait `2–3` minutes before clicking **⏯ Resume** if `2/2` retries stopped), and consider setting **Delay (s)** to `15`–`25` seconds for larger batches to avoid PayPal rate limits.

## UK Session Auto-Recovery Stops (`CAPTCHA / security challenge`, `stopped after 2 attempts`, or `No TOTP secret`)
- **What happened**: During **UK** auto-recovery, PayPal presented a CAPTCHA/security challenge, rejected login credentials, requested a 2FA code without a TOTP secret in **UK Creds (Optional)**, or reached the `2`-attempt safety limit.
- **How to resolve**: Sign in manually in Chrome (solving any CAPTCHA or 2FA), open `https://www.paypal.com/businessmanage/users`, and click **⏯ Resume**.

## License Activation or Clipboard Paste Issues
- **`Clipboard access blocked — press Ctrl+V to paste.`**: Click inside **License Key** and paste with `Ctrl+V`.
- **`Invalid or unauthorized license key.` / `Cannot reach license server.`**: Verify your key, check internet access to `https://ivib.cc`, or contact support (`WhatsApp: +880 1795-470603`, `Telegram: @xtrem100`, `Website: https://vib.tools/`).
