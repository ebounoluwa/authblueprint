# AuthBlueprint

> **Your stack. Your architecture. Your authentication.**

[![Licence](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)
[![Statut](https://img.shields.io/badge/statut-cadrage-orange)](#-statut)
[![Documentation](https://img.shields.io/badge/documentation-v1.2-informational)](docs/README.md)

AuthBlueprint est une **CLI et un générateur de code source** distribué via npm. Il intègre progressivement une authentification dans les applications Node.js en produisant du code lisible, maintenable et **détenu par le projet cible**.

Ce n'est pas un service d'authentification hébergé : aucune dépendance runtime propriétaire, aucun service AuthBlueprint en production.

---

## 📌 Statut

> **Cadrage.** La documentation de conception est consolidée en **v1.2**. L'implémentation de la CLI n'a pas encore commencé : aucune commande d'installation n'est disponible à ce jour.

---

## 📋 Sommaire

- [Ce que fait AuthBlueprint](#-ce-que-fait-authblueprint)
- [Périmètre du MVP](#-périmètre-du-mvp)
- [Stack](#-stack)
- [Documentation](#-documentation)
- [Feuille de route](#-feuille-de-route)
- [Contribution](#-contribution)
- [Licence](#-licence)

---

## 🚀 Ce que fait AuthBlueprint

AuthBlueprint s'intègre dans trois contextes :

| Contexte | Comportement |
|---|---|
| **Dossier vide** | Initialise un socle de projet. |
| **Projet Node.js existant** | Détecte l'environnement et les conventions. |
| **Application Express existante** | Intègre les composants sans réorganiser le projet. |

- **Génération incrémentale** : seule la fonctionnalité demandée et ses prérequis manquants sont produits.
- **Pas d'écrasement silencieux** : les fichiers existants et les modifications manuelles sont protégés.
- **Architecture explicite** : Layered ou Feature-based, avec des dépendances acycliques.

> Vision, principes et public cible : [`docs/product/vision.md`](docs/product/vision.md).

---

## 🎯 Périmètre du MVP

- Inscription, normalisation de l'e-mail et hachage **Argon2id**.
- Vérification d'e-mail par **OTP** via SMTP, connexion et **refresh token**.
- Validation **Joi**, erreurs HTTP centralisées et logs **Pino**.
- Routes sous `/api/v1/auth` : `register`, `verify-email`, `resend-otp`, `login`, `refresh`.
- Persistance **PostgreSQL** via **Prisma** (`User`, `EmailVerification`, `UserSession`).

> Détails fonctionnels, routes et exclusions : [`docs/product/mvp.md`](docs/product/mvp.md).

---

## 🧱 Stack

- **Node.js** 22 LTS · **Express** 5 (4 et 5 pour l'existant) · **Prisma** 7 (6 et 7 pour l'existant) · **PostgreSQL** 15+
- **jose** (JWT HS256) · **argon2** · **Joi** · **Pino** · adaptateur **SMTP**
- **npm**, **pnpm**, **Yarn** · **JavaScript/TypeScript** · **CommonJS/ESM**

> Compatibilité : [`docs/reference/compatibility.md`](docs/reference/compatibility.md).
> Architecture et conventions : [`docs/architecture/architecture-conventions.md`](docs/architecture/architecture-conventions.md).

---

## 📚 Documentation

Index complet : [`docs/README.md`](docs/README.md).

| Document | Contenu |
|---|---|
| [Vision produit](docs/product/vision.md) | Vision, principes, public cible |
| [Périmètre du MVP](docs/product/mvp.md) | Fonctionnalités, OTP, JWT, routes |
| [Architecture](docs/architecture/architecture-conventions.md) | Couches, nommage, dépendances |
| [Décisions (ADR)](docs/decisions/technical-decisions.md) | Décisions validées et points ouverts |
| [Configuration](docs/reference/configuration.md) | Variables, secrets, cookies |
| [Compatibilité](docs/reference/compatibility.md) | Versions et gestionnaires de paquets |
| [Historique](docs/CHANGELOG.md) | Versions documentaires et évolutions |
| [Spécification CLI](docs/specifications/cli-specification.md) | Commandes, modes, protections, codes de sortie (v0.3) |
| [Protocole interne](docs/internal/ai-update-protocol.md) | Intégration, version documentaire, release |

---

## 🧭 Feuille de route

| Étape | Statut |
|---|---|
| Cadrage produit et technique (v1.1) | ✅ Terminé |
| Documentation interne et protocole (v1.2) | ✅ Terminé |
| Spécification de la CLI (v0.3) | ✅ Terminé |
| Spécifications détaillées restantes (authentification, technique) | ⏳ À rédiger |
| Implémentation de la CLI et des templates | ⏳ À venir |
| Tests et publication npm | ⏳ À venir |

> Sujets ouverts et décisions : [`docs/decisions/technical-decisions.md`](docs/decisions/technical-decisions.md).

---

## 🤝 Contribution

Une branche par tâche depuis `develop`, un commit par tâche au format `type(scope): description`, formatage et tests avant commit, puis push avec `-u`.

> Workflow complet : [`CONTRIBUTING.md`](CONTRIBUTING.md).
> Intégration et release : [`docs/internal/ai-update-protocol.md`](docs/internal/ai-update-protocol.md).

---

## 📄 Licence

Distribué sous licence [MIT](LICENSE).

---

<div align="center">

**AuthBlueprint** — *Your stack. Your architecture. Your authentication.*

Dernière mise à jour : 16 décembre 2026 · Version documentaire : 1.2

</div>
