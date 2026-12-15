---
title: License Activation
description: How to activate your LicenX key with the Paste button, verify status, release a device slot, and resolve activation errors.
order: 3
draft: false
---

# License Activation

**Overview:** **p2 send** uses **LicenX** license verification before allowing access to the Control Deck.

**Location:** Shown automatically on the **License Key** screen (`#licenseScreen`) whenever the extension is locked.

---

## How to Activate Your License

1. Click the **p2 send** icon in the Chrome toolbar to open the Side Panel.
2. Copy your LicenX key to the clipboard.
3. Click the **Paste** button beside the **License Key** field (or click inside the field and press `Ctrl+V`).
   - Clicking **Paste** reads your clipboard and shows `"Pasted"` for `1.2` seconds.
4. Click **Activate License** (or press `Enter`).
5. Wait while the extension verifies your key with `https://ivib.cc`.
   - When accepted, the badge updates to **VERIFIED** and the main **Dashboard** opens automatically.

---

## Managing an Active License

Once unlocked, two buttons appear in the top status strip of the **Dashboard**:

| Button | Purpose | What Happens |
| :--- | :--- | :--- |
| **Verify** | Re-checks your active license session with the server | Updates status to `✅ LicenX verified (...)` or locks the UI if the session is no longer authorized |
| **Logout** | Ends your current session and releases your server device slot | Returns to the **License Key** screen (`LOCKED`) so you can activate on another device or switch keys |

---

## Need a License?
The **License Key** screen includes direct support links under **For buy license, contact us:**:
- **WhatsApp**: `+880 1795-470603`
- **Telegram**: `@xtrem100`
- **Website**: `https://vib.tools/`

---

## Common Activation Messages

| Message | Meaning & What to Do |
| :--- | :--- |
| `Invalid or unauthorized license key.` | Double-check your key for extra characters or spaces and try again. |
| `License terminated or revoked by server.` | Contact support (`WhatsApp` / `Telegram`) to check your license status. |
| `Rate limited by license server. Try again shortly.` | Wait a moment before clicking **Activate License** or **Verify** again. |
| `Cannot reach license server.` / `License server request timed out.` | Check your internet connection and verify `https://ivib.cc` is reachable. |
| `Clipboard access blocked — press Ctrl+V to paste.` | Click inside the **License Key** box and paste manually with `Ctrl+V`. |
