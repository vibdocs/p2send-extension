---
title: Extension Settings Reference
description: Complete table of p2 send settings, default values, valid ranges, and local vs RAM-only storage behavior.
order: 1
draft: false
---

# Extension Settings Reference

All settings are configured directly in the **p2 send** Side Panel (`Dashboard`).

---

## Configuration Reference

| Setting | Default | Valid Values / Format | Where Stored | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Account** | `Mexico` | `Mexico`, `Philippines`, `Australia`, `USA`, `United Kingdom (UK)` | `chrome.storage.local` (active job) | Selects the country workflow and shows/hides **UK Recovery** and **Gmail Dot Retry** panels |
| **User ID Prefix** | Empty (`""`) | Letters & numbers (`a-z`, `A-Z`, `0-9`); non-alphanumeric chars stripped | `chrome.storage.local` (active job) | Prepends `<prefix>` + 4 random digits for `MX`/`PH`/`AU` User IDs; bypassed on `USA`/`UK` |
| **Auto-Login (UK / USA)** | Checked (`true`) | Checkbox (`ON` / `OFF`) | `chrome.storage.local.ukAutoRecovery` | Enables automatic session recovery & auto-resume on timeout/logout (`UK` & `USA`) |
| **Save Login (AES Local)** | Checked (`true`) | Checkbox (`ON` / `OFF`) | `chrome.storage.local.ukSaveCredsLocal` + `ukSavedCredsEnc` (`AES-GCM`) | Persists PayPal credentials across browser restarts in WebCrypto `AES-GCM` encrypted form (no plaintext passwords on disk) |
| **PayPal Creds (Optional)** | Empty (`""`) | `email:password` or `email:password:2FA` (Base32 TOTP) | `chrome.storage.session.ukSessionCreds` (RAM) + optional `ukSavedCredsEnc` (`AES-GCM`) | Optional Tier 2 auto-login credentials; erased from both RAM & local vault when **Clear** is clicked |
| **Gmail Dot Retry** | Checked (`true`) | Checkbox (`ON` / `OFF`) | `chrome.storage.local.gmailDotRetry` | Retries up to `3` Gmail dot-inserted variants on `Duplicate Email` (`UK` & `USA` only) |
| **Delay (s)** | `3` | Integer `0`–`120` seconds | `chrome.storage.local.jobDelayMs` | Wait time after each invite; holds `"Done"` popup open during wait on `UK`/`USA` |
| **Refresh** | `10` | Integer `0`–`500` users (`0` = disabled) | `chrome.storage.local.jobRefreshEvery` | Automatically reloads PayPal (`bypassCache: true`) and resumes after every *N* users (with slow-load retry & `0` preserved across reloads) |
| **Keep-Alive (1.5m)** | Checked (`true`) | Checkbox (`ON` / `OFF`) | `chrome.storage.local.idleKeepAlive` | Refreshes idle PayPal tabs every `1.5` minutes when no visible modal, login/public home page, or input focus is active; automatically clicks PayPal's `"Need more time?"` **Stay Logged In** prompt (`15s` guard + Keep-Alive pre-check); displays `Paused • Auto-Resume`, `Paused • Run Guard`, or `Paused • Manual Login` while automation recovery/run guard is active (preventing idle reloads from interrupting an active run lease, while automatically rescuing up to `2` unexpected PayPal reloads in-session) |

---

## Data Persistence & Privacy Summary

- **Saved Across Browser Restarts (`chrome.storage.local`)**: LicenX session state, `Keep-Alive (1.5m)` toggle, `Auto-Login (UK / USA)` toggle, `Save Login (AES Local)` toggle, optional `AES-GCM` encrypted `ukSavedCredsEnc`, `Gmail Dot Retry` toggle, active/paused batch queue (`jobEmails`, `jobOriginalTotal`, `jobSentCount`, `jobBatchId`, `jobSkippedCount`, `Delay (s)`, `Refresh`, `Account`, `User ID Prefix`), permanent cumulative statistics (`jobStats` with up to `30` batch sessions until **Reset Stats**), and persistent **Logs** (`jobLogs`, max `300` entries until **Clear Logs**).
- **RAM Session (`chrome.storage.session`)**: Active `ukSessionCreds` (hydrated from `ukSavedCredsEnc` when **Save Login (AES Local)** is enabled, or strictly RAM-only when disabled) — cleared immediately on **Clear**.
