# Roger Briguet — Bisse Studio

> 🇬🇧 English (default) · [🇫🇷 Français](README.fr.md)

**Local, reversible and measured Windows tools** + **privacy-first mobile apps**.  
Everything stays on the user's machine: no data sent, no mandatory cloud dependency.

## 🧰 Open source (Windows tools)

| Project | What it does | Stack |
|---|---|---|
| [diskmap](https://github.com/Roger364/diskmap) | Disk space explorer: size, last activity, reversible deletion by default. | Rust |
| [ramscope](https://github.com/Roger364/ramscope) | Memory, services and startup inventory for Windows; reversible settings, gains labeled measured/estimated/not quantifiable. | Rust |
| [ecoclock-rs-web](https://github.com/Roger364/ecoclock-rs-web) | Web configurator + Rust crate to underclock Windows without a kernel driver. | TypeScript / Rust |
| [hygropoint](https://github.com/Roger364/hygropoint) | Relative humidity estimate from public weather data. | TypeScript |

## 📱 Apps & products (Bisse Studio)

- **SubAware** — mobile subscription manager (Flutter, Isar, RevenueCat), in closed testing (Google Play).

### Android development

- **Android-first** mobile apps (Flutter), offline-first and privacy-first: local storage (Isar), state (Riverpod), monetization (RevenueCat).
- Play Store target (closed testing) for SubAware; other apps in preparation.
- Practices: minimal permissions, no data collection, sober UX.

- **Bisse Studio** — showcase site and app catalog: https://bissestudio.ch

## 🛠️ Practices

- Windows native, read-only by default, reversible actions, gains never invented.
- GitHub Actions CI: fmt, clippy, tests, Playwright probes, releases with SHA-256.
- Honest documentation: limits, incidents and untested areas documented (SECURITY.md, SAFETY.md).

## 🔐 Security & contact

- Vulnerability reporting: see `SECURITY.md` in each repository (private channel).
- Contributions: issues and pull requests welcome.
- Contact: contact@bissestudio.ch
