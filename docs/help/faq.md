---
title: Frequently Asked Questions (FAQ)
description: Answers to common questions about supported countries, Done modal hold, persistent Logs, and RAM-only UK credentials.
order: 2
draft: false
---

# Frequently Asked Questions (FAQ)

### Which PayPal accounts are supported?
**p2 send** supports **Mexico**, **Philippines**, **Australia**, **USA**, and **United Kingdom (UK)** Business accounts on `https://www.paypal.com/businessmanage/users`.

### Why is `User ID Prefix` bypassed on `USA` and `UK`?
`USA` and `UK` use PayPal's **Invite your developer** modal, which only asks for an email address and permission confirmation—there is no User ID input field like on `Mexico`, `Philippines`, and `Australia`.

### Why does PayPal's `"We've emailed an invitation to your developer"` (`Done`) popup stay open after an invite?
On `USA` and `UK`, **p2 send** intentionally keeps the `"Done"` confirmation popup visible throughout your configured **Delay (s)** wait (and leaves the final email's popup open when the batch finishes) so you can visually verify confirmation. It closes automatically before the next invite starts.

### What is the difference between `Failed` in `LIVE STATUS` and `Skipped`?
In **LIVE STATUS**, the **Failed** card counts emails that were skipped due to permanent PayPal rejections (such as `Duplicate Email` after exhausting Gmail dot retries) or stuck/timed-out invites. You can see the exact per-email **UI Error** and **Network Error** inside the **Logs** tab.

### Do my logs disappear when I click `Stop` or start a new batch?
No. Saved logs (up to `300` entries) persist across Side Panel close/reopen, **Stop**, and new **Start** runs. Only clicking **Clear Logs** in the **Logs** tab clears them.

### Are my `UK Creds (Optional)` saved to disk?
No. **UK Creds (Optional)** are stored strictly in volatile browser RAM (`chrome.storage.session`) and are automatically wiped when you close Chrome or click **Clear**.

### Does **p2 send** work if Chrome is minimized or PayPal logs out?
Automation runs inside the active PayPal tab. If PayPal logs out on `MX`/`PH`/`AU`/`USA`, **p2 send** stops safely and preserves your queue for **⏯ Resume**. On **UK** with **Auto-Login (UK)** enabled, it can resume automatically after manual or credential-assisted login (unless a CAPTCHA appears).
