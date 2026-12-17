---
title: First-Time Setup
description: How to open the Side Panel, navigate to PayPal Manage Users, choose your account country, and start your first batch.
order: 4
draft: false
---

# First-Time Setup

**Overview:** Prepare your PayPal tab and Side Panel settings before running your first batch.

**Requirements:**
- **p2 send** installed and activated ([Installation](installation.md), [License Activation](activation.md)).
- A PayPal Business account you can sign in to.

---

## Step-by-Step Setup

1. **Open the Side Panel**: Click the **p2 send** icon in the Chrome toolbar.
2. **Open PayPal Manage Users**:
   - Click **Open Users Page** in the Side Panel to open `https://www.paypal.com/businessmanage/users/`, or simply leave any tab open and click **▶ Start** / **⏯ Resume** later (**p2 send** navigates the active tab to `https://www.paypal.com/businessmanage/users/` automatically before starting if it is not open yet).
   - If you are not signed in yet, sign in to your PayPal Business account manually and confirm you are on the **Manage Users** page where the **Add User** button is visible.
3. **Select Your Account Country**:
   - In the **Account** dropdown, choose the country matching your PayPal Business account: **Mexico**, **Philippines**, **Australia**, **New Zealand (NZ)**, **Canada (CA)**, **USA**, or **United Kingdom (UK)**.
4. **Configure Settings (Saved Across Restarts)**:
   - Click the **Settings** tab (or click **⚙ Settings** from **Dashboard**'s **Active Settings Summary** bar) whenever you want to adjust persistent defaults:
   - **MX / PH / AU / NZ / CA**: Optionally enter an alphanumeric **User ID Prefix** (for example `member`). Leave empty for a random 9-character ID.
   - **Session & Auto-Login (`UK / USA / NZ / CA`)**: **Session & Developer Recovery** appears automatically inside **Settings** when **Account** is `USA`, `UK`, `New Zealand (NZ)`, or `Canada (CA)`: keep **Auto-Login (UK / USA / NZ / CA)** checked for session recovery and throttle/mid-run re-login, and optionally check **Save Login (AES Local)** for 256-bit encrypted persistence across restarts (`email:password` or `email:password:2FA` inside `PayPal Creds (Optional)`). On **`USA` / `UK`**, **Gmail Dot Retry** also appears so `@gmail.com` / `@googlemail.com` duplicates can be retried.
   - **Timing & Safety Limits**: Adjust **Delay (s)** (`0–120`, default `3`), **Refresh** (`0–500`, default `10`), **Keep-Alive (1.5m)**, or advanced **Safety & Retry Limits** (`Circuit Breaker Skips`, `Gmail Dot Retries`, `Throttle Re-Logins`, `429 Cooldown Retries`, `Stuck Spinner Wait`, `Manual Recovery Timeout`). These stay saved even after a batch finishes.
5. **Paste Your Email List**:
   - Switch back to **Dashboard** and paste one email address per line into **Email List**.
   - Check the **LIVE STATUS** box to confirm **Total** and **Remaining** match your valid email count, and glance at **Active Settings Summary** to confirm Delay/Refresh/Keep-Alive before starting.
6. **Start**: Click **▶ Start** to begin processing.

## Next Step
- Explore all controls in the [Side Panel Guide](../guides/sidepanel-guide.md).
- Follow country-specific steps in [Standard Country Invites](../workflows/standard-country-invites.md) or [Developer Invites (USA & UK)](../workflows/developer-invites.md).
