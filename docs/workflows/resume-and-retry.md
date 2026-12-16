---
title: Pause, Resume & Auto-Refresh
description: How to pause with Stop, edit paused settings, resume remaining queues without losing telemetry, and use Refresh auto-resume.
order: 3
draft: false
---

# Pause, Resume & Auto-Refresh

**Overview:** Safely pause a running batch, modify settings or remaining emails, resume without losing `Sent` or `Failed` totals, and configure automatic PayPal page refreshes.

---

## Pausing & Resuming a Batch

1. Click **■ Stop** at any time while **RUNNING** (`MODE` badge returns to **IDLE MODE**).
   - Remaining unsent emails, `Total`, `Sent`, and `Failed` counts remain saved in extension storage.
2. While paused (optional):
   - You can change **Account**, **User ID Prefix**, **Delay (s)**, **Refresh**, or edit the remaining lines in **Email List**.
3. Click **⏯ Resume** when ready to continue.
   - **p2 send** applies your updated settings and continues from the remaining list while keeping your original **Total** and **Failed** (`Skipped`) counts intact.

> [!NOTE]
> Clicking **▶ Start** (instead of **⏯ Resume**) starts a brand-new batch and resets **Total**, **Sent**, and **Failed** counters for the new list.

---

## Automatic Page Refresh (`Refresh`)

- Set **Refresh** to a number *N* (default `10`). After every *N* completed users, **p2 send** saves your queue, triggers a browser-level reload of the PayPal **Manage Users** tab, and **auto-resumes** cleanly once loaded (automatically retrying with a hard reload or resuming directly if PayPal's router blocks the reload so your queue never freezes).
- Set **Refresh** to `0` if you never want automatic mid-batch page reloads.
