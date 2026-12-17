---
title: UK, USA, NZ & CA Session Recovery
description: How Auto-Login (UK / USA / NZ / CA), session & optional AES-GCM encrypted PayPal Creds, Base32 2FA TOTP, and CAPTCHA safety pauses recover interrupted sessions.
order: 4
draft: false
---

# Session Auto-Recovery (`UK`, `USA`, `New Zealand`, `Canada`)

**Overview:** When running **United Kingdom (UK)**, **USA**, **New Zealand (NZ)**, or **Canada (CA)** automations, PayPal sessions can expire mid-batch (or throttle on `UK`/`USA`). **Auto-Login (UK / USA / NZ / CA)** automatically pauses, recovers your session without losing or overwriting your active country mode (`NZ` and `CA` stay `newzealand`/`canada`), and resumes your remaining email queue.

**Location:** Open the **Settings** tab in the Side Panel (`Dashboard | Stats | Logs | Settings`); the **Session & Developer Recovery** card expands automatically whenever **Account** is set to **United Kingdom (UK)**, **USA**, **New Zealand (NZ)**, or **Canada (CA)** (**Gmail Dot Retry** appears for `USA` and `UK` only).

---

## Two Recovery Modes

### 1. Tier 1 — Manual Re-Login Auto-Resume (No Password Needed)
- Leave **PayPal Creds (Optional)** blank and keep **Auto-Login (UK / USA / NZ / CA)** checked.
- If PayPal logs out or redirects to a sign-in page (including mid-run on **New Zealand** / **Canada** Add User, Continue, Permissions, or Step 6), **p2 send** saves your remaining queue (`jobAutoResume` + exact active country mode) and waits for you to sign in manually.
- As soon as you finish logging back in and land on PayPal **Manage Users**, automation resumes automatically.

### 2. Tier 2 — Session + Encrypted Vault Auto-Login + Optional 2FA TOTP
- Enter your PayPal credentials in **PayPal Creds (Optional)** using one of these formats, **or** sign in once normally on PayPal's sign-in page — **p2 send** passively captures your login email and password into your browser session (and encrypted AES vault when **Save Login (AES Local)** is checked, preserving any `:2FA_TOTP_SECRET` configured for that email):
  - `email:password`
  - `email:password:2FA_TOTP_SECRET` (Base32 TOTP secret for automatic 6-digit authenticator code generation)
- Keep **Save Login (AES Local)** checked to persist credentials across browser restarts using 256-bit WebCrypto **AES-GCM** encryption (`ukSavedCredsEnc` in `chrome.storage.local` — plaintext passwords are never saved to disk), or uncheck it to keep credentials strictly in browser RAM (`chrome.storage.session`) only.
- When PayPal expires a session on `/signin/` or a logged-out homepage (`/uk/home`, `/us/home`, `/nz/home`, `/ca/home`)—or throttles `UK`/`USA` Developer invites across `1` clean reload—while **Auto-Login (UK / USA / NZ / CA)** is enabled, **p2 send** preserves all queued emails and your exact country mode, signs back in cleanly (`/mep/dashboard` -> `/businessmanage/users/`), and resumes automatically. Ordinary form-validation errors on a logged-in page still stop safely without triggering fake logouts.
- 2-step PayPal sign-in screens (`#email` -> **Next** -> `#password`) retain your email automatically across steps when passively saving credentials.
- Click **Clear** anytime to wipe credentials immediately from both RAM and the encrypted local vault.

> [!IMPORTANT]
> **Encrypted Persistence vs RAM-Only:** When **Save Login (AES Local)** is enabled, credentials are encrypted locally with WebCrypto **AES-GCM** (`ukSavedCredsEnc`) and automatically re-hydrated into volatile `chrome.storage.session` on startup. Turning off **Save Login (AES Local)** deletes the encrypted local vault immediately while keeping active RAM credentials until Chrome closes or **Clear** is clicked.

---

## Built-In Safety Guards

- **One Touch (`#slLanding`) & Chrome Autofill Support**: Automatically dismisses PayPal's secondary One Touch prompt when needed and can submit browser-autofilled `#email` + `#password` fields even if **PayPal Creds (Optional)** was left empty.
- **Manual 2FA / App Approval Graceful Pause (`awaiting_manual_signin`)**: If PayPal requests **Open the PayPal app** approval, an OTP without a configured TOTP secret, or a real CAPTCHA/security check, **p2 send** pauses cleanly without overwriting your pause state or clearing your remaining queue (`jobAutoResume` remains armed up to your configured **Manual Recovery Timeout**, default `15` minutes / configurable `5–30` minutes in **Settings**). Standard `/authflow/challenges/softwareToken/` authenticator screens automatically submit 6-digit TOTP when `:2FA_TOTP_SECRET` is set instead of pausing as CAPTCHA. As soon as you approve manually and PayPal opens your dashboard (`/mep/dashboard`), **p2 send** routes back to **Manage Users** and resumes automatically (or you can click **⏯ Resume** anytime).
- **Hard-Stop on Rejected Credentials & Retry Cap (`2` attempts)**: Invalid passwords, locked accounts, or rejected TOTP secrets disarm auto-login cleanly with your email queue intact so the extension never loops on bad credentials.
- **Progress Preservation**: Both your **Sent** and **Skipped** (`Failed`) counts remain intact across recovery reloads.
