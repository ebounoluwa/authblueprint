# AuthBlueprint

> **Your stack. Your architecture. Your authentication.**

[![Licence](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)
[![Statut](https://img.shields.io/badge/statut-cadrage-orange)](#-statut)
[![Documentation](https://img.shields.io/badge/documentation-v3.6-informational)](docs/README.md)

AuthBlueprint est une **CLI et un générateur de code source** distribué via npm. Il intègre progressivement une authentification dans les applications Node.js en produisant du code lisible, maintenable et **détenu par le projet cible**.

Ce n'est pas un service d'authentification hébergé : aucune dépendance runtime propriétaire, aucun service AuthBlueprint en production.

---

## 📌 Statut

> **Cadrage.** Les spécifications CLI **v1.0** sont finalisées et constituent la baseline normative d'implémentation. Les documents produit, architecture, décisions et références sont actifs dans [`docs/product/`](docs/product/) et [`docs/architecture/`](docs/architecture/). Les contrats normatifs de configuration, du manifeste local, de leur cycle de vie, des ports/adaptateurs et de la transaction sont publiés dans [`docs/specifications/`](docs/specifications/). Le contrat du système de templates (B5) est publié avec quatre décisions à valider ; la structure d'implémentation de la CLI (B6) est publiée comme proposition à valider. La [feuille de route documentaire](docs/internal/documentation-roadmap-v1.2.md) organise les travaux et décisions restants. Le protocole interne de mise à jour reste actif dans [`docs/internal/`](docs/internal/ai-update-protocol.md). Les anciennes versions remplacées sont conservées dans [`docs/archive/`](docs/archive/README.md). L'implémentation de la CLI n'a pas encore commencé : aucune commande d'installation n'est disponible à ce jour.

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

> Compatibilité : [`docs/product/compatibility.md`](docs/product/compatibility.md).
> Architecture et conventions : [`docs/architecture/architecture-conventions.md`](docs/architecture/architecture-conventions.md).

---

## 📚 Documentation

Index actif : [`docs/README.md`](docs/README.md).

**Spécifications CLI v1.0 (baseline normative)**

| Document | Contenu |
|---|---|
| [Spécification CLI](docs/specifications/cli-specification-v1.0.md) | Commandes, modes, protections, transactions, codes de sortie |
| [Décisions d'architecture CLI](docs/specifications/cli-architecture-decisions-v1.0.md) | Couches, dépendances, ports, planification, exécution |
| [ProjectContext](docs/specifications/project-context-spec-v1.0.md) | Schéma normalisé, invariants, builder, validator |
| [Détecteurs ProjectContext](docs/specifications/project-context-detectors-spec-v1.0.md) | Contrats des sept détecteurs, priorités, snapshot |
| [Revue finale interdocumentaire](docs/reviews/FINAL-CROSS-DOCUMENT-REVIEW.md) | Résultats de la revue et décisions de fermeture |

**Contrats normatifs P1**

| Document | Contenu |
|---|---|
| [Schéma de configuration](docs/specifications/authblueprint-config-schema-v1.0.md) | Schéma exact de `authblueprint.config.json`, types, défauts, validation, exemples |
| [Schéma du manifeste local](docs/specifications/authblueprint-manifest-schema-v1.0.md) | Schéma exact de `authblueprint.manifest.json`, features, fichiers, empreintes, packages |
| [Cycle de vie configuration et manifeste](docs/specifications/configuration-and-manifest-lifecycle.md) | États, préconditions, cohérence croisée, mise à jour, corruption et récupération |
| [Contrats internes des ports et adaptateurs](docs/specifications/cli-internal-contracts-spec-v1.0.md) | Signatures JSDoc, contrats des sept ports, erreurs, entrées/sorties et invariants |
| [Plan de changement et transaction](docs/specifications/change-plan-and-transaction-spec-v1.0.md) | Schéma du `ChangePlan`, journal, staging, revalidation, commit, rollback, limites et reprise |

**Contrats P2 (organisation CLI)**

| Document | Contenu |
|---|---|
| [Système de templates](docs/specifications/template-system-spec-v1.0.md) | Catalogue, contexte de rendu, déterminisme, sécurité, staging transactionnel — quatre décisions à valider |
| [Structure d'implémentation de la CLI](docs/specifications/cli-implementation-structure.md) | Arborescence cible, modules, responsabilités, points d'entrée, règles d'import, tests — proposition à valider |

**Documents produit et architecture actifs**

| Document | Contenu |
|---|---|
| [Vision produit](docs/product/vision.md) | Vision, principes, public cible |
| [Périmètre du MVP](docs/product/mvp.md) | Catalogue canonique, OTP, JWT, routes |
| [Architecture et conventions](docs/architecture/architecture-conventions.md) | Couches, nommage, dépendances du code généré |
| [Décisions techniques (ADR)](docs/architecture/technical-decisions.md) | Décisions validées et points ouverts |
| [Configuration](docs/product/configuration.md) | Variables, secrets, cookies |
| [Compatibilité](docs/product/compatibility.md) | Versions, gestionnaires de paquets, langages et modules |

**Processus et historique**

| Document | Contenu |
|---|---|
| [Archive](docs/archive/README.md) | Ancienne spécification CLI v0.3 et ancien rapport de revue v1.2 |
| [Feuille de route documentaire](docs/internal/documentation-roadmap-v1.2.md) | Inventaire, domaines A à G, décisions ouvertes, phases P0 à P6 |
| [Protocole interne](docs/internal/ai-update-protocol.md) | Intégration, version documentaire, release |
| [Historique](CHANGELOG.md) | Versions documentaires et évolutions |

---

## 🧭 Feuille de route

| Étape | Statut |
|---|---|
| Cadrage produit et technique (v1.2) | ✅ Terminé |
| Documentation interne et protocole (v2.0) | ✅ Terminé |
| Spécifications CLI, architecture et ProjectContext (v1.0) | ✅ Terminé |
| Réorganisation de la documentation active (v3.0) | ✅ Terminé |
| Schémas de configuration et du manifeste local (v3.2) | ✅ Terminé |
| Cycle de vie configuration/manifeste (v3.3) | ✅ Terminé |
| Contrats transverses P1 : ports, adaptateurs et transaction (v3.4) | ✅ Terminé |
| Système de templates (B5, P2) | ✅ Publié — 4 décisions À VALIDER |
| Structure d'implémentation de la CLI (B6, P2) | 📝 Proposition à valider |
| Architecture du code généré et modèle de données (E1/F4, P2) | ⏳ À rédiger |
| Spécifications détaillées des 4 features MVP (P3) | ⏳ À rédiger |
| Sécurité, intégrations et stratégie de tests (P4) | ⏳ À rédiger |
| Revue de cohérence croisée et corrections (P5) | ⏳ À réaliser |
| Dossier de transfert à l'IA de codage (P6) | ⏳ À réaliser |
| Implémentation de la CLI et des templates | ⏳ À venir |
| Tests et publication npm | ⏳ À venir |

> Feuille de route documentaire détaillée (P0 à P6 et critères de préparation) : [`docs/internal/documentation-roadmap-v1.2.md`](docs/internal/documentation-roadmap-v1.2.md).
> Sujets ouverts et décisions : [`docs/architecture/technical-decisions.md`](docs/architecture/technical-decisions.md).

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

Dernière mise à jour : 19 décembre 2026 · Version documentaire : 3.6

</div>
