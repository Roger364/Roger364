# Roger Briguet — Bisse Studio

> [🇬🇧 English](README.md) · 🇫🇷 Français (résumé)

**Outils Windows locaux, réversibles et mesurés** + **apps mobiles privacy-first**.  
Tout reste sur la machine de l’utilisateur : aucune donnée envoyée, aucune dépendance cloud obligatoire.

## 🧰 Open source (outils Windows)

| Projet | Ce qu’il fait | Stack |
|---|---|---|
| [diskmap](https://github.com/Roger364/diskmap) | Explorateur d’espace disque : taille, dernière activité, suppression réversible par défaut. | Rust |
| [ramscope](https://github.com/Roger364/ramscope) | Inventaire mémoire, services et démarrage Windows ; réglages réversibles. | Rust |
| [ecoclock-rs-web](https://github.com/Roger364/ecoclock-rs-web) | Configurateur web + crate Rust pour underclocker Windows sans pilote noyau. | TypeScript / Rust |
| [hygropoint](https://github.com/Roger364/hygropoint) | Estimation de l’humidité relative à partir de données météo publiques. | TypeScript |

## 📱 Apps & produits

- **SubAware** — gestionnaire d’abonnements mobile (Flutter, Isar, RevenueCat), en test fermé (Google Play).

### Développement Android

- Applications mobiles **Android-first** (Flutter), offline-first et privacy-first : stockage local (Isar), état (Riverpod), monétisation (RevenueCat).
- Cible Play Store (test fermé) pour SubAware ; autres apps en cours de préparation.
- Pratiques : permissions minimales, pas de collecte de données, UX sobre.

- **Bisse Studio** — site vitrine : https://bissestudio.ch

## 🔐 Sécurité & contact

- Signalement de vulnérabilité : voir `SECURITY.md` dans chaque dépôt.
- Contact : contact@bissestudio.ch
