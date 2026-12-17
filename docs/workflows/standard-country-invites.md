---
title: Standard Country Invites (MX, PH, AU, NZ, CA)
description: Step-by-step PayPal Add a user automation workflow for Mexico, Philippines, Australia, New Zealand, and Canada Business accounts.
order: 1
draft: false
---

# Standard Country Invites (`Mexico`, `Philippines`, `Australia`, `New Zealand`, `Canada`)

**Overview:** Automates PayPal's multi-step **Add a user** wizard for **Mexico (`MX`)**, **Philippines (`PH`)**, **Australia (`AU`)**, **New Zealand (`NZ`)**, and **Canada (`CA`)** Business accounts and assigns **Developer options** (`Access APIs and developer support site`). On **New Zealand** and **Canada**, **Auto-Login (`UK / USA / NZ / CA`)** also automatically recovers expired sessions mid-batch without losing your queue or country selection.

**Requirements:**
- Active LicenX license (`VERIFIED`).
- Logged-in PayPal Business account (clicking **▶ Start** or **⏯ Resume** opens `https://www.paypal.com/businessmanage/users/` automatically if not already open; works across `15` regional PayPal domains including `paypal.co.nz` & `paypal.ca`).
- **Account** set to **Mexico**, **Philippines**, **Australia**, **New Zealand (NZ)**, or **Canada (CA)** matching your PayPal account's country.

---

## Step-by-Step Execution

1. **Open Form**: Clicks **Add User** on PayPal's Manage Users page (or reuses the open **Add a user** form if **Add Another User** stayed open) and waits for the form fields.
2. **Country Mismatch Guard**: Checks PayPal's form country against your selected **Account**.
   - If PayPal shows a different country, automation **stops immediately** before entering mismatched addresses and preserves your queue.
3. **Fill User Info**:
   - Generates a random First Name, Last Name, Date of Birth (`DD/MM/YYYY`), and User ID (`<User ID Prefix>####` if **User ID Prefix** is filled, otherwise a 9-character random ID).
   - Enters the current email from **Email List**.
   - Fills a verified local street address, line 2, city, postcode, and **State/Province/Region** for `MX`, `PH`, `AU`, `NZ` (`Auckland`/`Wellington`/`Canterbury` with `4`-digit postcodes), or `CA` (province-matched `Ontario`/`M5V 3L9`, `Alberta`/`T2P 1N2`, `British Columbia`/`V7Y 1G5` pools).
4. **Continue Gate**: Clicks **Continue** (up to `3` attempts) and strictly verifies PayPal advances to the **Permissions** step. If PayPal reports any field validation error while signed in, automation stops safely with your email preserved; on `NZ`/`CA` with **Auto-Login** enabled, a mid-run logout / session expiry automatically triggers sign-in recovery (`Tier 1` / `Tier 2`) and resumes seamlessly.
5. **Permissions Selection**: Expands **Developer options** (`group_DEVELOPER_OPTIONS`), selects **Access APIs and developer support site** (`permission_API_ACCESS`), confirms the counter is non-zero (`1/1`), and clicks **Next**. (**Australia (`AU`)** also clicks the final `Add user` confirmation button when shown.)
6. **Confirmation Gate**: Waits for PayPal's confirmation or stops immediately if a PayPal alert banner appears.
7. **Next User / Refresh**: Waits for **Delay (s)**, removes the completed email from the remaining queue, triggers a clean page reload if **Refresh** threshold is reached, and continues until all emails finish.

---

## Related Guides
- [Pause, Resume & Auto-Refresh](resume-and-retry.md)
- [Troubleshooting](../help/troubleshooting.md)
