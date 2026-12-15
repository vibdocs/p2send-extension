---
title: Developer Invites (USA & UK)
description: Streamlined Developer invite workflow for USA and UK accounts, including Gmail Dot Retry, stuck-invite skip, and Done popup hold.
order: 2
draft: false
---

# Developer Invites (`USA` & `United Kingdom (UK)`)

**Overview:** Automates PayPal's streamlined **Invite your developer** flow for **USA** and **United Kingdom (UK)** Business accounts, including automatic Gmail duplicate dot-retry, hung-invite skipping, and confirmation popup hold.

**Requirements:**
- Active LicenX license (`VERIFIED`).
- Logged-in PayPal Business **Manage Users** page (`https://www.paypal.com/businessmanage/users`).
- **Account** set to **USA** or **United Kingdom (UK)**.

---

## Step-by-Step Execution

1. **Clean Leftover Modal**: If a `"We've emailed an invitation to your developer"` (**Done**) popup remained open from the previous email's delay window, **p2 send** closes it automatically before starting the next invite.
2. **Open Developer Invite**:
   - **USA**: Clicks **Add User** and selects the **Developer** invite option.
   - **UK**: Clicks **Add User**, selects the Developer radio option, verifies it is selected, and clicks **Continue** / **Next** to reach **Invite your developer**.
3. **Fill Email & Protocol Checkbox**: Enters the target email, checks the developer connection authorization checkbox, and verifies it is checked.
4. **Submit & Monitor Outcome**: Clicks **Invite** and monitors PayPal's modal for confirmation, alerts, or spinning hangs:
   - **Success (`"We've emailed an invitation to your developer"`)**: Increments **Sent**, removes the email from the remaining list, and **keeps the `"Done"` confirmation popup visible** on screen throughout your **Delay (s)** wait. On the final email of the batch, the `"Done"` popup stays open for your inspection.
   - **`Duplicate Email` + `Gmail Dot Retry` ON**: For `@gmail.com` / `@googlemail.com` addresses, tries up to **`3`** dot-inserted local-part variants (for example `john.doe@gmail.com`) directly inside the open modal without touching non-Gmail domains (`Yahoo`, `Outlook`, `Zoho`, `Yandex`, custom domains).
   - **Stuck / Invalid / Exhausted Duplicate (`15s` spinner / `20s` timeout / permanent alert)**: Captures exact UI + Network root diagnostics into **Logs**, increments **Failed** (**Skipped**), closes the modal in-page without full-page reload loops, and moves straight to the next email.
   - **Rate Limit (`HTTP 429` / `"We're unable to process this request. Please try again later."`)**: Logs exact UI + Network diagnostics into **Logs**, closes the stale open dialog, runs an interruptible cooldown wait (`75s` on retry `1/2`, `120s` on retry `2/2` — instant cancel on **■ Stop**), reloads PayPal **Manage Users** cleanly, and retries the **same preserved email** without adding a skip. If `2` cooldown retries still hit `429`, stops safely with the email preserved.
5. **Safety Circuit Breaker**: If **`3` consecutive emails** fail/skip in a row, automation stops safely so remaining emails are protected during a PayPal outage or account block.
6. **UK Session Auto-Recovery (UK Only)**: If PayPal logs out mid-batch and **Auto-Login (UK)** is enabled, **p2 send** handles manual or credential-assisted re-login automatically. See [UK Session Recovery](../guides/uk-session-recovery.md).
