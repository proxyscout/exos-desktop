# EXOS — Community Edition

A **local-first, single-user executive operating system** for your desktop. Free.

Dashboard, tasks, projects, roadmaps, notes, decisions, ideas — all on your own
machine, no account, no cloud login, works fully offline.

## Download

Grab the latest installer from **[Releases](../../releases/latest)**:

- **`EXOS_<version>_x64-setup.exe`** — Windows installer (recommended)
- `EXOS_<version>_x64_en-US.msi` — MSI alternative

## Install (Windows 10/11, x64)

1. Download `EXOS_<version>_x64-setup.exe`.
2. Run it. The installer is **unsigned**, so Windows SmartScreen may warn —
   click **More info → Run anyway**.
3. WebView2 (a Windows component) installs automatically if missing.
4. Launch **EXOS**. First run walks you through a short offline onboarding.

## What you get

- **Local-first**: your data lives on your device at
  `%APPDATA%\com.exos.app\` (an embedded Postgres/PGlite database — nothing to
  set up, nothing in the cloud).
- **Offline**: fully usable with no internet.
- **Optional AI (bring your own key)**: connect Anthropic, OpenAI, OpenRouter,
  or a local LM Studio in Settings. Without a key, AI-assisted features simply
  no-op — nothing breaks.

## Not included in the Community Edition

Pro modules — Agent Control Room, Navigator, governed email, and Vantage — are
not part of this free build.

## Data & backups

Everything is under `%APPDATA%\com.exos.app\` (`pgdata` = your database). Back up
that folder to keep your data; delete it to start fresh.

## License

Proprietary — free to use, no redistribution, no warranty. See
**[LICENSE](LICENSE)**.

---

_EXOS Community Edition · © 2026 ProxyScout · all rights reserved._
