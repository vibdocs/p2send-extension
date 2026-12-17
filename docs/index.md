---
title: p2 send — User Documentation
description: End-user guide for the p2 send Chrome extension, covering installation, LicenX activation, PayPal Business user automation, live logs, and troubleshooting.
order: 1
---

# p2 send — User Documentation (`v3.0.9`)

**p2 send** is a Chrome browser extension (`Manifest V3`) that automates adding users and sending Developer API invitations inside **PayPal Business Manage Users** (`https://www.paypal.com/businessmanage/users/`).

---

## Quick Navigation

| Section | What You Will Find | Start Here |
| :--- | :--- | :--- |
| **Getting Started** | Browser requirements, Windows CLI & manual installation, first-time setup, and license activation | [Getting Started](getting-started/index.md) |
| **User Guides** | Side Panel (`Dashboard \| Stats \| Logs \| Settings`), `LIVE STATUS` cards, permanent statistics, `Logs` & root diagnostics, and `UK / USA / NZ / CA` Auto-Login Session Recovery | [User Guides](guides/index.md) |
| **Workflows** | Step-by-step guides for `MX / PH / AU / NZ / CA`, `USA / UK` Developer invites, and `Resume` | [Workflows](workflows/index.md) |
| **Settings** | Every toggle, timer, prefix, and storage behavior explained | [Settings](settings/index.md) |
| **Help & Support** | Verified error messages, troubleshooting, FAQ, and known limitations | [Help & Troubleshooting](help/index.md) |

---

## Supported PayPal Account Modes

| Account Option | Workflow Type | Key Features |
| :--- | :--- | :--- |
| **Mexico** | Standard **Add a user** wizard | Country mismatch guard, auto-filled MX profile/address/state, optional `User ID Prefix`, Step 5 **Developer options** (`Access APIs and developer support site`) |
| **Philippines** | Standard **Add a user** wizard | Country mismatch guard, auto-filled PH profile/address/state, optional `User ID Prefix`, Step 5 **Developer options** (`Access APIs and developer support site`) |
| **Australia** | Standard **Add a user** wizard | Country mismatch guard, auto-filled AU profile/address/state, optional `User ID Prefix`, Step 5 **Developer options** (`Access APIs and developer support site`) + AU confirmation |
| **New Zealand (NZ)** | Standard **Add a user** wizard | Country mismatch guard, auto-filled NZ profile/4-digit postcode/region, optional `User ID Prefix`, Step 5 **Developer options**, **Auto-Login (UK / USA / NZ / CA)** + **Save Login (AES Local)** session recovery |
| **Canada (CA)** | Standard **Add a user** wizard | Country mismatch guard, province-matched CA address/postal code (`ON`/`AB`/`BC`), optional `User ID Prefix`, Step 5 **Developer options**, **Auto-Login (UK / USA / NZ / CA)** + **Save Login (AES Local)** session recovery |
| **USA** | **Developer** invite modal | Direct developer invite, `Gmail Dot Retry` (default `3` variants, configurable `0–5`), stuck-invite retry/auto-skip (`15s`/`20s` default, configurable `10–30s`), `Circuit Breaker` safety stop (default `3`, configurable `1–10`), `Delay (s)` `"Done"` popup hold, **Auto-Login (UK / USA / NZ / CA)** + **Save Login (AES Local)** session recovery |
| **United Kingdom (UK)** | **Developer** invite modal | Direct developer invite, `Gmail Dot Retry` (configurable `0–5`), stuck-invite retry/auto-skip (`15s`/`20s` default, configurable `10–30s`), `Circuit Breaker` safety stop (default `3`, configurable `1–10`), `Delay (s)` `"Done"` popup hold, **Auto-Login (UK / USA / NZ / CA)** + **Save Login (AES Local)** session recovery |

---

## Key Capabilities at a Glance

- **Chrome Side Panel Workspace**: Stays open beside your PayPal tab with a clean Light Theme, **Dashboard | Stats | Logs | Settings** navigation, persistent cross-session preferences (`userSettings`), configurable **Safety & Retry Limits**, and automatic Manage Users navigation whenever **▶ Start** or **⏯ Resume** is clicked from another tab.
- **Live Telemetry (`LIVE STATUS`) & Permanent `Stats` Tab**: Real-time **Total**, **Sent**, **Failed**, and **Remaining** cards preserving `Sent` progress across **Resume** / **Auto-Refresh**, plus permanent **Stats** KPIs (`Attempted`, `Sent`, `Failed`, `Rate %`), per-account totals, and recent batch history (`<= 30` runs).
- **Persistent Logs & Root Diagnostics**: Dedicated **Logs** tab recording up to `300` entries with exact PayPal UI alerts and background network errors, plus **Copy All Logs** and **Clear Logs**.
- **Session & Run Protection**: Built-in **Keep-Alive (1.5m)** refreshes idle PayPal tabs safely, auto-clicks `"Need more time?"` **Stay Logged In** prompts, shields active queues under **Active-Run Lease** (`Paused • Run Guard` + `<= 2` unexpected reload self-rescue), and **Auto-Login (UK / USA / NZ / CA)** recovers interrupted or throttled sessions cleanly while preserving your active country mode.
- **License Gate**: Protected by **LicenX** activation with one-click clipboard **Paste**, **Verify**, and **Logout**.
