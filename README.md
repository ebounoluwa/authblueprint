# AuthBlueprint

> **Your stack. Your architecture. Your authentication.**

**Statut : cadrage.** Ce dépôt contient la documentation de conception consolidée (v1.0). L'implémentation de la CLI n'a pas encore commencé : aucune commande d'installation n'est disponible à ce jour.

## Sommaire

1. [Présentation du projet](#présentation-du-projet)
2. [Contexte](#contexte)
3. [Objectifs](#objectifs)
4. [Vision et principes](#vision-et-principes)
5. [Public cible](#public-cible)
6. [Périmètre du MVP](#périmètre-du-mvp)
7. [Architecture](#architecture)
8. [Stack et compatibilité](#stack-et-compatibilité)
9. [Configuration](#configuration)
10. [Documentation](#documentation)
11. [Points ouverts et prochaines étapes](#points-ouverts-et-prochaines-étapes)
12. [Contribution](#contribution)
13. [Licence](#licence)

## Présentation du projet

AuthBlueprint est une **CLI et un générateur de code source** distribué via npm. Il aide les développeurs à intégrer progressivement une authentification dans leurs applications Node.js en générant du code lisible, maintenable et **entièrement détenu par le projet cible**.

AuthBlueprint n'est pas un service d'authentification hébergé et n'impose aucune dépendance runtime propriétaire. Le code généré vit dans votre dépôt : vous pouvez le lire, le modifier et le maintenir indépendamment de l'outil.

## Contexte

La mise en place d'une authentification exige de coordonner de nombreuses responsabilités : validation des entrées, persistance, hachage des mots de passe, OTP, JWT, sessions, envoi d'e-mails, gestion des erreurs et tests. Les implémentations manuelles sont répétitives et deviennent facilement incohérentes d'un projet à l'autre.

Le problème est accentué par la diversité des pratiques : les équipes n'utilisent pas le même langage, le même framework, le même ORM ni la même organisation architecturale. Une solution qui impose une structure unique ne répond donc pas à tous les besoins.

AuthBlueprint vise à accélérer cette mise en place sans enfermer le développeur dans une architecture opaque ou dans un service externe.

## Objectifs

Le projet est réussi si un développeur peut :

1. détecter ou sélectionner correctement le contexte de son projet ;
2. générer une fonctionnalité d'authentification isolée et ses prérequis ;
3. comprendre les fichiers et les responsabilités produits ;
4. exécuter les migrations et les tests générés ;
5. personnaliser le code sans que les générations ultérieures détruisent ses changements.

L'objectif du MVP est de générer une authentification de base dans un projet Node.js/Express, avec persistance PostgreSQL via Prisma, vérification d'adresse e-mail par OTP, connexion et renouvellement d'access token.

## Vision et principes

1. **Code détenu par le développeur** — le code généré appartient au projet cible.
2. **Génération incrémentale** — seule la fonctionnalité demandée et ses prérequis manquants sont générés.
3. **Respect du projet existant** — structure, conventions et outillage déjà en place sont détectés.
4. **Pas d'écrasement silencieux** — les fichiers existants et les modifications manuelles sont protégés.
5. **Architecture explicite** — responsabilités des couches définies, dépendances acycliques.
6. **Configuration centralisée** — les variables d'environnement sont lues et validées à un point unique.
7. **Extensibilité sans promesse prématurée** — les adaptateurs préparent l'avenir sans annoncer des intégrations non disponibles.

Modèle de produit :

- distribution sous forme de package npm et de CLI ;
- AuthBlueprint n'intervient qu'à la génération et aux mises à jour ;
- le runtime de l'application cible exécute le code généré et les dépendances open source choisies ;
- aucun service AuthBlueprint hébergé n'est requis en production ;
- aucune bibliothèque runtime AuthBlueprint obligatoire dans le MVP.

## Public cible

Développeurs Node.js qui souhaitent :

- initialiser une base d'authentification dans un nouveau projet ;
- ajouter l'authentification à une application Express existante ;
- choisir JavaScript ou TypeScript et CommonJS ou ESM ;
- conserver la maîtrise du code et de l'architecture générés.

Contextes de génération pris en charge :

- **dossier vide** : initialisation d'un socle de projet ;
- **projet Node.js existant** : détection de l'environnement et des conventions ;
- **application Express existante** : intégration sans réorganisation arbitraire du projet.

La détection automatique est privilégiée. En cas d'ambiguïté (plusieurs lockfiles, configuration incertaine), AuthBlueprint demande une clarification au lieu de choisir arbitrairement.

## Périmètre du MVP

### Fonctionnalités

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

### Routes

Préfixe par défaut : `/api/v1/auth` (configurable).

| Méthode | Route | Fonction |
|---|---|---|
| `POST` | `/register` | Inscription |
| `POST` | `/verify-email` | Vérification OTP |
| `POST` | `/resend-otp` | Renvoi OTP |
| `POST` | `/login` | Connexion |
| `POST` | `/refresh` | Émission d'un nouvel access token |

### OTP

| Paramètre | Défaut |
|---|---:|
| Longueur | 6 chiffres |
| Expiration | 300 s |
| Tentatives de vérification | 5 |
| Cooldown avant renvoi | 60 s |
| Renvois maximum | 3 |
| Fenêtre de renvoi | 900 s |

Un seul OTP actif par utilisateur et par usage ; chaque nouvel OTP invalide le précédent. Seul le hash HMAC-SHA-256 de l'OTP est stocké (`OTP_HASH_SECRET`).

### Jetons et sessions

| Jeton | Durée | Signature |
|---|---:|---|
| Access token | 900 s (15 min) | HS256, `jose`, `JWT_ACCESS_SECRET` |
| Refresh token | 604 800 s (7 jours) | HS256, `jose`, `JWT_REFRESH_SECRET` |

- Deux secrets distincts, générés indépendamment avec `crypto.randomBytes(64)` pour un nouveau projet.
- `POST /refresh` vérifie la signature, le type, la session associée et son expiration, puis émet **uniquement** un nouvel access token.
- Pas de rotation ni d'expiration glissante dans le MVP.
- Transport configurable : **web** (access token en JSON, refresh token en cookie `HttpOnly`) ou **mobile** (les deux jetons en JSON). Access token transmis via `Authorization: Bearer <token>`.
- Protection CSRF par validation stricte de l'en-tête `Origin` (pas de double-submit cookie dans le MVP).

### Exclusions

- Logout et révocation de session, logout individuel par appareil, limitation du nombre de sessions.
- Modification d'adresse e-mail et suppression de compte.
- Rotation du refresh token et expiration glissante.
- Double-submit cookie CSRF.
- Bases de données autres que PostgreSQL.
- Fournisseurs e-mail autres que SMTP comme intégration initiale.

## Architecture

Deux organisations sont prises en charge, avec des responsabilités logiques constantes :

- **Layered** : `config/`, `errors/`, `middlewares/`, `integrations/`, `controllers/`, `services/`, `repositories/`, `helpers/`, `builders/`, `rules/`, `validators/`, `utils/`, `lib/`.
- **Feature-based** : mêmes couches, regroupées par module (par exemple `modules/auth/`).

Règles principales :

- les dossiers de couche sont au pluriel, les fichiers suivent `nomFonctionnel.nomCouche.js` (ex. `auth.controller.js`) ;
- les controllers gèrent la frontière HTTP et ne contiennent pas de règles métier ;
- les services orchestrent sans contenir de règles métier et ne s'appellent pas entre eux ;
- les repositories ne font que l'accès aux données et ne s'appellent pas entre eux ;
- les règles métier vivent dans `rules`/`helpers`, sans accès DB ni fournisseur externe ;
- les validators assurent la forme des entrées avec Joi, sans interrogation DB ;
- seul le module de configuration lit `process.env` ;
- le graphe de dépendances reste acyclique ;
- aucun fichier existant n'est écrasé silencieusement : aperçu, confirmation et manifeste local suivent l'état des fichiers.

## Stack et compatibilité

| Composant | Nouveau projet | Projet existant |
|---|---|---|
| Node.js | 22 LTS minimum | 22 LTS minimum (support officiel) |
| Express | 5.x | 4.x et 5.x |
| Prisma | 7.x | 6.x et 7.x |
| PostgreSQL | 15+ | 15+ |

- **Bases de données** : PostgreSQL est le seul moteur officiellement supporté au MVP.
- **Gestionnaires de paquets** : npm, pnpm et Yarn (détection par lockfile, npm par défaut, confirmation si plusieurs lockfiles).
- **Langages et modules** : JavaScript, TypeScript, CommonJS et ESM. JavaScript + CommonJS par défaut pour un dossier vide ; aucune conversion implicite d'un projet existant.

| Besoin | Technologie |
|---|---|
| ORM | Prisma |
| Validation | Joi |
| JWT | jose |
| Hachage mot de passe | argon2 (Argon2id) |
| Logging | Pino |
| E-mail initial | SMTP via adaptateur |

## Configuration

- Un module central (`src/config`) lit et valide les variables au démarrage ; une configuration invalide bloque le démarrage.
- `.env.example` documente les clés sans secrets ; `.env` n'est jamais commité.
- Les secrets (`OTP_HASH_SECRET`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`) ne sont jamais générés ou remplacés sans confirmation explicite.
- Le projet cible est configurable via `authblueprint.config.json` (architecture, langage, modules, chemins, préfixe d'API, transport des jetons, mapping des variables).

Le détail des variables, des cookies et des règles de sécurité est dans [`docs/reference/configuration.md`](docs/reference/configuration.md).

## Documentation

Index complet : [`docs/README.md`](docs/README.md).

- **Produit** : [vision](docs/product/vision.md) · [périmètre du MVP](docs/product/mvp.md)
- **Architecture** : [architecture et conventions](docs/architecture/architecture-conventions.md)
- **Décisions** : [registre ADR](docs/decisions/technical-decisions.md)
- **Références** : [configuration](docs/reference/configuration.md) · [compatibilité](docs/reference/compatibility.md)

## Points ouverts et prochaines étapes

Le registre ADR documente les décisions validées et les sujets non tranchés (ADR-027) :

- framework de tests et conventions de placement ;
- paramètres de coût Argon2id ;
- stratégie exacte de contrainte et d'atomicité pour un OTP actif unique ;
- politique précise pour `Origin` absent et méthodes/chemins sensibles supplémentaires ;
- politique de réponse concernant les erreurs d'authentification et l'énumération d'e-mails ;
- schéma exact de `authblueprint.config.json` et du manifeste ;
- stratégie de migration et de résolution de conflits du manifeste.

Prochaines étapes : rédiger les spécifications détaillées (CLI, authentification), puis implémenter le générateur et les templates.

## Contribution

Le workflow Git (une branche par tâche, un commit par tâche, messages `type(scope): description`, formatage et tests, push `-u`) et les règles de mise à jour de la documentation sont décrits dans [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE)
