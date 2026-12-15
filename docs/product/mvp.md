# AuthBlueprint — MVP

**Version documentaire :** 1.0  
**Statut :** cadrage consolidé — périmètre validé

## 1. Objectif

Le MVP doit permettre de générer une authentification de base dans un projet Node.js/Express, avec persistance PostgreSQL via Prisma, vérification d'adresse e-mail par OTP, connexion et renouvellement d'access token.

## 2. Contextes de génération

La CLI prend en charge :
1. un dossier vide, pour initialiser un socle ;
2. un projet Node.js existant ;
3. une application Express existante.

La détection automatique est utilisée lorsqu'elle est suffisamment fiable. En cas d'ambiguïté, AuthBlueprint demande une clarification plutôt que de choisir arbitrairement.

## 3. Fonctionnalités incluses

- Inscription.
- Normalisation et stockage de l'adresse e-mail.
- Hachage et vérification du mot de passe avec Argon2id.
- Vérification de l'adresse e-mail par OTP.
- Envoi et renvoi d'OTP par e-mail via un adaptateur SMTP.
- Connexion.
- Émission d'un access token et d'un refresh token à la connexion.
- Endpoint `POST /api/v1/auth/refresh`.
- Création d'une entrée `UserSession` à chaque connexion.
- Validation Joi des entrées.
- Gestion centralisée des erreurs HTTP.
- Tests générés avec chaque fonctionnalité.
- Configuration centralisée et validation au démarrage.
- Logging avec Pino.

## 4. Flux OTP

Valeurs par défaut configurables :

| Paramètre | Valeur par défaut |
|---|---:|
| Longueur OTP | 6 chiffres |
| Expiration | 300 secondes |
| Tentatives de vérification maximales | 5 |
| Cooldown avant renvoi | 60 secondes |
| Renvois maximum | 3 |
| Fenêtre de renvoi | 900 secondes |

Règles :
- OTP numérique à 6 chiffres par défaut.
- Un seul OTP actif par utilisateur et par usage.
- Chaque nouvel OTP invalide immédiatement le précédent.
- Le compteur de vérification est réinitialisé à l'émission d'un nouvel OTP.
- Le compteur de vérification et celui des renvois sont indépendants.
- Un OTP expiré ou remplacé ne peut plus être utilisé.
- Seul le hash de l'OTP est stocké.
- Le hash utilise HMAC-SHA-256 avec un secret dédié `OTP_HASH_SECRET`.
- Le secret est chargé et validé par la configuration centralisée.
- Après 3 renvois dans une fenêtre de 15 minutes, les renvois sont bloqués jusqu'à la fin de cette fenêtre ; le compteur est ensuite réinitialisé.

Les règles de consommation exacte du compteur de tentatives (par exemple traitement d'une valeur égale à la limite) devront être couvertes par des tests explicites lors de l'implémentation.

## 5. Mot de passe

- Algorithme : Argon2id via la bibliothèque `argon2`.
- Les mots de passe en clair ne sont jamais persistés ni journalisés.
- Les paramètres de coût Argon2 pourront être configurés ou fixés par une convention d'implémentation à documenter avant la génération finale.

## 6. JWT et sessions

### 6.1 Durées par défaut

| Jeton | Durée |
|---|---:|
| Access token | 900 secondes (15 minutes) |
| Refresh token | 604800 secondes (7 jours) |

Variables par défaut :
- `ACCESS_TOKEN_EXPIRES_IN=900`
- `REFRESH_TOKEN_EXPIRES_IN=604800`

### 6.2 Payload

Payload logique retenu :

```js
{
  userId: user.id,
  sessionId: sessionId,
  tokenVersion: user.tokenVersion,
  type: 'access' // ou 'refresh'
}
```

Les deux jetons partagent le même `sessionId`. Les claims standards JWT nécessaires, notamment `iat` et `exp`, sont également présents.

### 6.3 Signature

- Bibliothèque : `jose`.
- Algorithme : HS256.
- Deux secrets distincts par défaut : `JWT_ACCESS_SECRET` et `JWT_REFRESH_SECRET`.
- Chaque secret est généré indépendamment avec `crypto.randomBytes(64)` lors de l'initialisation d'un nouveau projet.
- Les valeurs réelles sont écrites dans le `.env` local, jamais dans `.env.example`.
- Un secret déjà présent ne doit jamais être remplacé silencieusement.
- Une configuration existante peut utiliser une convention différente de nommage ; la configuration logique AuthBlueprint doit pouvoir mapper les clés physiques. Si plusieurs conventions sont détectées ou si le choix est ambigu, demander confirmation.
- Un secret commun aux deux types de jetons n'est possible que si le développeur le choisit explicitement ; deux secrets séparés restent le défaut.

### 6.4 Refresh

`POST /api/v1/auth/refresh` :
1. vérifie la signature avec le secret refresh dédié ;
2. vérifie l'expiration et le type `refresh` ;
3. vérifie la présence et la cohérence de `sessionId` ;
4. vérifie que la session existe, appartient à l'utilisateur et n'est pas révoquée ;
5. vérifie que `expiresAt` de la session n'est pas dépassé ;
6. émet uniquement un nouvel access token.

Le refresh token n'est pas renouvelé. Il n'y a ni rotation ni expiration glissante dans le MVP.

Lorsque le refresh token expire :
- l'API retourne `401 Unauthorized` ;
- aucun access token n'est émis ;
- côté web, le cookie refresh doit être supprimé par le client/flux HTTP approprié ;
- côté mobile, le client doit demander une nouvelle authentification.

### 6.5 Limites de sécurité et fonctionnalités reportées

- Les JWT ne sont pas stockés en base.
- Les sessions sont persistées pour préparer les évolutions futures.
- `tokenVersion` est initialisé à `0` et préparé pour une invalidation globale future.
- La révocation des sessions, le logout, le logout individuel par appareil et le contrôle systématique de session sur toutes les routes protégées sont hors MVP.
- La vérification de l'état de session lors du refresh est incluse.
- Aucune limite du nombre de sessions simultanées n'est imposée dans le MVP.
- La révocation immédiate future nécessitera une vérification DB ou un mécanisme de cache invalidable.

## 7. Transport des jetons

La stratégie est explicitement configurable ; AuthBlueprint ne doit pas déduire silencieusement le type de client.

### Web
- Access token retourné dans le JSON.
- Refresh token placé dans un cookie `HttpOnly`.
- `Secure=true` en production.
- `SameSite=Strict` par défaut ; valeurs configurables : `Strict`, `Lax`, `None`.
- `Path=/api/v1/auth/refresh` par défaut, aligné sur la route effective.
- `Max-Age=604800` secondes, aligné sur la durée du refresh token.

### Mobile
- Access token et refresh token retournés dans le JSON.

### Access token
- Transmis dans `Authorization: Bearer <token>`.

### Protection CSRF
- Pour les requêtes sensibles utilisant le cookie, notamment le refresh, le serveur valide strictement l'en-tête `Origin` contre une liste centralisée d'origines autorisées.
- Une origine absente ou non autorisée est rejetée selon la politique configurée.
- Le double-submit cookie n'est pas inclus dans le MVP.
- `SameSite` et le contrôle `Origin` ne dispensent pas d'une configuration exacte des origines autorisées.

## 8. Modèles de données initiaux

Les modèles ci-dessous sont des bases de génération, pas des contrats immuables. Toute évolution doit être accompagnée d'une migration Prisma et d'une mise à jour de la documentation ; aucune modification destructive ne doit être appliquée silencieusement.

### User

```prisma
model User {
  id            String   @id @default(dbgenerated("gen_random_uuid()")) @db.Uuid
  email         String   @unique
  password      String
  emailVerified Boolean  @default(false)
  tokenVersion  Int      @default(0)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
}
```

`gen_random_uuid()` est exécuté côté PostgreSQL. La disponibilité de la fonction et les prérequis de migration doivent être vérifiés avec la version PostgreSQL ciblée.

### EmailVerification

Champs initiaux :
- `id` UUID ;
- `userId` UUID ;
- `otpHash` ;
- `expiresAt` ;
- `attempts` ;
- `resendCount` ;
- `resendWindowStartedAt` ;
- `lastSentAt` ;
- `createdAt`.

Le schéma doit garantir un seul OTP actif par utilisateur et par usage. La stratégie exacte de contrainte/transaction doit être déterminée dans l'implémentation Prisma.

### UserSession

Champs initiaux :
- `id` ;
- `userId` ;
- `expiresAt` (aligné sur l'expiration du refresh token) ;
- `revokedAt` (nullable) ;
- `createdAt` ;
- `lastUsedAt` (nullable) ;
- `userAgent` ;
- `ipAddress`.

Une session est créée à chaque connexion.

## 9. Normalisation de l'e-mail

- Supprimer les espaces périphériques (`trim`).
- Convertir l'adresse entière en minuscules.
- Appliquer cette normalisation avant inscription, connexion, vérification, stockage et recherche.
- L'unicité en base porte sur la valeur normalisée.
- Ne pas supprimer les points ni les suffixes `+`.
- Ne pas appliquer de règles propres à Gmail à tous les fournisseurs.

## 10. Routes MVP

Préfixe par défaut : `/api/v1/auth`.

| Méthode | Route | Fonction |
|---|---|---|
| POST | `/register` | Inscription |
| POST | `/verify-email` | Vérification OTP |
| POST | `/resend-otp` | Renvoi OTP |
| POST | `/login` | Connexion |
| POST | `/refresh` | Émission d'un nouvel access token |

Le préfixe doit être configurable. Les chemins exacts peuvent être adaptés si le projet cible possède déjà une convention compatible.

## 11. Réponses HTTP et erreurs

Enveloppe de succès :

```json
{
  "success": true,
  "statusCode": 200,
  "message": "Operation completed successfully",
  "data": {}
}
```

- `success`, `statusCode`, `message` et `data` sont toujours présents dans une réponse JSON de succès.
- `message` est obligatoire.
- `data` peut contenir un objet, un tableau, une valeur primitive ou `null`.
- Ne pas envoyer de corps avec `204 No Content` ; utiliser un statut avec corps, typiquement `200`, lorsque l'enveloppe JSON doit être conservée.

Enveloppe d'erreur :

```json
{
  "success": false,
  "statusCode": 400,
  "message": "Validation failed",
  "data": null
}
```

- En production, ne pas exposer de stack trace, SQL, secret ou détail interne.
- En développement, `debug` peut contenir le code d'erreur, timestamp, chemin et stack trace.
- `statusCode` est le statut HTTP ; `errorCode` est un code applicatif stable distinct.
- Le middleware centralisé est l'unique frontière qui traduit l'erreur applicative en réponse HTTP.

Statuts de référence :
- inscription réussie : `201`;
- succès des autres opérations : généralement `200`;
- validation invalide : `400`;
- authentification invalide : `401`;
- ressource inexistante : `404`;
- e-mail déjà utilisé : `409`;
- erreur inattendue : `500`.

## 12. Validation Joi

- Joi est la bibliothèque de validation.
- Le middleware valide `body`, `params` ou `query`.
- Options retenues : `convert: true`, `abortEarly: true`, `stripUnknown: false`.
- En cas d'erreur, transmettre `errors.validationError(error.details[0].message)` à `next()`.
- Le middleware ne construit jamais directement la réponse HTTP.
- Les données validées et converties sont réinjectées dans la requête.
- Pour Express 5, `req.query` est redéfini avec `Object.defineProperty` afin de figer la valeur validée.
- `source` doit être limité à `body`, `params` ou `query`.
- La réponse finale suit l'enveloppe d'erreur centralisée ; la proposition de placer les erreurs de champ dans `data.validationErrors` n'a pas été retenue.

## 13. Tests

Des tests sont générés avec chaque fonctionnalité. Les tests doivent couvrir au minimum :
- cas nominaux ;
- entrées invalides ;
- erreurs métier attendues ;
- limites OTP et expirations ;
- signature, type et expiration JWT ;
- session absente, expirée ou révoquée au refresh ;
- transport web/mobile configuré ;
- comportement des réponses HTTP et des erreurs.

Le framework de test et la stratégie exacte d'exécution restent à préciser.

## 14. Exclusions MVP

- Logout et révocation de session.
- Logout individuel par appareil.
- Limitation du nombre de sessions.
- Modification d'adresse e-mail.
- Suppression de compte.
- Rotation du refresh token.
- Expiration glissante.
- Double-submit cookie CSRF.
- Bases autres que PostgreSQL.
- Fournisseurs e-mail autres que SMTP comme intégration initiale.
