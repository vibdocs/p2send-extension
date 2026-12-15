---
title: Popup View Guide
description: Comparison between the standalone popup.html view and the default Chrome Side Panel workspace.
order: 5
draft: false
---

# Popup View Guide (`popup.html`)

**Overview:** **p2 send** includes `popup.html` as a lightweight standalone control view, while clicking the Chrome toolbar icon opens the full **Side Panel** (`sidepanel.html`) by default.

---

## Key Differences from the Side Panel

| Feature | Side Panel (`sidepanel.html`) | Popup View (`popup.html`) |
| :--- | :--- | :--- |
| **Default Toolbar Action** | Yes — opens automatically when you click the **p2 send** icon | No — secondary compact page |
| **LicenX License Gate** | Included (`#licenseScreen`, **Paste**, **Verify**, **Logout**) | Not rendered |
| **Dashboard \| Logs Tabs** | Included (persistent error logs & **Copy All Logs**) | Not rendered |
| **UK Recovery Panel** | Included (**Auto-Login (UK)** & **UK Creds**) | Not rendered |
| **Gmail Dot Retry Toggle** | Included (`USA` & `UK`) | Not rendered |
| **Keep-Alive (1.5m) Bar** | Included | Not rendered |
| **Core Automation Controls** | **Account**, **User ID Prefix**, **Email List**, **Delay (s)**, **Refresh**, **Open Users Page**, **Start / Resume / Stop**, **LIVE STATUS**, **Status Box** | Same core controls |

> [!TIP]
> Always use the **Chrome Side Panel** (by clicking the **p2 send** toolbar icon) for full licensing, **Logs**, **Gmail Dot Retry**, **UK Session Recovery**, and **Keep-Alive (1.5m)** access.
