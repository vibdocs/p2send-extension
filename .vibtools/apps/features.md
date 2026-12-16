# p2 send — PayPal Business User & Developer Automation

**p2 send v3.0.3 · Google Chrome Manifest V3 + Isolated Windows CDP Launcher**

Automate PayPal Business **Manage Users** and **Developer** invitations directly from the Chrome Side Panel with real-time error diagnostics, automatic session recovery, and profile-safe Windows CLI deployment.

## Key Highlights

- **Multi-Region PayPal Automation:** Supports full 6-step user workflows for **Mexico**, **Philippines**, and **Australia** (including automatic `Developer options` / `API_ACCESS` selection), plus dedicated Developer invite pipelines for **USA** and **United Kingdom (UK)**.
- **Reliable Auto-Refresh & Throttle Recovery (`UK` / `USA` / `MX` / `PH` / `AU`):** Uses native browser-level `chrome.tabs.reload` with hard-reload, `pageshow` BFCache, and anti-freeze self-rescue fallbacks across all accounts. For `UK` and `USA` silent `>15s` `'processing'` throttles or `HTTP 429` limits, executes `1` clean reload retry preserving the target email, then bounded `Signout -> Signin` session resets (keeping queued emails intact) or interruptible `75s`/`120s` cooldowns, alongside optional `@gmail.com`-only dot-variant retries (`max 3`) and a `3`-consecutive-skip safety circuit breaker.
- **Session & Encrypted Vault Auto-Recovery (`UK` / `USA`):** Reconnects cleanly via `chrome.runtime.onConnect`, passive `/signin` capture, Chrome Password Manager autofill support, optional WebCrypto 256-bit `AES-GCM` local vault persistence (`Clear` purges RAM + disk), Base32 TOTP 2FA auto-fill, One Touch (`#slLanding`) bypass, and non-destructive `awaiting_manual_signin` pausing on App Approval or CAPTCHAs -> automatic `/mep/dashboard` resume.
- **Dashboard & Persistent Diagnostic Logs:** Compact light-themed Side Panel featuring card-wise **LIVE STATUS** counters (`Total | Sent | Failed | Remaining`), `Dashboard | Logs` navigation, persistent FIFO `jobLogs` (`Copy All Logs` / `Clear Logs` / `Filter`), passive `MAIN`-world network error capture, and `Delay (s)` `"Done"` confirmation popup hold.
- **Commercial Security & Session Keep-Alive:** Protected by **LicenX** verification (`Start`/`Resume` gate + one-click Clipboard **Paste** button) and `1.5m` idle PayPal Keep-Alive alarms.
- **One-Command Windows Deployment:** Installs to `%LOCALAPPDATA%\VibTools\p2-send` with a standalone Rust CDP launcher (`launcher.exe`), isolated Chrome `--user-data-dir`, Desktop `p2 send.lnk` shortcut, and profile-preserving upgrades.

## Quick Install (Windows PowerShell)

```powershell
irm "https://get.vib.tools/p2-send" | iex
```

## Links & Prerequisites

- [User Documentation](https://docs.vib.tools/p2-send)
- [System Requirements](https://docs.vib.tools/p2-send/getting-started/system-requirements/)
- Requires desktop **Google Chrome**, a valid **LicenX** license key, and an active PayPal Business account with **Manage Users** permissions.
