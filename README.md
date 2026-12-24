<p align="center">
  <img src="src-tauri/icons/icon.png" width="128" alt="Certy logo">
</p>

<h1 align="center">Certy</h1>

<p align="center">
  Know before your API tokens, certificates and passwords expire. A local, encrypted Windows app.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tauri_2-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri 2">
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=for-the-badge" alt="platform: Windows">
  <img src="https://img.shields.io/github/actions/workflow/status/Hezi777/Certy/windows.yml?style=for-the-badge&label=installers" alt="Windows installers build">
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#status">Status</a>
</p>

![Certy's overview screen, showing which secrets need attention and what expires next](docs/screenshots/overview-dark.png)

Tokens for GitLab, Airflow and Azure DevOps, plus a pile of TLS certificates, all expire on different dates, and nobody remembers which one is next. Certy keeps them in one list, works out the expiry date where it can, and sends a Windows notification in time to act.

Nothing leaves your machine. Secrets are sealed with AES-256-GCM, and the key lives in Windows Credential Manager.

## Features

- **Finds the date for you.** It reads JWTs, certificate files (PEM, DER, PFX), live TLS certificates and the GitLab API. Anything else takes a date.
- **Reminders** at 30, 14, 7, 3 and 1 days before, and on the day. Change them globally or per item.
- **Live checks** on a schedule or on demand, to confirm a secret still works.
- **Locked by default.** Revealing, copying or exporting a secret asks for Windows Hello or your Windows password.
- **Any service.** Add your own with a URL, an auth header and where to find the expiry.
- **Easy renewal.** Swap in the new token or certificate and the new date is read again.
- **Runs in the tray** and keeps checking after you close the window.

| Secrets | Add a secret | Onboarding |
|---|---|---|
| ![The secrets list](docs/screenshots/secrets.png) | ![Adding a GitLab token](docs/screenshots/add-secret.png) | ![The setup wizard](docs/screenshots/onboarding.png) |

An optional AI helper can fill in service settings using a model you host. It is sent service names and descriptions, never secrets.

## Getting started

You need Node.js 24, pnpm and stable Rust. On Windows, also install the Microsoft C++ Build Tools.

```bash
git clone https://github.com/Hezi777/Certy.git
cd Certy
pnpm install
pnpm tauri dev
```

To work on the interface alone, run `pnpm dev` and open <http://localhost:1420>. It uses demo data in the browser.

| Command | Description |
|---|---|
| `pnpm build` | Type-check and build the interface |
| `pnpm test` | Unit tests |
| `pnpm lint` | Lint |
| `cargo test` | Rust tests. Run it in `src-tauri/` |

### Installers

Run the **Windows installers** workflow in GitHub Actions, or push a `v*` tag. The `.exe` and `.msi` are attached to the run. On Windows, `pnpm tauri build` produces the same files.

## Tech stack

| Layer | Technology |
|---|---|
| Desktop shell | Tauri 2 |
| Backend | Rust, SQLite, AES-GCM, Windows Credential Manager |
| Interface | React 19, TypeScript, Vite, Tailwind CSS 4, shadcn/ui |
| Installers | NSIS and WiX, built in GitHub Actions |
| Testing | Vitest, `cargo test` |

## Project structure

```
src/features/    overview, items, services, settings, onboarding
src/lib/         expiry math, JWT parsing, presets, store
src/mascot/      the animated seal, a port of bloub (MIT)
src-tauri/src/   checks, certificates, encryption, scheduler, database
```

## Status

Developed on macOS, with the Windows installers built in CI. Still to verify on a real Windows machine: notifications, the sign-in prompt with a smart card, and live checks against Azure DevOps and DagsHub. Those two services use a manual date plus a validity check.

Brand logos belong to their owners. The mascot is ported from [bloub](https://github.com/jeremy-prt/bloub).
