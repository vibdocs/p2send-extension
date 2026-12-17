---
title: Operational Workflows
description: Step-by-step workflows for Mexico, Philippines, Australia, New Zealand, Canada, USA, and UK PayPal user invitations, plus Pause and Resume.
order: 4
---

# Operational Workflows

**p2 send** runs one of two PayPal Business user-addition workflows depending on the **Account** you select in the Side Panel:

```mermaid
flowchart LR
    A["Select Account + Paste Emails + Click ▶ Start"] --> B{"Account Mode?"}
    B -->|"Mexico / Philippines / Australia / New Zealand / Canada"| C["Standard Add a User Wizard (MX/PH/AU/NZ/CA)"]
    B -->|"USA / United Kingdom (UK)"| D["Developer Invite Modal (USA/UK)"]
    C --> E["Country Guard -> Fill Profile/Address -> Continue -> Developer Options -> Next"]
    D --> F["Developer Card/Radio -> Email -> Permissions -> Invite -> Delay Done Hold"]
```

- [Standard Country Invites (`MX`, `PH`, `AU`, `NZ`, `CA`)](standard-country-invites.md) — Multi-step **Add a user** form, Country Mismatch Guard, matched region/province-postcode pools, Developer API permission selection, and **Auto-Login** session recovery on **New Zealand (NZ)** & **Canada (CA)**.
- [Developer Invites (`USA` & `UK`)](developer-invites.md) — Direct Developer invite modal, **Gmail Dot Retry**, stuck-invite auto-skip, `3`-skip safety stop, Delay `"Done"` hold, and UK recovery.
- [Pause, Resume & Auto-Refresh](resume-and-retry.md) — Stopping safely, editing paused settings, resuming remaining emails, and scheduled page refreshes.
