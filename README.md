# AuthBlueprint

> **Your stack. Your architecture. Your authentication.**

AuthBlueprint est une **CLI et un générateur de code source** distribué via npm. Il intègre progressivement une authentification dans les applications Node.js en produisant du code lisible, maintenable et **détenu par le projet cible**.

- **Génération incrémentale** : uniquement la fonctionnalité demandée et ses prérequis.
- **Sans service hébergé** : aucune dépendance runtime propriétaire.
- **Respect du projet existant** : détection des conventions et protection des fichiers.

> **Statut : cadrage.** Documentation v1.0 consolidée ; la CLI n'est pas encore implémentée.

---

## 📋 Sommaire

- [Présentation](#-présentation)
- [Périmètre du MVP](#-périmètre-du-mvp)
- [Stack](#-stack)
- [Documentation](#-documentation)
- [Workflow Git](#-workflow-git)
- [Contribution](#-contribution)
- [Licence](#-licence)

---

## 🚀 Présentation

AuthBlueprint cible trois contextes : **dossier vide**, **projet Node.js existant** et **application Express existante**. La détection automatique est privilégiée ; en cas d'ambiguïté, l'outil demande une clarification.

Le code généré appartient au développeur et reste indépendant de l'outil. Aucun service AuthBlueprint n'est requis en production.

> Vision, principes et public cible : [`docs/product/vision.md`](docs/product/vision.md).

---

## 🎯 Périmètre du MVP

- Inscription, normalisation de l'e-mail et hachage **Argon2id**.
- Vérification d'e-mail par **OTP** (SMTP), connexion et **refresh token**.
- Validation **Joi**, erreurs HTTP centralisées, logs **Pino**.
- Routes sous `/api/v1/auth` : `register`, `verify-email`, `resend-otp`, `login`, `refresh`.
- Persistance **PostgreSQL** via **Prisma** (modèles `User`, `EmailVerification`, `UserSession`).

> Détails fonctionnels, routes et exclusions : [`docs/product/mvp.md`](docs/product/mvp.md).
> Variables, secrets et cookies : [`docs/reference/configuration.md`](docs/reference/configuration.md).
> Décisions et points ouverts : [`docs/decisions/technical-decisions.md`](docs/decisions/technical-decisions.md).

---

## 🧱 Stack

- **Node.js** 22 LTS · **Express** 5 (4 et 5 pour l'existant) · **Prisma** 7 (6 et 7 pour l'existant) · **PostgreSQL** 15+
- **jose** (JWT HS256) · **argon2** · **Joi** · **Pino** · adaptateur **SMTP**
- **npm**, **pnpm**, **Yarn** · **JavaScript/TypeScript** · **CommonJS/ESM**
- Architectures **Layered** et **Feature-based**

> Matrice complète : [`docs/reference/compatibility.md`](docs/reference/compatibility.md).
> Responsabilités des couches et conventions : [`docs/architecture/architecture-conventions.md`](docs/architecture/architecture-conventions.md).

---

## 📚 Documentation

Index complet : [`docs/README.md`](docs/README.md).

| Document | Lien |
|---|---|
| Vision produit | [`vision.md`](docs/product/vision.md) |
| Périmètre du MVP | [`mvp.md`](docs/product/mvp.md) |
| Architecture et conventions | [`architecture-conventions.md`](docs/architecture/architecture-conventions.md) |
| Décisions techniques (ADR) | [`technical-decisions.md`](docs/decisions/technical-decisions.md) |
| Configuration | [`configuration.md`](docs/reference/configuration.md) |
| Compatibilité | [`compatibility.md`](docs/reference/compatibility.md) |

---

## 🌿 Workflow Git

```text
feature/* ──PR──▶ develop ──▶ staging ──▶ main
```

Une branche par tâche depuis `develop`, **un commit par tâche** (`type(scope): description`), formatage et tests avant commit, puis push avec `-u`.

> Règles détaillées : [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## 🤝 Contribution

Les règles de contribution et de mise à jour de la documentation sont dans [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## 📄 Licence

[MIT](LICENSE)

---

<div align="center">

**AuthBlueprint** — *Your stack. Your architecture. Your authentication.*

Dernière mise à jour : 15 décembre 2026 · Version documentaire : 1.0

</div>
