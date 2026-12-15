# p2 send — PayPal Business User & Developer Automation

**p2 send v3.0.2 · Google Chrome Manifest V3 + Isolated Windows CDP Launcher**

Automate PayPal Business **Manage Users** and **Developer** invitations directly from the Chrome Side Panel with real-time error diagnostics, automatic session recovery, and profile-safe Windows CLI deployment.

## Key Highlights

- **Multi-Region PayPal Automation:** Supports full 6-step user workflows for **Mexico**, **Philippines**, and **Australia** (including automatic `Developer options` / `API_ACCESS` selection), plus dedicated Developer invite pipelines for **USA** and **United Kingdom (UK)**.
- **Smart Retry & Cooldown Recovery:** Automatically classifies PayPal `HTTP 429` / soft rate-limit errors with interruptible `75s`/`120s` cooldown retries (`max 2` per email), resolves stuck spinners (`15s`/`20s`) in-modal without reload loops, and runs optional Gmail dot-variant retries (`max 3`) on `Duplicate Email` responses.
- **UK Session Auto-Recovery:** Reconnects seamlessly during UK batches using `chrome.runtime.onConnect` and volatile `chrome.storage.session` RAM credentials + WebCrypto TOTP 2FA (never saved to disk; halts immediately on security challenges).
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
