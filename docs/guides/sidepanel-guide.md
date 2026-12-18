---
title: Side Panel Guide
description: Detailed reference for every field, button, LIVE STATUS card, and Keep-Alive control in the p2 send Side Panel.
order: 2
draft: false
---

# Side Panel Guide (`sidepanel.html`)

**Overview:** The Chrome Side Panel is the primary workspace for configuring, running, and monitoring **p2 send (`v3.1.0`)**.

**Location:** Click the **p2 send** icon in the Chrome toolbar to open the Side Panel beside your browser tab.

---

## 1. Topbar & License Strip

- **Topbar**: Displays the extension icon, **p2 send**, version **`v3.1.0`**, an active **Country SVG Flag + Code** pill whenever a proxy is enabled (click it to jump directly to **Settings → Proxy**), and a `?` Documentation link button.
- **License Gate (when locked)**: Enter your LicenX key or click **Paste**, then click **Activate License**. See [License Activation](../getting-started/activation.md).
- **Status Strip (when verified)**:
  - **VERIFIED** badge + **IDLE MODE** / **RUNNING** badge.
  - **Verify**: Re-checks license status with `https://ivib.cc`.
  - **Logout**: Releases the server device slot and returns to the License Gate.

---

## 2. Workspace Navigation (`Dashboard | Stats | Logs | Settings`)

- **Dashboard**: Clean batch execution deck (**Account**, **Email List**, live **Active Settings Summary** readout with a one-click **Settings** shortcut, **Open Users Page**, **Start / Resume / Stop**, **LIVE STATUS** cards, and compact **Keep-Alive** status note).
- **Stats**: Shows permanent lifetime statistics (**Attempted**, **Sent**, **Failed**, **Rate %**), current active batch status, per-account totals (`UK`, `USA`, `MX`, `PH`, `AU`, `NZ`, `CA`), and up to `30` recent batch run sessions that remain saved even after completed emails leave **Email List** or a batch finishes (until **Reset Stats** is clicked).
- **Logs**: Shows saved execution history, UI alerts, and PayPal network errors, with a red counter pill showing total `error` + `warn` entries. See [Logs & Root Diagnostics](logs-and-diagnostics.md).
- **Settings**: Organized cleanly into **`General`** | **`Proxy`** sub-tabs sharing one bottom **Save Settings** / **Reset to Safe Defaults** bar across browser restarts, paused queues, and completed batches (**General**: `User ID Prefix`, `Delay (s)`, `Refresh`, `Keep-Alive (1.5m)`, contextual `Auto-Login (UK / USA / NZ / CA)` & `UK / USA`-only `Gmail Dot Retry` controls, `6` bounded **Safety & Retry Limits**; **Proxy**: `Use Proxy`, `WebRTC Leak Guard`, rotation mode, traffic scope, non-blanking universal **`AUTO · HTTP · SOCKS5`** encrypted proxy list incl. `ip:port:user:pass` & `socks5://user:pass@`, `Total / Live / Invalid / Used` analysis chips, protocol/`Bridge` badges, red invalid highlights, **[Test IP] / [Test All] / [Next IP] / [Clear]**, and bottom **Connected Location** card). See [Extension Settings Reference](../settings/extension-settings.md).

---

## 3. Dashboard & Settings Fields

| Control | Purpose | Availability / Location |
| :--- | :--- | :--- |
| **Account** | Selects PayPal country workflow: `Mexico`, `Philippines`, `Australia`, `New Zealand (NZ)`, `Canada (CA)`, `USA`, or `United Kingdom (UK)` | **Dashboard** tab (always visible) |
| **Email List** | One email per line. Invalid lines and duplicate lines are automatically filtered before Start/Resume | **Dashboard** tab (always visible) |
| **Active Settings Summary** | Displays active Prefix/`Auto-Login`, **Delay (s)**, **Refresh**, and **Keep-Alive (1.5m)** state with a **⚙ Settings** button jumping straight to **Settings** | **Dashboard** tab (always visible) |
| **User ID Prefix** | Optional alphanumeric prefix (`<prefix>####`, max `24` chars) for generated User IDs; non-alphanumeric characters are stripped automatically. Leave blank for a random 9-character ID | **Settings** tab (used by `MX`, `PH`, `AU`, `NZ`, `CA`; bypassed on `USA` and `UK`) |
| **Auto-Login (UK / USA / NZ / CA)** | Enables automatic session recovery on logout/timeout while keeping your active country (`UK`, `USA`, `NZ`, or `CA`) intact | **Settings** tab (visible when **Account** = `USA`, `UK`, `New Zealand (NZ)`, or `Canada (CA)`) |
| **Save Login (AES Local)** | Encrypts saved PayPal credentials locally using WebCrypto `AES-GCM` so they hydrate automatically across browser restarts (unchecking purges local vault immediately while keeping active RAM) | **Settings** tab (visible when **Account** = `USA`, `UK`, `New Zealand (NZ)`, or `Canada (CA)`) |
| **PayPal Creds (Optional)** | Optional `email:password` or `email:password:2FA` stored in browser RAM (`chrome.storage.session`) plus optional AES-GCM encrypted local vault, with **Clear** button erasing both | **Settings** tab (visible when **Account** = `USA`, `UK`, `New Zealand (NZ)`, or `Canada (CA)`) |
| **Gmail Dot Retry** | Retries dot-inserted `@gmail.com` / `@googlemail.com` variants when PayPal reports `Duplicate Email` (count configured in **Gmail Dot Retries**, default `3`) | **Settings** tab (visible when **Account** = `USA` or `UK` only) |
| **Delay (s)** | Seconds to wait after each user (`0`–`120`, default `3`). Configured in **Settings** and displayed in Dashboard's **Active Settings Summary**; on `UK` & `USA`, PayPal's `"Done"` confirmation modal stays visible during this wait | **Settings** tab (saved permanently) |
| **Refresh** | Reloads the PayPal page automatically after every *N* users (`0`–`500`, default `10`; `0` disables auto-refresh) | **Settings** tab (saved permanently) |
| **Safety & Retry Limits** | Six bounded controls in **Settings** (`Circuit Breaker Skips`, `Gmail Dot Retries`, `Throttle Re-Logins`, `429 Cooldown Retries`, `Stuck Spinner Wait`, `Manual Recovery Timeout`) plus **Save Settings** & **Reset to Safe Defaults** | **Settings** tab (saved permanently) |
| **Network & Proxy & Connected Location** | Dedicated **Proxy** sub-tab: **Use Proxy**, **WebRTC Leak Guard**, **Rotation Mode** (`Sticky` / `Switch on Relogin` / `Switch on Refresh`), **Traffic Scope** (`PayPal Only` / `All Web`), live **`Total / Live / Invalid / Used`** chips, visible non-blanking `AES-GCM` encrypted **Proxy List** (`AUTO · HTTP · SOCKS5` supporting bare `ip:port:user:pass`, `http://`, `https://`, `socks4://`, & `socks5://user:pass@` via launcher bridge), clickable per-line health list (protocol/`Bridge` badges + red invalid highlights), **[Test IP]** / **[Test All]** / **[Next IP]** / **[Clear]** controls, auto-connect/failover on **Save Settings**, and bottom **Connected Location** Geo card | **Settings → Proxy** sub-tab (saved cleanly) |

---

## 4. Action Buttons

| Button | Behavior |
| :--- | :--- |
| **Open Users Page** | Navigates the active Chrome tab to `https://www.paypal.com/businessmanage/users` |
| **▶ Start** | Verifies your license, validates **Email List**, saves progress, auto-opens `https://www.paypal.com/businessmanage/users/` if the active tab is elsewhere, and begins processing from the top of the list |
| **⏯ Resume** | Enabled whenever unsent emails remain in storage; auto-opens `https://www.paypal.com/businessmanage/users/` if needed, applies paused control/list edits, and continues cleanly while preserving your existing `Sent` and `Failed` counts |
| **■ Stop** | Stops automation safely, saves remaining emails and progress, and switches the badge back to **IDLE MODE** |

---

## 5. `LIVE STATUS`, Status Box & `Keep-Alive (1.5m)`

- **LIVE STATUS**: Displays live **Total**, **Sent**, **Failed**, and **Remaining** cards, overall completion `%`, and a split green/red progress bar. When a batch finishes, the final summary stays visible until you edit **Email List** or start a new run.
- **Status Box**: Shows the current live step, validation message, or error summary.
- **Keep-Alive (1.5m)**: Checked by default (toggleable inside the **Settings** tab and status shown on **Dashboard**). Every `1.5` minutes when automation is idle, refreshes an open PayPal tab if no modal is open, you are not on a login page, and no input field is focused.
