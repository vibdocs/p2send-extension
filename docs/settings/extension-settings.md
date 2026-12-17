---
title: Extension Settings Reference
description: Complete table of p2 send settings, default values, valid ranges, and local vs RAM-only storage behavior.
order: 1
draft: false
---

# Extension Settings Reference

All settings are configured in the **p2 send** Side Panel (**Settings** tab, with **Account** also selectable on **Dashboard** and live active settings shown in the **Active Settings Summary** bar). Click **Save Settings** (or press **Enter**) to commit and verify changes immediately — pending edits also flush automatically if you return to **Dashboard** or switch tabs, staying preserved across paused queues, completed batches (`done`), and browser restarts.

---

## Configuration Reference

| Setting | Default | Valid Values / Format | Where Stored | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Account** | `Mexico` | `Mexico`, `Philippines`, `Australia`, `USA`, `United Kingdom (UK)` | `chrome.storage.local.userSettings` (+ active `jobAccountType`) | Selects the country workflow (`Dashboard`) and shows/hides **UK Recovery** and **Gmail Dot Retry** panels inside **Settings** |
| **User ID Prefix** | Empty (`""`) | Letters & numbers (`a-z`, `A-Z`, `0-9`); max `24` chars, non-alphanumeric stripped | `chrome.storage.local.userSettings` (+ active `jobUserIdPrefix`) | Prepends `<prefix>` + 4 random digits for `MX`/`PH`/`AU` User IDs; bypassed on `USA`/`UK` |
| **Auto-Login (UK / USA)** | Checked (`true`) | Checkbox (`ON` / `OFF`) | `chrome.storage.local.userSettings` + `ukAutoRecovery` | Enables automatic session recovery & auto-resume on timeout/logout (`UK` & `USA`) |
| **Save Login (AES Local)** | Checked (`true`) | Checkbox (`ON` / `OFF`) | `chrome.storage.local.ukSaveCredsLocal` + `ukSavedCredsEnc` (`AES-GCM`) | Persists PayPal credentials across browser restarts in WebCrypto `AES-GCM` encrypted form (no plaintext passwords on disk) |
| **PayPal Creds (Optional)** | Empty (`""`) | `email:password` or `email:password:2FA` (Base32 TOTP) | `chrome.storage.session.ukSessionCreds` (RAM) + optional `ukSavedCredsEnc` (`AES-GCM`) | Optional Tier 2 auto-login credentials; erased from both RAM & local vault when **Clear** is clicked |
| **Gmail Dot Retry** | Checked (`true`) | Checkbox (`ON` / `OFF`) | `chrome.storage.local.userSettings` + `gmailDotRetry` | Retries duplicate `@gmail.com` / `@googlemail.com` addresses up to **Gmail Dot Retries** variants (`UK` & `USA` only) |
| **Delay (s)** | `3` | Integer `0`–`120` seconds | `chrome.storage.local.userSettings` (+ active `jobDelayMs`) | Wait time after each invite; holds `"Done"` popup open during wait on `UK`/`USA` |
| **Refresh** | `10` | Integer `0`–`500` users (`0` = disabled) | `chrome.storage.local.userSettings` (+ active `jobRefreshEvery`) | Automatically reloads PayPal (`bypassCache: true`) and resumes after every *N* users (with slow-load retry & `0` preserved across reloads) |
| **Keep-Alive (1.5m)** | Checked (`true`) | Checkbox (`ON` / `OFF`) | `chrome.storage.local.userSettings` + `idleKeepAlive` | Refreshes idle PayPal tabs every `1.5` minutes when no visible modal, login/public home page, or input focus is active; automatically clicks PayPal's `"Need more time?"` **Stay Logged In** prompt (`15s` guard + Keep-Alive pre-check); displays `Paused • Auto-Resume`, `Paused • Run Guard`, or `Paused • Manual Login` while automation recovery/run guard is active (preventing idle reloads from interrupting an active run lease, while automatically rescuing up to `2` unexpected PayPal reloads in-session) |
| **Circuit Breaker Skips** | `3` | Integer `1`–`10` skips | `chrome.storage.local.userSettings` | Stops automation safely after *N* consecutive skipped/stuck emails on `UK`/`USA` (`Safety & Retry Limits` in **Settings**) |
| **Gmail Dot Retries** | `3` | Integer `0`–`5` variants (`0` = disabled) | `chrome.storage.local.userSettings` | Maximum dot-inserted `@gmail.com` / `@googlemail.com` variants attempted per `Duplicate Email` alert (`UK`/`USA`) |
| **Throttle Re-Logins** | `3` | Integer `0`–`5` cycles (`0` = disabled) | `chrome.storage.local.userSettings` | Maximum `/signout -> /signin` session reset cycles per batch on persistent `>Stuck Spinner` / `429` throttling when **Auto-Login** is ON |
| **429 Cooldown Retries** | `2` | Integer `1`–`4` retries | `chrome.storage.local.userSettings` | Maximum interruptible cooldown + clean reload attempts (`75s` / `120s`) on `HTTP 429` when Auto-Login is OFF or exhausted |
| **Stuck Spinner Wait (s)** | `15` | Integer `10`–`30` seconds (`Outcome timeout >= Spinner + 5s`) | `chrome.storage.local.userSettings` | Seconds an active `Invite` spinner or pending API request may wait before triggering stuck/throttle recovery (`Outcome timeout` auto-scales to at least `Spinner + 5s`, minimum `15s`) |
| **Manual Recovery Timeout (m)** | `15` | Integer `5`–`30` minutes | `chrome.storage.local.userSettings` | Maximum minutes an armed manual login / 2FA / CAPTCHA pause (`awaiting_manual_signin`) stays valid before auto-disarm |
| **Use Proxy** | Unchecked (`false`) | Checkbox (`ON` / `OFF`) | `chrome.storage.local.proxyConfig` | Routes PayPal automation traffic inside the isolated profile through the active proxy (`OFF` = direct connection) |
| **WebRTC Leak Guard** | Checked (`true`) | Checkbox (`ON` / `OFF`) | `chrome.storage.local.proxyConfig` + `chrome.privacy` | Enforces `disable_non_proxied_udp` while proxy is enabled and restores default WebRTC policy when proxy is turned off |
| **Rotation Mode** | `Sticky (Manual)` | `Sticky (Manual)`, `Switch on Relogin`, `Switch on Refresh` | `chrome.storage.local.proxyConfig` | Selects manual switching (`Next IP` / `3m` cooldown failover on proxy/`407` error), automatic rotation before `/signout -> /signin` throttle recovery, or rotation on `Refresh` reloads |
| **Traffic Scope** | `PayPal Only (Safe)` | `PayPal Only (Safe)`, `All Web Traffic` | `chrome.storage.local.proxyConfig` | `PayPal Only` routes PayPal + IP-check hosts fail-closed through the proxy while keeping unrelated sites direct; `localhost`/`127.0.0.1`/LAN/`ivib.cc`/`vib.tools` always bypass `DIRECT` |
| **Proxy List (1 per line)** | Empty (`""`) | Max `200` lines: `ip:port`, `http://...`, `https://...`, `scheme://user:pass@ip:port`, `ip:port:user:pass`, IP-whitelisted `socks5://ip:port` / `socks4://ip:port`, `[ipv6]:port` | `chrome.storage.local.proxyVaultEnc` (`AES-256-GCM`) | Encrypted at rest (`AES-GCM`) inside `chrome.storage.local`, yet kept visible and editable inside **Settings → Proxy** across saves and restarts; pairs with live `Total / Live / Invalid / Used` analysis counters, red per-line invalid diagnostics, **[Test IP]**, **[Test All]**, **[Next IP]**, clickable row activation, and `RUNNING`-locked **[Clear]** (erasing the list and clicking **Save Settings** also clears it cleanly) |
| **Save Settings** | Primary button (`Submit`) | Enabled anytime on **General** & **Proxy** sub-tabs | `chrome.storage.local.userSettings` + mirrored toggles + paused `job*` keys + optional `proxyControl` | Validates and commits all **Settings** atomically (automatically switching to whichever sub-tab has an invalid field), updates **Active Settings Summary**, and when **Use Proxy** is enabled automatically connects, probes exit Geo/IP, fails over off broken entries, and updates the topbar SVG Country Flag + bottom **Connected Location** card |
| **Reset to Safe Defaults** | Action button | Disabled while `RUNNING` | `chrome.storage.local.userSettings` + `proxyConfig` | Restores all `userSettings` defaults, sets **Use Proxy** to `OFF`, and hides the topbar country badge without deleting saved **AES Vault** credentials, saved encrypted **Proxy List**, **Stats** (`jobStats`), or **Logs** (`jobLogs`) |

---

## Data Persistence & Privacy Summary

- **Saved Across Browser Restarts & Finished Batches (`chrome.storage.local`)**: LicenX session state, persistent **`userSettings`** (`Account`, `User ID Prefix`, `Delay (s)`, `Refresh`, `Keep-Alive (1.5m)`, `Auto-Login (UK / USA)`, `Gmail Dot Retry`, and all `6` bounded **Safety & Retry Limits** — preserved even after batches finish), `Save Login (AES Local)` toggle, optional `AES-GCM` encrypted `ukSavedCredsEnc`, isolated **`proxyConfig`** + masked `proxyRuntimeState` + optional `AES-GCM` encrypted **`proxyVaultEnc`** (never accessible to PayPal page content scripts), active/paused batch queue (`jobEmails`, `jobOriginalTotal`, `jobSentCount`, `jobBatchId`, `jobSkippedCount`, `jobDelayMs`, `jobRefreshEvery`, `jobAccountType`, `jobUserIdPrefix`), permanent cumulative statistics (`jobStats` with up to `30` batch sessions until **Reset Stats**), and persistent **Logs** (`jobLogs`, max `300` entries until **Clear Logs**).
- **RAM Session (`chrome.storage.session`)**: Active `ukSessionCreds` (hydrated from `ukSavedCredsEnc` when **Save Login (AES Local)** is enabled, or strictly RAM-only when disabled) — cleared immediately on **Clear**.
