# AuthBlueprint

> **Your stack. Your architecture. Your authentication.**

CLI et générateur de code source pour intégrer progressivement une authentification dans les applications Node.js.

- **Générateur CLI** : produit du code lisible, maintenable et détenu par le projet cible.
- **Sans service hébergé** : aucune dépendance runtime propriétaire, aucun service AuthBlueprint en production.
- **Intégration progressive** : seule la fonctionnalité demandée et ses prérequis manquants sont générés.

> **Statut du projet : cadrage.** La documentation de conception est consolidée (v1.0). L'implémentation de la CLI n'a pas encore commencé : aucune commande d'installation n'est disponible à ce jour.

---

## 📋 Table des matières

- [🚀 Présentation du projet](#-présentation-du-projet)
- [🧩 Contexte](#-contexte)
- [🎯 Objectifs](#-objectifs)
- [💡 Vision et principes](#-vision-et-principes)
- [👥 Public cible](#-public-cible)
- [📦 Périmètre du MVP](#-périmètre-du-mvp)
- [🧱 Architecture](#-architecture)
- [🧰 Stack et compatibilité](#-stack-et-compatibilité)
- [🔧 Configuration](#-configuration)
- [🔐 Sécurité](#-sécurité)
- [📚 Documentation](#-documentation)
- [🌿 Workflow Git](#-workflow-git)
- [🧭 Points ouverts et prochaines étapes](#-points-ouverts-et-prochaines-étapes)
- [🤝 Contribution](#-contribution)
- [📄 Licence](#-licence)

---

## 🚀 Présentation du projet

AuthBlueprint est une **CLI et un générateur de code source** distribué via npm. Il aide les développeurs à intégrer une authentification dans leurs applications Node.js en générant du code lisible et maintenable.

Le code généré vit dans le dépôt du développeur : il peut être lu, modifié et maintenu indépendamment de l'outil. AuthBlueprint n'est pas un service d'authentification hébergé et n'impose aucune bibliothèque runtime obligatoire.

| Élément | Description |
|---|---|
| **Distribution** | Package npm + CLI |
| **Moment d'intervention** | Génération et mises à jour uniquement |
| **Propriété du code** | Projet cible |
| **Runtime** | Code généré + dépendances open source choisies |
| **Service hébergé** | Aucun |

---

## 🧩 Contexte

La mise en place d'une authentification exige de coordonner de nombreuses responsabilités : validation des entrées, persistance, hachage des mots de passe, OTP, JWT, sessions, envoi d'e-mails, gestion des erreurs et tests. Les implémentations manuelles sont répétitives et deviennent facilement incohérentes d'un projet à l'autre.

Le problème est accentué par la diversité des pratiques : langages, frameworks, ORM et organisations architecturales diffèrent. Une solution qui impose une structure unique ne répond donc pas à tous les besoins.

AuthBlueprint vise à accélérer cette mise en place sans enfermer le développeur dans une architecture opaque ou dans un service externe.

---

## 🎯 Objectifs

Le projet est réussi si un développeur peut :

1. **Détecter** ou sélectionner correctement le contexte de son projet ;
2. **Générer** une fonctionnalité d'authentification isolée et ses prérequis ;
3. **Comprendre** les fichiers et les responsabilités produits ;
4. **Exécuter** les migrations et les tests générés ;
5. **Personnaliser** le code sans que les générations ultérieures détruisent ses changements.

> **Objectif du MVP** : générer une authentification de base dans un projet Node.js/Express, avec persistance PostgreSQL via Prisma, vérification d'adresse e-mail par OTP, connexion et renouvellement d'access token.

---

## 💡 Vision et principes

| # | Principe | Engagement |
|---|---|---|
| 1 | **Code détenu par le développeur** | Le code généré appartient au projet cible. |
| 2 | **Génération incrémentale** | Seule la fonctionnalité demandée et ses prérequis manquants sont générés. |
| 3 | **Respect du projet existant** | Structure, conventions et outillage déjà en place sont détectés. |
| 4 | **Pas d'écrasement silencieux** | Les fichiers existants et les modifications manuelles sont protégés. |
| 5 | **Architecture explicite** | Responsabilités des couches définies, dépendances acycliques. |
| 6 | **Configuration centralisée** | Les variables d'environnement sont lues et validées à un point unique. |
| 7 | **Extensibilité maîtrisée** | Les adaptateurs préparent l'avenir sans annoncer des intégrations indisponibles. |

---

## 👥 Public cible

Développeurs Node.js qui souhaitent :

- initialiser une base d'authentification dans un nouveau projet ;
- ajouter l'authentification à une application Express existante ;
- choisir JavaScript ou TypeScript et CommonJS ou ESM ;
- conserver la maîtrise du code et de l'architecture générés.

### Contextes de génération

| Contexte | Comportement |
|---|---|
| **Dossier vide** | Initialisation d'un socle de projet. |
| **Projet Node.js existant** | Détection de l'environnement et des conventions. |
| **Application Express existante** | Intégration sans réorganisation arbitraire du projet. |

La détection automatique est privilégiée. En cas d'ambiguïté (plusieurs lockfiles, configuration incertaine), AuthBlueprint demande une clarification plutôt que de choisir arbitrairement.

---

## 📦 Périmètre du MVP

### ✨ Fonctionnalités

- Inscription et normalisation de l'adresse e-mail (`trim` + minuscules, unicité sur la valeur normalisée).
- Hachage et vérification des mots de passe avec **Argon2id**.
- Vérification de l'adresse e-mail par **OTP** envoyé via un adaptateur **SMTP**.
- Connexion, émission d'un **access token** et d'un **refresh token**.
- Renouvellement de l'access token via `POST /api/v1/auth/refresh`.
- Création d'une entrée `UserSession` à chaque connexion.
- Validation des entrées avec **Joi**.
- Gestion centralisée des erreurs HTTP et enveloppes de réponse uniformes.
- Tests générés avec chaque fonctionnalité.
- Configuration centralisée validée au démarrage et logs structurés avec **Pino**.

### 🛣️ Routes

Préfixe par défaut : `/api/v1/auth` (configurable).

| Méthode | Route | Fonction |
|:---:|---|---|
| `POST` | `/register` | Inscription |
| `POST` | `/verify-email` | Vérification OTP |
| `POST` | `/resend-otp` | Renvoi OTP |
| `POST` | `/login` | Connexion |
| `POST` | `/refresh` | Émission d'un nouvel access token |

### 🔑 OTP

| Paramètre | Valeur par défaut |
|---|---:|
| Longueur | 6 chiffres |
| Expiration | 300 s |
| Tentatives de vérification | 5 |
| Cooldown avant renvoi | 60 s |
| Renvois maximum | 3 |
| Fenêtre de renvoi | 900 s |

Un seul OTP actif par utilisateur et par usage ; chaque nouvel OTP invalide le précédent. Seul le hash HMAC-SHA-256 de l'OTP est stocké (`OTP_HASH_SECRET`).

### 🎫 Jetons et sessions

| Jeton | Durée | Signature |
|---|---:|---|
| Access token | 900 s (15 min) | HS256, `jose`, `JWT_ACCESS_SECRET` |
| Refresh token | 604 800 s (7 jours) | HS256, `jose`, `JWT_REFRESH_SECRET` |

- Deux secrets distincts, générés indépendamment avec `crypto.randomBytes(64)` pour un nouveau projet.
- `POST /refresh` vérifie la signature, le type, la session associée et son expiration, puis émet **uniquement** un nouvel access token.
- Pas de rotation ni d'expiration glissante dans le MVP.
- Transport configurable : **web** (access token en JSON, refresh token en cookie `HttpOnly`) ou **mobile** (les deux jetons en JSON).
- Access token transmis via `Authorization: Bearer <token>`.
- Protection CSRF par validation stricte de l'en-tête `Origin` (pas de double-submit cookie dans le MVP).

### 🚫 Exclusions

| Domaine | Hors périmètre MVP |
|---|---|
| Sessions | Logout, révocation, logout par appareil, limite du nombre de sessions |
| Compte | Modification d'e-mail, suppression de compte |
| Jetons | Rotation du refresh token, expiration glissante |
| CSRF | Double-submit cookie |
| Données | Bases autres que PostgreSQL |
| E-mail | Fournisseurs autres que SMTP comme intégration initiale |

---

## 🧱 Architecture

Deux organisations sont prises en charge, avec des responsabilités logiques constantes.

| Organisation | Principe |
|---|---|
| **Layered** | Fichiers regroupés par couche. |
| **Feature-based** | Fichiers regroupés par fonctionnalité, puis par couche (ex. `modules/auth/`). |

```text
src/
├── config/          # Configuration centralisée
├── errors/          # AppError, codes et factories
├── middlewares/     # Validation, erreurs, middlewares dédiés
├── integrations/    # Adaptateurs externes (SMTP, …)
├── controllers/     # Frontière HTTP
├── services/        # Orchestration des cas d'utilisation
├── repositories/    # Accès aux données
├── helpers/         # Opérations qui allègent les services
├── builders/        # Assemblage des données à persister
├── rules/           # Règles métier isolées
├── validators/      # Schémas Joi
├── utils/           # Fonctions techniques réutilisables
└── lib/             # Infrastructure partagée (logger, …)
```

### Conventions

- Dossiers de couche au **pluriel**, fichiers au format `nomFonctionnel.nomCouche.js` (ex. `auth.controller.js`).
- Les controllers gèrent la frontière HTTP et ne contiennent pas de règles métier.
- Les services orchestrent sans règles métier et ne s'appellent pas entre eux.
- Les repositories ne font que l'accès aux données et ne s'appellent pas entre eux.
- Les règles métier vivent dans `rules`/`helpers`, sans accès DB ni fournisseur externe.
- Seul le module de configuration lit `process.env`.
- Le graphe de dépendances reste **acyclique**.
- Aucun fichier existant n'est écrasé silencieusement : aperçu, confirmation et manifeste local suivent l'état des fichiers.

---

## 🧰 Stack et compatibilité

| Composant | Nouveau projet | Projet existant |
|---|---|---|
| Node.js | 22 LTS minimum | 22 LTS minimum (support officiel) |
| Express | 5.x | 4.x et 5.x |
| Prisma | 7.x | 6.x et 7.x |
| PostgreSQL | 15+ | 15+ |

| Besoin | Technologie |
|---|---|
| ORM | Prisma |
| Base de données | PostgreSQL |
| Validation | Joi |
| JWT | jose |
| Hachage mot de passe | argon2 (Argon2id) |
| Logging | Pino |
| E-mail initial | SMTP via adaptateur |

- **Gestionnaires de paquets** : npm, pnpm et Yarn — détection par lockfile, npm par défaut, confirmation si plusieurs lockfiles.
- **Langages et modules** : JavaScript, TypeScript, CommonJS et ESM — JavaScript + CommonJS par défaut pour un dossier vide, aucune conversion implicite.
- **PostgreSQL** est le seul moteur officiellement supporté au MVP.

---

## 🔧 Configuration

- Un module central (`src/config`) lit et valide les variables au démarrage ; une configuration invalide **bloque le démarrage**.
- `.env.example` documente les clés sans secrets ; `.env` n'est jamais commité.
- Les secrets ne sont jamais générés ou remplacés sans confirmation explicite.
- Le projet cible est configurable via `authblueprint.config.json`.

| Groupe | Variables principales | Rôle |
|---|---|---|
| OTP | `OTP_LENGTH`, `OTP_EXPIRES_IN`, `OTP_MAX_ATTEMPTS`, `OTP_RESEND_*`, `OTP_HASH_SECRET` | Codes de vérification |
| JWT | `ACCESS_TOKEN_EXPIRES_IN`, `REFRESH_TOKEN_EXPIRES_IN`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | Signature et durées des jetons |
| SMTP | `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | Envoi des OTP |
| Environnement | `NODE_ENV`, niveau de log, origines autorisées | Exécution et sécurité |
| Projet | `authblueprint.config.json` | Architecture, langage, modules, chemins, préfixe API, transport |

> Détail complet des variables, cookies et règles de sécurité : [`docs/reference/configuration.md`](docs/reference/configuration.md).

---

## 🔐 Sécurité

| Mesure | Mise en œuvre |
|---|---|
| Mots de passe | Argon2id, jamais persistés ni journalisés en clair |
| OTP | Hash HMAC-SHA-256 avec `OTP_HASH_SECRET`, un seul OTP actif |
| JWT | HS256, secrets distincts access/refresh, expiration explicite |
| Refresh | Session vérifiée (existence, propriétaire, révocation, expiration) |
| CSRF | Contrôle strict de `Origin` sur les requêtes sensibles |
| Secrets | Validation au démarrage, masquage dans les logs, `.env` ignoré |
| Erreurs | Frontière HTTP unique, pas de stack trace ni de détail interne en production |
| Logs | Pino structuré, redaction des mots de passe, OTP, jetons et en-têtes sensibles |

---

## 📚 Documentation

Index complet : [`docs/README.md`](docs/README.md).

| Document | Contenu | Lien |
|---|---|---|
| Vision produit | Vision, principes, public, frontière runtime | [`vision.md`](docs/product/vision.md) |
| Périmètre du MVP | Fonctionnalités, OTP, JWT, routes, exclusions | [`mvp.md`](docs/product/mvp.md) |
| Architecture | Structures, responsabilités, nommage | [`architecture-conventions.md`](docs/architecture/architecture-conventions.md) |
| Décisions (ADR) | Décisions validées et points ouverts | [`technical-decisions.md`](docs/decisions/technical-decisions.md) |
| Configuration | Variables, secrets, cookies, `authblueprint.config.json` | [`configuration.md`](docs/reference/configuration.md) |
| Compatibilité | Versions, gestionnaires de paquets, matrice | [`compatibility.md`](docs/reference/compatibility.md) |
| Contribution | Workflow Git et règles de documentation | [`CONTRIBUTING.md`](CONTRIBUTING.md) |

---

## 🌿 Workflow Git

| Branche | Rôle |
|---|---|
| `main` | **Production** — code stable et déployé. |
| `staging` | **Pré-production** — recette des fonctionnalités validées. |
| `develop` | **Intégration** — base de travail courante. |
| `feature/*`, `fix/*`, `docs/*`, `chore/*` | **Développement** — une branche par tâche, créée depuis `develop`. |

```text
feature/* ──PR──▶ develop ──▶ staging ──▶ main
```

1. Créer une branche `feature/…`, `fix/…`, `docs/…` ou `chore/…` depuis `develop`.
2. Réaliser la tâche sur cette branche uniquement.
3. Créer **un commit par tâche** au format `type(scope): description`.
4. Vérifier le formatage et relancer les tests.
5. Pousser la branche avec `-u` à la première publication, puis ouvrir une Pull Request.

Les agents IA ne travaillent jamais directement sur `develop`. Les règles détaillées sont dans [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 🧭 Points ouverts et prochaines étapes

Le registre ADR documente les décisions validées et les sujets non tranchés (ADR-027) :

- framework de tests et conventions de placement ;
- paramètres de coût Argon2id ;
- stratégie exacte de contrainte et d'atomicité pour un OTP actif unique ;
- politique précise pour `Origin` absent et méthodes/chemins sensibles supplémentaires ;
- politique de réponse concernant les erreurs d'authentification et l'énumération d'e-mails ;
- schéma exact de `authblueprint.config.json` et du manifeste ;
- stratégie de migration et de résolution de conflits du manifeste.

| Étape | Statut |
|---|---|
| Cadrage produit et technique v1.0 | ✅ Terminé |
| Spécifications détaillées (CLI, authentification) | ⏳ À rédiger |
| Implémentation de la CLI et des templates | ⏳ À venir |
| Tests et publication npm | ⏳ À venir |

---

## 🤝 Contribution

Les règles de workflow Git, de convention de commits et de mise à jour de la documentation sont décrites dans [CONTRIBUTING.md](CONTRIBUTING.md).

```text
type(scope): description
```

Types autorisés : `feat`, `fix`, `docs`, `chore`, `refactor`, `test`.

---

## 📄 Licence

Distribué sous licence [MIT](LICENSE).

---

<div align="center">

**AuthBlueprint** — *Your stack. Your architecture. Your authentication.*

Dernière mise à jour : 15 décembre 2026 · Version documentaire : 1.0

</div>
