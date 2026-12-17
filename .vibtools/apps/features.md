# p2 send — PayPal Business User & Developer Automation

**p2 send v3.0.6 · Google Chrome Manifest V3 + Isolated Always-Live Windows CDP Launcher**

Automate PayPal Business **Manage Users** and **Developer** invitations directly from the Chrome Side Panel with real-time error diagnostics, automatic session recovery, persistent invite analytics, and profile-safe Windows CLI deployment.

## Key Highlights

- **Multi-Region PayPal Automation:** Supports full 6-step user workflows across **13 regional PayPal origins** (`paypal.com`, `co.uk`, `com.au`, `com.mx`, `com.ph`, `ca`, `auth.paypal.com`) for **Mexico**, **Philippines**, and **Australia** (including automatic `Developer options` / `API_ACCESS` selection), plus dedicated Developer invite pipelines for **USA** and **United Kingdom (UK)**.
- **Smart Start & Resume Auto-Navigation:** Clicking **Start** or **Resume** from any browser tab or PayPal dashboard automatically opens `https://www.paypal.com/businessmanage/users/` while keeping your queue and telemetry intact.
- **Anti-Freeze Auto-Refresh & Throttle Recovery (`UK` / `USA` / `MX` / `PH` / `AU`):** Uses native browser-level `chrome.tabs.reload` with hard-reload, `pageshow` BFCache, and active-run lease (`Paused • Run Guard`) unexpected-reload self-rescue across all accounts. Automatically clicks PayPal's `"Need more time?"` **Stay Logged In** prompt, detects page-level `"We're unable to process this request"` & `HTTP 429` throttles, executes `1` clean reload retry preserving the target email, and triggers bounded `Signout -> Signin` resets or cooldowns alongside `@gmail.com`-only dot-variant retries (`max 3`) and a `3`-skip safety circuit breaker.
- **Session & Encrypted Vault Auto-Recovery (`UK` / `USA`):** Race-safe `/uk/home` -> `/signin/` routing via `chrome.runtime.onConnect`, hardened 2-step PayPal split-login (`#btnNext` -> `#password` -> `#btnLogin`) submit recovery, passive `/signin` capture, Chrome Password Manager autofill support, optional WebCrypto 256-bit `AES-GCM` local vault persistence (**Save Login (AES Local)**; **Clear** purges RAM + disk), Base32 TOTP 2FA auto-fill with accurate `2FA` vs `CAPTCHA` disambiguation, One Touch (`#slLanding`) bypass, and non-destructive `awaiting_manual_signin` (`5–30m` configurable window) pausing -> `/mep/dashboard` auto-resume.
- **Persistent Settings & Safety Controls (`Dashboard | Stats | Logs | Settings`):** Dedicated compact **Settings** tab with explicit **Save Settings**, dirty-edit / zero-reset persistence (`userSettings`), **Reset to Safe Defaults** (non-destructive toward vaults, Stats, and Logs), and 6 bounded **Safety & Retry Limits** (`Max Consecutive Skips`, `Gmail Dot Retries`, `Max Throttle Relogins`, `429 Cooldown Retries`, `Stuck Spinner Wait`, `Manual Login Window`), plus a compact **Dashboard** configuration summary and branded **Vib Tools** footer.
- **Isolated-Profile IP / Proxy Engine & AES-GCM Proxy Vault:** Opt-in isolated Chrome profile proxy routing (`Use Proxy`) supporting multi-format HTTP/HTTPS & SOCKS hosts (`ip:port`, `scheme://user:pass@ip:port`, `ip:port:user:pass`, IPv6) stored exclusively in an extension-only WebCrypto `AES-256-GCM` vault, fail-closed PAC routing (bypassing `127.0.0.1`, localhost/LAN, `ivib.cc`, and `vib.tools` `DIRECT`), automatic `407` HTTP/HTTPS proxy authentication with infinite-popup loop protection & `3m` cooldown failover, WebRTC non-proxied UDP leak guard, **`Test IP` / `Next IP` / `Clear`**, and optional automatic rotation (`Sticky`, `Rotate on Throttle Relogin`, or `Rotate on Auto-Refresh`).
- **Dashboard, Stats, Persistent Logs & Topbar Help:** Compact light-themed Side Panel featuring card-wise **LIVE STATUS** counters (`Total | Sent | Failed | Remaining`) that preserve `Sent` counts across pauses/refreshes, **`Dashboard | Stats | Logs | Settings`** navigation with lifetime KPIs + per-account totals + `<= 30` session history (**Reset Stats**), persistent `jobLogs` with passive `MAIN`-world network error capture, `Delay (s)` `"Done"` confirmation popup hold, and a one-click topbar **Help** documentation icon.
- **Commercial Security & Session Keep-Alive:** Protected by **LicenX** verification (`Start`/`Resume` gate + one-click Clipboard **Paste** button) and `1.5m` idle PayPal Keep-Alive alarms (strictly guarded against interrupting active runs).
- **Always-Live Chrome Runner & Smart Auto-Chrome CLI:** Installs via `irm "https://get.vib.tools/p2-send" | iex` (auto-installing Google-signed Chrome if missing), wraps the extension icon for `p2 send.lnk`, and launches isolated Chrome with anti-throttling/occlusion flags plus a silent detached Always-Live helper (`launcher.exe --daemon`, Win32 Named Mutex + `SetThreadExecutionState` + `10s` MV3 Service Worker CDP keep-alive + extension auto-heal + clean exit on Chrome close) so batches stay unthrottled even while Chrome is minimized.

## Quick Install (Windows PowerShell)

```powershell
irm "https://get.vib.tools/p2-send" | iex
```

## Links & Prerequisites

- [User Documentation](https://docs.vib.tools/p2-send)
- [System Requirements](https://docs.vib.tools/p2-send/getting-started/system-requirements/)
- Requires desktop **Google Chrome**, a valid **LicenX** license key, and an active PayPal Business account with **Manage Users** permissions.
