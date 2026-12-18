---
title: Interface Overview
description: Complete layout map of the p2 send Side Panel, License Gate, Dashboard, Stats, Logs, and Settings tabs, and status badges.
order: 1
draft: false
---

# Interface Overview

**p2 send** runs in a compact **Light Theme** Chrome Side Panel (`sidepanel.html`) designed to stay open beside your PayPal **Manage Users** tab.

---

## Screen Hierarchy

```text
p2 send v3.1.1 Topbar (Logo + Title + Version + Country SVG Flag Pill + Help Link)
 ├── License Gate (shown when LOCKED)
 │    ├── License Key input + Paste button
 │    ├── Status message + Activate License button
 │    └── Support Contact Card (WhatsApp, Telegram, Website, Copyright)
 │
 └── Main Workspace (shown when VERIFIED)
      ├── Navigation Tabs: [ Dashboard ]  [ Stats ]  [ Logs (error badge) ]  [ Settings ]
      │
      ├── Dashboard Tab (Clean Execution View)
      │    ├── Status Strip: [VERIFIED] [IDLE MODE / RUNNING] | [Verify] [Logout]
      │    ├── Account selector (Mexico, Philippines, Australia, New Zealand (NZ), Canada (CA), USA, United Kingdom (UK))
      │    ├── Email List textarea + inline progress summary
      │    ├── Active Settings Summary chip row (Prefix/Account config, Delay, Refresh, Keep-Alive, Active Proxy + [⚙ Settings] shortcut)
      │    ├── Open Users Page button
      │    ├── Action Buttons: [ ▶ Start ]  [ ⏯ Resume ]  [ ■ Stop ]
      │    ├── LIVE STATUS Cards: [ Total ] [ Sent ] [ Failed ] [ Remaining ] + Progress Bar
      │    ├── Live Status Box (current step / error text)
      │    └── Compact Keep-Alive Status Note (click ⚙ Settings to toggle or adjust)
      │
      ├── Stats Tab
      │    ├── Toolbar: Overall Statistics title + [Reset Stats] button
      │    ├── Overall KPI Cards: [ Attempted ] [ Sent ] [ Failed ] [ Rate % ] + Total Runs
      │    ├── Current Batch live summary
      │    ├── By Account breakdown (UK, USA, MX, PH, AU, NZ, CA)
      │    └── Recent Sessions history list (up to 30 batches across completed/stopped/running runs)
      │
      ├── Logs Tab
      │    ├── Toolbar: Filter dropdown (All / Errors & Skips / Success Only) + [Copy All Logs] [Clear Logs]
      │    ├── Summary counter ("X shown / Y saved") + copy feedback
      │    └── Scrollable Log Entries (timestamp, level, mode, email, step, UI Error, Network Error)
      │
      └── Settings Tab (Sub-Tabs: [ General ] | [ Proxy ])
           ├── General Sub-Page
           │    ├── Batch & Timing: User ID Prefix, Delay (s), Refresh, Keep-Alive (1.5m)
           │    ├── Session & Developer Recovery (auto-collapses on MX / PH / AU; Auto-Login shown on USA, UK, NZ, CA; Gmail Dot Retry shown on USA & UK only): Auto-Login (UK / USA / NZ / CA), Save Login (AES Local), PayPal Creds (Optional) + [Clear], Gmail Dot Retry
           │    └── Safety & Retry Limits (6 bounded inputs with compact inline range tags): Max Skips (1-10), Dot Retries (0-5), Relogin Cap (0-5), 429 Retries (1-4), Spinner Wait (10-30s), Manual Login (5-30m)
           ├── Proxy Sub-Page
           │    ├── Network & Proxy: Use Proxy, WebRTC Leak Guard, Rotation Mode, Traffic Scope, Analysis Bar (Total / Live / Invalid / Used), Universal Proxy List (AUTO · HTTP · SOCKS5, AES-GCM stored at rest), Clickable Health List (Protocol/Bridge badges + red Invalid highlight + Live Geo), [Test IP] [Test All] [Next IP] [Clear], Status line
           │    └── Connected Location Geo Card: Vector Country Flag, Country, Exit IP, City / Area, ISP / Org, Latency, Route (Scope · Mode · Bridge/Proto)
           └── Shared Footer ([ Save Settings ] + [ Reset to Safe Defaults ] + inline status feedback)
      Footer (Dashboard, Stats, Logs, Settings): Copyright © 2026 Vib Tools · vib.tools
```

---

## Status Indicators

| Indicator | States | Meaning |
| :--- | :--- | :--- |
| **License Badge** | `LOCKED` (red) / `VERIFIED` (green) | Whether your LicenX session is active |
| **Mode Badge** | `IDLE MODE` (green) / `RUNNING` (blue) | Whether automation is actively running in the PayPal tab |
| **Live Dot** | Gray (idle) / Pulsing green (running) | Mirrors active automation inside the **LIVE STATUS** header |
| **Logs Error Badge** | `0` (muted) / `N` (red) | Count of saved `error` and `warn` entries in **Logs** |
