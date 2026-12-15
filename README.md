# AuthBlueprint

> **Your stack. Your architecture. Your authentication.**

AuthBlueprint est une **CLI et un générateur de code source** distribué via npm. Il aide les développeurs à intégrer progressivement une authentification dans leurs applications Node.js en générant du code lisible, maintenable et **entièrement détenu par le projet cible**.

AuthBlueprint n'est pas un service d'authentification hébergé et n'impose aucune dépendance runtime propriétaire. Le code généré vit dans votre dépôt : vous pouvez le lire, le modifier et le maintenir indépendamment de l'outil.

> **Statut du projet : cadrage.** Ce dépôt contient la documentation de conception consolidée (v1.0). L'implémentation de la CLI n'a pas encore commencé : aucune commande d'installation n'est disponible à ce jour.

## Principes

1. **Code détenu par le développeur** — le code généré appartient au projet cible.
2. **Génération incrémentale** — seule la fonctionnalité demandée et ses prérequis manquants sont générés.
3. **Respect du projet existant** — structure, conventions et outillage déjà en place sont détectés.
4. **Pas d'écrasement silencieux** — les fichiers existants et les modifications manuelles sont protégés.
5. **Architecture explicite** — responsabilités des couches définies, dépendances acycliques.
6. **Configuration centralisée** — les variables d'environnement sont lues et validées à un point unique.
7. **Extensibilité sans promesse prématurée** — les adaptateurs préparent l'avenir sans annoncer des intégrations non disponibles.

## Contextes de génération

- **Dossier vide** : initialisation d'un socle de projet.
- **Projet Node.js existant** : détection de l'environnement et des conventions.
- **Application Express existante** : intégration sans réorganisation arbitraire du projet.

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

## Architecture générée

Deux organisations sont prises en charge, avec des responsabilités logiques constantes :

- **Layered** : `config/`, `errors/`, `middlewares/`, `integrations/`, `controllers/`, `services/`, `repositories/`, `helpers/`, `builders/`, `rules/`, `validators/`, `utils/`, `lib/`.
- **Feature-based** : mêmes couches, regroupées par module (par exemple `modules/auth/`).

Règles principales :

- les dossiers de couche sont au pluriel, les fichiers suivent `nomFonctionnel.nomCouche.js` (ex. `auth.controller.js`) ;
- les services orchestrent sans contenir de règles métier et ne s'appellent pas entre eux ;
- les repositories ne font que l'accès aux données et ne s'appellent pas entre eux ;
- les règles métier vivent dans `rules`/`helpers`, sans accès DB ni fournisseur externe ;
- seul le module de configuration lit `process.env` ;
- le graphe de dépendances reste acyclique.

## Configuration

- Un module central (`src/config`) lit et valide les variables au démarrage ; une configuration invalide bloque le démarrage.
- `.env.example` documente les clés sans secrets ; `.env` n'est jamais commité.
- Les secrets (`OTP_HASH_SECRET`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`) ne sont jamais générés ou remplacés sans confirmation explicite.
- Le projet cible est configurable via `authblueprint.config.json` (architecture, langage, modules, chemins, préfixe d'API, transport des jetons, mapping des variables).

Le détail des variables, des cookies et des règles de sécurité est dans [`docs/reference/configuration.md`](docs/reference/configuration.md).

## Documentation

Index complet : [`docs/README.md`](docs/README.md).

### Produit

- [Vision produit](docs/product/vision.md)
- [Périmètre du MVP](docs/product/mvp.md)

### Architecture

- [Architecture et conventions](docs/architecture/architecture-conventions.md)

### Décisions

- [Décisions techniques (ADR)](docs/decisions/technical-decisions.md)

### Références

- [Configuration](docs/reference/configuration.md)
- [Compatibilité](docs/reference/compatibility.md)

## Points encore ouverts

Le registre ADR documente les décisions validées et les sujets non tranchés (ADR-027) : framework de tests, paramètres de coût Argon2id, contrainte d'unicité de l'OTP actif, politique pour `Origin` absent, anti-énumération des e-mails, schéma exact de `authblueprint.config.json` et du manifeste.

## Contribution

Le workflow Git (une branche par tâche, un commit par tâche, messages `type(scope): description`, formatage et tests, push `-u`) et les règles de mise à jour de la documentation sont décrits dans [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE)
