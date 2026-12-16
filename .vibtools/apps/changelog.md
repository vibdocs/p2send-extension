# Release Changelog

## v3.0.3 (2026-12-16)

**Latest stable Chrome release & Windows automated installer**

- **Added:** Browser-level `chrome.tabs.reload` port bridge (`tabControl`) and shared 3-layer `performAutoRefreshReload()` + `pageshow` BFCache rescue eliminating `Auto-Refresh` mid-batch hangs across `UK`, `USA`, `MX`, `PH`, and `AU`, with clean `Stop`/`Start` watchdog cancellation.
- **Added:** Silent throttle (`>15s 'processing'` / `HTTP 429`) `1-reload -> /signout -> /signin` session recovery preserving queued emails (`max 3` cycles / `45s` loop guard) plus `Auto-Login (UK / USA)` panel visibility and passive `/signin` credential capture.
- **Added:** Opt-in WebCrypto 256-bit `AES-GCM` encrypted local credential vault (**Save Login (AES Local)**) hydrating `chrome.storage.session` across browser restarts (`Clear` purges RAM and encrypted disk storage cleanly).
- **Added:** `#slLanding` (`One Touch`) bypass, Chrome Password Manager autofill submit support, colon-safe password handling (`credParts`), `#verification` (`Open the PayPal app`) detection, `15m` in-page recovery window, and non-destructive `awaiting_manual_signin` pause -> `/mep/dashboard` -> `/businessmanage/users/` auto-resume.
- **Fixed:** Hardened `CircuitBreaker` (`3`-consecutive-skip cap) with in-memory fallback and suppressed false checkbox missing errors when manually clicking **Stop** mid-modal.

[Download v3.0.3 ZIP](https://dl.vib.tools/extension/p2-send/v3.0.3/p2-send-v3.0.3-chrome.zip) · **SHA256:** `474defc5a4a70f512dccff3b9724a1abac10905bcf0dcd180df2cdc0eab251c5`

## v3.0.2 (2026-12-15)

**Deprecated — superseded by `v3.0.3` Auto-Refresh, silent throttle `Signout -> Signin` recovery, and AES credential vault updates**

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
