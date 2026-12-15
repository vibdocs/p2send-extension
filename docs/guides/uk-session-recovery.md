---
title: UK Session Recovery
description: How Auto-Login (UK), RAM-only UK Creds, Base32 2FA TOTP, and CAPTCHA safety stops recover interrupted UK sessions.
order: 4
draft: false
---

# UK Session Recovery

**Overview:** When running **United Kingdom (UK)** Developer invites, PayPal sessions can expire mid-batch. **Auto-Login (UK)** automatically pauses, recovers your session, and resumes your remaining email queue.

**Location:** Appears automatically below **User ID Prefix** when **Account** is set to **United Kingdom (UK)**.

---

## Two Recovery Modes

### 1. Tier 1 — Manual Re-Login Auto-Resume (No Password Needed)
- Leave **UK Creds (Optional)** blank and keep **Auto-Login (UK)** checked.
- If PayPal logs out or redirects to a sign-in page, **p2 send** saves your remaining queue (`jobAutoResume`) and waits for you to sign in manually.
- As soon as you finish logging back in and land on PayPal **Manage Users**, automation resumes automatically.

### 2. Tier 2 — Session-Only Auto-Login + Optional 2FA TOTP
- Enter your UK PayPal credentials in **UK Creds (Optional)** using one of these formats:
  - `email:password`
  - `email:password:2FA_TOTP_SECRET` (Base32 TOTP secret for automatic 6-digit authenticator code generation)
- Click **Clear** anytime to wipe credentials immediately.

> [!IMPORTANT]
> **Volatile RAM Storage Only:** **UK Creds (Optional)** is stored exclusively in `chrome.storage.session` (browser RAM). It is **never** written to disk and clears automatically as soon as you close Chrome.

---

## Built-In Safety Guards

- **Retry Cap (`2` attempts)**: If recovery fails twice in a row (for example, rejected credentials or missing 2FA secret), **p2 send** disarms recovery and stops safely with your queue intact.
- **5-Minute Stale Timeout**: Stale recovery states older than `5` minutes are cleared automatically.
- **CAPTCHA Hard Stop**: If PayPal presents a reCAPTCHA, hCaptcha, or security challenge at any stage, **p2 send** stops immediately so you can solve it manually and click **⏯ Resume**.
- **Progress Preservation**: Both your **Sent** and **Skipped** (`Failed`) counts remain intact across recovery reloads.
