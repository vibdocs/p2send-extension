---
title: Side Panel Guide
description: Detailed reference for every field, button, LIVE STATUS card, and Keep-Alive control in the p2 send Side Panel.
order: 2
draft: false
---

# Side Panel Guide (`sidepanel.html`)

**Overview:** The Chrome Side Panel is the primary workspace for configuring, running, and monitoring **p2 send (`v3.0.2`)**.

**Location:** Click the **p2 send** icon in the Chrome toolbar to open the Side Panel beside your browser tab.

---

## 1. Topbar & License Strip

- **Topbar**: Displays the extension icon, **p2 send**, and version **`v3.0.2`**.
- **License Gate (when locked)**: Enter your LicenX key or click **Paste**, then click **Activate License**. See [License Activation](../getting-started/activation.md).
- **Status Strip (when verified)**:
  - **VERIFIED** badge + **IDLE MODE** / **RUNNING** badge.
  - **Verify**: Re-checks license status with `https://ivib.cc`.
  - **Logout**: Releases the server device slot and returns to the License Gate.

---

## 2. Workspace Navigation (`Dashboard | Logs`)

- **Dashboard**: Shows all automation controls, **LIVE STATUS** cards, and **Keep-Alive (1.5m)**.
- **Logs**: Shows saved execution history, UI alerts, and PayPal network errors, with a red counter pill showing total `error` + `warn` entries. See [Logs & Root Diagnostics](logs-and-diagnostics.md).

---

## 3. Control Deck Fields

| Control | Purpose | Availability |
| :--- | :--- | :--- |
| **Account** | Selects PayPal country workflow: `Mexico`, `Philippines`, `Australia`, `USA`, or `United Kingdom (UK)` | Always visible |
| **User ID Prefix** | Optional alphanumeric prefix (`<prefix>####`) for generated User IDs; non-alphanumeric characters are stripped automatically. Leave blank for a random 9-character ID | Used by `MX`, `PH`, `AU`; bypassed on `USA` and `UK` |
| **Auto-Login (UK)** | Enables automatic UK session recovery on logout/timeout | Visible only when **Account** = `United Kingdom (UK)` |
| **UK Creds (Optional)** | Optional `email:password` or `email:password:2FA` stored in browser RAM (`chrome.storage.session`) for Tier 2 UK re-login, plus **Clear** button | Visible only when **Account** = `United Kingdom (UK)` |
| **Gmail Dot Retry** | Retries up to `3` dot-inserted `@gmail.com` / `@googlemail.com` variants when PayPal reports `Duplicate Email` | Visible when **Account** = `USA` or `United Kingdom (UK)` |
| **Email List** | One email per line. Invalid lines and duplicate lines are automatically filtered before Start/Resume | Always visible |
| **Delay (s)** | Seconds to wait after each user (`0`–`120`, default `3`). On `UK` & `USA`, PayPal's `"Done"` confirmation modal stays visible during this wait | Always visible |
| **Refresh** | Reloads the PayPal page automatically after every *N* users (`0`–`500`, default `10`; `0` disables auto-refresh) | Always visible |

---

## 4. Action Buttons

| Button | Behavior |
| :--- | :--- |
| **Open Users Page** | Navigates the active Chrome tab to `https://www.paypal.com/businessmanage/users` |
| **▶ Start** | Verifies your license, validates **Email List**, saves progress, and begins processing from the top of the list |
| **⏯ Resume** | Enabled whenever unsent emails remain in storage; continues from the remaining queue while preserving your `Total` and `Failed` counts (and applying any paused edits to **Account**, **User ID Prefix**, **Delay (s)**, **Refresh**, or **Email List**) |
| **■ Stop** | Stops automation safely, saves remaining emails and progress, and switches the badge back to **IDLE MODE** |

---

## 5. `LIVE STATUS`, Status Box & `Keep-Alive (1.5m)`

- **LIVE STATUS**: Displays live **Total**, **Sent**, **Failed**, and **Remaining** cards, overall completion `%`, and a split green/red progress bar. When a batch finishes, the final summary stays visible until you edit **Email List** or start a new run.
- **Status Box**: Shows the current live step, validation message, or error summary.
- **Keep-Alive (1.5m)**: Checked by default. Every `1.5` minutes when automation is idle, refreshes an open PayPal tab if no modal is open, you are not on a login page, and no input field is focused.
