# AuthBlueprint — Périmètre du MVP

> **Version :** 0.4  
> **Statut :** décisions fonctionnelles consolidées ; certains détails techniques restent à spécifier  
> **Date :** 10 décembre 2026  
> **Périmètre :** JavaScript et TypeScript — Node.js, Express, Prisma et PostgreSQL

## 1. Objectif du MVP

Valider qu'AuthBlueprint peut préparer un projet backend ou s'intégrer à un projet Node.js existant, puis générer à la demande un parcours d'authentification cohérent, lisible, testable et sécurisé.

Le parcours fonctionnel du MVP est limité à :

1. **Inscription** d'un utilisateur.
2. **Vérification de l'adresse e-mail par OTP**, comprenant l'envoi initial, la vérification du code et le renvoi (`resend-otp`).
3. **Connexion** d'un utilisateur dont l'adresse e-mail est vérifiée, avec émission d'un access token et d'un refresh token.
4. **Renouvellement de l'access token** au moyen d'un refresh token valide : `POST /auth/refresh` émet un nouvel access token uniquement. Le refresh token n'est pas renouvelé.

La gestion centralisée des erreurs, la configuration centralisée, le suivi des composants générés et les tests font partie des exigences transversales du MVP.

## 2. Périmètre technologique

### 2.1. Langages et modules

- JavaScript ;
- TypeScript ;
- CommonJS et ES Modules (ESM).

Dans un nouveau projet, le développeur choisit le langage et le système de modules. Dans un projet existant, AuthBlueprint détecte ces paramètres lorsque les indices sont cohérents et ne demande confirmation qu'en cas d'ambiguïté.

### 2.2. Stack initiale

- Runtime : Node.js ;
- framework HTTP : Express ;
- ORM : Prisma ;
- base de données : PostgreSQL.

Ces technologies constituent la seule stack officiellement supportée par le MVP. Une combinaison différente doit être signalée comme non prise en charge plutôt que traitée comme compatible par supposition.

La version minimale de Node.js, les versions exactes des dépendances et le gestionnaire de paquets de référence restent à déterminer dans la matrice de compatibilité.

### 2.3. Architectures

Le MVP propose deux organisations pour la même stack :

1. **Architecture en couches (Layered)** : composants regroupés par responsabilité technique.
2. **Organisation par fonctionnalité (Feature-based)** : composants regroupés autour d'une fonctionnalité ou d'un module, par exemple `modules/auth/`.

Les noms et chemins standard sont proposés par AuthBlueprint, mais le développeur peut personnaliser les noms et emplacements des dossiers et fichiers avant génération. Les responsabilités définies dans `docs/architecture/architecture-conventions.md` ne changent pas selon l'organisation physique.

Les architectures hexagonale, Clean Architecture et les architectures entièrement personnalisées ne sont pas dans le périmètre du MVP.

## 3. Modes de prise en charge des projets

La commande principale d'initialisation est :

```bash
npx authblueprint init
```

Elle prend en charge trois situations opérationnelles.

### 3.1. Dossier complètement vide

AuthBlueprint prépare un socle backend minimal et exécutable, adapté aux choix du développeur. Ce socle peut inclure :

- initialisation du projet Node.js et du `package.json` ;
- choix JavaScript ou TypeScript ;
- choix CommonJS ou ESM ;
- installation et configuration d'Express ;
- installation et configuration de Prisma ;
- préparation du schéma Prisma initial ;
- structure minimale d'application (`app`, point de démarrage, configuration, gestion des erreurs et dossiers transversaux nécessaires) ;
- `.env.example`, scripts et instructions de démarrage ;
- configuration AuthBlueprint.

Le socle doit être minimal, fonctionnel et extensible. Il ne doit pas générer des modules métier sans rapport avec l'authentification. L'initialisation du socle ne génère pas automatiquement toutes les fonctionnalités d'authentification : celles-ci restent ajoutées par commandes dédiées.

AuthBlueprint prépare `DATABASE_URL` dans le fichier d'exemple et configure Prisma, mais **ne crée pas le serveur ni la base PostgreSQL**. Le développeur provisionne sa base et fournit sa chaîne de connexion.

### 3.2. Projet Node.js déjà initialisé

Lorsque le dossier contient déjà un `package.json` ou une partie de la configuration, AuthBlueprint inspecte le projet, détecte ce qui est présent et complète uniquement les éléments manquants nécessaires dans la stack supportée.

Il ne réinitialise pas le projet et ne remplace pas ses scripts ou dépendances sans présenter les changements proposés.

### 3.3. Application backend existante

AuthBlueprint détecte les éléments qu'il peut identifier de façon fiable : langage, système de modules, Express, Prisma, schéma de données et configurations connues.

Il demande uniquement les décisions non détectables ou ambiguës. L'architecture n'est pas déduite arbitrairement : elle est confirmée lorsqu'elle ne peut pas être identifiée de manière fiable.

La génération doit s'insérer dans les chemins configurés et préserver les composants existants. La compatibilité avec des composants personnalisés repose sur des correspondances et contrats explicites ; l'outil ne prétend pas comprendre automatiquement le code métier arbitraire.

### 3.4. Règles communes de non-destruction

Avant toute écriture, AuthBlueprint présente les fichiers à créer et les modifications proposées. Il ne doit jamais écraser silencieusement un fichier, modifier arbitrairement un point d'entrée ou remplacer une configuration existante. Les conflits doivent être signalés et soumis à validation.

## 4. Configuration de projet et expérience CLI

### 4.1. Configuration persistante

La configuration du projet est conservée dans `authblueprint.config.json`. Elle comprend notamment :

- langage et système de modules ;
- framework et stack de persistance ;
- architecture ;
- chemins et conventions personnalisés ;
- options de génération et d'intégration prises en charge.

Le schéma complet sera défini dans `cli-specification.md`.

### 4.2. Détection et questions

La CLI détecte les informations factuelles à partir des fichiers et dépendances du projet, par exemple `package.json`, `tsconfig.json`, extensions et syntaxe des imports, dépendances Express et Prisma et schéma Prisma.

La détection est automatique lorsque les indices concordent. Une question est posée uniquement en présence d'une ambiguïté ou lorsqu'un choix appartient au développeur (notamment l'architecture ou le module system d'un nouveau projet).

La configuration n'est pas redemandée à chaque commande `add`.

### 4.3. Commandes de fonctionnalités

Commandes envisagées pour le MVP :

```bash
authblueprint add register
authblueprint add email-verification
authblueprint add login
```

La fonctionnalité `email-verification` comprend l'envoi initial de l'OTP lorsqu'elle est raccordée à l'inscription, la vérification du code et son renvoi. La connexion exige un compte vérifié.

Les noms et options définitifs seront arrêtés dans la spécification de la CLI.

## 5. Génération incrémentale, manifeste et intégrité

### 5.1. Manifeste

Le MVP doit créer un manifeste local, par exemple :

```text
.authblueprint/manifest.json
```

Le manifeste enregistre au minimum :

- version du format du manifeste et version du générateur ;
- configuration de génération pertinente ;
- identifiants logiques stables des composants générés ;
- chemins physiques courants ;
- fonctionnalité d'origine et dépendances ;
- informations permettant de détecter les fichiers manquants ou modifiés.

Les identifiants logiques ne doivent pas dépendre des noms ou chemins physiques. Par exemple, `auth.register.controller` peut conserver son identité même si le développeur personnalise son chemin.

### 5.2. Résolution de chemins

Les templates et le moteur doivent résoudre les chemins à partir de la configuration et du manifeste, et non utiliser des chemins physiques codés en dur. Les personnalisations de noms et emplacements doivent être prises en compte par les générations suivantes.

### 5.3. Vérification d'intégrité

Avant chaque `add`, AuthBlueprint vérifie l'existence et la cohérence des composants requis, les conflits de chemins, les fichiers déplacés ou manquants et les modifications détectables.

### 5.4. Protection des personnalisations

Si un fichier généré a été modifié manuellement et qu'une nouvelle génération souhaite le modifier, AuthBlueprint doit préserver le fichier et présenter un aperçu des changements proposés. Aucune modification ne peut être appliquée sans validation explicite. Si une fusion sûre ne peut pas être établie, l'outil doit signaler le conflit et proposer une résolution manuelle plutôt que d'écraser le contenu.

### 5.5. Renommage des fichiers

Le MVP permet de définir des noms et chemins personnalisés avant génération et de les enregistrer dans la configuration/manifeste. Une commande de renommage contrôlé après génération et la réconciliation automatique de renommages manuels sont des évolutions ultérieures. Le moteur du MVP doit néanmoins utiliser des identifiants logiques et une résolution de chemins qui ne rendent pas ces évolutions impossibles.

## 6. Dépendances entre fonctionnalités

Les fonctionnalités partagent des composants : modèles, repositories, validateurs, utilitaires, gestion des erreurs, intégrations ou composants de tokens.

Lorsqu'une fonctionnalité est demandée, AuthBlueprint :

1. consulte le manifeste et le graphe de dépendances ;
2. détermine les composants requis ;
3. vérifie ceux qui sont déjà disponibles ;
4. génère automatiquement uniquement les composants prérequis manquants ;
5. n'ajoute pas les fonctionnalités complètes non demandées ;
6. actualise le manifeste et vérifie la cohérence après génération.

Exécuter `add login` ne doit donc pas obligatoirement générer l'ensemble des parcours `register` ou `email-verification`, mais doit fournir les composants techniques réellement requis par la connexion et appliquer la règle de compte vérifié selon le contrat du modèle utilisateur.

## 7. Parcours fonctionnel du MVP

### 7.1. Inscription

La fonctionnalité d'inscription :

- valide les données entrantes ;
- applique les règles de création du compte ;
- vérifie l'unicité de l'adresse e-mail ;
- hache le mot de passe avec une bibliothèque appropriée ;
- crée le compte dans un état non vérifié ;
- déclenche l'envoi initial de l'OTP lorsque la fonctionnalité de vérification est installée.

Le compte n'est pas considéré comme vérifié après la seule réussite de l'inscription.

### 7.2. Vérification d'adresse e-mail par OTP

La fonctionnalité comprend :

1. l'envoi initial d'un OTP à la suite de l'inscription ;
2. la vérification du code et le passage du compte à l'état vérifié ;
3. le renvoi d'un nouveau code (`resend-otp`).

Routes indicatives, à confirmer dans la conception de l'API :

```text
POST /auth/register
POST /auth/verify-email
POST /auth/resend-otp
```

#### Paramètres OTP configurables

Tous les paramètres opérationnels de l'OTP doivent provenir de variables d'environnement. Ils sont lus et validés par le module central `src/config`. Aucun composant métier ne doit lire directement `process.env`, ni coder en dur ces paramètres.

Valeurs initiales retenues, à exposer dans `.env.example` :

| Variable | Valeur | Rôle |
|---|---:|---|
| `OTP_LENGTH` | `6` | Nombre de chiffres du code |
| `OTP_EXPIRES_IN` | `300` | Durée de validité, en secondes |
| `OTP_MAX_ATTEMPTS` | `5` | Nombre maximal de tentatives de vérification |
| `OTP_RESEND_COOLDOWN` | `60` | Délai minimal entre deux renvois, en secondes |
| `OTP_MAX_RESEND_ATTEMPTS` | `3` | Nombre maximal de renvois supplémentaires |
| `OTP_RESEND_WINDOW` | `900` | Fenêtre de comptabilisation des renvois, en secondes |

Règles retenues :

- OTP numérique à six chiffres par défaut ;
- validité de cinq minutes par défaut ;
- au plus cinq tentatives de vérification ;
- délai minimal de soixante secondes entre deux renvois ;
- au plus trois renvois supplémentaires dans une fenêtre de quinze minutes ;
- le compteur de renvoi est réinitialisé à l'issue de la fenêtre ;
- chaque nouveau code invalide immédiatement le précédent ;
- un seul OTP actif est autorisé par processus de vérification ;
- l'OTP ne doit être ni stocké en clair ni écrit dans les logs ou messages d'erreur ;
- la génération utilise une source aléatoire cryptographiquement sûre.

Les comportements précis après épuisement des tentatives de vérification et les détails de persistance du challenge OTP seront spécifiés dans `authentication-specification.md`.

### 7.3. Connexion

La connexion :

- valide les données entrantes ;
- vérifie les identifiants ;
- refuse l'accès si l'adresse e-mail n'est pas vérifiée ;
- crée une session utilisateur ;
- émet un access token et un refresh token associés à cette session.

Route indicative :

```text
POST /auth/login
```

#### Claims des JWT

Les deux jetons contiennent les propriétés applicatives suivantes :

```javascript
{
    userId: user.id,
    sessionId: sessionId,
    tokenVersion: user.tokenVersion,
    type: 'access' // ou 'refresh'
}
```

La valeur de `type` est `access` dans l'access token et `refresh` dans le refresh token. Les claims standards nécessaires à la validation cryptographique et temporelle (notamment expiration) seront définis dans la spécification technique.

#### Durées de vie configurables

| Variable | Valeur initiale | Rôle |
|---|---:|---|
| `ACCESS_TOKEN_EXPIRES_IN` | `900` secondes | Durée de vie de l'access token (15 minutes) |
| `REFRESH_TOKEN_EXPIRES_IN` | `604800` secondes | Durée de vie du refresh token (7 jours) |

Les secrets de signature et les paramètres de validation seront également fournis par la configuration d'environnement ; leur nommage et les algorithmes retenus restent à spécifier.

### 7.4. Renouvellement de l'access token

Le MVP inclut :

```text
POST /auth/refresh
```

Le endpoint accepte un refresh token valide : signature vérifiée, type `refresh` et jeton non expiré. Il émet un nouvel access token uniquement.

Le refresh token n'est pas renouvelé ni roté. Il reste valide jusqu'à son expiration. Lorsque celui-ci expire, l'utilisateur doit se reconnecter pour obtenir une nouvelle paire de jetons.

Les JWT ne sont pas enregistrés en base de données. Les informations de session sont persistées séparément dans `UserSession`.

La méthode de transmission du refresh token dépend du mode configuré pour le projet : JSON ou cookie sécurisé. Les détails exacts de transport, les contrôles associés à la session lors du refresh et les protections CSRF lorsque les cookies sont utilisés seront précisés dans la spécification technique.

## 8. Modèle utilisateur et sessions

### 8.1. `User`

Le modèle utilisateur doit contenir un compteur :

```prisma
 tokenVersion Int @default(0)
```

La valeur `tokenVersion` est incluse dans les deux JWT. Le contrôle de cette version à chaque requête protégée et son incrémentation pour invalider les jetons sont réservés à une évolution hors MVP. Le champ est néanmoins prévu dès le MVP pour éviter une modification ultérieure du contrat des tokens.

### 8.2. `UserSession`

Une ligne `UserSession` est créée lors de chaque connexion réussie. L'identifiant de cette ligne devient `sessionId` dans les deux JWT.

Champs retenus pour le modèle :

| Champ | Rôle |
|---|---|
| `id` | Identifiant de session (`sessionId`) |
| `userId` | Utilisateur auquel appartient la session |
| `expiresAt` | Expiration alignée sur celle du refresh token |
| `revokedAt` | Date de révocation éventuelle, nullable |
| `createdAt` | Date de création |
| `lastUsedAt` | Dernière activité connue, nullable |
| `userAgent` | Informations du client/navigateur, nullable |
| `ipAddress` | Adresse IP observée lors de la connexion, nullable |

Les JWT eux-mêmes ne sont pas stockés en base. La table stocke uniquement les métadonnées de session nécessaires à la traçabilité et à une future gestion des sessions par appareil.

La déconnexion individuelle, la révocation effective d'une session et le middleware de contrôle des sessions sont hors MVP. Le modèle est préparé dès le départ pour permettre leur ajout ultérieur.

### 8.3. Révocation par `tokenVersion`

Le champ `tokenVersion` et le claim correspondant sont inclus dès le MVP. L'incrémentation de la version et sa comparaison avec celle portée par les JWT pour invalider les anciennes générations de tokens sont hors MVP.

## 9. Transport des tokens

Le transport doit être configurable selon le type de client et les besoins du projet. AuthBlueprint ne doit pas imposer un mode unique.

Les modes envisagés sont :

- tokens transmis dans le corps JSON ;
- access token transmis en JSON et refresh token dans un cookie `HttpOnly` ;
- configuration de cookies (`Secure`, `SameSite` et autres paramètres requis).

Les détails du contrat de transport, de la configuration et des protections CSRF associées aux cookies seront définis dans `authentication-specification.md`.

## 10. Intégration e-mail

Le MVP utilise SMTP générique comme première intégration d'envoi d'e-mails. Les paramètres de connexion SMTP sont fournis par l'environnement et centralisés dans `src/config`.

L'envoi est isolé derrière `src/integrations` et un contrat de fournisseur commun. Les helpers et services métier ne doivent pas appeler directement une API SMTP ou celle d'un fournisseur.

L'architecture doit permettre d'ajouter plus tard un autre fournisseur sous forme d'adaptateur et de sélectionner un fournisseur configuré par variable d'environnement, sans modifier la logique métier. Le MVP ne promet que l'adaptateur SMTP.

## 11. Configuration centralisée

Le projet généré doit posséder `src/config`.

Ce module :

- lit les variables d'environnement ;
- convertit et valide leurs types ;
- vérifie les paramètres obligatoires au démarrage ;
- expose une configuration centralisée aux autres couches.

Les services, helpers, repositories, rules, builders et utils ne doivent pas accéder directement à `process.env`. Les paramètres opérationnels des OTP, JWT, cookies, SMTP et base de données sont centralisés. Les secrets ne sont jamais committés ; `.env.example` contient uniquement des noms et exemples non sensibles.

## 12. Gestion centralisée des erreurs

La gestion centralisée des erreurs est obligatoire dans le code généré.

### 12.1. Structure de référence

La structure retenue par défaut est :

```text
src/
├── errors/
│   ├── appError.error.js
│   ├── errorFactory.error.js
│   ├── codes/
│   │   ├── auth.codes.js
│   │   └── user.codes.js
│   └── domains/
│       ├── auth.errors.js
│       └── user.errors.js
│
└── middlewares/
    ├── errorNormalizer.middleware.js
    └── errorHandler.middleware.js
```

L'organisation physique peut être adaptée à l'architecture sélectionnée, mais les responsabilités restent les mêmes.

### 12.2. Fonctionnement

- `AppError` est la classe de base des erreurs applicatives opérationnelles ; elle porte au minimum le message public, le statut HTTP, le code d'erreur stable et l'indicateur opérationnel.
- `errorFactory` construit et retourne une instance `AppError` ; il ne déclenche pas lui-même le `throw`.
- `codes/` regroupe les codes stables par domaine.
- `domains/` expose les fonctions de création des erreurs d'un domaine. Ces fonctions retournent une instance `AppError`.
- Une rule déclenche l'erreur avec `throw`, par exemple `throw authErrors.emailAlreadyExists()`.
- `errorNormalizer` convertit les erreurs techniques connues (par exemple Prisma ou JWT) en erreurs applicatives appropriées et préserve les `AppError` déjà créées.
- `errorHandler` constitue la frontière HTTP finale : journalisation, choix du statut et production du format JSON commun.

Une erreur inattendue ne doit jamais exposer son message technique ou sa stack au client en production. Le handler renvoie un message générique et conserve les détails techniques uniquement dans les logs protégés. En développement, des informations de diagnostic peuvent être exposées de manière contrôlée.

### 12.3. Projet existant

AuthBlueprint ne remplace pas silencieusement le gestionnaire d'erreurs d'un projet existant. Il présente le contrat attendu et les points de raccordement. Une intégration automatique avec un gestionnaire personnalisé arbitraire est hors MVP.

## 13. Responsabilités architecturales

Les responsabilités détaillées sont définies dans `docs/architecture/architecture-conventions.md`. Les principes principaux à respecter dans le MVP sont :

- controller : frontière HTTP, extraction des données, appel au service et réponse HTTP ;
- service : orchestration uniquement, sans branchement conditionnel métier ;
- repository : accès à la base de données, sans règle métier ;
- validator : validation des entrées avec Joi ;
- rule : vérification métier à partir des données reçues, sans appel à une autre couche ;
- helper : encapsulation d'une opération métier qui allège le service ;
- builder : assemblage de données déjà préparées, sans sanitization ni traitement métier ;
- utils : fonctions utilitaires transversales réutilisées dans plusieurs parties du projet ;
- middleware : uniquement ceux nécessaires aux fonctionnalités générées ;
- integration : communication avec les fournisseurs externes.

## 14. Tests générés et qualité

AuthBlueprint doit générer des fichiers de tests correspondant aux fonctionnalités installées. Le projet doit recevoir des tests pertinents pour les cas réussis, les erreurs, les limites d'OTP, l'état de vérification, l'émission des jetons et le renouvellement de l'access token.

Les tests de la CLI, du moteur, des adapters et des templates font également partie de la qualité interne d'AuthBlueprint. Le framework de test, les conventions de nommage et la répartition exacte entre tests unitaires et tests d'intégration seront définis dans la conception technique.

Aucune combinaison technologique ne sera déclarée supportée sans exécution de tests sur le code généré.

## 15. Hors périmètre du MVP

- déconnexion individuelle ou globale ;
- révocation effective d'une session et middleware contrôlant `UserSession` sur chaque requête ;
- incrémentation et contrôle de `tokenVersion` ;
- rotation et détection de rejeu des refresh tokens ;
- stockage des JWT en base de données ;
- réinitialisation et changement du mot de passe ;
- OAuth/OIDC, connexion sociale ;
- MFA/2FA et Passkeys ;
- SSO, multi-tenant, rôles et permissions ;
- autres langages et frameworks ;
- commande de renommage contrôlé après génération et réparation automatique de renommages manuels.

Les métadonnées `UserSession`, `tokenVersion` et `sessionId` sont néanmoins présentes dès le MVP afin de préparer les évolutions de gestion des sessions et de révocation.

## 16. Critères d'acceptation

Le MVP sera considéré comme acceptable lorsque :

1. `init` fonctionne dans un dossier vide, un projet Node.js initialisé et une application Express existante appartenant à la stack supportée.
2. Les langages JavaScript et TypeScript, ainsi que CommonJS et ESM, sont couverts par les tests.
3. Les architectures Layered et Feature-based sont générées et personnalisables.
4. Le socle d'un nouveau projet est minimal, exécutable et n'inclut pas de modules métier inutiles.
5. Prisma est préparé et `DATABASE_URL` documenté ; AuthBlueprint ne crée pas le serveur ou la base PostgreSQL.
6. L'initialisation ne remplace pas silencieusement les dépendances, scripts ou fichiers existants.
7. Les commandes `add` génèrent uniquement la fonctionnalité demandée et les composants prérequis absents.
8. Le manifeste conserve les identifiants logiques, chemins, dépendances et informations d'intégrité des composants générés.
9. Les chemins physiques sont résolus depuis la configuration et le manifeste, pas depuis des chemins codés en dur dans les templates.
10. Une modification manuelle d'un fichier généré est détectée ; aucun écrasement n'a lieu sans aperçu et validation.
11. L'inscription crée un compte non vérifié et déclenche le parcours initial d'OTP lorsque la vérification est installée.
12. La vérification et le renvoi respectent toutes les règles OTP configurées ; le nouveau code invalide immédiatement le précédent.
13. La connexion est refusée si le compte n'est pas vérifié.
14. Chaque connexion réussie crée un `UserSession` et émet un access token et un refresh token contenant les claims convenus.
15. `POST /auth/refresh` accepte un refresh token valide et non expiré et émet uniquement un nouvel access token.
16. Les JWT ne sont pas stockés en base ; les métadonnées de session sont persistées.
17. Tous les paramètres OTP et JWT sont centralisés dans `src/config` et validés au démarrage.
18. L'envoi OTP utilise l'adaptateur SMTP du MVP.
19. Les erreurs suivent le mécanisme central défini, sans fuite de secrets ou de détails internes.
20. Des tests sont générés avec chaque fonctionnalité et couvrent les scénarios nominaux et les principaux échecs.
21. La documentation décrit l'initialisation, la configuration, les commandes, les migrations, les variables d'environnement, les transports de tokens et les points d'intégration.

## 17. Décisions techniques à détailler dans les prochains documents

Les choix suivants sont cadrés dans leur intention, mais nécessitent encore une spécification :

- version minimale de Node.js et versions exactes des dépendances ;
- détail du graphe de dépendances fonctionnelles ;
- modèle de données complet pour OTP et utilisateur, stratégie de stockage haché des OTP et politique après cinq tentatives ;
- algorithme de signature, claims standards, secrets et validation des JWT ;
- source exacte du refresh token pour chaque mode de transport et détails des cookies/CSRF ;
- vérifications à effectuer sur `UserSession` pendant `POST /auth/refresh` ;
- contrat du fournisseur SMTP et variables de configuration correspondantes ;
- règles détaillées de limitation des abus et prévention de l'énumération de comptes ;
- comportement d'intégrité et résolution des conflits du manifeste ;
- framework de test et stratégie d'exécution ;
- commandes et options exactes de la CLI.

## 18. Définition de « terminé »

Le MVP n'est pas terminé lorsque la CLI sait simplement créer des fichiers. Il est terminé lorsque le code généré fonctionne réellement dans une application Express utilisant Prisma et PostgreSQL, suit le parcours inscription → vérification par OTP → connexion → renouvellement de l'access token, respecte les règles de sécurité et de configuration définies, conserve la cohérence de ses générations successives et fournit des tests exécutables.
