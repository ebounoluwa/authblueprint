# AuthBlueprint — Schéma de configuration du projet

**Version :** 1.0  
**Statut :** FINAL — schéma normatif validé  
**Périmètre :** schéma normatif de `authblueprint.config.json`  
**Document propriétaire :** schéma de configuration du projet généré  
**Baseline documentaire :** 3.2

> Ce document lève la dette documentaire signalée dans [`configuration.md`](../product/configuration.md) (§10) et complète [`cli-specification-v1.0.md`](cli-specification-v1.0.md) (§6.5 et §13.6). Les décisions de la section 9 sont validées pour la baseline documentaire 3.2.

---

## 1. Objectif et périmètre

Ce document définit le schéma exact du fichier `authblueprint.config.json` : emplacement, structure JSON, types, valeurs par défaut, règles de validation, sérialisation, compatibilité et exemples.

Il couvre les paramètres de génération du projet cible. Les clés d'environnement d'exécution et leurs valeurs par défaut restent définies dans [`configuration.md`](../product/configuration.md) ; ce schéma ne contient jamais leurs valeurs, uniquement un mapping optionnel entre clés logiques et noms physiques de variables.

Sont exclus de ce document :

- le schéma du manifeste local, défini dans [`authblueprint-manifest-schema-v1.0.md`](authblueprint-manifest-schema-v1.0.md) ;
- le cycle de vie absent/créé/corrompu/sauvegardé et la cohérence config/manifeste, définis dans `configuration-and-manifest-lifecycle.md` (D3) ;
- le catalogue des templates et les noms exacts des fichiers générés (spécifications ultérieures) ;
- les valeurs réelles des secrets, qui ne doivent jamais figurer dans ce fichier.

## 2. Emplacement et format du fichier

- Nom exact : `authblueprint.config.json`.
- Emplacement : racine du projet cible (`ProjectContext.project.rootPath`).
- Encodage : UTF-8 sans BOM.
- Format : objet JSON strict, sans commentaire, sans virgule finale et sans clé dupliquée.
- Le fichier ne contient aucun secret, token, mot de passe, chaîne de connexion complète ni contenu `.env`.
- Toute propriété inconnue est rejetée ; elle n'est jamais ignorée ni supprimée automatiquement.

L'absence du fichier relève du cycle de vie D3. Lorsqu'il existe, il doit satisfaire intégralement le présent schéma.

## 3. Structure générale

Toutes les propriétés sont en `camelCase`. Sauf mention contraire, les objets interdisent les propriétés supplémentaires (`additionalProperties: false`).

| Propriété | Type | Obligatoire | Rôle |
|---|---|---:|---|
| `schemaVersion` | string | Oui | Version du schéma de configuration ; seule la valeur `"1.0"` est acceptée par la CLI v1.0 |
| `project` | object | Oui | Paramètres structurants du projet cible |
| `api` | object | Oui | Préfixe des routes et stratégie de transport des jetons |
| `paths` | object | Non | Surcharges de chemins de génération par rapport aux valeurs par défaut |
| `environment` | object | Non | Mapping entre clés logiques et noms physiques de variables d'environnement |

### 3.1 `project`

| Propriété | Type | Obligatoire | Valeurs autorisées | Valeur par défaut (nouveau projet) |
|---|---|---:|---|---|
| `architecture` | string | Oui | `layered`, `feature-based` | `layered` |
| `language` | string | Oui | `javascript`, `typescript` | `javascript` |
| `moduleSystem` | string | Oui | `commonjs`, `esm` | `commonjs` |
| `packageManager` | string | Oui | `npm`, `pnpm`, `yarn` | `npm` |

Les quatre propriétés sont persistées explicitement après résolution. Pour un projet existant, les valeurs sont celles détectées et confirmées selon les règles de la CLI ; aucune conversion automatique n'est effectuée. Les valeurs par défaut ne s'appliquent qu'à l'initialisation d'un nouveau projet ou lors de la résolution d'une clé absente dans une opération de lecture autorisée.

### 3.2 `api`

| Propriété | Type | Obligatoire | Valeurs autorisées | Défaut |
|---|---|---:|---|---|
| `prefix` | string | Oui | Chemin d'API normalisé | `/api/v1/auth` |
| `tokenTransport` | string | Non | `web-cookie`, `mobile-json` | Aucun — choix explicite requis avant génération de `login` ou `refresh` |

Règles sur `api.prefix` :

- commence par `/` ;
- segments non vides séparés par `/`, sans `//` ;
- pas de `/` final, sauf si le préfixe vaut `/` ;
- caractères autorisés dans les segments : lettres ASCII, chiffres, `-`, `_`, `.` ;
- pas de query, fragment, espace ni segment `.` ou `..` ;
- longueur maximale : 128 caractères.

`tokenTransport` ne possède volontairement aucune valeur par défaut : le type de client ne doit pas être déduit silencieusement. En mode non interactif, l'absence de cette valeur au moment de générer `login` ou `refresh` produit une erreur explicite (code de sortie `2`).

### 3.3 `paths`

Toutes les valeurs sont des chemins relatifs POSIX, séparés par `/`, sans slash initial, sans slash final, sans segment vide, sans `.` ni `..`, sans `\`, sans préfixe de lecteur et sans caractère de contrôle.

| Propriété | Type | Obligatoire | Défaut |
|---|---|---:|---|
| `sourceRoot` | string | Non | `src` |
| `testRoot` | string | Non | `tests` |
| `layers` | object | Non | Dépend de `project.architecture` (voir ci-dessous) |

`paths.layers` est un objet dont les clés autorisées sont exactement les treize identifiants logiques de couches :

```text
config, errors, middlewares, integrations, controllers, services,
repositories, helpers, builders, rules, validators, utils, lib
```

Ses valeurs sont relatives à `paths.sourceRoot`. Une couche omise reçoit sa valeur par défaut selon `project.architecture`.

| Couche | Défaut `layered` | Défaut `feature-based` |
|---|---|---|
| `config` | `config` | `config` |
| `errors` | `errors` | `errors` |
| `middlewares` | `middlewares` | `middlewares` |
| `integrations` | `integrations` | `integrations` |
| `lib` | `lib` | `lib` |
| `controllers` | `controllers` | `modules/auth/controllers` |
| `services` | `services` | `modules/auth/services` |
| `repositories` | `repositories` | `modules/auth/repositories` |
| `helpers` | `helpers` | `modules/auth/helpers` |
| `builders` | `builders` | `modules/auth/builders` |
| `rules` | `rules` | `modules/auth/rules` |
| `validators` | `validators` | `modules/auth/validators` |
| `utils` | `utils` | `modules/auth/utils` |

Règles supplémentaires :

- deux couches ne peuvent pas résoudre vers le même chemin normalisé ;
- toute valeur doit rester sous `paths.sourceRoot` après résolution ;
- les noms de fichiers générés restent régis par les conventions d'architecture (`nomFonctionnel.nomCouche.ext`) ; ce schéma ne permet pas de renommer individuellement chaque fichier en v1.0.

### 3.4 `environment`

`environment` ne contient que des noms de variables, jamais de valeurs.

| Propriété | Type | Obligatoire | Défaut |
|---|---|---:|---|
| `variables` | object | Non | Mapping identité pour toutes les clés logiques |

`environment.variables` associe une clé logique autorisée à un nom physique de variable d'environnement. Une clé logique absente conserve le mapping identité (nom physique identique au nom logique).

Clés logiques autorisées dans la version 1.0 (définies par [`configuration.md`](../product/configuration.md)) :

```text
NODE_ENV
OTP_LENGTH
OTP_EXPIRES_IN
OTP_MAX_ATTEMPTS
OTP_RESEND_COOLDOWN
OTP_MAX_RESEND_ATTEMPTS
OTP_RESEND_WINDOW
OTP_HASH_SECRET
ACCESS_TOKEN_EXPIRES_IN
REFRESH_TOKEN_EXPIRES_IN
JWT_ACCESS_SECRET
JWT_REFRESH_SECRET
SMTP_HOST
SMTP_PORT
SMTP_SECURE
SMTP_USER
SMTP_PASSWORD
SMTP_FROM
AUTH_ALLOWED_ORIGINS
LOG_LEVEL
```

Règles :

- chaque valeur est une chaîne non vide conforme à `^[A-Za-z_][A-Za-z0-9_]*$` ;
- après résolution des mappages identité, deux clés logiques ne peuvent pas pointer vers le même nom physique ;
- les clés logiques inconnues sont rejetées ;
- les secrets ne sont jamais stockés dans ce fichier.

## 4. Résolution des valeurs par défaut

La configuration effective est obtenue en appliquant les règles suivantes dans l'ordre :

1. lecture et validation syntaxique du JSON ;
2. contrôle de `schemaVersion` ;
3. application des valeurs par défaut des champs obligatoires et des sections optionnelles ;
4. fusion des surcharges `paths` et `environment` avec leurs valeurs par défaut ;
5. validation des contraintes de domaine, d'unicité et de collision.

Les valeurs par défaut ne sont jamais écrites à la place d'une surcharge existante. Les constantes de configuration d'exécution (durées OTP/JWT, SMTP, etc.) restent régies par `configuration.md` et les variables d'environnement ; elles ne sont pas dupliquées dans `authblueprint.config.json`.

## 5. Sérialisation canonique

Lorsqu'une commande écrit le fichier, elle produit un JSON UTF-8 lisible avec indentation de deux espaces et retour à la ligne final :

- `schemaVersion`, `project` et `api.prefix` sont toujours présents ;
- `api.tokenTransport` n'est écrit que s'il a été explicitement choisi ;
- `paths` n'est écrit que s'il contient au moins une surcharge différente du défaut effectif ;
- `paths.layers` n'écrit que les couches surchargées ;
- `environment.variables` n'écrit que les mappages différents du mapping identité ;
- les sections devenues vides après un `--reset` sont supprimées ;
- l'ordre des clés suit l'ordre du présent schéma.

## 6. Validation et diagnostics

La validation s'effectue avant toute écriture ou génération. En cas d'échec, la CLI s'arrête sans modifier le projet et retourne le code de sortie `3` (configuration ou manifeste invalide/incompatible), sauf pour une valeur manquante de `tokenTransport` en mode non interactif qui relève du code `2` conformément à la spécification CLI.

Codes d'erreur proposés (stables, à rattacher au futur catalogue d'erreurs) :

| Code | Cas |
|---|---|
| `CONFIG_JSON_INVALID` | JSON illisible, non-objet, clé dupliquée ou syntaxe invalide |
| `CONFIG_SCHEMA_UNSUPPORTED` | `schemaVersion` absent ou différent de `"1.0"` |
| `CONFIG_PROPERTY_UNKNOWN` | Propriété supplémentaire ou clé logique inconnue |
| `CONFIG_TYPE_INVALID` | Type JSON incorrect |
| `CONFIG_VALUE_INVALID` | Valeur hors énumération, préfixe d'API invalide ou nom de variable invalide |
| `CONFIG_PATH_INVALID` | Chemin absolu, traversal, segment interdit ou collision de chemins |
| `CONFIG_MAPPING_CONFLICT` | Plusieurs clés logiques résolues vers le même nom physique |

Chaque diagnostic inclut le chemin JSON concerné (par exemple `api.prefix`, `paths.layers.controllers`, `environment.variables.SMTP_HOST`) sans exposer de valeur secrète.

## 7. Compatibilité et évolution

- La CLI v1.0 accepte uniquement `schemaVersion: "1.0"`. Une version absente, inconnue ou incompatible provoque un refus contrôlé.
- Toute évolution incompatible ou ajout de propriété est accompagnée d'un changement de `schemaVersion` ; une migration n'est jamais implicite.
- Aucune propriété inconnue n'est supprimée ou ignorée silencieusement.
- Une future commande de migration devra être documentée, sauvegarder le fichier original et s'exécuter de façon transactionnelle.
- Les modifications de schéma suivent la procédure de proposition, revue d'impact, validation explicite et version documentaire.

## 8. Exemples

### 8.1 Exemple minimal valide — nouveau projet

```json
{
  "schemaVersion": "1.0",
  "project": {
    "architecture": "layered",
    "language": "javascript",
    "moduleSystem": "commonjs",
    "packageManager": "npm"
  },
  "api": {
    "prefix": "/api/v1/auth"
  }
}
```

Configuration effective : chemins par défaut Layered, mapping d'environnement identité, transport des jetons non encore choisi.

### 8.2 Exemple valide — projet existant avec surcharges

```json
{
  "schemaVersion": "1.0",
  "project": {
    "architecture": "feature-based",
    "language": "typescript",
    "moduleSystem": "esm",
    "packageManager": "pnpm"
  },
  "api": {
    "prefix": "/api/auth",
    "tokenTransport": "mobile-json"
  },
  "paths": {
    "sourceRoot": "app",
    "testRoot": "test",
    "layers": {
      "middlewares": "http/middlewares",
      "controllers": "modules/auth/http/controllers"
    }
  },
  "environment": {
    "variables": {
      "SMTP_USER": "MAIL_USER",
      "SMTP_PASSWORD": "MAIL_PASSWORD"
    }
  }
}
```

### 8.3 Exemples invalides

```json
{ "schemaVersion": "1.0", "project": {}, "api": { "prefix": "/api/v1/auth" } }
```

Invalide : propriétés obligatoires de `project` manquantes.

```json
{ "schemaVersion": "2.0", "project": { "architecture": "layered", "language": "javascript", "moduleSystem": "commonjs", "packageManager": "npm" }, "api": { "prefix": "/api/v1/auth" } }
```

Invalide : `schemaVersion` non supportée.

```json
{ "schemaVersion": "1.0", "project": { "architecture": "layered", "language": "javascript", "moduleSystem": "commonjs", "packageManager": "npm" }, "api": { "prefix": "api/v1/auth" }, "unknownKey": true }
```

Invalide : préfixe sans `/` initial et propriété inconnue.

```json
{ "schemaVersion": "1.0", "project": { "architecture": "layered", "language": "javascript", "moduleSystem": "commonjs", "packageManager": "npm" }, "api": { "prefix": "/api/v1/auth" }, "paths": { "layers": { "controllers": "../outside" } } }
```

Invalide : traversal hors de `sourceRoot`.

```json
{ "schemaVersion": "1.0", "project": { "architecture": "layered", "language": "javascript", "moduleSystem": "commonjs", "packageManager": "npm" }, "api": { "prefix": "/api/v1/auth" }, "environment": { "variables": { "JWT_ACCESS_SECRET": "NODE_ENV" } } }
```

Invalide : collision de noms physiques après résolution et tentative de mapper un secret vers une autre variable.

## 9. Décisions validées

1. Fichier `authblueprint.config.json` à la racine du projet, JSON strict UTF-8 sans commentaire.
2. Structure racine `schemaVersion`, `project`, `api`, `paths`, `environment`.
3. `schemaVersion` exact `"1.0"` pour la CLI v1.0, sans migration implicite.
4. Énumérations et valeurs par défaut de `project` : `layered`, `javascript`, `commonjs`, `npm`.
5. `api.tokenTransport` limité à `web-cookie` et `mobile-json`, sans valeur par défaut, requis avant génération de `login`/`refresh`.
6. Surcharges de chemins par couche relatives à `sourceRoot`, avec défauts Layered/Feature-based définis au §3.3.
7. Mapping d'environnement limité aux clés logiques de `configuration.md`, identité par défaut, aucun secret stocké.
8. Écriture canonique avec omission des surcharges par défaut et suppression des sections vides.
9. Jeu de codes d'erreur `CONFIG_*` et code de sortie `3`, sauf absence de `tokenTransport` en non interactif (`2`).

---

**Fin du schéma de configuration AuthBlueprint v1.0.**
