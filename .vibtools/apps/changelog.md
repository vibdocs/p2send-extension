# Release Changelog

## v3.0.2 (2026-12-15)

**Latest stable Chrome release & Windows automated installer**

- **Fixed:** Content-script `chrome.runtime.onMessage` synchronous `sendResponse` acknowledgment eliminating false `(Connect) The message port closed` errors on Start and Resume.
- **Added:** Dedicated `ukRecovery` `chrome.runtime.onConnect` port bridge bypassing background listener collisions during UK session recovery.
- **Added:** Safe `AutoRefresh` `jobAutoResume` clearing after verifying `Manage Users` (`Add User`) readiness across all account types.
- **Added:** PayPal `HTTP 429` / soft rate-limit alert detection, stale dialog dismissal, interruptible `75s`/`120s` cooldown countdown, and clean reload retry (`max 2` preserving target email).
- **Added:** Immutable `release/v3.0.2/` package plus standalone Windows Rust Chrome CDP launcher (`launcher.exe`) and profile-safe `installer.ps1` pipeline.

[Download v3.0.2 ZIP](https://dl.vib.tools/extension/p2-send/v3.0.2/p2-send-v3.0.2-chrome.zip) · **SHA256:** `cc18b66a6da3ac268b00d906df6967e5f97ce7d5dfc153b2afe69dfb47bf3299`

## v3.0.1 (2026-12-15)

**Deprecated — superseded by `v3.0.2` rate-limit and IPC reliability updates**

- **Added:** Light compact Side Panel UI, hero icon branding, License screen owner contact card, and one-click License **Paste** button.
- **Added:** Card-wise **LIVE STATUS** telemetry (`Total | Sent | Failed | Remaining`) and `Dashboard | Logs` persistent diagnostic tab with passive `MAIN`-world network observer.
- **Added:** `Delay (s)` `"Done"` confirmation modal hold for UK and USA Developer invitations.

[Download v3.0.1 ZIP](https://dl.vib.tools/extension/p2-send/v3.0.1/p2-send-v3.0.1-chrome.zip) · **SHA256:** `45fc576c5e90f7eb1c50bd7f27ce20529262c70bbd1342e75ce2e3dee271c4fd`
