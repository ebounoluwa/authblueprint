# AuthBlueprint — Configuration

**Version documentaire :** 1.0  
**Statut :** conventions et valeurs par défaut consolidées

## 1. Principes

- Toutes les variables d'environnement sont lues dans un module central sous `src/config`.
- Les autres couches importent la configuration normalisée ; elles ne lisent pas directement `process.env`.
- Les variables obligatoires sont validées au démarrage.
- Les valeurs par défaut sont réservées aux variables facultatives ou aux paramètres explicitement définis avec un défaut.
- Une configuration invalide empêche le démarrage avec un message explicite.
- `.env.example` documente les clés, leur rôle et les valeurs attendues, sans secrets réels.
- `.env` doit être ignoré par Git.
- Ne jamais remplacer un secret existant silencieusement.

## 2. Structure

```text
src/
  config/
    env.config.js
    index.js
```

`env.config.js` lit et valide les variables. `index.js` expose une interface de configuration stable aux autres modules. Les noms physiques des variables d'environnement peuvent être mappés vers des clés logiques AuthBlueprint afin de s'adapter aux projets existants.

## 3. Variables OTP

```env
OTP_LENGTH=6
OTP_EXPIRES_IN=300
OTP_MAX_ATTEMPTS=5
OTP_RESEND_COOLDOWN=60
OTP_MAX_RESEND_ATTEMPTS=3
OTP_RESEND_WINDOW=900
OTP_HASH_SECRET=
```

| Variable | Rôle | Défaut |
|---|---|---:|
| `OTP_LENGTH` | Nombre de chiffres | 6 |
| `OTP_EXPIRES_IN` | Durée de validité en secondes | 300 |
| `OTP_MAX_ATTEMPTS` | Tentatives de vérification maximales | 5 |
| `OTP_RESEND_COOLDOWN` | Délai minimal entre renvois, secondes | 60 |
| `OTP_MAX_RESEND_ATTEMPTS` | Nombre de renvois par fenêtre | 3 |
| `OTP_RESEND_WINDOW` | Fenêtre de renvoi, secondes | 900 |
| `OTP_HASH_SECRET` | Secret HMAC dédié au hash OTP | Obligatoire |

`OTP_HASH_SECRET` doit être un secret fort, distinct des secrets JWT. Sa valeur réelle ne figure jamais dans `.env.example`.

## 4. Variables JWT

```env
ACCESS_TOKEN_EXPIRES_IN=900
REFRESH_TOKEN_EXPIRES_IN=604800
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=
```

| Variable | Rôle | Défaut |
|---|---|---:|
| `ACCESS_TOKEN_EXPIRES_IN` | Durée access token, secondes | 900 |
| `REFRESH_TOKEN_EXPIRES_IN` | Durée refresh token, secondes | 604800 |
| `JWT_ACCESS_SECRET` | Secret de signature access | Généré pour nouveau projet |
| `JWT_REFRESH_SECRET` | Secret de signature refresh | Généré indépendamment |

Pour un nouveau projet, les deux secrets sont générés indépendamment avec `crypto.randomBytes(64)` et ajoutés au `.env` local. `.env.example` indique les noms et descriptions sans valeurs réelles. Si un secret est déjà présent, il ne doit pas être remplacé sans confirmation explicite.

Les projets existants peuvent utiliser d'autres noms physiques. Le mapping de configuration doit permettre de relier ces noms aux clés logiques. Si la détection est ambiguë, demander confirmation.

## 5. Variables e-mail SMTP

Les clés proposées ci-dessous sont une convention de génération à finaliser avec l'adaptateur SMTP :

```env
SMTP_HOST=
SMTP_PORT=
SMTP_SECURE=
SMTP_USER=
SMTP_PASSWORD=
SMTP_FROM=
```

- `SMTP_HOST`, `SMTP_PORT` et `SMTP_FROM` sont requis lorsque l'envoi d'e-mail est activé.
- `SMTP_USER` et `SMTP_PASSWORD` dépendent du serveur SMTP.
- `SMTP_PASSWORD` est un secret et ne doit jamais être journalisé.
- `SMTP_SECURE` doit être interprété selon la convention du client SMTP choisi.
- Les valeurs exactes par défaut de port et de sécurité restent à préciser selon la bibliothèque SMTP retenue.

## 6. Environnement Node

Variable logique minimale :
- `NODE_ENV` : `development`, `test` ou `production`.

Le nom physique existant peut être détecté et mappé. La configuration doit exposer une valeur normalisée telle que `config.nodeEnv`.

## 7. Cookie refresh web

Paramètres logiques :
- `HttpOnly=true` ;
- `Secure=true` en production ;
- `SameSite=Strict` par défaut, options configurables `Strict`, `Lax`, `None` ;
- `Path=/api/v1/auth/refresh` par défaut ;
- `Max-Age=604800` secondes, aligné sur le refresh token.

Le chemin du cookie doit suivre le préfixe de route configuré. La combinaison `SameSite=None` exige les attributs compatibles du navigateur, notamment `Secure`.

## 8. Origines autorisées / CSRF

Une liste centralisée d'origines autorisées est nécessaire pour valider `Origin` sur les requêtes sensibles utilisant le cookie refresh.

Le nom exact de la variable de configuration (par exemple `AUTH_ALLOWED_ORIGINS`) et la politique lorsque l'en-tête `Origin` est absent restent à finaliser. La valeur doit être validée et documentée ; ne pas accepter toutes les origines par défaut en production.

Le double-submit cookie n'est pas inclus dans le MVP.

## 9. Logger

Pino est configuré dans `src/lib/logger.js`.

Configuration minimale :
- niveau de log par environnement ;
- sortie JSON structurée ;
- redaction des champs sensibles, notamment password, OTP, tokens, secrets, cookies et en-têtes d'autorisation ;
- aucune donnée d'authentification sensible dans les logs.

Le nom de variable du niveau de log (par exemple `LOG_LEVEL`) reste à fixer lors de l'implémentation.

## 10. Configuration du projet AuthBlueprint

Le fichier `authblueprint.config.json` permet de personnaliser notamment :
- architecture (`layered` ou `feature-based`) ;
- langage (`javascript` ou `typescript`) ;
- système de modules (`commonjs` ou `esm`) ;
- chemins et noms de fichiers générés ;
- préfixe API ;
- stratégie de transport des tokens ;
- mapping entre clés logiques et noms physiques des variables d'environnement ;
- choix de gestionnaire de paquets si la détection est ambiguë.

Le manifeste local conserve les identifiants logiques stables, chemins, dépendances et informations d'intégrité des fichiers générés.

Le schéma exact de `authblueprint.config.json` et du manifeste reste à définir avant l'implémentation CLI.

## 11. Exemple `.env.example`

Cet exemple est un modèle documentaire ; il ne contient aucune valeur secrète :

```env
NODE_ENV=development

OTP_LENGTH=6
OTP_EXPIRES_IN=300
OTP_MAX_ATTEMPTS=5
OTP_RESEND_COOLDOWN=60
OTP_MAX_RESEND_ATTEMPTS=3
OTP_RESEND_WINDOW=900
OTP_HASH_SECRET=

ACCESS_TOKEN_EXPIRES_IN=900
REFRESH_TOKEN_EXPIRES_IN=604800
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=

SMTP_HOST=
SMTP_PORT=
SMTP_SECURE=
SMTP_USER=
SMTP_PASSWORD=
SMTP_FROM=

# À finaliser dans la configuration de sécurité :
# AUTH_ALLOWED_ORIGINS=
# LOG_LEVEL=info
```

## 12. Règles de sécurité de configuration

- Ne jamais committer `.env`.
- Ne jamais placer de secrets réels dans `.env.example`, les templates ou les logs.
- Valider la présence et le format des secrets au démarrage.
- Ne jamais générer ou remplacer un secret existant sans confirmation.
- Masquer les secrets dans les erreurs et logs.
- Les variables obligatoires ne doivent pas recevoir de valeur fictive silencieuse.
