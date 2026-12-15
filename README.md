<div align="center">

<img src=".vibtools/logo.png" alt="p2 send logo" width="84" height="84" />

# p2 send

**Automated PayPal Business User & Developer Invite Workspace for Chrome**

[![Version](https://img.shields.io/badge/release-v3.0.1-2563EB?style=for-the-badge)](https://docs.vib.tools/p2-send)
[![Platform](https://img.shields.io/badge/platform-Chrome%20MV3%20Side%20Panel-0F172A?style=for-the-badge)](https://docs.vib.tools/p2-send/getting-started/system-requirements/)
[![Live Docs](https://img.shields.io/badge/docs-docs.vib.tools%2Fp2--send-16A34A?style=for-the-badge)](https://docs.vib.tools/p2-send)
[![License](https://img.shields.io/badge/license-Commercial%20(LicenX)-D97706?style=for-the-badge)](https://vib.tools/)

</div>

---

> **Notice:** This repository contains **public end-user documentation only** for **p2 send (`v3.0.1`)**, synchronized for the [Vib Tools Documentation Hub](https://docs.vib.tools/p2-send). Application source code is private.

---

## 3-Second Visual Blueprint

```text
+-----------------------------------------------------------------------+
|  Chrome Browser (PayPal Business)   |  p2 send v3.0.1 (Side Panel)    |
|  paypal.com/businessmanage/users    |  [ Dashboard ]  [ Logs (0) ]    |
|-------------------------------------|---------------------------------|
|                                     |  VERIFIED  |  IDLE / RUNNING    |
|   [ Add User ]                      |  Account: Mexico / PH / AU /    |
|                                     |           USA / United Kingdom  |
|   +-----------------------------+   |  User ID Prefix (MX/PH/AU)      |
|   | Invite your developer /     |   |  UK Recovery / Gmail Dot Retry  |
|   | Add a user Wizard           |   |  Email List (1 email per line)  |
|   |                             |   |  Delay (s) [3] | Refresh [10]   |
|   | [ Email ] -> [ Permissions ]|   |  [ ▶ Start ] [ ⏯ Resume ] [ ■ ] |
|   | [ Done Confirmation Hold ]  |   |---------------------------------|
|   +-----------------------------+   |  LIVE STATUS:                   |
|                                     |  [Total] [Sent] [Failed] [Rem]  |
|                                     |  Keep-Alive (1.5m)  [Active]    |
+-----------------------------------------------------------------------+
```

---

## Value Proposition

| Capability | What It Does | Why It Matters |
| :--- | :--- | :--- |
| **5-Country PayPal Support** | Automates **Mexico**, **Philippines**, **Australia** (`Add a user` + Developer API permissions) and **USA / UK** (`Invite your developer`) | Eliminates repetitive manual form entry across multiple PayPal regions |
| **Built-In Validation & Safety Gates** | Enforces Country Mismatch checks, field validation checks, `3`-skip circuit breaker, and manual CAPTCHA stops | Prevents wrong-country submissions and protects queues during outages |
| **Gmail Dot Retry (`USA` & `UK`)** | Automatically tries up to `3` dot-inserted Gmail variants on `Duplicate Email` inside the open modal | Recovers duplicate rejections without reloading or mutating non-Gmail domains |
| **Delay `"Done"` Modal Hold** | Keeps PayPal's `"We've emailed an invitation to your developer"` confirmation open across `Delay (s)` | Lets operators visually confirm every sent invite without rushing |
| **Persistent Logs & Root Diagnostics** | Records up to `300` entries with exact PayPal **UI Errors** and **Network Errors** plus **Copy All Logs** | Makes troubleshooting fast even after closing the Side Panel |
| **UK Session Auto-Recovery** | Resumes interrupted UK sessions manually (Tier 1) or via RAM-only `email:password:2FA` (Tier 2) | Keeps long UK batches running smoothly without storing passwords on disk |

---

## Documentation Hub

<details>
<summary><strong>Getting Started</strong> — Requirements, Chrome setup, LicenX activation & onboarding</summary>

- [Getting Started Overview](docs/getting-started/index.md)
- [System Requirements](docs/getting-started/system-requirements.md)
- [Installation](docs/getting-started/installation.md)
- [License Activation](docs/getting-started/activation.md)
- [First-Time Setup](docs/getting-started/first-time-setup.md)

</details>

<details>
<summary><strong>User Guides</strong> — Side Panel controls, LIVE STATUS, Logs & UK Recovery</summary>

- [User Guides Overview](docs/guides/index.md)
- [Interface Overview](docs/guides/interface-overview.md)
- [Side Panel Guide](docs/guides/sidepanel-guide.md)
- [Logs & Root Diagnostics](docs/guides/logs-and-diagnostics.md)
- [UK Session Recovery](docs/guides/uk-session-recovery.md)
- [Popup View Guide](docs/guides/popup-guide.md)

</details>

<details>
<summary><strong>Operational Workflows</strong> — MX/PH/AU, USA/UK Developer invites & Resume</summary>

- [Workflows Overview](docs/workflows/index.md)
- [Standard Country Invites (MX, PH, AU)](docs/workflows/standard-country-invites.md)
- [Developer Invites (USA & UK)](docs/workflows/developer-invites.md)
- [Pause, Resume & Auto-Refresh](docs/workflows/resume-and-retry.md)

</details>

<details>
<summary><strong>Settings & Help</strong> — Configuration table, Troubleshooting, FAQ & Limitations</summary>

- [Settings Overview](docs/settings/index.md)
- [Extension Settings Reference](docs/settings/extension-settings.md)
- [Help & Support Overview](docs/help/index.md)
- [Troubleshooting](docs/help/troubleshooting.md)
- [Frequently Asked Questions (FAQ)](docs/help/faq.md)
- [Known Limitations](docs/help/limitations.md)

</details>

---

## Core Automation Flow

```mermaid
flowchart TD
    A["Activate LicenX Key in Side Panel"] --> B["Open PayPal Manage Users Page"]
    B --> C["Select Account Country & Paste Email List"]
    C --> D{"Account Mode"}
    D -->|"MX / PH / AU"| E["Country Guard -> User Info -> Continue -> Developer Options -> Next"]
    D -->|"USA / UK"| F["Developer Invite -> Gmail Dot Retry / Stuck Skip -> Delay Done Hold"]
    E --> G["LIVE STATUS + Persistent Logs (UI & Network Diagnostics)"]
    F --> G
```

---

## Technical Specifications

| Specification | Details |
| :--- | :--- |
| **Product Version** | `v3.0.1` |
| **Platform** | Desktop Google Chrome / Chromium (`Manifest V3`, Chrome Side Panel API) |
| **Supported Regions** | Mexico (`MX`), Philippines (`PH`), Australia (`AU`), `USA`, United Kingdom (`UK`) |
| **Storage & Privacy** | Queue/settings in `chrome.storage.local`; optional UK recovery creds in volatile RAM (`chrome.storage.session`) |
| **Licensing** | Commercial (**LicenX**) — [https://vib.tools/](https://vib.tools/) |
| **Live Documentation** | [https://docs.vib.tools/p2-send](https://docs.vib.tools/p2-send) |
