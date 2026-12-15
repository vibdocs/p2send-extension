---
title: p2 send — User Documentation
description: End-user guide for the p2 send Chrome extension, covering installation, LicenX activation, PayPal Business user automation, live logs, and troubleshooting.
order: 1
---

# p2 send — User Documentation (`v3.0.1`)

**p2 send** is a Chrome browser extension (`Manifest V3`) that automates adding users and sending Developer API invitations inside **PayPal Business Manage Users** (`https://www.paypal.com/businessmanage/users`).

---

## Quick Navigation

| Section | What You Will Find | Start Here |
| :--- | :--- | :--- |
| **Getting Started** | Browser requirements, installation, first-time setup, and license activation | [Getting Started](getting-started/index.md) |
| **User Guides** | Side Panel layout, `LIVE STATUS` cards, `Logs` & root diagnostics, and UK Session Recovery | [User Guides](guides/index.md) |
| **Workflows** | Step-by-step guides for `MX / PH / AU`, `USA / UK` Developer invites, and `Resume` | [Workflows](workflows/index.md) |
| **Settings** | Every toggle, timer, prefix, and storage behavior explained | [Settings](settings/index.md) |
| **Help & Support** | Verified error messages, troubleshooting, FAQ, and known limitations | [Help & Troubleshooting](help/index.md) |

---

## Supported PayPal Account Modes

| Account Option | Workflow Type | Key Features |
| :--- | :--- | :--- |
| **Mexico** | Standard **Add a user** wizard | Country mismatch guard, auto-filled MX profile/address/state, optional `User ID Prefix`, Step 5 **Developer options** (`Access APIs and developer support site`) |
| **Philippines** | Standard **Add a user** wizard | Country mismatch guard, auto-filled PH profile/address/state, optional `User ID Prefix`, Step 5 **Developer options** (`Access APIs and developer support site`) |
| **Australia** | Standard **Add a user** wizard | Country mismatch guard, auto-filled AU profile/address/state, optional `User ID Prefix`, Step 5 **Developer options** (`Access APIs and developer support site`) |
| **USA** | **Developer** invite modal | Direct developer invite, `Gmail Dot Retry` (up to `3` variants), `15s`/`20s` stuck-invite auto-skip, `3`-skip safety stop, `Delay (s)` `"Done"` popup hold |
| **United Kingdom (UK)** | **Developer** invite modal | Direct developer invite, `Gmail Dot Retry`, `15s`/`20s` stuck-invite auto-skip, `3`-skip safety stop, `Delay (s)` `"Done"` popup hold, **Auto-Login (UK)** session recovery |

---

## Key Capabilities at a Glance

- **Chrome Side Panel Workspace**: Stays open beside your PayPal tab with a clean Light Theme and compact controls.
- **Live Telemetry (`LIVE STATUS`)**: Real-time **Total**, **Sent**, **Failed**, and **Remaining** cards with a split progress bar.
- **Persistent Logs & Root Diagnostics**: Dedicated **Logs** tab recording up to `300` entries with exact PayPal UI alerts and background network errors, plus **Copy All Logs** and **Clear Logs**.
- **Session Protection**: Built-in **Keep-Alive (1.5m)** refreshes idle PayPal tabs safely, and **Auto-Login (UK)** recovers interrupted UK sessions.
- **License Gate**: Protected by **LicenX** activation with one-click clipboard **Paste**, **Verify**, and **Logout**.
