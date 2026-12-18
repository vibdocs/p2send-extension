---
title: System Requirements
description: Supported desktop Chrome browser, operating systems, internet, PayPal account, and license prerequisites for p2 send.
order: 1
draft: false
---

# System Requirements

Before installing and running **p2 send (`v3.1.1`)**, verify that your environment meets these requirements:

| Requirement | Details |
| :--- | :--- |
| **Browser** | Desktop **Google Chrome** (or a Chromium-based browser that supports **Manifest V3** and the **Chrome Side Panel** API) |
| **Operating System** | **Windows 10 / Windows 11 (64-bit) with PowerShell 5.1+** for the one-command CLI installer (`irm "https://get.vib.tools/p2-send" \| iex`); Windows, macOS, or Linux desktop for manual unpacked Chrome installs |
| **Internet Access** | Required to reach **PayPal** (`15` regional PayPal domains including `paypal.com`, `paypal.co.uk`, `paypal.co.nz`, `paypal.com.au`, `paypal.com.mx`, `paypal.com.ph`, `paypal.ca`, `auth.paypal.com`), **LicenX** (`https://ivib.cc`), and `https://get.vib.tools` / `https://dl.vib.tools` (CLI installer) |
| **PayPal Account** | A logged-in **PayPal Business** account with access to **Manage Users** (`https://www.paypal.com/businessmanage/users`) for one of the supported regions: **Mexico**, **Philippines**, **Australia**, **New Zealand (NZ)**, **Canada (CA)**, **USA**, or **United Kingdom (UK)** |
| **License Key** | An active **LicenX** license key (required to unlock the Side Panel controls) |
| **Proxy Bridge (Optional)** | **Windows Launcher (`launcher.exe`)** included with `irm "https://get.vib.tools/p2-send" \| iex` provides an automatic RAM-only loopback bridge supporting `AUTO` (`HTTP` / `HTTPS` / `SOCKS5 user:pass` / `SOCKS4`); direct unpacked installs support `HTTP`/`HTTPS` auth and IP-whitelisted `SOCKS5`/`SOCKS4` |
| **Windows Launcher Protection** | Isolated `%LOCALAPPDATA%\VibTools\p2-send` profile enforces `"developer_mode": false`, non-blocking `200ms` DevTools/`view-source:`/`chrome://extensions` blocking (`127.0.0.1` CDP), and in `LauncherOnly` vault mode decrypts runtime files strictly into a locked hidden `.rt` cache wiped on Chrome exit (`0` changes to your regular Chrome `User Data` profile) |

> [!NOTE]
> Mobile browsers do not support this desktop Chrome Side Panel extension.
