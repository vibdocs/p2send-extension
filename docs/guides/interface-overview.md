---
title: Interface Overview
description: Complete layout map of the p2 send Side Panel, License Gate, Dashboard and Logs tabs, and status badges.
order: 1
draft: false
---

# Interface Overview

**p2 send** runs in a compact **Light Theme** Chrome Side Panel (`sidepanel.html`) designed to stay open beside your PayPal **Manage Users** tab.

---

## Screen Hierarchy

```text
p2 send v3.0.1 Topbar (Logo + Title + Version)
 ├── License Gate (shown when LOCKED)
 │    ├── License Key input + Paste button
 │    ├── Status message + Activate License button
 │    └── Support Contact Card (WhatsApp, Telegram, Website, Copyright)
 │
 └── Main Workspace (shown when VERIFIED)
      ├── Navigation Tabs: [ Dashboard ]  [ Logs (error badge) ]
      │
      ├── Dashboard Tab
      │    ├── Status Strip: [VERIFIED] [IDLE MODE / RUNNING] | [Verify] [Logout]
      │    ├── Account selector (Mexico, Philippines, Australia, USA, United Kingdom (UK))
      │    ├── User ID Prefix (used on MX / PH / AU)
      │    ├── Contextual Panels:
      │    │    ├── UK Recovery Panel (visible only when Account = UK)
      │    │    └── Gmail Dot Retry Toggle (visible only when Account = USA or UK)
      │    ├── Email List textarea + inline progress summary
      │    ├── Delay (s) & Refresh inputs
      │    ├── Open Users Page button
      │    ├── Action Buttons: [ ▶ Start ]  [ ⏯ Resume ]  [ ■ Stop ]
      │    ├── LIVE STATUS Cards: [ Total ] [ Sent ] [ Failed ] [ Remaining ] + Progress Bar
      │    ├── Live Status Box (current step / error text)
      │    └── Keep-Alive (1.5m) toggle + last ping note
      │
      └── Logs Tab
           ├── Toolbar: Filter dropdown (All / Errors & Skips / Success Only) + [Copy All Logs] [Clear Logs]
           ├── Summary counter ("X shown / Y saved") + copy feedback
           └── Scrollable Log Entries (timestamp, level, mode, email, step, UI Error, Network Error)
```

---

## Status Indicators

| Indicator | States | Meaning |
| :--- | :--- | :--- |
| **License Badge** | `LOCKED` (red) / `VERIFIED` (green) | Whether your LicenX session is active |
| **Mode Badge** | `IDLE MODE` (green) / `RUNNING` (blue) | Whether automation is actively running in the PayPal tab |
| **Live Dot** | Gray (idle) / Pulsing green (running) | Mirrors active automation inside the **LIVE STATUS** header |
| **Logs Error Badge** | `0` (muted) / `N` (red) | Count of saved `error` and `warn` entries in **Logs** |
