# AuthBlueprint

> **Your stack. Your architecture. Your authentication.**

[![Licence](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)
[![Statut](https://img.shields.io/badge/statut-cadrage-orange)](#-statut)
[![Documentation](https://img.shields.io/badge/documentation-v2.0-informational)](docs/README.md)

AuthBlueprint est une **CLI et un générateur de code source** distribué via npm. Il intègre progressivement une authentification dans les applications Node.js en produisant du code lisible, maintenable et **détenu par le projet cible**.

Ce n'est pas un service d'authentification hébergé : aucune dépendance runtime propriétaire, aucun service AuthBlueprint en production.

---

## 📌 Statut

> **Cadrage.** Les spécifications CLI **v1.0** sont finalisées et la documentation de conception est consolidée en **v2.0**. L'implémentation de la CLI n'a pas encore commencé : aucune commande d'installation n'est disponible à ce jour.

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

**Références produit v1.2**

| Document | Contenu |
|---|---|
| [Vision produit](docs/product/vision.md) | Vision, principes, public cible |
| [Périmètre du MVP](docs/product/mvp.md) | Fonctionnalités, OTP, JWT, routes |
| [Architecture](docs/architecture/architecture-conventions.md) | Couches, nommage, dépendances |
| [Décisions (ADR)](docs/decisions/technical-decisions.md) | Décisions validées et points ouverts |
| [Configuration](docs/reference/configuration.md) | Variables, secrets, cookies |
| [Compatibilité](docs/reference/compatibility.md) | Versions et gestionnaires de paquets |

**Spécifications CLI v1.0 (baseline)**

| Document | Contenu |
|---|---|
| [Spécification CLI](docs/specifications/cli-specification-v1.0.md) | Commandes, modes, protections, transactions, codes de sortie |
| [Décisions d'architecture CLI](docs/specifications/cli-architecture-decisions-v1.0.md) | Couches, dépendances, ports, planification, exécution |
| [ProjectContext](docs/specifications/project-context-spec-v1.0.md) | Schéma normalisé, invariants, builder, validator |
| [Détecteurs ProjectContext](docs/specifications/project-context-detectors-spec-v1.0.md) | Contrats des sept détecteurs, priorités, snapshot |
| [Revue finale interdocumentaire](docs/reviews/FINAL-CROSS-DOCUMENT-REVIEW.md) | Résultats de la revue et décisions de fermeture |

**Processus et historique**

| Document | Contenu |
|---|---|
| [Protocole interne](docs/internal/ai-update-protocol.md) | Intégration, version documentaire, release |
| [Historique](CHANGELOG.md) | Versions documentaires et évolutions |
| [Archive v1.2](archive/docs-v1.2/README.md) | Ancienne documentation et spec CLI v0.3 |

---

## 🧭 Feuille de route

| Étape | Statut |
|---|---|
| Cadrage produit et technique (v1.2) | ✅ Terminé |
| Documentation interne et protocole (v2.0) | ✅ Terminé |
| Spécifications CLI, architecture et ProjectContext (v1.0) | ✅ Terminé |
| Spécifications détaillées restantes (authentification) | ⏳ À rédiger |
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

Dernière mise à jour : 18 décembre 2026 · Version documentaire : 2.0

</div>
