# Release Changelog

## v3.1.1 (2026-12-19)

**Latest stable Chrome release (`v3.1.1` — Static-CRT Zero VC++ Dependency `launcher.exe`, Pre-Publish PE Whitelist Gate & Fail-Fast `--extract-icon` Installer)**

- **Fixed Runtime Crash (`M49` — Static MSVC CRT `launcher.exe`):** Enabled Cargo static CRT linking (`+crt-static`) with `[lints.rust] warnings = "deny"`, eliminating external `VCRUNTIME140.dll` and `api-ms-win-crt-*.dll` (`0xC0000135` / `-1073741515`) runtime dependencies so `launcher.exe` (`1,602,560` B, SHA-256 `a4aeb351389c84e54c598c56abee4093279475a7761b0f572557f31923715170`) runs immediately on fresh Windows 10/11 and Server RDP hosts without installing `vc_redist.x64.exe`.
- **Hardened Release & Installer Gates (`M49`):** Enforced an automated PE32/PE32+ Import & Delay-Load system-DLL whitelist validator inside the Cloudflare R2 release publisher (`0` VC++ / UCRT DLLs permitted) and replaced silent `try/catch` `--extract-icon` handling in `installer.ps1` (`59,990` B) with fail-fast `-1073741515` (`0xC0000135 STATUS_DLL_NOT_FOUND`) & invalid-ICO validation while preserving full backward compatibility for `v3.0.1–v3.1.0`.

[Download v3.1.1 Wrapper ZIP](https://dl.vib.tools/extension/p2-send/v3.1.1/p2-send-v3.1.1-chrome.zip) (`SHA256: 52baa0d47e5b49f7ea213c9fb2544fd7903ef311fa0760de8ad11b23c008e5ee`) · [Download v3.1.1 Launcher](https://dl.vib.tools/extension/p2-send/v3.1.1/launcher.exe) (`SHA256: a4aeb351389c84e54c598c56abee4093279475a7761b0f572557f31923715170`)

## v3.1.0 (2026-12-18)

**Deprecated — superseded by `v3.1.1` Zero-Dependency Static-CRT `launcher.exe`, Pre-Publish PE Whitelist Gate & Fail-Fast `--extract-icon` Installer**

- **Security & Architecture (`M47` — Protected EXE Extension Vault & Modular `10`-Module Launcher):** Minified extension assets (`esbuild`, preserving `LicenX` `3.0.0` WASM & `124` UI controls) are packed into an authenticated `P2V1` AES-256-GCM vault embedded directly inside the rebuilt Rust launcher (`launcher.exe`, `1,504,256` B, SHA-256 `6212b83f799b423b34f3f06ad15bdd765a4033217415b1a18b93673544f497bc`). At launch, `launcher.exe` decrypts in RAM via Win32 CNG `bcrypt.dll` into a deterministic `Hidden | System` `.rt\` cache (keeping Extension ID, AES vaults, and `chrome.storage` persistent across runs), holds `FILE_SHARE_READ` anti-tamper locks blocking external writes/deletes, and wipes `.rt\` cleanly upon Chrome exit (`0` plaintext files left on disk).
- **Anti-Inspection Hardening (`M47`):** Atomically locks isolated `profile\Default\Preferences` `"extensions.ui.developer_mode": false` (`0` global Registry edits), binds CDP strictly to `127.0.0.1`, hides `.p2send-*` profile state files, and enforces a non-blocking `200ms` CDP target guard closing `devtools://`, `chrome://extensions`, `chrome://inspect`, `chrome://settings/extensions`, `view-source:`, raw extension `.js`/`.wasm` tabs, and localhost CDP views with a `3`-strike lockdown while preserving the Side Panel and MV3 Service Worker.
- **Zero-Source Wrapper ZIP & `LauncherOnly` CLI (`M47` / `M48`):** Ships `v3.1.0` natively via `InstallMode = 'LauncherOnly'` inside `installer/install.ps1` (`59,041` B, extracting `bin\p2send.ico` via `--extract-icon` without extracting source `.js` files) alongside the `985` B Zero-Source `Start-p2-send.cmd` Wrapper ZIP (`v3.0.1–v3.0.9` `ArchiveWithLauncher` releases remain fully intact).

[Download v3.1.0 Wrapper ZIP](https://dl.vib.tools/extension/p2-send/v3.1.0/p2-send-v3.1.0-chrome.zip) (`SHA256: 49f4a6de59579a3b7ed524ec760a2786e66d3bf05a1a0cb0ecf5f637c6f23055`) · [Download v3.1.0 Launcher](https://dl.vib.tools/extension/p2-send/v3.1.0/launcher.exe) (`SHA256: 6212b83f799b423b34f3f06ad15bdd765a4033217415b1a18b93673544f497bc`)

## v3.0.9 (2026-12-18)

**Deprecated — superseded by `v3.1.0` Protected EXE Extension Vault, Win32 `FILE_SHARE_READ` Lock, DevTools Guard & `LauncherOnly` Installer**

- **Added:** **`New Zealand (NZ)` & `Canada (CA)` PayPal Business Automation (`M45` — `15` Regional Origins)** — Added `New Zealand (NZ)` (`newzealand`, `4`-digit NZ postcodes) and `Canada (CA)` (`canada`, matched province-postcode pools) across the Side Panel (`#accountType`), `15`-origin host injection (adding `paypal.co.nz`), `paypal_only` PAC routing (`paypal.ca` & `paypal.co.nz`), `MX / PH / AU / NZ / CA` `User ID Prefix`, unified Step 5 (`permission_API_ACCESS`) / Step 6 (`"You added a user"`) completion while keeping Australia's `handle-add-user` cleanly isolated, and a `7`-country `Stats` breakdown (`UK`, `USA`, `MX`, `PH`, `AU`, `NZ`, `CA`).
- **Improved:** **`UK / USA / NZ / CA` Auto-Login Session Preservation (`M45`)** — Preserves the exact active `accountType` (`uk`, `usa`, `newzealand`, or `canada`) across Watchdog public-home routing, mid-flow `/signin/` session-expiry auto-recovery, and post-refresh auto-resume, while keeping `Gmail Dot Retry` strictly restricted to `UK` and `USA` Developer flows.

[Download v3.0.9 ZIP](https://dl.vib.tools/extension/p2-send/v3.0.9/p2-send-v3.0.9-chrome.zip) · **SHA256:** `7e089fc1cb9dd3f27df83b7702ded55c8f373c79d090394a3a31ed5c5620906f`

## v3.0.8 (2026-12-17)

**Deprecated — superseded by `v3.0.9` `New Zealand (NZ)` & `Canada (CA)` Invite Workflows, Mid-Run Auto-Login `accountType` Preservation, and `7`-Country `Stats`**

- **Added:** **RAM-Token Loopback Proxy Bridge in Always-Live Runner (`M43` — Rebuilt `launcher.exe`)** — Upgraded `launcher.exe --daemon` (`481,792` B, SHA-256 `694a6132031a11c053c75b50eac15016f92ce67db80a22c3ac519bf3fd8f82e4`) with an in-memory `RtlGenRandom` `256`-bit token-protected local bridge (`127.0.0.1:0` `/__p2send_bridge` `403` + `Proxy-Authorization` `407` guards), CDP `awaitPromise` injection into `chrome.storage.session["p2sendLauncherBridge"]` (`0` plaintext secrets on disk), `AUTO` upstream protocol detection (`HTTP`, `HTTPS CONNECT`, remote-DNS `SOCKS5 user:pass`, `SOCKS4a`), `10s` network timeouts, and clean shutdown when Chrome closes.
- **Improved & Fixed:** **Universal `AUTO` Proxy Engine, Multi-Provider Geo Probes & Honest `USED` Telemetry (`M43`)** — Updated `proxy-manager.js` and Proxy UI (`#proxyFormatHint` `AUTO · HTTP · SOCKS5`, bare `ip:port:user:pass` & `socks5://user:pass@` preview acceptance without false red errors, `DETECTED` scheme & `BRIDGE` badges), expanded Geo probes (`ipinfo.io`, `ipwho.is`, `get.geojs.io`, `free.freeipapi.com` + `*.freeipapi.com` PAC parity), normalized HTTPS-to-proxy `CONNECT` handling, removed premature `AbortError`/`>=2` loop breaks, and eliminated double/dead-probe `USED` counter inflation.

[Download v3.0.8 ZIP](https://dl.vib.tools/extension/p2-send/v3.0.8/p2-send-v3.0.8-chrome.zip) · **SHA256:** `10db8a7675ff1edd4e1430311787aff5d47ac35fc1b67ea25d3aa3cedcf61652`

## v3.0.7 (2026-12-17)

**Deprecated — superseded by `v3.0.8` Universal Auto-Detect Proxy Bridge (`HTTP` / `HTTPS` / `SOCKS5 user:pass`), multi-provider Geo-IP probes, and accurate `USED` telemetry**

- **Added & Fixed:** **Visible Proxy List, Non-Stuck Dirty State & `General | Proxy` Sub-Pages (`M41`)** — Kept saved/tested proxies visible inside `#proxyListInput` across **Save Settings**, **`[Test IP]`**, **`[Test All]`**, **`[Next IP]`**, and Side Panel reopen (`lastSyncedProxyListText` dirty diff fix), and cleanly organized `<form id="settingsForm">` into **`General | Proxy`** sub-pages while keeping `100%` of existing settings IDs and the shared **Vib Tools** footer intact.
- **Added:** **Geo-IP Location Check, PAC Bypass Fix, Live Health Strip & Save Auto-Connect (`M41`)** — Added multi-provider Geo lookups (`ipwho.is`, `freeipapi.com`, `ipapi.co` + fallback endpoints) with dynamic `TEST_PAC_HOSTS` `paypal_only` PAC parity (eliminating false `Failed to fetch` VPS leaks), per-entry **`Total / Live / Invalid / Used`** chips, red `.invalid` row diagnostics inside `#proxyLineHealthList`, **`[Test All]`** + clickable row activation, `Save Settings` **`autoConnect`** with live proxy failover, crisp inline `<svg>` country flags in `.topbar` (`#topbarProxyBadge`) + bottom **Connected Location** Geo card (`Country`, `Exit IP`, `City / Area`, `ISP`, `Latency`, `Route`), and strict extension-only vault/log masking.
- **Improved:** **Clean App + Profile Upgrade Installer (`M40 Option-01`)** — `installer/install.ps1` now cleanly resets prior `extension\`, `bin\`, `profile\`, and `launcher.log` artifacts after SHA-256 verification so Chrome never retains stale MV3 Service Worker bytecode caches across upgrades, while leaving your personal Chrome `User Data` untouched.

[Download v3.0.7 ZIP](https://dl.vib.tools/extension/p2-send/v3.0.7/p2-send-v3.0.7-chrome.zip) · **SHA256:** `1c42961e105a275fb197b012c7b5d4acd9ca0b23df9414e31dfa8bcd73d808a3`

## v3.0.6 (2026-12-17)

**Deprecated — superseded by `v3.0.7` Visible Proxy List, `General | Proxy` sub-pages, per-line health diagnostics, Save Auto-Connect, inline SVG Geo flags, and clean-wipe installer**

- **Added:** **Isolated-Profile IP / Proxy Engine & `AES-256-GCM` Proxy Vault (`M38`)** — Opt-in `Use Proxy` toggle inside the bottom **Network & Proxy** card supports single or multi-line HTTP/HTTPS & SOCKS lists (guarding Chrome's `SOCKS5` user:pass restriction and PAC injection), stores proxy credentials exclusively in an extension-only AES-256-GCM vault inaccessible to content scripts, enforces fail-closed PAC (`127.0.0.1`/localhost/`ivib.cc`/`vib.tools` `DIRECT`), handles HTTP `407` proxy authentication with a `>2`-retry loop breaker and `3m` cooldown failover, enables WebRTC `disable_non_proxied_udp` protection, exposes **`Test IP` / `Next IP` / `Clear`** (`RUNNING`-locked) + **Reset** (`Use Proxy = OFF` preserving saved proxies), and supports **`Sticky`**, **`Rotate on Throttle Relogin`**, and **`Rotate on Auto-Refresh`** rotation without touching `content.js`.
- **Added:** **Compact `Settings` Page (`#settingsTab`) & Bounded Safety Limits (`M35`)** — Expanded navigation to **`Dashboard | Stats | Logs | Settings`** with live `#activeSettingsSummary` on **Dashboard**, persistent cross-session `userSettings`, and 6 bounded **Safety & Retry Limits** (`Max Consecutive Skips`, `Gmail Dot Retries`, `Max Throttle Relogins`, `429 Cooldown Retries`, `Stuck Spinner Wait`, `Manual Login Window`).
- **Added & Polished:** **Explicit `Save Settings`, Zero-Reset Persistence & Branded Footer (`M37`)** — Added semantic `<form id="settingsForm">` + primary **Save Settings** (`#saveSettingsBtn`), FIFO `settingsWriteQueue` + dirty-edit / tab-leave auto-flush guards preventing paused queues or storage events from resetting edits, eliminated bottom viewport voids, and added a consistent `Copyright © 2026 Vib Tools · vib.tools` footer.
- **Fixed:** **2-Step PayPal Split-Login `#btnNext` / `#btnLogin` Recovery (`M36`)** — Replaced premature `isRunning`-aborted waits during `/signin` auto-recovery with `{ requireRunning: false }`, settled prefilled `#email` inputs, enforced single-click visible/enabled `#btnNext` & `#btnLogin` submission with max-1 safe retry before manual 2FA pause, and extended network diagnostics capture to `25s`.

[Download v3.0.6 ZIP](https://dl.vib.tools/extension/p2-send/v3.0.6/p2-send-v3.0.6-chrome.zip) · **SHA256:** `dfaf147542633d3a7f5a62dd0306bce9207ea363c2814608a9ff78659ad4932e`

## v3.0.5 (2026-12-16)

**Deprecated — superseded by `v3.0.6` isolated-profile IP / Proxy engine, Persistent `Settings` tab, `Save Settings`, footer polish, and 2-step split-login recovery updates**

- **Added:** **Always-Live Background Engine (`launcher.exe --daemon`)** — `#![windows_subsystem = "windows"]` eliminates console flash on Desktop shortcut clicks; Chromium anti-throttling/occlusion flags (`--disable-background-timer-throttling`, `--disable-backgrounding-occluded-windows`, `--disable-renderer-backgrounding`, `--disable-features=CalculateNativeWinOcclusion,IntensiveWakeUpThrottling`) keep timers unthrottled while Chrome is minimized or occluded (`maxGapMs=112ms` vs `1000ms–60000ms` throttling); Win32 `SetThreadExecutionState` prevents host OS sleep during active runs, Named Mutex enforces a single profile daemon with non-destructive active-session shortcut clicks, `10s` CDP heartbeat keeps MV3 `background.js` alive without visual debugging banners and auto-heals missing unpacked targets, and `--daemon` exits cleanly (`~471ms`) when Chrome closes.
- **Added:** **Smart Auto-Chrome & Shortcut Icon Installer (`installer.ps1`)** — Automatically detects missing Chrome on fresh Windows/RDP hosts, downloads Google-signed official Google Chrome (`dl.google.com`, `Google LLC` Authenticode signature + `300 MB` limit), builds crisp `bin\p2send.ico` for `p2 send.lnk`, and enforces fail-closed `-PassThru` / `HasExited` startup verification.
- **Docs:** Updated end-user documentation (`docs/`) and Vib Apps manifests cleanly to `v3.0.5`.

[Download v3.0.5 ZIP](https://dl.vib.tools/extension/p2-send/v3.0.5/p2-send-v3.0.5-chrome.zip) · **SHA256:** `fd992123ce44c531674d7ae9dd4ec8a1aea7732bb9b51703c4f0f01004e1e6ba`

## v3.0.4 (2026-12-16)

**Deprecated — superseded by `v3.0.5` Always-Live Windows CDP background runner & Auto-Chrome installer**

- **Added:** Topbar **Help** documentation icon (`#helpDocsLink` -> `https://docs.vib.tools/p2-send/`) accessible across both the License screen and main Control Deck.
- **Added:** Persistent **`Dashboard | Stats | Logs`** navigation and serialized `jobStats` ledger tracking cumulative `Attempted`, `Sent`, `Failed`, `Success %`, per-account totals, and recent sessions (`<= 30`, with explicit **Reset Stats**), plus `Sent` counter continuity across pauses, `Resume`, and `Auto-Refresh`.
- **Added:** Smart off-URL **Start** / **Resume** auto-navigation to `https://www.paypal.com/businessmanage/users/` from any tab or PayPal page, plus expanded `manifest.json` coverage across `13` regional PayPal domains (`com`, `co.uk`, `com.au`, `com.mx`, `com.ph`, `ca`, `auth.paypal.com`).
- **Added:** Auto-handling of PayPal `"Need more time?"` **Stay Logged In** dialogs, `Active-Run Lease` (`Paused • Run Guard`) unexpected-reload self-rescue & `RUNNING` badge reconciliation, and port-backed `p2Storage` compatibility with LicenX `TRUSTED_CONTEXTS`.
- **Fixed:** Eliminated `/uk/home` -> `/signin/` -> `awaiting_manual_signin` recovery races (`900ms` nudge cooldown + `8s` status dedup + in-flight nav lock), fixed `/challenges` 2FA vs CAPTCHA disambiguation, and routed page-level `"We're unable to process this request"` (`!Add User`) banners into clean throttle recovery.
- **Docs:** Updated public user documentation (`installation.md`, `first-time-setup.md`, `faq.md`, `limitations.md`, guides) to document the one-command Windows CLI (`irm "https://get.vib.tools/p2-send" | iex`), `Stats` tab, `UK / USA` AES local vault, and `15m` recovery window.

[Download v3.0.4 ZIP](https://dl.vib.tools/extension/p2-send/v3.0.4/p2-send-v3.0.4-chrome.zip) · **SHA256:** `84f5d7b7afd4f5c0e8f57515c7e437191d33b21cdef7f154785029b86c72771e`

## v3.0.3 (2026-12-16)

**Deprecated — superseded by `v3.0.4` Stats tab, Start/Resume Manage Users auto-navigation, Stay Logged In, Auto-Login race fixes, and Topbar Help link**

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
