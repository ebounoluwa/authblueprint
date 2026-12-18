# AuthBlueprint — Schéma du manifeste local

**Version :** 1.0  
**Statut :** PROPOSITION — À VALIDER  
**Périmètre :** schéma normatif de `authblueprint.manifest.json`  
**Document propriétaire :** schéma du manifeste local AuthBlueprint  
**Baseline documentaire :** 3.2 (proposition P1)

> Ce document lève la dette documentaire signalée dans [`configuration.md`](../product/configuration.md) (§10) et précise les exigences de [`cli-specification-v1.0.md`](cli-specification-v1.0.md) (§8 et §13.6). Il ne devient normatif qu'après validation explicite des décisions de la section 11.

---

## 1. Objectif et périmètre

Ce document définit le schéma exact du manifeste local : emplacement, structure JSON, types, invariants, règles de validation, sérialisation canonique, compatibilité et exemples.

Le manifeste conserve l'état géré par AuthBlueprint : fonctionnalités installées, fichiers suivis, identifiants logiques stables, templates utilisés, empreintes SHA-256, dépendances entre fonctionnalités et provenance des packages npm.

Sont exclus de ce document :

- le schéma de `authblueprint.config.json`, défini dans [`authblueprint-config-schema-v1.0.md`](authblueprint-config-schema-v1.0.md) ;
- le cycle de vie absent/créé/corrompu/sauvegardé, les sauvegardes et la cohérence config/manifeste, définis dans `configuration-and-manifest-lifecycle.md` (D3) ;
- les contrats détaillés du plan de changement, du journal, du staging et du rollback, définis dans `change-plan-and-transaction-spec-v1.0.md` (B4) ;
- le catalogue des templates et leurs règles de rendu, définis dans `template-system-spec-v1.0.md` (B5) ;
- toute migration de schéma, qui reste hors périmètre de la CLI v1.0.

## 2. Emplacement et format du fichier

- Nom exact : `authblueprint.manifest.json`.
- Emplacement : racine du projet cible (`ProjectContext.project.rootPath`).
- `ProjectContext.authblueprint.manifestPath` désigne le chemin absolu de ce fichier lorsqu'il existe.
- Encodage : UTF-8 sans BOM.
- Format : objet JSON strict, sans commentaire, sans virgule finale et sans clé dupliquée.
- Le fichier est destiné à être versionné dans le dépôt du projet.
- Il ne contient jamais de secret, token, mot de passe, chaîne de connexion, contenu `.env` ni contenu de fichier généré.
- Le manifeste ne se référence pas lui-même dans `files[]`.

L'absence du fichier relève du cycle de vie D3. Lorsqu'il existe, il doit satisfaire intégralement le présent schéma.

## 3. Structure générale et types communs

Toutes les propriétés sont en `camelCase`. Sauf mention contraire, chaque objet interdit les propriétés supplémentaires (`additionalProperties: false`).

### 3.1 Structure racine

| Propriété | Type | Obligatoire | Rôle |
|---|---|---:|---|
| `schemaVersion` | string | Oui | Version du schéma du manifeste ; seule la valeur `"1.0"` est acceptée par la CLI v1.0 |
| `authblueprintVersion` | string | Oui | Version SemVer 2.0.0 de la CLI ayant écrit pour la dernière fois le manifeste avec succès |
| `features` | array | Oui | Fonctionnalités installées ; peut être vide après `init` |
| `files` | array | Oui | Fichiers suivis par AuthBlueprint |
| `packages` | array | Oui | Packages npm connus d'AuthBlueprint et leur provenance |

Les cinq propriétés racine sont toujours présentes, y compris lorsque les tableaux sont vides.

### 3.2 Types communs

- **Version SemVer :** chaîne conforme à SemVer 2.0.0, exacte, sans préfixe `v` ni opérateur de plage.
- **Identifiant logique :** chaîne ASCII conforme à `^[a-z][a-z0-9]*(?:[.-][a-z0-9]+)*$`, de longueur maximale 128. Un identifiant logique est stable et indépendant du chemin physique.
- **Empreinte SHA-256 :** chaîne de 64 caractères hexadécimaux minuscules (`^[0-9a-f]{64}$`).
- **Chemin relatif normalisé :** chemin POSIX relatif à la racine du projet, séparé par `/`, sans slash initial ni final, sans segment vide, `.` ou `..`, sans `\`, sans préfixe de lecteur et sans caractère de contrôle.
- **Tableau trié :** à l'écriture, les tableaux d'identifiants sont triés par ordre lexicographique ASCII croissant et sans doublon. À la lecture, l'ordre n'est pas significatif ; l'unicité et les références sont contrôlées.

### 3.3 Informations non stockées

Le manifeste ne duplique pas les paramètres de configuration, les valeurs par défaut d'exécution, les secrets, les versions résolues des lockfiles ni les contenus de fichiers. Les paramètres de génération restent dans `authblueprint.config.json` ; les versions résolues par le gestionnaire de paquets restent dans les lockfiles.

## 4. `features` — Fonctionnalités installées

Chaque entrée décrit une fonctionnalité effectivement installée.

| Propriété | Type | Obligatoire | Règles |
|---|---|---:|---|
| `id` | string | Oui | Identifiant de fonctionnalité ; en v1.0, uniquement `registration`, `email-verification`, `login` ou `refresh` |
| `version` | string | Oui | Version SemVer de la fonctionnalité et de son ensemble de templates |
| `dependsOn` | string[] | Oui | Identifiants des fonctionnalités installées requises ; tableau éventuellement vide |

Invariants :

- les `id` sont uniques ;
- chaque élément de `dependsOn` référence une fonctionnalité présente dans `features` ;
- une fonctionnalité ne peut pas se référencer elle-même ni former de cycle de dépendances ;
- `verify-otp` et `resend-otp` ne sont pas des fonctionnalités et ne peuvent pas apparaître dans `features` ;
- `core` n'est pas une fonctionnalité et ne peut pas apparaître dans `features` ;
- la projection vers `ProjectContext.authblueprint.installedFeatures` est exactement `{ id, version }` pour chaque entrée, sans exposer `dependsOn`.

## 5. `files` — Fichiers suivis

Chaque entrée décrit un fichier créé ou modifié par AuthBlueprint.

| Propriété | Type | Obligatoire | Règles |
|---|---|---:|---|
| `id` | string | Oui | Identifiant logique stable du fichier, indépendant de son chemin |
| `path` | string | Oui | Chemin relatif normalisé à la racine du projet |
| `kind` | string | Oui | `source`, `test` ou `config` |
| `origin` | string | Oui | `created` ou `existing` |
| `templates` | array | Oui | Un ou plusieurs `{ id, version }` décrivant les templates ayant contribué au contenu généré |
| `generatedSha256` | string | Oui | Empreinte SHA-256 des octets exacts du fichier après la dernière écriture réussie d'AuthBlueprint |
| `featureIds` | string[] | Oui | Fonctionnalités installées qui requièrent ce fichier ; tableau vide pour un fichier du socle `core` |

### 5.1 `id` et `path`

- `id` est unique et stable : changer un chemin physique ou une convention de nommage ne change pas l'identifiant logique.
- `path` est unique après normalisation.
- `path` ne peut pas désigner un chemin hors de la racine, un répertoire `.git/` ou `node_modules/`.
- À la racine, `path` ne peut pas désigner `authblueprint.manifest.json`, `authblueprint.config.json`, `.env`, `.env.*`, `package.json`, `package-lock.json`, `pnpm-lock.yaml` ou `yarn.lock`. Ces fichiers relèvent respectivement du manifeste, de la configuration, des secrets, des packages ou du gestionnaire de paquets.
- Un fichier suivi reste enregistré même s'il est supprimé manuellement du disque, afin que `doctor` et les plans puissent détecter l'absence sans le recréer silencieusement.

### 5.2 `origin`

- `created` : le fichier a été créé par AuthBlueprint.
- `existing` : le fichier préexistait dans le projet et AuthBlueprint l'a modifié ou intégré.
- `origin` est fixé lors de la première prise en charge et reste inchangé tant que le fichier est suivi.

Un fichier `existing` n'est jamais supprimé par `remove`. Un fichier `created` ne peut être supprimé que si plus aucune fonctionnalité installée ne le requiert et si son empreinte actuelle permet une suppression sûre.

### 5.3 `templates` et `generatedSha256`

- `templates` est un tableau non vide d'objets `{ id, version }` ; `id` est un identifiant logique, `version` une version SemVer, et les `id` sont uniques dans le tableau.
- Pour un fichier partagé, `templates` liste les templates qui ont contribué à son contenu ; pour un fichier d'intégration, il identifie le template d'intégration appliqué.
- `generatedSha256` est calculé sur les octets exacts écrits par AuthBlueprint, sans normalisation supplémentaire.
- La comparaison entre l'empreinte actuelle du fichier et `generatedSha256` détecte les modifications manuelles, les remplacements par un tiers, les suppressions et les divergences de version.
- Une mise à jour automatique n'est autorisée que si l'empreinte actuelle correspond à `generatedSha256`, conformément à [`cli-specification-v1.0.md`](cli-specification-v1.0.md) (§13.8).

### 5.4 `featureIds` et composants partagés

- Chaque élément de `featureIds` référence une fonctionnalité présente dans `features`.
- Un fichier référencé par plusieurs fonctionnalités est partagé : `remove` ne le supprime pas tant qu'une autre fonctionnalité installée le référence.
- Un tableau `featureIds` vide identifie un fichier du socle `core`. Il n'est pas supprimé par le retrait d'une fonctionnalité.
- Si un fichier créé pour une fonctionnalité est conservé lors d'un `remove` pour cause de modification manuelle ou de conflit, il cesse d'être suivi par AuthBlueprint plutôt que d'être attribué artificiellement à `core`.

## 6. `packages` — Dépendances et provenance

Chaque entrée décrit un package npm requis par une fonctionnalité installée ou par le socle `core`.

| Propriété | Type | Obligatoire | Règles |
|---|---|---:|---|
| `name` | string | Oui | Nom npm valide, unique dans `packages` |
| `version` | string | Oui | Version exacte SemVer si `provenance` vaut `authblueprint-added` ; spécification de version npm non vide déclarée ou résolue au moment de la première observation si `provenance` vaut `preexisting` |
| `manager` | string | Oui | `npm`, `pnpm` ou `yarn` |
| `provenance` | string | Oui | `authblueprint-added` ou `preexisting` |
| `requiredBy` | string[] | Oui | Tableau non vide contenant `"core"` et/ou des identifiants de fonctionnalités installées |

### 6.1 Provenance

- `authblueprint-added` : le package était absent de la déclaration du projet avant l'opération d'installation AuthBlueprint qui l'a ajouté. La version enregistrée est la version exacte demandée par le catalogue de templates et effectivement installée.
- `preexisting` : le package était déjà déclaré dans le projet avant l'intervention d'AuthBlueprint. Sa version enregistrée reflète la spécification déclarée ou résolue localement, sans requête réseau.

Un package ne peut être désinstallé que si `provenance` vaut `authblueprint-added`, qu'aucune fonctionnalité restante ni `core` ne figure dans `requiredBy`, et que l'opération de retrait est sûre. Un package `preexisting` n'est jamais désinstallé automatiquement.

### 6.2 Références et mise à jour

- Chaque élément de `requiredBy` vaut `"core"` ou référence une fonctionnalité présente dans `features`.
- `"core"` est une valeur réservée et n'est pas une fonctionnalité.
- À l'issue d'un `remove` ou d'un `update`, seuls les packages encore requis par `core` ou par une fonctionnalité installée restent dans `packages`. Un package qui n'est plus requis est retiré du manifeste ; s'il est conservé dans le projet, il devient non suivi et ne peut plus être désinstallé automatiquement par AuthBlueprint.
- Le manifeste ne remplace pas `package.json` ni les lockfiles : il établit la provenance AuthBlueprint, tandis que le gestionnaire de paquets reste propriétaire des déclarations et résolutions.

## 7. Invariants de validation

Avant toute opération qui lit ou écrit le manifeste, la CLI valide dans l'ordre :

1. lisibilité et syntaxe JSON stricte, sans clé dupliquée ;
2. présence et valeur exacte de `schemaVersion` ;
3. absence de propriétés inconnues et conformité des types ;
4. domaines de valeurs, formats SemVer, identifiants, chemins et empreintes ;
5. unicité des identifiants, chemins, noms de packages et identifiants de templates par fichier ;
6. intégrité référentielle des dépendances de fonctionnalités, de `featureIds` et de `requiredBy` ;
7. absence de cycle dans le graphe `features[].dependsOn` ;
8. cohérence des tableaux obligatoires et des invariants de provenance.

La validation du manifeste est distincte du contrôle d'intégrité des fichiers. Un manifeste peut être structurellement valide alors qu'un fichier suivi est absent ou modifié ; ces écarts relèvent de `doctor` et des plans de changement, sont signalés sans réparation automatique et ne transforment pas le manifeste en manifeste invalide.

En cas d'échec de validation structurelle, la CLI s'arrête sans modifier le projet et retourne le code de sortie `3` (configuration ou manifeste invalide/incompatible).

Codes d'erreur proposés, stables et à rattacher au futur catalogue d'erreurs :

| Code | Cas |
|---|---|
| `MANIFEST_JSON_INVALID` | JSON illisible, non-objet, clé dupliquée ou syntaxe invalide |
| `MANIFEST_SCHEMA_UNSUPPORTED` | `schemaVersion` absent ou différent de `"1.0"` |
| `MANIFEST_PROPERTY_UNKNOWN` | Propriété supplémentaire dans le manifeste ou un objet imbriqué |
| `MANIFEST_TYPE_INVALID` | Type JSON incorrect |
| `MANIFEST_VALUE_INVALID` | Valeur hors énumération, SemVer invalide, hash invalide, package ou version invalide |
| `MANIFEST_PATH_INVALID` | Chemin absolu, traversal, segment interdit ou chemin réservé |
| `MANIFEST_DUPLICATE_ENTRY` | Identifiant, chemin, package ou template dupliqué |
| `MANIFEST_REFERENCE_INVALID` | Référence de fonctionnalité, de `featureIds`, de `requiredBy` ou auto-référence invalide |
| `MANIFEST_DEPENDENCY_CYCLE` | Cycle dans les dépendances entre fonctionnalités |

Chaque diagnostic inclut le chemin JSON concerné (par exemple `features[1].dependsOn[0]`, `files[2].path`, `packages[0].provenance`) sans exposer de valeur secrète. Ces codes de validation sont distincts des avertissements de détection `AUTHBLUEPRINT_*` définis par [`project-context-detectors-spec-v1.0.md`](project-context-detectors-spec-v1.0.md).

## 8. Sérialisation canonique

Lorsqu'une commande écrit le manifeste, elle produit un JSON UTF-8 lisible avec indentation de deux espaces et retour à la ligne final :

- ordre des clés conforme au présent schéma ;
- `features` trié par `id` ;
- `files` trié par `id` ;
- `packages` trié par `name` ;
- `dependsOn`, `featureIds` et `requiredBy` triés et dédoublonnés ;
- `templates` trié par `id` ;
- tableaux vides écrits comme `[]` ;
- aucune propriété absente ou supplémentaire, aucun horodatage ni champ volatil non défini par le schéma.

Le manifeste est écrit par le moteur transactionnel avec le reste des changements : un échec avant le commit ne doit pas laisser un manifeste partiellement mis à jour.

## 9. Projection vers `ProjectContext`

Lorsque le manifeste est présent et valide :

- `ProjectContext.authblueprint.manifestExists` vaut `true` ;
- `manifestPath` vaut le chemin absolu du manifeste ;
- `manifestStatus` vaut `valid` ;
- `schemaVersion` et `authblueprintVersion` reprennent les valeurs du manifeste ;
- `installedFeatures` reprend uniquement `{ id, version }` pour chaque entrée de `features` ;
- `isInitialized` vaut `true`.

Un manifeste illisible, invalide ou de schéma incompatible donne `manifestStatus: invalid` ou `unknown` selon les règles de [`project-context-spec-v1.0.md`](project-context-spec-v1.0.md) (§11.10), avec `installedFeatures: []`. Les incohérences entre le manifeste et les fichiers générés sont signalées par les avertissements dédiés, sans réparation.

## 10. Compatibilité et évolution

- La CLI v1.0 accepte uniquement `schemaVersion: "1.0"`. Un schéma absent, inconnu ou incompatible provoque un refus contrôlé avant toute écriture.
- Le schéma du manifeste est versionné séparément de la CLI, du schéma de configuration, des fonctionnalités et des templates.
- Toute évolution de structure, de sémantique ou de catalogue de fonctionnalités incompatible nécessite une nouvelle version de `schemaVersion`.
- Une migration de schéma n'est jamais implicite. Une future commande de migration devra être documentée, sauvegarder le manifeste original et s'exécuter de façon transactionnelle.
- Toute propriété inconnue est rejetée ; elle n'est jamais supprimée ni ignorée silencieusement.
- Les modifications de schéma suivent la procédure de proposition, revue d'impact, validation explicite et version documentaire.

## 11. Décisions à valider

1. Nom et emplacement : `authblueprint.manifest.json` à la racine du projet, JSON strict UTF-8, versionné dans le dépôt.
2. Structure racine `schemaVersion`, `authblueprintVersion`, `features`, `files`, `packages`, avec propriétés supplémentaires interdites.
3. `schemaVersion` exact `"1.0"` pour la CLI v1.0, sans migration implicite ; catalogue de fonctionnalités v1.0 limité à `registration`, `email-verification`, `login` et `refresh`.
4. Entrées `features` limitées à `id`, `version`, `dependsOn` ; dépendances référencées, installées et acycliques.
5. Entrées `files` avec `id`, `path`, `kind`, `origin`, `templates`, `generatedSha256`, `featureIds` ; identifiants logiques stables, chemins uniques et restrictions sur les fichiers réservés.
6. Sémantique de `origin`: `created` ou `existing`, un fichier préexistant n'étant jamais supprimé par `remove`.
7. Entrées `packages` avec `name`, `version`, `manager`, `provenance`, `requiredBy` ; provenance `authblueprint-added` ou `preexisting` et conditions de désinstallation alignées sur la spécification CLI.
8. Serialisation canonique, validation référentielle et distinction entre validation structurelle et contrôle d'intégrité des fichiers.
9. Codes d'erreur `MANIFEST_*` et code de sortie `3` en cas de manifeste invalide ou incompatible.

## 12. Exemples

Les empreintes et versions ci-dessous sont illustratives.

### 12.1 Exemple minimal valide — projet initialisé sans fonctionnalité

```json
{
  "schemaVersion": "1.0",
  "authblueprintVersion": "1.0.0",
  "features": [],
  "files": [
    {
      "id": "app.entry",
      "path": "src/app.js",
      "kind": "source",
      "origin": "created",
      "templates": [
        {
          "id": "core.app",
          "version": "1.0.0"
        }
      ],
      "generatedSha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
      "featureIds": []
    }
  ],
  "packages": [
    {
      "name": "express",
      "version": "^5.1.0",
      "manager": "npm",
      "provenance": "preexisting",
      "requiredBy": [
        "core"
      ]
    }
  ]
}
```

### 12.2 Exemple valide — fonctionnalités installées et fichiers partagés

```json
{
  "schemaVersion": "1.0",
  "authblueprintVersion": "1.0.0",
  "features": [
    {
      "id": "email-verification",
      "version": "1.0.0",
      "dependsOn": [
        "registration"
      ]
    },
    {
      "id": "login",
      "version": "1.0.0",
      "dependsOn": [
        "email-verification",
        "registration"
      ]
    },
    {
      "id": "registration",
      "version": "1.0.0",
      "dependsOn": []
    }
  ],
  "files": [
    {
      "id": "app.entry",
      "path": "src/app.js",
      "kind": "source",
      "origin": "existing",
      "templates": [
        {
          "id": "auth.routes-mount",
          "version": "1.0.0"
        },
        {
          "id": "core.app-routing",
          "version": "1.0.0"
        }
      ],
      "generatedSha256": "4e07408562bedb8b60ce05c1decfe3ad16b72230967de01f640b7e4729b49fce",
      "featureIds": [
        "email-verification",
        "login",
        "registration"
      ]
    },
    {
      "id": "auth.routes",
      "path": "src/modules/auth/routes/auth.routes.js",
      "kind": "source",
      "origin": "created",
      "templates": [
        {
          "id": "auth.routes",
          "version": "1.0.0"
        }
      ],
      "generatedSha256": "6b86b273ff34fce19d6b804eff5a3f5747ada4eaa22f1d49c01e52ddb7875b4b",
      "featureIds": [
        "email-verification",
        "login",
        "registration"
      ]
    },
    {
      "id": "email-verification.controller",
      "path": "src/modules/auth/controllers/email-verification.controller.js",
      "kind": "source",
      "origin": "created",
      "templates": [
        {
          "id": "email-verification.controller",
          "version": "1.0.0"
        }
      ],
      "generatedSha256": "d4735e3a265e16eee03f59718b9b5d03019c07d8b6c51f90da3a666eec13ab35",
      "featureIds": [
        "email-verification"
      ]
    },
    {
      "id": "email-verification.controller.test",
      "path": "tests/modules/auth/controllers/email-verification.controller.test.js",
      "kind": "test",
      "origin": "created",
      "templates": [
        {
          "id": "email-verification.controller.test",
          "version": "1.0.0"
        }
      ],
      "generatedSha256": "4e07408562bedb8b60ce05c1decfe3ad16b72230967de01f640b7e4729b49fce",
      "featureIds": [
        "email-verification"
      ]
    }
  ],
  "packages": [
    {
      "name": "argon2",
      "version": "0.44.0",
      "manager": "npm",
      "provenance": "authblueprint-added",
      "requiredBy": [
        "registration"
      ]
    },
    {
      "name": "express",
      "version": "^5.1.0",
      "manager": "npm",
      "provenance": "preexisting",
      "requiredBy": [
        "core"
      ]
    },
    {
      "name": "jose",
      "version": "6.0.11",
      "manager": "npm",
      "provenance": "authblueprint-added",
      "requiredBy": [
        "email-verification",
        "login"
      ]
    },
    {
      "name": "nodemailer",
      "version": "7.0.0",
      "manager": "npm",
      "provenance": "authblueprint-added",
      "requiredBy": [
        "email-verification"
      ]
    }
  ]
}
```

### 12.3 Exemples invalides

```json
{
  "schemaVersion": "2.0",
  "authblueprintVersion": "1.0.0",
  "features": [],
  "files": [],
  "packages": []
}
```

Invalide : `schemaVersion` non supportée (`MANIFEST_SCHEMA_UNSUPPORTED`).

```json
{
  "schemaVersion": "1.0",
  "authblueprintVersion": "1.0.0",
  "features": [
    {
      "id": "login",
      "version": "1.0.0",
      "dependsOn": [
        "registration"
      ]
    }
  ],
  "files": [],
  "packages": []
}
```

Invalide : `dependsOn` référence une fonctionnalité non installée (`MANIFEST_REFERENCE_INVALID`).

```json
{
  "schemaVersion": "1.0",
  "authblueprintVersion": "1.0.0",
  "features": [
    {
      "id": "login",
      "version": "1.0.0",
      "dependsOn": [
        "registration"
      ]
    },
    {
      "id": "registration",
      "version": "1.0.0",
      "dependsOn": [
        "login"
      ]
    }
  ],
  "files": [],
  "packages": []
}
```

Invalide : cycle entre fonctionnalités (`MANIFEST_DEPENDENCY_CYCLE`).

```json
{
  "schemaVersion": "1.0",
  "authblueprintVersion": "1.0.0",
  "features": [],
  "files": [
    {
      "id": "auth.routes",
      "path": "../outside.js",
      "kind": "source",
      "origin": "created",
      "templates": [
        {
          "id": "auth.routes",
          "version": "1.0.0"
        }
      ],
      "generatedSha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
      "featureIds": []
    }
  ],
  "packages": []
}
```

Invalide : traversée hors du projet (`MANIFEST_PATH_INVALID`).

```json
{
  "schemaVersion": "1.0",
  "authblueprintVersion": "1.0.0",
  "features": [],
  "files": [
    {
      "id": "auth.routes",
      "path": "src/auth.routes.js",
      "kind": "source",
      "origin": "created",
      "templates": [
        {
          "id": "auth.routes",
          "version": "1.0.0"
        }
      ],
      "generatedSha256": "ABC123",
      "featureIds": []
    }
  ],
  "packages": []
}
```

Invalide : empreinte SHA-256 invalide (`MANIFEST_VALUE_INVALID`).

```json
{
  "schemaVersion": "1.0",
  "authblueprintVersion": "1.0.0",
  "features": [],
  "files": [],
  "packages": [
    {
      "name": "jose",
      "version": "6.0.11",
      "manager": "npm",
      "provenance": "authblueprint-added",
      "requiredBy": []
    }
  ]
}
```

Invalide : `requiredBy` vide (`MANIFEST_VALUE_INVALID`).

---

**Fin de la proposition de schéma du manifeste local AuthBlueprint v1.0.**
