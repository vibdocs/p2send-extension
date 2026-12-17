---
title: Logs & Root Diagnostics
description: How to filter, copy, clear, and read persistent PayPal UI and Network error diagnostics in the Logs tab.
order: 3
draft: false
---

# Logs & Root Diagnostics

**Overview:** The **Logs** tab records a persistent history of invitations, skips, stops, PayPal UI alerts, and background PayPal network errors so you can diagnose failures even after a batch finishes or the Side Panel is closed and reopened.

**Location:** Click **Logs** in the top navigation bar of the Side Panel (`Dashboard | Stats | Logs | Settings`).

---

## What Each Log Entry Shows

Logs are displayed newest-first (up to the most recent `300` entries):

| Field | Description |
| :--- | :--- |
| **Level & Context** | `SUCCESS` (green), `ERROR` (red), `WARN` (amber), or `INFO` (slate), alongside account mode (`MX`, `PH`, `AU`, `USA`, `UK`) and step name |
| **Timestamp** | Local `HH:MM:SS` time when the event occurred |
| **Email** | Target email address being processed (when applicable) |
| **Message** | Human-readable summary of what happened |
| **UI Error** | Exact alert banner, field validation error (`Required Information.`, `Duplicate Email`), or disabled modal/button state captured from PayPal before dismissing the dialog |
| **Network Error** | Sanitized HTTP status, GraphQL/REST API error code, error message, and PayPal `debugId` captured passively when PayPal's backend rejected a request |

> [!NOTE]
> Network diagnostics never record your passwords, cookies, tokens, or 2FA secrets.

---

## Available Controls

1. **Filter Dropdown (`#logsFilterSelect`)**:
   - **All Logs**: Shows every recorded entry.
   - **Errors & Skips**: Shows only `error` and `warn` entries.
   - **Success Only**: Shows only completed invitations and finished runs.
2. **Copy All Logs**: Copies all saved entries (including `UI:` and `NET:` lines) to your clipboard for support or review.
3. **Clear Logs**: Permanently clears saved logs from extension storage (`jobLogs`). Starting a new batch or clicking **Stop** does **not** erase your logs — only clicking **Clear Logs** removes them.
