# Roger Briguet — Bisse Studio

> 🇬🇧 English (default) · [🇫🇷 Français](README.fr.md)

**Outils Windows locaux, réversibles et mesurés** + **apps mobiles privacy-first**.  
Tout reste sur la machine de l’utilisateur : aucune donnée envoyée, aucune dépendance cloud obligatoire.

## 🧰 Open source (outils Windows)

| Projet | Ce qu’il fait | Stack |
|---|---|---|
| [diskmap](https://github.com/Roger364/diskmap) | Explorateur d’espace disque : taille, dernière activité, suppression réversible par défaut. | Rust |
| [ramscope](https://github.com/Roger364/ramscope) | Inventaire mémoire, services et démarrage Windows ; réglages réversibles, gains étiquetés mesuré/estimé/non chiffrable. | Rust |
| [ecoclock-rs-web](https://github.com/Roger364/ecoclock-rs-web) | Configurateur web + crate Rust pour underclocker Windows sans pilote noyau. | TypeScript / Rust |
| [hygropoint](https://github.com/Roger364/hygropoint) | Estimation de l’humidité relative à partir de données météo publiques. | TypeScript |

## 📱 Apps & produits (Bisse Studio)

- **SubAware** — gestionnaire d’abonnements mobile (Flutter, Isar, RevenueCat), en test fermé (Google Play).

### Développement Android

- Applications mobiles **Android-first** (Flutter), offline-first et privacy-first : stockage local (Isar), état (Riverpod), monétisation (RevenueCat).
- Cible Play Store (test fermé) pour SubAware ; autres apps en cours de préparation.
- Pratiques : permissions minimales, pas de collecte de données, UX sobre.

- **Bisse Studio** — site vitrine et catalogue apps : https://bissestudio.ch

## 🛠️ Pratiques

- Windows natif, lecture seule par défaut, actions réversibles, gains jamais inventés.
- CI GitHub Actions : fmt, clippy, tests, sondes Playwright, releases avec SHA-256.
- Documentation honnête : limites, incidents et non-testé documentés (SECURITY.md, SAFETY.md).

## 🔐 Sécurité & contact

- Signalement de vulnérabilité : voir `SECURITY.md` dans chaque dépôt (canal privé).
- Contributions : issues et pull requests bienvenues.
- Contact : contact@bissestudio.ch
