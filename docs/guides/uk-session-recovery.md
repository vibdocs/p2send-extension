---
title: UK Session Recovery
description: How Auto-Login (UK / USA), session & optional AES-GCM encrypted PayPal Creds, Base32 2FA TOTP, and CAPTCHA safety pauses recover interrupted sessions.
order: 4
draft: false
---

# UK Session Recovery

**Overview:** When running **United Kingdom (UK)** or **USA** Developer invites, PayPal sessions can expire mid-batch. **Auto-Login (UK / USA)** automatically pauses, recovers your session, and resumes your remaining email queue.

**Location:** Open the **Settings** tab in the Side Panel (`Dashboard | Stats | Logs | Settings`); the **Session & Developer Recovery** card expands automatically whenever **Account** is set to **USA** or **United Kingdom (UK)**.

---

## Two Recovery Modes

### 1. Tier 1 — Manual Re-Login Auto-Resume (No Password Needed)
- Leave **PayPal Creds (Optional)** blank and keep **Auto-Login (UK / USA)** checked.
- If PayPal logs out or redirects to a sign-in page, **p2 send** saves your remaining queue (`jobAutoResume`) and waits for you to sign in manually.
- As soon as you finish logging back in and land on PayPal **Manage Users**, automation resumes automatically.

### 2. Tier 2 — Session + Encrypted Vault Auto-Login + Optional 2FA TOTP
- Enter your PayPal credentials in **PayPal Creds (Optional)** using one of these formats, **or** sign in once normally on PayPal's sign-in page — **p2 send** passively captures your login email and password into your browser session (and encrypted AES vault when **Save Login (AES Local)** is checked, preserving any `:2FA_TOTP_SECRET` configured for that email):
  - `email:password`
  - `email:password:2FA_TOTP_SECRET` (Base32 TOTP secret for automatic 6-digit authenticator code generation)
- Keep **Save Login (AES Local)** checked to persist credentials across browser restarts using 256-bit WebCrypto **AES-GCM** encryption (`ukSavedCredsEnc` in `chrome.storage.local` — plaintext passwords are never saved to disk), or uncheck it to keep credentials strictly in browser RAM (`chrome.storage.session`) only.
- When PayPal throttles Developer invites (`15s` default spinner hang or `HTTP 429` persisting across `1` clean page reload) while **Auto-Login (UK / USA)** is enabled, **p2 send** preserves all queued emails, navigates through `https://www.paypal.com/signout` (automatically hopping from PayPal's logged-out public homepage `/uk/home` or `/us/home` straight to `https://www.paypal.com/signin/`), signs back in (up to `3` cycles by default, configurable `0–5` in **Settings**, with a `45s` loop guard and automatic reset after `3` consecutive successful invites), and resumes on **Manage Users**.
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
