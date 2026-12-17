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
- Logged-in PayPal Business account (clicking **▶ Start** or **⏯ Resume** opens `https://www.paypal.com/businessmanage/users/` automatically if not already open).
- **Account** set to **USA** or **United Kingdom (UK)**.

---

## Step-by-Step Execution

1. **Clean Leftover Modal**: If a `"We've emailed an invitation to your developer"` (**Done**) popup remained open from the previous email's delay window, **p2 send** closes it automatically before starting the next invite.
2. **Open Developer Invite**:
   - **USA**: Clicks **Add User** and selects the **Developer** invite option.
   - **UK**: Clicks **Add User**, selects the Developer radio option, verifies it is selected, and clicks **Continue** / **Next** to reach **Invite your developer**.
3. **Fill Email & Protocol Checkbox**: Enters the target email, checks the developer connection authorization checkbox, and verifies it is checked (on both **UK** and **USA**, automation stops safely before clicking **Invite** if the consent checkbox cannot be verified checked).
4. **Submit & Monitor Outcome**: Clicks **Invite** (verifying the click transitioned the modal/button and performing 1 clean re-click if PayPal dropped the first click) and monitors PayPal's modal & network state for confirmation, alerts, modal spinners, or `>15s` pending API request hangs:
   - **Success (`"We've emailed an invitation to your developer"`)**: Increments **Sent**, removes the email from the remaining list, and **keeps the `"Done"` confirmation popup visible** on screen throughout your **Delay (s)** wait. On the final email of the batch, the `"Done"` popup stays open for your inspection.
   - **`Duplicate Email` + `Gmail Dot Retry` ON**: For `@gmail.com` / `@googlemail.com` addresses, tries up to your configured **Gmail Dot Retries** limit (default **`3`**, configurable `0–5` in **Settings**) directly inside the open modal without touching non-Gmail domains (`Yahoo`, `Outlook`, `Zoho`, `Yandex`, custom domains).
   - **Stuck / Throttle Pre-Reload & Auto Re-Login (Default `15s` spinner / `20s` timeout / `HTTP 429`)**: First dismisses the open modal, preserves the active email (`0` skips), and reloads PayPal **Manage Users** once cleanly (`ThrottleReload`). If the same email remains throttled after the reload while **Auto-Login (UK / USA)** is enabled (default `max 3` cycles per batch, configurable `0–5` in **Settings**, with a `45s` loop guard), **p2 send** preserves your entire remaining email list, signs out via `https://www.paypal.com/signout`, and opens `https://www.paypal.com/signin` for a fresh session (`ThrottleRelogin`) instead of burning valid emails. When **Auto-Login** is off (or retry limits are reached), `HTTP 429` waits an interruptible `75s` / `120s` cooldown (up to **429 Cooldown Retries**, default `2`, configurable `1–4`) and persistent non-`429` errors skip cleanly (`Skipped`).
   - **Permanent Rejection (`Duplicate Email` exhausted or invalid email)**: Captures exact UI + Network root diagnostics into **Logs**, increments **Failed** (**Skipped**), closes the modal in-page, and moves straight to the next email.
5. **Safety Circuit Breaker**: If consecutive skipped/stuck emails reach **Circuit Breaker Skips** (default **`3`**, configurable `1–10` in **Settings**), automation stops safely so remaining emails are protected during a PayPal outage or account block.
6. **Session Auto-Recovery (`UK` & `USA`)**: When **Auto-Login (UK / USA)** is enabled, **p2 send** handles manual or credential-assisted re-login automatically when PayPal logs out or hits persistent rate throttling. See [UK Session Recovery](../guides/uk-session-recovery.md).
