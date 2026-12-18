# AuthBlueprint — Plan de changement et transaction

**Version :** 1.0  
**Statut :** PROPOSITION — À VALIDER  
**Périmètre :** schéma du `ChangePlan`, planification, prévisualisation, autorisation, staging, revalidation, application, vérification, commit, journal, rollback et récupération  
**Document propriétaire :** moteur de planification et d'exécution transactionnelle de la CLI  
**Baseline documentaire :** 3.4 (proposition P1 — B4)

> Ce document précise les décisions D8, D10, D11 et D15 de [`cli-architecture-decisions-v1.0.md`](cli-architecture-decisions-v1.0.md), les règles de [`cli-specification-v1.0.md`](cli-specification-v1.0.md) (§7, §8, §9, §13.7 et §13.8), le contrat [`configuration-and-manifest-lifecycle.md`](configuration-and-manifest-lifecycle.md) (D3) et les ports définis dans `cli-internal-contracts-spec-v1.0.md` (B3). Il ne devient normatif qu'après validation explicite des décisions de la section 11.

---

## 1. Objectif et périmètre

Ce document définit le contrat complet du moteur qui prépare et applique les mutations du projet cible :

- le schéma exact du `ChangePlan` produit par `ChangePlanner` ;
- la prévisualisation et l'autorisation d'un plan ;
- le cycle transactionnel `plan -> preview -> authorize -> stage -> revalidate -> apply -> verify -> commit` ;
- le contenu et la durabilité du journal de transaction ;
- les règles de staging, de sauvegarde, de vérification d'empreinte et de remplacement ;
- le rollback, les interruptions, les pannes et la récupération explicite ;
- les limites de restauration des gestionnaires de paquets et du système de fichiers.

Sont exclus de ce document :

- les signatures détaillées des ports, définies dans `cli-internal-contracts-spec-v1.0.md` (B3) ;
- le catalogue et le rendu des templates, définis dans `template-system-spec-v1.0.md` (B5) ;
- les schémas de configuration et de manifeste, définis dans [`authblueprint-config-schema-v1.0.md`](authblueprint-config-schema-v1.0.md) et [`authblueprint-manifest-schema-v1.0.md`](authblueprint-manifest-schema-v1.0.md) ;
- les états et préconditions du couple configuration/manifeste, définis dans [`configuration-and-manifest-lifecycle.md`](configuration-and-manifest-lifecycle.md) ;
- les grammaires de commandes et les options CLI, définies dans [`cli-specification-v1.0.md`](cli-specification-v1.0.md) ;
- l'implémentation concrète du moteur dans Node.js.

## 2. Références et principes

Références normatives par priorité :

1. [`cli-specification-v1.0.md`](cli-specification-v1.0.md) pour les règles observables, les protections et les codes de sortie ;
2. [`configuration-and-manifest-lifecycle.md`](configuration-and-manifest-lifecycle.md) pour les états, préconditions et erreurs du couple local ;
3. les schémas D1 et D2 pour les contenus de configuration et de manifeste ;
4. [`cli-architecture-decisions-v1.0.md`](cli-architecture-decisions-v1.0.md) pour D8, D10, D11, D15 ;
5. `cli-internal-contracts-spec-v1.0.md` (B3) pour les ports utilisés par le moteur ;
6. le présent document pour le schéma et le comportement transactionnel.

Principes :

- **Planification sans écriture :** `ChangePlanner.plan` ne crée, ne modifie et ne supprime aucun fichier et n'installe rien.
- **Plan immuable :** un `ChangePlan` est figé avant prévisualisation ; toute modification des entrées impose un nouveau plan avec un nouvel identifiant et une nouvelle empreinte.
- **Autorisation liée au plan :** `ChangeExecutor` n'applique jamais un plan non exécutable ou dont l'autorisation ne correspond pas exactement au plan.
- **Préparation avant mutation :** tous les contenus et sauvegardes sont préparés en staging avant la première mutation de fichier cible.
- **Revalidation systématique :** les préconditions sont contrôlées avant l'application et immédiatement avant chaque mutation.
- **Rollback limité et prouvable :** seules les mutations de la transaction courante dont l'empreinte correspond à l'état écrit par l'opération peuvent être annulées ; toute modification concurrente est préservée et signalée.
- **Journal durable :** la progression est consignée avant et après chaque transition ; une panne brutale laisse un état récupérable ou signalable.
- **Aucune réparation silencieuse :** une transaction incomplète, un journal illisible ou un conflit de rollback n'est jamais corrigé automatiquement.
- **Aucune fuite de secret :** plans, prévisualisations, journaux, sauvegardes et erreurs ne contiennent jamais de secret, contenu `.env`, jeton ou chaîne de connexion complète.

## 3. Conventions et types communs

### 3.1 Types de base

```js
/**
 * @typedef {'init' | 'add' | 'remove' | 'update' | 'config'} ChangeOperation
 * @typedef {'create' | 'replace' | 'delete' | 'keep'} PlannedFileActionType
 * @typedef {'source' | 'test' | 'config' | 'manifest' | 'authblueprint-config'} PlannedFileKind
 * @typedef {'install' | 'uninstall' | 'keep'} PlannedDependencyActionType
 * @typedef {'blocking' | 'non-blocking'} PlanConflictSeverity
 * @typedef {'manual' | 'confirmation' | 'none'} PlanConflictResolution
 */

/**
 * @typedef {string} ActionId Identifiant ASCII conforme à `^[a-z][a-z0-9-]{0,63}$`, unique dans le plan.
 */
```

- Toutes les chaînes `path` de plan et de journal sont des chemins POSIX relatifs à la racine du projet, normalisés comme dans D2, sans slash initial ni final.
- Toutes les dates sont des chaînes ISO 8601 UTC avec suffixe `Z`.
- Une empreinte `sha256` est un hexadécimal minuscule de 64 caractères calculé sur les octets exacts, sans normalisation de fin de ligne.
- Un contenu `content` est une chaîne UTF-8 représentant exactement les octets du fichier cible ; aucun BOM n'est ajouté automatiquement.
- Un `actionId` est unique parmi toutes les actions de fichiers et de dépendances du plan. Les tests référencent l'`actionId` de l'action de fichier correspondante.

### 3.2 Répertoire interne de transaction

La transaction utilise un répertoire interne dédié :

```text
.authblueprint/
└── transactions/
    └── <transactionId>/
        ├── journal.json
        ├── staged/
        └── backups/
```

- `<transactionId>` est un UUID non vide généré par l'exécuteur.
- Les noms de fichiers dans `staged/` et `backups/` dérivent de l'`actionId` et ne permettent aucun chemin arbitraire.
- `.authblueprint/` est réservé à l'usage interne d'AuthBlueprint ; il n'apparaît jamais dans `files[]` du manifeste et n'est jamais livré ni commité comme code généré.
- Le répertoire de transaction est supprimé après un commit ou un rollback réussi. Il est conservé lorsqu'un rollback échoue ou qu'une panne laisse une transaction incomplète.
- **Compatibilité D2 :** pour que cette réserve soit normative, `.authblueprint/` doit être ajouté aux chemins réservés du schéma du manifeste lors de l'intégration de B4, sans autre modification du schéma D2.
- L'emplacement sous la racine du projet garantit un même volume pour les renommages atomiques entre `staged/` et les fichiers cibles.

### 3.3 Plan, empreinte et autorisation

```js
/**
 * @typedef {Object} PlanAuthorization
 * @property {string} planId
 * @property {Sha256Hex} planFingerprint
 * @property {'interactive' | 'yes-flag' | 'non-interactive'} source
 * @property {string} grantedAt
 */
```

- `planFingerprint` est le SHA-256 de la sérialisation canonique du plan : ordre des propriétés conforme au présent document, clés d'objets triées lorsque leur ordre n'est pas normatif, tableau conservé dans son ordre normatif, contenu textuel non normalisé.
- Une autorisation est liée à `planId` et `planFingerprint` ; elle est à usage unique et n'autorise qu'un seul cycle d'exécution.
- `source: 'yes-flag'` n'est valide que si le plan ne contient que des actions ordinaires confirmables et aucun conflit bloquant. Il ne convertit jamais une résolution manuelle ou une ambiguïté en autorisation.
- Un plan non exécutable (`summary.isExecutable === false`) ne peut jamais être autorisé.

## 4. Schéma du `ChangePlan`

### 4.1 Structure racine

```js
/**
 * @typedef {Object} ChangePlan
 * @property {string} id UUID non vide et unique du plan.
 * @property {ChangeOperation} operation Opération à l'origine du plan.
 * @property {string} createdAt Date ISO 8601 UTC de création.
 * @property {string} projectRoot Chemin absolu normalisé de la racine du projet.
 * @property {ChangePlanActions} actions Actions prévues.
 * @property {PlanConflict[]} conflicts Conflits détectés, triés par code puis cible.
 * @property {PlanWarning[]} warnings Avertissements non bloquants, triés par code puis cible.
 * @property {ChangePlanSummary} summary Résumé déterministe et exécutabilité.
 */

/**
 * @typedef {Object} ChangePlanActions
 * @property {PlannedFileAction[]} files Actions de fichiers, triées par path.
 * @property {PlannedDependencyAction[]} dependencies Actions de packages, triées par name puis type.
 * @property {PlannedTestAction[]} tests Vue des actions de tests, triées par path.
 */
```

Tous les objets du plan sont profonds, immuables et sérialisables en JSON strict. Le plan ne contient ni fonction, ni `Date`, ni `Buffer`, ni `Map`, ni secret. Le plan ne contient aucun contenu `.env` ni fichier réservé.

### 4.2 Actions de fichiers

```js
/**
 * @typedef {Object} PlannedTemplateRef
 * @property {string} id Identifiant logique stable du template.
 * @property {string} version Version SemVer du template.
 */

/**
 * @typedef {Object} PlannedFileAction
 * @property {string} actionId
 * @property {PlannedFileActionType} type
 * @property {string} path Chemin relatif normalisé.
 * @property {PlannedFileKind} kind
 * @property {string | null} content Contenu UTF-8 exact cible, ou null pour `delete` et `keep`.
 * @property {PlannedTemplateRef[]} templates Templates ayant contribué au contenu, triés par id.
 * @property {Sha256Hex | null} expectedCurrentSha256 Empreinte de l'état courant attendu, ou null si le fichier doit être absent.
 * @property {Sha256Hex | null} targetSha256 Empreinte du contenu cible, ou null pour `delete` et `keep`.
 * @property {string} reasonCode Code stable expliquant l'action.
 */
```

**Règles par type :**

| `type` | `content` | `expectedCurrentSha256` | `targetSha256` | Precondition |
|---|---|---|---|---|
| `create` | chaîne | `null` | SHA-256 de `content` | Le chemin doit être absent au moment de l'application |
| `replace` | chaîne | SHA-256 de l'état lu à la planification | SHA-256 de `content` | Le chemin doit exister avec l'empreinte attendue |
| `delete` | `null` | SHA-256 du fichier suivi à supprimer | `null` | Le chemin doit exister avec l'empreinte attendue |
| `keep` | `null` | SHA-256 de l'état observé, ou `null` si absent | `null` | Aucune mutation ; l'état observé est enregistré pour la prévisualisation et la vérification |

**Invariants :**

- `path` respecte les règles D2 et ne cible jamais `.git/`, `node_modules/`, `.authblueprint/`, `.env`, `.env.*`, `authblueprint.config.json` hors action `kind: authblueprint-config`, `authblueprint.manifest.json` hors action `kind: manifest`, `package.json` ni lockfiles (qui relèvent des actions de dépendances).
- Un plan contient au plus une action par `path`. Un chemin ne peut pas être à la fois cible d'une suppression et d'une création.
- Les actions `kind: source` ou `kind: test` créées ou remplacées ont un tableau `templates` non vide ; les actions `manifest` et `authblueprint-config` ont `templates: []`. `delete` et `keep` peuvent avoir `templates: []`.
- `content` ne contient jamais de secret ni de valeur issue de `.env` ; les templates ne peuvent pas interpoler ces valeurs.
- `reasonCode` provient d'un catalogue stable et documenté (`FEATURE_CREATE`, `FEATURE_UPDATE`, `FEATURE_DELETE`, `PREREQUISITE_CREATE`, `MANIFEST_SYNC`, `CONFIG_UPDATE`, `PROTECTED_KEEP`, `SHARED_KEEP`, etc.). Un code inconnu n'est pas interprété comme une action.
- Un plan ne peut pas contenir à la fois une action `delete` sur un fichier `origin: "existing"` du manifeste et une opération `remove` de sa fonctionnalité ; les fichiers `existing` ne sont jamais supprimés par `remove`.
- Toute action `create`, `replace` ou `delete` est soumise aux préconditions D2/D3 et aux protections de fichiers de la spécification CLI (§8).

### 4.3 Actions de dépendances

```js
/**
 * @typedef {Object} PlannedDependencyAction
 * @property {string} actionId
 * @property {PlannedDependencyActionType} type
 * @property {PackageName} name
 * @property {string} version Version exacte SemVer pour `install` ; version déclarée/exacte observée sinon.
 * @property {PackageManagerName} manager Gestionnaire courant du projet.
 * @property {'authblueprint-added' | 'preexisting'} provenance
 * @property {string[]} requiredBy Identifiants de fonctionnalités et/ou `"core"`, triés.
 * @property {string} reasonCode
 */
```

**Invariants :**

- `manager` est identique pour toutes les actions et correspond à `project.packageManager` de la configuration validée.
- `install` exige `provenance: "authblueprint-added"`, une `version` SemVer exacte et un `requiredBy` non vide ; le package ne doit pas déjà être déclaré sous une version différente non résolue par le plan.
- `uninstall` exige `provenance: "authblueprint-added"`, `requiredBy: []` et aucune fonctionnalité restante ne doit le requérir ; un package `preexisting` ne peut jamais être ciblé par `uninstall`.
- `keep` ne produit aucune commande de gestionnaire ; il documente un package conservé et ses dépendants.
- Un `name` n'apparaît qu'une fois dans `actions.dependencies`.
- Les actions `install` et `uninstall` ne modifient jamais `package.json` via `actions.files` ; les fichiers de déclaration et lockfiles sont pris en charge par le snapshot de package décrit en section 6.

### 4.4 Tests, conflits, avertissements et résumé

```js
/**
 * @typedef {Object} PlannedTestAction
 * @property {string} fileActionId Identifiant d'une action `files[]`.
 * @property {string} path Copie conforme du chemin de l'action référencée.
 * @property {'create' | 'replace' | 'delete' | 'keep'} type Copie conforme du type de l'action référencée.
 */

/**
 * @typedef {Object} PlanTarget
 * @property {'path' | 'package' | 'feature' | 'manifest' | 'config' | 'project'} type
 * @property {string | null} ref Chemin relatif, nom de package, identifiant ou null.
 */

/**
 * @typedef {Object} PlanConflict
 * @property {string} code Code stable en UPPER_SNAKE_CASE.
 * @property {PlanTarget} target
 * @property {string} cause Explication non sensible.
 * @property {PlanConflictSeverity} severity
 * @property {PlanConflictResolution} resolution
 */

/**
 * @typedef {Object} PlanWarning
 * @property {string} code Code stable en UPPER_SNAKE_CASE.
 * @property {PlanTarget} target
 * @property {string} message Explication non sensible.
 */

/**
 * @typedef {Object} ChangePlanSummary
 * @property {{ create: number, replace: number, delete: number, keep: number }} files
 * @property {{ install: number, uninstall: number, keep: number }} dependencies
 * @property {number} tests
 * @property {{ blocking: number, nonBlocking: number }} conflicts
 * @property {boolean} isExecutable
 */
```

**Invariants :**

- `actions.tests[]` est dérivé des actions `files[]` de `kind: "test"` : chaque `fileActionId` référence une action existante de type et de chemin identiques, sans duplication de contenu.
- `warnings[]` et `conflicts[]` ne contiennent jamais de secret ni de contenu de fichier.
- `isExecutable` vaut `true` uniquement si `conflicts.blocking` vaut zéro, si tous les prérequis sont déterminés, si le cycle de vie autorise l'opération et si aucune action n'est marquée `keep` par un conflit de résolution obligatoire non résolu.
- Un conflit `severity: "blocking"` avec `resolution: "manual"` rend le plan non exécutable ; une résolution explicite de l'utilisateur produit un nouveau plan, jamais une mutation du plan courant.
- Les codes de conflit noyau sont notamment : `FILE_MODIFIED_MANUALLY`, `TRACKED_FILE_MISSING`, `TARGET_EXISTS`, `PATH_INVALID`, `PACKAGE_NOT_REMOVABLE`, `PACKAGE_MANAGER_INCOMPATIBLE`, `CONFIG_MANIFEST_INCONSISTENT`, `PREREQUISITE_UNDETERMINED`. Des codes spécifiques à une fonctionnalité peuvent être ajoutés avec le même schéma.
- `summary` est recalculé par le planificateur et vérifié par l'exécuteur ; il ne peut pas contredire les tableaux d'actions ou de conflits.
- Le plan ne contient ni journal, ni sauvegarde, ni identifiant de transaction : ceux-ci sont créés au moment de l'exécution.

## 5. Planification, prévisualisation et autorisation

### 5.1 Responsabilités

```js
/**
 * @typedef {Object} ChangePlanningInput
 * @property {ChangeOperation} operation
 * @property {ProjectRootPath} projectRoot
 * @property {ProjectContext} projectContext
 * @property {Object} configuration Configuration effective validée D1.
 * @property {Manifest | null} manifest Manifeste validé, ou null pour `init`.
 * @property {Object} [parameters] Paramètres de l'opération (feature, clé, valeur, etc.).
 */

/**
 * @typedef {Object} ChangePlanner
 * @property {(input: ChangePlanningInput) => Promise<ChangePlan>} plan
 */
```

- `ChangePlanner.plan` lit l'état via les ports en lecture seule (`FileSystem`, `ProjectAnalyzer`, `ManifestRepository`) et le service de cycle de vie D3. Il n'écrit aucun fichier, ne crée aucun répertoire, n'installe aucun package et ne lance aucune commande externe.
- Il vérifie l'état du couple selon D3 : `init` exige `not_initialized` ; `add`, `remove`, `update` et `config` exigent `ready`.
- Il construit les actions à partir du catalogue de templates B5, de la configuration effective D1, du manifeste D2 et, le cas échéant, du service de configuration.
- Il identifie les prérequis absents, les fichiers partagés, les fichiers modifiés manuellement, les packages préexistants et les conflits. Toute ambiguïté bloquante produit un conflit, jamais une supposition.
- Pour `add`, une fonctionnalité non demandée n'est jamais ajoutée ; seuls les prérequis techniques absents sont ajoutés.
- Pour `remove`, un package ou fichier encore requis, préexistant ou modifié manuellement est conservé ; une suppression non sûre devient un conflit ou une action `keep` explicite.
- Pour `update`, aucun fichier modifié manuellement n'est remplacé ; l'aperçu et le conflit sont présentés.
- Pour `config`, le plan ne contient qu'une action `authblueprint-config` et aucune action de fichier généré, de manifeste ou de dépendance ; la configuration candidate est validée D1 et comparée au manifeste selon D3 avant d'être déclarée exécutable.
- Le contenu de chaque action `create`/`replace` est déjà le contenu final rendu et validé ; le planificateur calcule `targetSha256`. Toute erreur de rendu ou de validation de template empêche la production d'un plan exécutable.
- Le planificateur inscrit dans le plan les écritures de configuration et de manifeste sous forme d'actions `authblueprint-config` et `manifest`, y compris pour `init`. Le descripteur `ManifestRepository.prepareWrite` fournit le contenu canonique D2 du manifeste.

### 5.2 Prévisualisation et `--dry-run`

- La prévisualisation est dérivée exclusivement du `ChangePlan` : fonctionnalité/opération, fichiers à créer, modifier, supprimer ou conserver, dépendances, tests, conflits, avertissements et éventuelles actions manuelles restantes.
- Elle indique explicitement qu'aucun fichier n'a encore été modifié tant que l'autorisation n'a pas été donnée et que le commit n'a pas eu lieu.
- `--dry-run` exécute la planification et affiche la prévisualisation, puis s'arrête avant toute autorisation, création de répertoire de transaction, écriture disque ou installation de package.
- La prévisualisation n'expose jamais le contenu complet des fichiers ni aucun secret ; elle présente les chemins, actions, tailles ou différences résumées pertinentes.

### 5.3 Autorisation

- En mode interactif, l'autorisation est demandée après la prévisualisation ; une réponse négative ou une annulation n'entreprend aucune étape de staging.
- En mode non interactif, `--yes` autorise uniquement les actions ordinaires et les confirmations non protégées. Une ambiguïté, un conflit de fichier modifié, une suppression de fichier suivi ou une résolution manuelle exige une intervention explicite et bloquent l'exécution.
- `ChangeExecutor` reçoit un `PlanAuthorization` ; il vérifie `id`, `planFingerprint`, `summary.isExecutable` et l'usage unique de l'autorisation avant de créer la transaction. Une autorisation absente, échue après modification du plan ou réutilisée est refusée avec `PLAN_NOT_AUTHORIZED`.
- Toute modification du plan après autorisation lève une erreur ; l'exécuteur ne recalcule jamais silencieusement le plan.

## 6. Cycle d'exécution transactionnel

### 6.1 Cycle normatif et états

Le cycle global est :

```text
plan -> preview -> authorize -> stage -> revalidate -> apply -> verify -> commit
```

`ChangePlanner` couvre `plan` et `preview` ; la présentation obtient `authorize` ; `ChangeExecutor` couvre `stage -> revalidate -> apply -> verify -> commit` et, en échec, le rollback.

```js
/**
 * @typedef {
 *   'staging' |
 *   'staged' |
 *   'revalidating' |
 *   'applying' |
 *   'verifying' |
 *   'committing' |
 *   'committed' |
 *   'aborted' |
 *   'rolling-back' |
 *   'rolled-back' |
 *   'recovery-required'
 * } TransactionPhase
 */

/**
 * @typedef {Object} ChangeExecutor
 * @property {(input: { plan: ChangePlan, authorization: PlanAuthorization }) => Promise<ChangeExecutionResult>} execute
 */

/**
 * @typedef {Object} ChangeExecutionResult
 * @property {'committed' | 'aborted' | 'rolled-back' | 'recovery-required'} status
 * @property {string} planId
 * @property {string} transactionId
 * @property {string | null} journalPath Chemin absolu du journal conservé ou null après nettoyage.
 * @property {string[]} changedPaths Chemins relatifs effectivement commités.
 * @property {string[]} packageResidue Dossiers ou effets de packages non garantis restaurés.
 * @property {{ code: string, message: string } | null} error
 */
```

### 6.2 Staging — `staging` → `staged`

Avant toute mutation de fichier cible :

1. Créer `.authblueprint/transactions/<transactionId>/` et ses sous-répertoires `staged/` et `backups/`, avec un journal initial en phase `staging`.
2. Pour chaque action `create` ou `replace`, écrire le contenu exact dans `staged/<actionId>` via `FileSystem.writeFile`, calculer son SHA-256 et vérifier qu'il égale `targetSha256`.
3. Pour chaque action `replace` ou `delete`, lire la cible actuelle, vérifier que son existence et son empreinte correspondent à `expectedCurrentSha256`, puis copier ses octets exacts dans `backups/<actionId>` et vérifier l'empreinte de la sauvegarde.
4. Pour chaque action `create`, vérifier l'absence de la cible au moment du staging ; pour `keep`, enregistrer l'état observé sans sauvegarde de mutation.
5. Pour chaque action de dépendance `install` ou `uninstall`, déterminer via `PackageManager.getManagedFiles` les fichiers candidats (`package.json`, lockfile du gestionnaire), sauvegarder ceux qui existent et enregistrer l'absence des autres.
6. Consigner chaque entrée et chaque empreinte dans le journal, puis synchroniser les fichiers staged/backups et le journal. Passer le journal en phase `staged`.

Une erreur de lecture, d'écriture de staging, de calcul d'empreinte ou de précondition avant `staged` produit un abandon sans mutation des fichiers cibles ; la cause est consignée dans `lastError` et la phase passe à `aborted` si le journal peut être écrit, le répertoire de transaction est nettoyé si possible et le résultat vaut `aborted`.

### 6.3 Revalidation — `revalidating`

Avant la première mutation :

- vérifier que l'autorisation correspond toujours au plan et n'a pas été consommée ;
- vérifier que `planFingerprint` et la sérialisation canonique n'ont pas changé ;
- vérifier que l'état du couple configuration/manifeste autorise encore l'opération selon D3 ;
- relire les états courants des cibles de fichiers et comparer existence et empreintes à `expectedCurrentSha256`/`targetSha256` selon le type ;
- vérifier que le gestionnaire de paquets et la configuration n'ont pas changé depuis la planification ;
- vérifier que le répertoire `.authblueprint/` ne contient aucune transaction incomplète antérieure non résolue.

Toute divergence produit `PLAN_PRECONDITION_CHANGED` avant mutation, sans rollback nécessaire ; le résultat vaut `aborted` avec code de sortie `6`.

### 6.4 Application — `applying`

L'application suit un ordre déterministe consigné dans le journal :

1. **Actions de dépendances :** `uninstall` d'abord, puis `install`, chacune triée par `name`. Chaque commande utilise uniquement le `PackageManager.kind` du projet. Un résultat `ok: false` déclenche le rollback.
2. **Suppressions de fichiers :** actions `delete` triées par `path`, hors configuration/manifeste.
3. **Créations et remplacements :** actions `create`/`replace` triées par `path`, hors configuration/manifeste.
4. **Manifeste :** action `kind: manifest` si présente.
5. **Configuration :** action `kind: authblueprint-config` si présente.
6. Les actions `keep` ne produisent aucune mutation.

Pour chaque mutation de fichier :

- vérifier immédiatement avant l'opération que l'existence et l'empreinte courantes correspondent toujours aux préconditions ;
- créer les répertoires parents manquants sous la racine et consigner leur création dans le journal pour un éventuel rollback ;
- pour `create`/`replace`, remplacer la cible par renommage du fichier staged sur le même volume, avec `overwrite: true` pour `replace` et `overwrite: false` pour `create` ;
- pour `delete`, supprimer la cible après vérification d'empreinte ;
- après chaque mutation, enregistrer dans le journal l'état `applied`, l'empreinte observée et le numéro de séquence ; cette écriture est synchronisée avant d'entreprendre l'action suivante.

Pour chaque commande de package :

- consigner l'entrée en `running` avant le lancement puis le résultat (`exitCode`, `signal`, état des snapshots) après la commande ;
- en cas de code non nul ou d'erreur technique, marquer l'entrée en échec et déclencher le rollback ;
- ne jamais réessayer automatiquement avec un autre gestionnaire ni avec des versions différentes.

### 6.5 Vérification — `verifying`

Après l'application de toutes les actions :

- vérifier que chaque fichier `create`/`replace` existe avec l'empreinte `targetSha256` ;
- vérifier que chaque fichier `delete` est absent ;
- vérifier que chaque fichier `keep` est inchangé par rapport à l'état observé ;
- vérifier que les actions de packages appliquées sont confirmées : `inspect` local retrouve les packages installés ou l'absence des packages désinstallés, et les snapshots de fichiers de gestionnaire ont été enregistrés ;
- vérifier que le manifeste et la configuration écrits correspondent exactement aux octets prévus et restent valides selon D1/D2/D3.

Un écart en vérification déclenche le rollback. `verify` ne corrige jamais un fichier et ne réécrit pas une action.

### 6.6 Commit — `committing` → `committed`

Le commit est le point de non-retour logique de la transaction opérationnelle :

1. écrire le journal en phase `committing` avec la liste des actions vérifiées et leurs empreintes observées, puis synchroniser ;
2. écrire la marque `committed`, `finishedAt` et le résumé final dans le journal, puis synchroniser ;
3. supprimer le répertoire de transaction après commit réussi ;
4. retourner `status: 'committed'`, `changedPaths` et les éventuels avertissements de résidu de packages.

Une fois `committed` enregistré, l'opération est considérée réussie : un échec de nettoyage du répertoire interne ne la fait pas basculer en rollback. Le résidu de transaction commitée est signalé pour nettoyage ultérieur et ne contient plus de sauvegarde nécessaire à la cohérence du projet.

## 7. Journal de transaction

### 7.1 Emplacement et format

Le journal est le fichier `.authblueprint/transactions/<transactionId>/journal.json` :

- JSON strict UTF-8 sans BOM, sans clé dupliquée ;
- contenu non secret, limité aux métadonnées de transaction, chemins relatifs, identifiants, états, empreintes, codes et minutes d'horodatage ;
- aucune sortie brute de processus, aucun contenu de fichier, aucun contenu `.env`, aucune valeur de variable d'environnement ;
- écrit de façon atomique : écriture dans un fichier temporaire du même répertoire, `flushFile`, `rename` avec écrasement, puis `flushDirectory` au mieux ;
- une écriture de journal en échec empêche la transition d'état et déclenche l'arrêt ou le rollback selon la phase atteinte.

### 7.2 Schéma

```js
/**
 * @typedef {Object} TransactionJournal
 * @property {'1.0'} journalVersion
 * @property {string} transactionId
 * @property {string} planId
 * @property {ChangeOperation} operation
 * @property {Sha256Hex} planFingerprint
 * @property {ProjectRootPath} projectRoot
 * @property {TransactionPhase} phase
 * @property {string} startedAt
 * @property {string} updatedAt
 * @property {PlanAuthorization} authorization
 * @property {FileJournalEntry[]} files
 * @property {PackageJournalEntry[]} packages
 * @property {{ code: string, message: string } | null} lastError
 */

/**
 * @typedef {Object} FilePreconditionState
 * @property {boolean} exists
 * @property {Sha256Hex | null} sha256
 */

/**
 * @typedef {Object} FileJournalEntry
 * @property {string} actionId
 * @property {PlannedFileActionType} type
 * @property {string} path
 * @property {PlannedFileKind} kind
 * @property {FilePreconditionState} expected
 * @property {Sha256Hex | null} targetSha256
 * @property {string | null} stagedPath Chemin relatif au répertoire de transaction, ou null.
 * @property {string | null} backupPath Chemin relatif au répertoire de transaction, ou null.
 * @property {'pending' | 'staged' | 'backed-up' | 'applied' | 'verified' | 'restored' | 'conflict'} state
 * @property {number | null} appliedSequence
 * @property {string[]} createdDirectories Répertoires relatifs créés par l'action.
 */

/**
 * @typedef {Object} PackageSnapshotEntry
 * @property {string} path Chemin relatif du fichier de gestionnaire.
 * @property {boolean} existedBefore
 * @property {Sha256Hex | null} sha256Before
 * @property {string | null} backupPath
 * @property {Sha256Hex | null} sha256After
 * @property {'pending' | 'backed-up' | 'post-recorded' | 'restored' | 'conflict'} state
 */

/**
 * @typedef {Object} PackageJournalEntry
 * @property {string} actionId
 * @property {PlannedDependencyActionType} type
 * @property {PackageName} name
 * @property {string} version
 * @property {PackageManagerName} manager
 * @property {string[]} requiredBy
 * @property {PackageSnapshotEntry[]} snapshots
 * @property {'pending' | 'running' | 'succeeded' | 'failed' | 'verified' | 'restored' | 'conflict'} state
 * @property {number | null} exitCode
 * @property {string | null} signal
 * @property {number | null} appliedSequence
 * @property {boolean} nodeModulesResiduePossible
 */
```

### 7.3 Invariants du journal

- `journalVersion` vaut exactement `"1.0"` ; un journal absent, illisible, JSON invalide ou de version inconnue est un état de récupération à signaler, jamais à interpréter comme un journal vide.
- Les entrées `files` couvrent exactement les actions de fichiers non `keep` du plan, plus les actions `keep` si utile à l'audit ; les entrées `packages` couvrent les actions de dépendances non `keep`.
- Chaque `backupPath` et `stagedPath` pointe sous le répertoire de la transaction ; aucun chemin ne sort de `.authblueprint/transactions/<transactionId>/`.
- `phase`, les états d'entrée et les séquences sont mis à jour de façon monotone ; une régression non prévue est un journal corrompu.
- `updatedAt` est réécrit à chaque transition ; les horodatages ne servent jamais de preuve d'intégrité.
- Les snapshots de packages enregistrent l'état avant, puis l'état après la commande ou l'état observé au moment de l'échec. Un snapshot sans empreinte après commande ne peut pas être restauré de façon sûre.
- Le journal ne remplace pas le manifeste : il décrit uniquement la transaction en cours ou inachevée.

## 8. Rollback, interruption et récupération

### 8.1 Déclenchement

Le rollback est déclenché lorsque, après le début de la phase `applying` ou à tout moment lors d'une phase ultérieure :

- une action de fichier échoue ou une précondition immédiate échoue ;
- une commande de package échoue ou une erreur technique survient ;
- la vérification post-application détecte un écart ;
- l'utilisateur interrompt l'opération (`SIGINT`, `AbortSignal`) ;
- le commit ne peut pas être enregistré durablement.

En cas d'échec avant `applying` (staging ou revalidation), aucun fichier cible n'a été muté : la transaction est abandonnée (`aborted`), le répertoire est nettoyé si possible et aucun rollback de projet n'est nécessaire.

### 8.2 Algorithme de rollback

Le rollback passe la phase du journal à `rolling-back` puis traite les actions appliquées en ordre inverse de leur `appliedSequence` :

1. **Fichiers créés (`create`) :** supprimer la cible uniquement si son existence et son empreinte courantes correspondent à `targetSha256` ; sinon marquer `conflict` et préserver la cible.
2. **Fichiers remplacés (`replace`) :** restaurer la sauvegarde uniquement si la cible courante correspond à `targetSha256` ; si elle a été modifiée ou supprimée concurremment, marquer `conflict` et préserver l'état courant.
3. **Fichiers supprimés (`delete`) :** restaurer la sauvegarde uniquement si la cible est toujours absente ; si un fichier est réapparu concurremment, marquer `conflict` et préserver l'état courant.
4. **Fichiers `keep` :** aucune action.
5. **Répertoires créés :** supprimer uniquement les répertoires créés par la transaction, en ordre inverse, s'ils sont vides ; ne jamais supprimer un répertoire contenant un élément préexistant ou concurrent.
6. **Actions de packages :** restaurer les fichiers de déclaration et lockfiles sauvegardés uniquement si l'état courant correspond à `sha256After` enregistré (ou si le fichier n'a pas été créé par la commande et reste absent) ; sinon marquer `conflict` et préserver l'état courant. Les mutations internes de `node_modules` ne sont pas garanties restaurables ; `nodeModulesResiduePossible` vaut `true` pour toute action de package appliquée et la CLI affiche les commandes de réinstallation/réparation adaptées au gestionnaire.

Pour chaque fichier restauré, le remplacement utilise de préférence un fichier préparé dans le répertoire de transaction et un renommage atomique, avec vérification d'empreinte juste avant. Chaque entrée restaurée est journalisée avec son état et synchronisée.

### 8.3 Issue du rollback

- **Rollback complet :** toutes les entrées mutées sont restaurées ou vérifiées, la phase passe à `rolled-back`, le journal est synchronisé, puis le répertoire de transaction est supprimé. Le résultat vaut `rolled-back`.
- **Rollback partiel ou conflit :** au moins une entrée reste `conflict`, ou une opération de restauration échoue. La phase passe à `recovery-required` ; le journal et toutes les sauvegardes disponibles sont conservés ; aucun fichier en conflit n'est écrasé ; le résultat vaut `recovery-required` avec la liste des chemins concernés.
- **Rollback idempotent :** relancer le rollback sur une transaction `rolling-back` ou `recovery-required` ne modifie que les entrées dont l'état courant satisfait encore les gardes d'empreinte. Une entrée déjà restaurée ou en conflit n'est pas réécrite par une seconde tentative.

Codes d'issue : une annulation utilisateur avec rollback complet produit `status: 'rolled-back'` et un code de sortie `5` ; un échec de génération, de vérification ou de restauration produit un code de sortie `6` ; un rollback incomplet conserve un état `recovery-required` et un code de sortie `6`.

### 8.4 Panne brutale et reprise

Une panne du processus ou du système peut survenir entre deux écritures du journal. Au redémarrage, les entrées dont l'état est `staged`, `backed-up`, `applied` ou `running` sont réévaluées à partir des empreintes réelles :

| État journal | Empreinte ou existence observée | Interprétation à la récupération |
|---|---|---|
| Entrée `create` non vérifiée | Chemin absent | Action non appliquée ; rien à annuler |
| Entrée `create` non vérifiée | Empreinte égale à `targetSha256` | Action appliquée ; suppression autorisée |
| Entrée `replace`/`delete` avant mutation | État égal à `expected` | Action non appliquée ; rien à annuler |
| Entrée `replace`/`delete` après mutation | État absent ou empreinte égale à `targetSha256` | Action appliquée ; restauration sauvegarde autorisée |
| Entrée de package après lancement | Snapshots observables et empreinte postérieure enregistrée | Restauration des fichiers de gestionnaire autorisée selon garde |
| Tout autre état | Empreinte différente des états connus | Conflit de récupération ; ne rien écraser |

- `journal.json` peut être en phase `staging`, `staged`, `revalidating`, `applying`, `verifying` ou `committing` au moment d'une panne. Une transaction non `committed` est considérée incomplète.
- Une transaction en phase `committed` est complète : si son répertoire subsiste à cause d'une panne de nettoyage, une commande d'écriture peut nettoyer ce répertoire interne après avoir vérifié qu'il est bien sous `.authblueprint/transactions/` ; elle ne modifie aucun fichier du projet.
- Une transaction incomplète ou un journal illisible est signalé par `doctor` sans aucune écriture.
- Toute commande d'écriture (`init`, `add`, `remove`, `update`, `config` en écriture) inspecte `.authblueprint/transactions/` avant de planifier. En présence d'une transaction incomplète :
  - en mode non interactif, elle s'arrête avec `TRANSACTION_RECOVERY_REQUIRED` et le code de sortie `6`, sans mutation ni nouvelle transaction ;
  - en mode interactif, elle présente un résumé de la transaction et propose explicitement le rollback selon le journal, avec réponse par défaut `No` ; seule une confirmation explicite déclenche le rollback. `--yes` n'autorise jamais cette récupération ;
  - si le journal est illisible, corrompu ou contient un conflit non résoluble, la commande s'arrête avec `TRANSACTION_RECOVERY_BLOCKED` et indique les sauvegardes et chemins à traiter manuellement ; elle ne supprime ni le journal ni les sauvegardes.
- Après un rollback de récupération complet, le répertoire de transaction est supprimé et l'utilisateur peut relancer l'opération initiale.
- Aucun mécanisme de reprise ne reconstruit un manifeste, ne le migre ni ne modifie un fichier au-delà des gardes d'empreinte ci-dessus.

### 8.5 Limites de garantie

- Les remplacements atomiques par renommage sont garantis pour des fichiers sur un même volume ; un déplacement inter-volume échoue sans copie silencieuse.
- Les garanties de durabilité dépendent du système de fichiers et du matériel : `flushFile` et `flushDirectory` demandent la synchronisation sans pouvoir garantir la survie à une panne matérielle qui viole ces primitives.
- Les mutations internes de `node_modules` et les effets réseau des gestionnaires de paquets ne sont pas transactionnels ; seuls `package.json` et les lockfiles candidats sont sauvegardés et restaurés sous garde d'empreinte.
- Une modification concurrente entre la dernière vérification d'empreinte et le renommage n'est pas totalement éliminable sans verrouillage global du système de fichiers ; elle est détectée lors de la vérification ou de la récupération et préservée plutôt qu'écrasée silencieusement.
- Aucun verrou inter-processus n'est imposé en v1.0 ; deux CLI concurrentes peuvent produire un conflit de précondition ou de récupération qui doit être signalé.

## 9. Relations avec les contrats P1

### 9.1 Utilisation des ports B3

| Composant | Ports utilisés | Interdictions |
|---|---|---|
| `ChangePlanner` | `FileSystem` (lecture), `ProjectAnalyzer`, `ManifestRepository.read`, `Logger` | Écriture, staging, installation, migration, réparation |
| Prévisualisation / autorisation | `Prompt` en mode interactif uniquement | Écriture avant autorisation ; attente stdin en non-interactif |
| `ChangeExecutor` | `FileSystem`, `PackageManager`, `ManifestRepository.prepareWrite`, `Logger` | Choix d'un autre gestionnaire, écriture hors transaction, modification non journalisée |
| `doctor` | `FileSystem` (lecture), `ManifestRepository.read`, services D3 en lecture | Toute mutation, tout nettoyage, toute récupération automatique |

Le configurateur D3 prépare l'action `authblueprint-config` avec le contenu canonique D1 ; le planificateur l'intègre au plan et l'exécuteur l'écrit dans la transaction.

### 9.2 Cohérence avec D1, D2 et D3

- Les écritures de configuration et de manifeste suivent les sérialisations canoniques D1 et D2, vérifiées avant staging puis après écriture.
- Les invariants de cohérence croisée D3 sont vérifiés avant exécution et après application des actions ; une incohérence déclenche le rollback.
- Les fichiers suivis modifiés manuellement ne sont pas réécrits ; le plan les marque `keep` ou en conflit selon l'opération.
- Un fichier suivi manquant n'est jamais recréé silencieusement ; la précondition de `replace`, `delete` ou `update` échoue ou produit un conflit bloquant.
- `config` ne produit jamais d'action de fichier généré, de manifeste ou de dépendance ; `add`, `remove` et `update` ne produisent jamais d'action `authblueprint-config`.
- Une suppression de fichier `origin: "existing"` est interdite ; un package `preexisting` ne fait jamais l'objet d'un `uninstall`.
- La réserve `.authblueprint/` ajoutée par B4 ne doit jamais apparaître dans `files[]` du manifeste ni être ciblée par un template.

## 10. Erreurs, codes de sortie et tests

### 10.1 Codes d'erreur du moteur

| Code | Situation | Code de sortie |
|---|---|---:|
| `PLAN_NOT_AUTHORIZED` | Autorisation absente, non correspondante, réutilisée ou plan non exécutable | `6` |
| `PLAN_PRECONDITION_CHANGED` | État cible, config, manifeste, gestionnaire ou empreinte modifié avant application | `6` |
| `TRANSACTION_STAGING_FAILED` | Échec de préparation, de lecture ou d'écriture en staging | `6` |
| `TRANSACTION_JOURNAL_FAILED` | Échec d'écriture ou de synchronisation du journal | `6` |
| `TRANSACTION_APPLY_FAILED` | Échec d'une mutation de fichier ou de répertoire pendant l'application | `6` |
| `TRANSACTION_PACKAGE_FAILED` | Commande de gestionnaire de paquets en échec pendant la transaction | `6` |
| `TRANSACTION_VERIFY_FAILED` | Écart constaté après application | `6` |
| `TRANSACTION_ROLLBACK_INCOMPLETE` | Rollback partiel ou conflit de restauration | `6` |
| `TRANSACTION_RECOVERY_REQUIRED` | Transaction incomplète présente avant une nouvelle écriture | `6` |
| `TRANSACTION_RECOVERY_BLOCKED` | Journal illisible/corrompu ou récupération non sûre | `6` |
| `TRANSACTION_JOURNAL_INVALID` | Journal invalide détecté par `doctor` | `6` si bloquant pour une écriture, sinon diagnostic |
| `TRANSACTION_CANCELLED` | Annulation utilisateur pendant l'application avec rollback complet | `5` |

Les erreurs de configuration/manifeste (`CONFIG_*`, `MANIFEST_*`, `CONFIG_MANIFEST_INCONSISTENT`) et de cycle de vie (`PROJECT_*`) conservent les codes et sorties définis par D1, D2 et D3. Les arguments invalides conservent `2`, l'environnement ou les dépendances incompatibles `4`, l'annulation avant mutation `5`, et les échecs de génération/restauration `6`.

### 10.2 Tests et scénarios d'acceptation

Stratégie : tests unitaires du planificateur avec ports factices et fixtures de manifestes ; tests d'intégration du moteur avec un `FileSystem` réel dans un répertoire temporaire ; injection de pannes avant staging, pendant apply, pendant rollback et après commit ; tests de concurrence par modification externe entre revalidation et application ; vérification des empreintes et de la préservation des changements concurrents.

| Scénario | Résultat attendu |
|---|---|
| `--dry-run` | Plan et prévisualisation calculés, aucun répertoire `.authblueprint/`, aucune écriture, aucune installation |
| Plan avec conflit bloquant | `summary.isExecutable = false`, aucune autorisation possible, code `6` ou arrêt interactif |
| Plan `config` | Une seule action `authblueprint-config`, aucun fichier généré, manifeste ou package modifié |
| Fichier modifié manuellement lors de `update` | Conflit ou `keep`, fichier préservé, aucune réécriture silencieuse |
| Fichier cible modifié entre `staged` et `apply` | `PLAN_PRECONDITION_CHANGED` en revalidation ou rollback avec préservation du contenu concurrent |
| Échec d'installation d'un package | Rollback des snapshots `package.json`/lockfiles, fichier généré non commité, résidu `node_modules` signalé |
| Échec pendant l'application d'un fichier | Retour arrière des actions précédentes en ordre inverse, cible verrouillée par empreinte |
| Interruption `Ctrl+C` pendant apply | Rollback complet si possible, code `5` ; sinon `recovery-required` et code `6` |
| Panne entre deux écritures du journal | `doctor` signale la transaction incomplète ; la reprise suit la table d'interprétation par empreinte |
| Transaction `recovery-required` puis nouvelle commande non interactive | Refus `TRANSACTION_RECOVERY_REQUIRED`, aucune nouvelle transaction |
| Récupération interactive d'une transaction incomplète | Confirmation explicite par défaut `No` ; un refus ne modifie rien ; un accord exécute le rollback sous gardes |
| Journal corrompu | `TRANSACTION_RECOVERY_BLOCKED`, sauvegardes conservées, aucune interprétation hasardeuse |
| Deux transactions concurrentes sur le même fichier | L'une détecte la modification d'empreinte et s'arrête ; l'état concurrent est préservé et signalé |
| Commit réussi | Journal `committed`, répertoire supprimé, manifeste et fichiers cohérents selon D2/D3 |

## 11. Décisions à valider

1. `ChangePlan` conforme à D10 avec `actions.files[]`, `actions.dependencies[]`, `actions.tests[]` dérivé des fichiers, `conflicts[]`, `warnings[]` et `summary` recalculée et vérifiée.
2. Plans immuables, sérialisables, sans secret ; empreinte canonique `planFingerprint` liant l'autorisation au plan exact.
3. `plan` et `preview` strictement sans écriture ; `--dry-run` s'arrête avant staging ; `--yes` n'autorise que les actions ordinaires et jamais les conflits bloquants ou protections.
4. Cycle `plan -> preview -> authorize -> stage -> revalidate -> apply -> verify -> commit` avec préconditions vérifiées avant application puis immédiatement avant chaque mutation.
5. Ordre d'application déterministe : packages (`uninstall` puis `install`), suppressions, créations/remplacements, manifeste, configuration ; journalisation de chaque transition.
6. Journal `.authblueprint/transactions/<transactionId>/journal.json`, schéma versionné `"1.0"`, écriture atomique et synchronisée, sans contenu de fichier ni secret.
7. Répertoire `.authblueprint/` réservé aux transactions internes, ajouté aux chemins réservés de D2 lors de l'intégration, jamais suivi par le manifeste.
8. Rollback inversé fondé sur les empreintes, préservant toute modification concurrente, restaurant les snapshots de fichiers de gestionnaire sous garde et déclarant les résidus `node_modules` non garantis.
9. Aucune récupération ou réparation automatique ; `doctor` signale, les écritures refusent une transaction incomplète, la récupération interactive est explicite avec `No` par défaut, `--yes` ne l'autorise pas et un journal illisible bloque toute reprise hasardeuse.
10. Limites explicites : atomicité intra-volume, pas de verrou inter-processus, pas de garantie sur `node_modules`, pas de migration ou reconstruction de manifeste.
11. Codes `PLAN_*` et `TRANSACTION_*` stables et mappés aux codes de sortie existants (`5` annulation avant commit, `6` échec de génération/restauration, `3`/`4`/`2` conservés pour les domaines D1–D3 et arguments).

---

**Fin de la proposition de plan de changement et de transaction AuthBlueprint v1.0.**