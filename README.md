# Roger Briguet — Bisse Studio

> 🇬🇧 English (default) · [🇫🇷 Français](README.fr.md)

**Bisse Studio** — independent Swiss studio. Useful, ad-free apps and local, reversible Windows tools. Everything stays on the user's machine; no tracking, no mandatory cloud.

## 📱 Products & apps

- **SubAware** — mobile subscription manager (Flutter, Isar, RevenueCat), in closed testing on Google Play. → https://bissestudio.ch/apps/
- **Ætherfall** — web app/game (Vite + TypeScript, Cloudflare Workers). → https://github.com/Roger364/etherfall

## 🧰 Open source (Windows tools)

| Project | What it does | Stack |
|---|---|---|
| [diskmap](https://github.com/Roger364/diskmap) | Disk space explorer: size, last activity, reversible deletion by default. | Rust |
| [ramscope](https://github.com/Roger364/ramscope) | Memory, services and startup inventory for Windows; reversible settings. | Rust |
| [ecoclock-rs-web](https://github.com/Roger364/ecoclock-rs-web) | Web configurator + Rust crate to underclock Windows without a kernel driver. | TypeScript / Rust |
| [hygropoint](https://github.com/Roger364/hygropoint) | Relative humidity estimate from public weather data. | TypeScript |

## 🛠️ Practices

- Windows native, read-only by default, reversible actions, gains never invented.
- GitHub Actions CI: fmt, clippy, tests, Playwright probes, releases with SHA-256.
- Honest documentation: limits, incidents and untested areas documented (SECURITY.md, SAFETY.md).

## 🔐 Security & contact

- Vulnerability reporting: see `SECURITY.md` in each repository (private channel).
- Contributions: issues and pull requests welcome.
- Contact: contact@bissestudio.ch
- Site: https://bissestudio.ch
