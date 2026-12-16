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
   - In the **Account** dropdown, choose the country matching your PayPal Business account: **Mexico**, **Philippines**, **Australia**, **USA**, or **United Kingdom (UK)**.
4. **Configure Optional Settings**:
   - **MX / PH / AU**: Optionally enter an alphanumeric **User ID Prefix** (for example `member`). Leave empty for a random 9-character ID.
   - **USA / UK**: Leave **Gmail Dot Retry** checked if you want `@gmail.com` / `@googlemail.com` duplicates retried automatically.
   - **Auto-Login & Creds (UK & USA)**: Keep **Auto-Login (UK / USA)** checked for session recovery and throttle re-login; optionally check **Save Login (AES Local)** for 256-bit encrypted persistence across restarts and enter `PayPal Creds (Optional)` in `email:password` or `email:password:2FA` format (or sign in normally on PayPal once for passive credential capture).
5. **Paste Your Email List**:
   - Paste one email address per line into **Email List**.
   - Check the **LIVE STATUS** box to confirm **Total** and **Remaining** match your valid email count.
6. **Set Timing**:
   - **Delay (s)**: Default is `3` seconds between users.
   - **Refresh**: Default is `10` users before an automatic page refresh (`0` disables auto-refresh).
7. **Start**: Click **▶ Start** to begin processing.

## Next Step
- Explore all controls in the [Side Panel Guide](../guides/sidepanel-guide.md).
- Follow country-specific steps in [Standard Country Invites](../workflows/standard-country-invites.md) or [Developer Invites (USA & UK)](../workflows/developer-invites.md).
