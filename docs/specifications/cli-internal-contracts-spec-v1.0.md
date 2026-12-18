# AuthBlueprint — Contrats internes des ports et adaptateurs CLI

**Version :** 1.0  
**Statut :** PROPOSITION — À VALIDER  
**Périmètre :** signatures JSDoc, erreurs, entrées/sorties, invariants des sept ports internes et responsabilités de leurs adaptateurs  
**Document propriétaire :** contrats internes de la CLI (ports et adaptateurs)  
**Baseline documentaire :** 3.4 (proposition P1 — B3)

> Ce document précise les décisions D5, D9, D13 et D14 de [`cli-architecture-decisions-v1.0.md`](cli-architecture-decisions-v1.0.md), les règles de [`cli-specification-v1.0.md`](cli-specification-v1.0.md) (§5.2, §7, §8, §13.2, §13.7 et §13.10), le contrat [`project-context-spec-v1.0.md`](project-context-spec-v1.0.md) et les contrats P1 de configuration, de manifeste et de cycle de vie. Il ne devient normatif qu'après validation explicite des décisions de la section 10.

---

## 1. Objectif et périmètre

Ce document définit les contrats internes que les cas d'utilisation et services applicatifs utilisent pour communiquer avec l'extérieur, ainsi que les responsabilités minimales des adaptateurs concrets. Il ferme les signatures, les modes d'échec, les entrées/sorties et les invariants des sept ports retenus par D5 :

1. `FileSystem`
2. `ProcessRunner`
3. `PackageManager`
4. `Logger`
5. `Prompt`
6. Port d'analyse du projet (D5 `ProjectDetector`, réalisé par le contrat `ProjectAnalyzer`)
7. `ManifestRepository`

Il précise également la frontière de stockage de la configuration et l'emplacement des adaptateurs dans les couches.

Sont exclus de ce document :

- le schéma détaillé de `authblueprint.config.json`, défini dans [`authblueprint-config-schema-v1.0.md`](authblueprint-config-schema-v1.0.md) ;
- le schéma détaillé de `authblueprint.manifest.json`, défini dans [`authblueprint-manifest-schema-v1.0.md`](authblueprint-manifest-schema-v1.0.md) ;
- les états et préconditions du couple configuration/manifeste, définis dans [`configuration-and-manifest-lifecycle.md`](configuration-and-manifest-lifecycle.md) ;
- le schéma du `ChangePlan`, le journal, le staging et le rollback, définis dans `change-plan-and-transaction-spec-v1.0.md` (B4) ;
- les contrats des sept détecteurs spécialisés, définis dans [`project-context-detectors-spec-v1.0.md`](project-context-detectors-spec-v1.0.md) ;
- le catalogue des templates et leur rendu, définis dans `template-system-spec-v1.0.md` (B5) ;
- les contrats du code généré dans le projet cible.

## 2. Références et principes

Les références normatives sont, par priorité :

1. [`cli-specification-v1.0.md`](cli-specification-v1.0.md) pour le comportement observable, les protections et les codes de sortie ;
2. [`cli-architecture-decisions-v1.0.md`](cli-architecture-decisions-v1.0.md) pour les couches et les responsabilités ;
3. [`project-context-spec-v1.0.md`](project-context-spec-v1.0.md) et [`project-context-detectors-spec-v1.0.md`](project-context-detectors-spec-v1.0.md) pour l'analyse ;
4. les contrats P1 de configuration, de manifeste et de cycle de vie pour les données locales ;
5. le présent document pour les signatures et invariants des ports.

Principes :

- Les ports sont définis côté cœur (`application/ports` ou contrats partagés équivalents) et ne dépendent d'aucune couche externe.
- Les implémentations concrètes résident en Infrastructure, à l'exception du `Prompt` terminal rattaché à Presentation (voir §6.1).
- Aucun port ne contient de règle métier de génération, de décision de compatibilité ou de plan de changement.
- Les lectures d'analyse sont en lecture seule. Aucune mutation du projet n'est effectuée par un port en dehors de `FileSystem`, `PackageManager` et de la persistance encadrée par le moteur transactionnel.
- Aucun secret, contenu `.env`, mot de passe, jeton, chaîne de connexion complète ni contenu de fichier sensible n'est retourné dans un diagnostic, un log ou une erreur.
- Les résultats sont déterministes pour des entrées et un état de projet identiques ; aucun port n'invente de version, de chemin ou de gestionnaire.

## 3. Conventions communes

### 3.1 Style et asynchronisme

- JavaScript CommonJS, JSDoc et `checkJs` conformément à D1 et D4.
- Toute méthode susceptible d'effectuer une entrée/sortie, d'attendre un processus ou une interaction utilisateur retourne une `Promise`.
- Les méthodes synchrones pures, comme la sérialisation d'un manifeste, retournent directement un résultat.
- Les entrées ne sont jamais mutées. Les résultats retournés à l'appelant ne partagent pas de référence mutable interne.
- Les itérations sur des collections produisent un ordre déterministe (tri lexicographique ASCII par défaut), indépendamment de l'ordre du système de fichiers ou d'achèvement asynchrone.
- Les types `Manifest`, `ProjectContext` et `Configuration` référencés dans les signatures sont ceux définis respectivement par [`authblueprint-manifest-schema-v1.0.md`](authblueprint-manifest-schema-v1.0.md), [`project-context-spec-v1.0.md`](project-context-spec-v1.0.md) et [`authblueprint-config-schema-v1.0.md`](authblueprint-config-schema-v1.0.md) ; le présent document ne les redéfinit pas.

### 3.2 Distinction résultat / erreur

- Une **situation attendue et interprétable par le cas d'utilisation** est représentée par une valeur de résultat typée : absence de fichier lors d'une inspection, manifeste invalide, choix annulé, commande externe terminée avec un code non nul.
- Un **échec technique** empêchant de fournir une réponse fiable est signalé par une exception de port, avec un code stable et un message non sensible.
- Une erreur de programmation (argument de type invalide, contenu de plan incohérent) lève une erreur applicative dédiée ; elle ne doit jamais être convertie en succès ni en avertissement silencieux.

### 3.3 Chemins et encodage

```js
/**
 * @typedef {string} ProjectRootPath Chemin absolu normalisé de la racine du projet.
 * @typedef {string} ProjectRelativePath Chemin POSIX relatif à la racine, sans slash initial ni final, sans segment vide, `.` ou `..`.
 * @typedef {string} Sha256Hex Empreinte SHA-256 de 64 caractères hexadécimaux minuscules.
 * @typedef {string} PackageName Nom npm valide.
 * @typedef {'npm' | 'pnpm' | 'yarn'} PackageManagerName
 * @typedef {'commonjs' | 'esm'} RuntimeModuleSystem
 */
```

- Un `ProjectRootPath` est absolu et normalisé. Il peut être utilisé pour l'affichage et l'analyse, jamais concaténé naïvement avec une entrée utilisateur.
- Toute cible d'écriture ou de suppression est exprimée par un `ProjectRelativePath` sous une `ProjectRootPath`.
- Le token `"."` est réservé à la désignation de la racine dans les opérations de répertoire de `FileSystem` ; il n'est jamais un chemin de fichier cible.
- Les chemins sont interprétés avec le séparateur POSIX dans les contrats. La conversion vers le séparateur système est interne aux adaptateurs.
- Les lectures et écritures de fichiers utilisent des octets exacts ; aucune normalisation de fins de ligne n'est effectuée.
- Les textes JSON et générés sont UTF-8 sans BOM. Un BOM en tête d'un fichier JSON le rend invalide pour les validateurs D1/D2/D3.
- Les liens symboliques ne sont jamais suivis pour les mutations ni pour les lectures de fichiers suivis. Un segment symbolique sur le chemin cible est refusé (`FS_PATH_INVALID`).

### 3.4 Annulation

- Les opérations longues (`ProcessRunner`, `PackageManager`, `Prompt`, `FileSystem` si l'adaptateur le permet) acceptent un `AbortSignal` optionnel.
- Une annulation demandée avant le démarrage ou pendant l'opération arrête l'opération au prochain point sûr et produit une erreur de port avec un code `*_CANCELLED`.
- Un port ne laisse jamais un fichier cible partiellement écrit après une annulation : la préparation et le remplacement sont atomiques ou laissent la cible intacte.
- La présentation traduit une annulation utilisateur en code de sortie `5` lorsque l'opération est interrompue avant commit.

## 4. Erreurs de port et confidentialité

### 4.1 Enveloppe commune

```js
/**
 * @typedef {Object} PortErrorDetails
 * @property {string | null} [path] Chemin relatif ou absolu non sensible concerné.
 * @property {string} [operation] Opération de port concernée.
 * @property {number} [exitCode] Code de sortie externe, si applicable.
 * @property {string[]} [affectedPaths] Chemins relatifs concernés.
 */

/**
 * @typedef {Object} PortError
 * @property {string} name
 * @property {string} code Code stable en UPPER_SNAKE_CASE préfixé par le domaine.
 * @property {string} message Message non sensible destiné à l'utilisateur ou au log.
 * @property {PortErrorDetails} [details]
 * @property {Error} [cause] Cause technique conservée en mémoire, jamais imprimée sans expurgation.
 */
```

- Une erreur de port est une instance d'`Error` (ou d'une sous-classe) portant les propriétés ci-dessous ; les codes d'origine sont conservés dans `cause` ou `details` sans fuite de donnée.
- Le `code` est stable, documenté et unique par famille (`FS_*`, `PROCESS_*`, `PACKAGE_*`, `PROMPT_*`, `MANIFEST_*`, `PROJECT_*`).
- `message` et `details` ne contiennent jamais le contenu d'un fichier lu, la valeur d'une variable d'environnement, un secret, un jeton ou une chaîne de connexion complète.
- `cause` peut contenir une erreur système (`ENOENT`, `EACCES`, etc.). La présentation et `Logger` n'affichent que son code ou sa nature expurgée, jamais une sortie brute non maîtrisée.
- Une erreur de port ne porte pas de champ `success: false` mélangé à un résultat valide : les deux canaux restent distincts.

### 4.2 Éléments communs

| Élément | Contrat |
|---|---|
| Annulation | Tout code `*_CANCELLED` correspond à une interruption volontaire ; le code de sortie CLI associé est `5` si aucun commit n'a eu lieu |
| Absence | `getMetadata` et les inspections retournent une absence ; toute autre lecture absente peut être une situation attendue selon le port ou une erreur `*_NOT_FOUND` |
| Revalidation | Les contrôles d'empreintes avant écriture sont effectués par le moteur transactionnel B4 avec les primitives de `FileSystem` |
| Expurgation | Les adaptateurs ne journalisent jamais les arguments sensibles, contenus de fichiers, valeurs d'environnement ou sorties externes brutes |
| Causes | Les erreurs système sont converties en erreurs de port ; les codes d'origine sont conservés dans `cause` ou `details` sans fuite de donnée |

## 5. Contrats des ports

### 5.1 `FileSystem`

Responsabilité : fournir des primitives de lecture, d'inspection et de mutation locales confinées à la racine du projet, sans logique métier ni validation de schéma.

```js
/**
 * @typedef {'file' | 'directory' | 'symlink' | 'other'} FileEntryType
 */

/**
 * @typedef {Object} FileMetadata
 * @property {FileEntryType} type
 * @property {number} size
 * @property {number | null} mode
 */

/**
 * @typedef {Object} DirectoryEntry
 * @property {string} name Nom simple sans séparateur.
 * @property {FileEntryType} type
 */

/**
 * @typedef {Object} FileSystem
 * @property {(input: { rootPath: ProjectRootPath, path: ProjectRelativePath | '.', signal?: AbortSignal }) => Promise<FileMetadata | null>} getMetadata
 * @property {(input: { rootPath: ProjectRootPath, path: ProjectRelativePath, signal?: AbortSignal }) => Promise<Buffer>} readFile
 * @property {(input: { rootPath: ProjectRootPath, path: ProjectRelativePath, signal?: AbortSignal }) => Promise<DirectoryEntry[]>} listDirectory
 * @property {(input: { rootPath: ProjectRootPath, path: ProjectRelativePath | '.', recursive?: boolean, signal?: AbortSignal }) => Promise<void>} createDirectory
 * @property {(input: { rootPath: ProjectRootPath, path: ProjectRelativePath, data: Buffer | string, signal?: AbortSignal }) => Promise<void>} writeFile
 * @property {(input: { rootPath: ProjectRootPath, from: ProjectRelativePath, to: ProjectRelativePath, overwrite: boolean, signal?: AbortSignal }) => Promise<void>} rename
 * @property {(input: { rootPath: ProjectRootPath, from: ProjectRelativePath, to: ProjectRelativePath, overwrite?: boolean, signal?: AbortSignal }) => Promise<void>} copyFile
 * @property {(input: { rootPath: ProjectRootPath, path: ProjectRelativePath, signal?: AbortSignal }) => Promise<void>} deleteFile
 * @property {(input: { rootPath: ProjectRootPath, path: ProjectRelativePath | '.', recursive?: boolean, signal?: AbortSignal }) => Promise<void>} removeDirectory
 * @property {(input: { rootPath: ProjectRootPath, path: ProjectRelativePath, signal?: AbortSignal }) => Promise<void>} flushFile
 * @property {(input: { rootPath: ProjectRootPath, path: ProjectRelativePath | '.', signal?: AbortSignal }) => Promise<void>} flushDirectory
 */
```

**Contrat par opération :**

| Méthode | Comportement | Erreurs techniques |
|---|---|---|
| `getMetadata` | Retourne les métadonnées via une inspection qui ne suit pas le lien symbolique final ; retourne `null` si le chemin est absent | `FS_PATH_INVALID`, `FS_IO_ERROR`, `FS_CANCELLED` |
| `readFile` | Retourne les octets exacts du fichier ; BOM non retiré ; un répertoire cible est refusé | `FS_NOT_FOUND`, `FS_NOT_FILE`, `FS_PATH_INVALID`, `FS_IO_ERROR`, `FS_CANCELLED` |
| `listDirectory` | Retourne les entrées triées par `name` croissant ; ne descend pas récursivement ; ne suit pas les liens | `FS_NOT_FOUND`, `FS_NOT_DIRECTORY`, `FS_PATH_INVALID`, `FS_IO_ERROR`, `FS_CANCELLED` |
| `createDirectory` | Crée le répertoire ; avec `recursive: true`, crée les parents manquants sous la racine uniquement ; sans `recursive`, échoue si le parent manque | `FS_ALREADY_EXISTS`, `FS_NOT_FOUND`, `FS_PATH_INVALID`, `FS_IO_ERROR`, `FS_CANCELLED` |
| `writeFile` | Écrit exactement les octets fournis, en créant ou remplaçant le fichier ; ne suit jamais un lien symbolique ; n'effectue pas de remplacement atomique (primitif de staging ou d'usage encadré) | `FS_NOT_FOUND`, `FS_NOT_DIRECTORY`, `FS_PATH_INVALID`, `FS_IO_ERROR`, `FS_CANCELLED` |
| `rename` | Déplace/renomme sur le même système de fichiers ; si `overwrite: false` et que la cible existe, échoue ; avec `overwrite: true`, remplacement atomique lorsque le système le permet | `FS_NOT_FOUND`, `FS_ALREADY_EXISTS`, `FS_PATH_INVALID`, `FS_CROSS_DEVICE`, `FS_IO_ERROR`, `FS_CANCELLED` |
| `copyFile` | Copie les octets exacts ; `overwrite` par défaut `false` ; ne suit pas les liens | `FS_NOT_FOUND`, `FS_ALREADY_EXISTS`, `FS_PATH_INVALID`, `FS_IO_ERROR`, `FS_CANCELLED` |
| `deleteFile` | Supprime un fichier ; ne supprime pas un répertoire ; ne suit pas les liens | `FS_NOT_FOUND`, `FS_NOT_FILE`, `FS_PATH_INVALID`, `FS_IO_ERROR`, `FS_CANCELLED` |
| `removeDirectory` | Supprime un répertoire vide, ou son contenu si `recursive: true` ; `recursive: true` est réservé aux répertoires internes de transaction | `FS_NOT_FOUND`, `FS_NOT_DIRECTORY`, `FS_PATH_INVALID`, `FS_IO_ERROR`, `FS_CANCELLED` |
| `flushFile` | Demande au système de fichiers de synchroniser les données du fichier sur disque | `FS_NOT_FOUND`, `FS_PATH_INVALID`, `FS_IO_ERROR`, `FS_CANCELLED` |
| `flushDirectory` | Demande la synchronisation des métadonnées du répertoire ; si la plateforme ne le permet pas, retourne sans échouer et l'adaptateur le documente | `FS_PATH_INVALID`, `FS_IO_ERROR`, `FS_CANCELLED` |

**Invariants :**

- Toute résolution réelle du chemin doit rester sous la racine fournie ; sinon `FS_PATH_INVALID`.
- Aucune mutation ni lecture de fichier suivi ne traverse un lien symbolique, y compris dans un segment parent.
- Les écritures ne modifient jamais les permissions des fichiers existants au-delà du minimum nécessaire à la création.
- `rename` avec `overwrite: true` ne garantit l'atomicité que sur un même volume ; un déplacement inter-volume échoue avec `FS_CROSS_DEVICE` et ne bascule jamais silencieusement en copie non atomique.
- L'adaptateur est sans état métier et n'interprète pas le contenu ; il ne valide ni JSON ni configuration.
- Les méthodes `flush*` ne prétendent pas à une garantie de survie au-delà de ce que permet le système et le matériel ; B4 précise les limites.

**Adaptateur :** `NodeFileSystem` dans `infrastructure/filesystem`, fondé sur les API `fs/promises` de Node.js 22. Les tests unitaires des services utilisent un fake en mémoire respectant les mêmes erreurs et invariants.

### 5.2 `ProcessRunner`

Responsabilité : exécuter une commande externe sans shell implicite, transmettre une annulation et retourner un résultat structuré.

```js
/**
 * @typedef {Object} ProcessRunInput
 * @property {string} command Nom ou chemin de l'exécutable.
 * @property {string[]} args Arguments transmis sans concaténation shell.
 * @property {string} cwd Répertoire de travail absolu normalisé.
 * @property {Record<string, string>} [env] Variables explicitement ajoutées ou surchargées.
 * @property {number} [timeoutMs] Délai maximal non négatif.
 * @property {AbortSignal} [signal]
 */

/**
 * @typedef {Object} ProcessRunResult
 * @property {number | null} exitCode Code de sortie, ou null si terminé par signal.
 * @property {string | null} signal Signal de terminaison, ou null.
 * @property {string} stdout Sortie standard capturée en UTF-8.
 * @property {string} stderr Sortie d'erreur capturée en UTF-8.
 */

/**
 * @typedef {Object} ProcessRunner
 * @property {(input: ProcessRunInput) => Promise<ProcessRunResult>} run
 */
```

**Invariants :**

- Aucun shell (`shell: false`) ; `args` est un tableau, jamais une chaîne interpolée. Aucune expansion de variables, glob ou redirection n'est interprétée par un shell.
- Le délai `timeoutMs` et le `signal` terminent le processus enfant et ses descendants directs dans la mesure permise par la plateforme.
- Un code de sortie non nul est retourné dans `ProcessRunResult` ; il n'est pas transformé en exception par ce port.
- Les erreurs de démarrage, d'E/S de pipe, de délai ou d'annulation lèvent `PROCESS_START_FAILED`, `PROCESS_IO_FAILED`, `PROCESS_TIMEOUT` ou `PROCESS_CANCELLED`.
- Par défaut, l'adaptateur n'hérite que d'un environnement minimal nécessaire à l'exécution des outils (chemins système et répertoires temporaires) ; il ne charge jamais un fichier `.env`. `env` ne doit contenir aucune valeur secrète du projet.
- La sortie brute est réservée au traitement appelant ; elle n'est jamais journalisée intégralement par l'adaptateur et peut contenir des données sensibles.
- `stdout` et `stderr` sont décodés sans modifier les octets ; l'appelant ne doit pas les inclure dans des diagnostics exposés sans expurgation.

**Adaptateur :** `ChildProcessRunner` dans `infrastructure/process`, fondé sur `child_process.spawn` sans shell. Les tests utilisent un fake qui enregistre commande, arguments et `cwd`.

### 5.3 `PackageManager`

Responsabilité : installer, désinstaller et inspecter les dépendances npm, pnpm ou Yarn du projet courant. Le gestionnaire est déjà déterminé et validé par `ProjectContext` et la configuration ; ce port ne détecte ni ne choisit un gestionnaire.

```js
/**
 * @typedef {Object} DeclaredPackage
 * @property {PackageName} name
 * @property {string} declaredRange Chaîne déclarée dans package.json, sans interprétation réseau.
 * @property {string | null} installedVersion Version locale résolue si déterminable sans réseau, sinon null.
 */

/**
 * @typedef {Object} PackageInspection
 * @property {PackageManagerName} manager
 * @property {DeclaredPackage[]} packages Triés par name.
 */

/**
 * @typedef {Object} PackageOperationInput
 * @property {ProjectRootPath} rootPath
 * @property {AbortSignal} [signal]
 */

/**
 * @typedef {Object} PackageInstallInput
 * @extends PackageOperationInput
 * @property {{ name: PackageName, version: string }[]} packages Versions exactes SemVer, triées par name.
 */

/**
 * @typedef {Object} PackageUninstallInput
 * @extends PackageOperationInput
 * @property {PackageName[]} names Triés lexicographiquement.
 */

/**
 * @typedef {Object} PackageOperationResult
 * @property {boolean} ok
 * @property {number | null} exitCode
 * @property {string | null} signal
 * @property {string[]} managedFiles Chemins relatifs des fichiers de déclaration/lockfile examinés.
 * @property {string} [diagnostic] Résumé expurgé, non secret, exploitable pour l'affichage.
 */

/**
 * @typedef {Object} PackageManager
 * @property {PackageManagerName} kind
 * @property {(input: PackageOperationInput) => Promise<string[]>} getManagedFiles
 * @property {(input: PackageOperationInput) => Promise<PackageInspection>} inspect
 * @property {(input: PackageInstallInput) => Promise<PackageOperationResult>} install
 * @property {(input: PackageUninstallInput) => Promise<PackageOperationResult>} uninstall
 */
```

**Contrat par opération :**

- `kind` est figé à l'instanciation de l'adaptateur sélectionné par le bootstrap ; un adaptateur npm ne peut pas exécuter une commande pnpm ou Yarn.
- `getManagedFiles({ rootPath })` retourne les chemins relatifs candidats aux mutations du gestionnaire : toujours `package.json`, plus les fichiers de lockfile propres au gestionnaire (`npm-shrinkwrap.json` et `package-lock.json` pour npm, `pnpm-lock.yaml` pour pnpm, `yarn.lock` pour Yarn). Les fichiers absents sont inclus dans la liste afin que leur éventuelle création puisse être rollbackée.
- `inspect({ rootPath })` lit localement `package.json` et les informations locales disponibles sans réseau ; les versions non déterminables valent `null`. Il ne modifie rien et ne lance pas de commande d'installation.
- `install` installe exactement les versions fournies avec le gestionnaire courant ; aucune résolution de version flottante ni ajout automatique de package non listé n'est autorisé. Un code de sortie non nul retourne `{ ok: false, exitCode, signal, managedFiles, diagnostic? }` sans lever d'exception pour échec fonctionnel de la commande.
- `uninstall` retire exactement les packages fournis avec le gestionnaire courant ; un package non déclaré ou une commande refusée produit `ok: false`.
- Les erreurs techniques de lancement, d'inspection, de lecture des fichiers de gestionnaire ou d'annulation lèvent `PACKAGE_START_FAILED`, `PACKAGE_INSPECTION_FAILED`, `PACKAGE_IO_FAILED` ou `PACKAGE_CANCELLED`.
- Le port ne décide jamais si un package peut être désinstallé : la décision appartient au planificateur et au manifeste (provenance et `requiredBy`).
- Aucune mutation de `node_modules` n'est garantie restaurable ; B4 définit les snapshots de `package.json` et lockfiles et la restitution des limites.
- `diagnostic` ne contient ni jeton de registre, ni URL d'authentification, ni contenu hérité d'environnement ; il est tronqué et expurgé par l'adaptateur.

**Adaptateurs :** `NpmPackageManager`, `PnpmPackageManager` et `YarnPackageManager` dans `infrastructure/package-managers`. Chaque adaptateur compose `ProcessRunner` et `FileSystem` ; le bootstrap injecte celui qui correspond au gestionnaire validé. Aucun n'installe ou ne substitue un autre gestionnaire.

### 5.4 `Logger`

Responsabilité : produire des événements structurés expurgés, sans devenir une source de vérité ni un mécanisme de reprise.

```js
/**
 * @typedef {'debug' | 'info' | 'warn' | 'error'} LogLevel
 */

/**
 * @typedef {Object} LogContext
 * @property {string} [operationId]
 * @property {string} [transactionId]
 * @property {string} [path] Chemin relatif non sensible.
 * @property {string} [featureId]
 * @property {string} [errorCode]
 * @property {number} [exitCode]
 */

/**
 * @typedef {Object} LogEntry
 * @property {LogLevel} level
 * @property {string} event Code d'événement stable en UPPER_SNAKE_CASE.
 * @property {string} message Message non sensible.
 * @property {LogContext} [context]
 */

/**
 * @typedef {Object} Logger
 * @property {(entry: LogEntry) => void} log
 */
```

**Invariants :**

- `event` est un code stable et non localisé ; le message est destiné à l'utilisateur et ne contient jamais de secret ni de contenu de fichier.
- `context` est limité à des valeurs scalaires non sensibles ; les clés `password`, `secret`, `token`, `authorization`, `cookie`, `connectionString`, `env` et équivalents sont interdites et supprimées par l'adaptateur.
- Le port est non bloquant pour le déroulement métier : une erreur du sink de log ne doit pas faire échouer une opération déjà commitée. L'adaptateur peut signaler l'erreur sur stderr, sans récursion de log.
- Aucun fichier de log permanent n'est créé dans le projet par défaut. Les diagnostics sont écrits sur stderr ou dans le répertoire temporaire utilisateur, conformément à la spécification CLI (§13.10).
- `Logger` n'est jamais utilisé pour journaliser des octets de fichiers, des sorties brutes de processus ou des valeurs d'environnement.

**Adaptateur :** `StructuredLogger` dans `infrastructure/logging`, avec sortie stderr et/ou fichier temporaire selon la configuration d'exécution. En tests, un `MemoryLogger` collecte les entrées.

### 5.5 `Prompt`

Responsabilité : recueillir un choix, une confirmation ou une saisie simple auprès de l'utilisateur, sans appliquer de règle métier et sans attendre stdin en mode non interactif.

```js
/**
 * @typedef {Object} PromptChoice
 * @property {string} value Valeur retournée, non vide.
 * @property {string} label Libellé affiché.
 * @property {string} [description]
 */

/**
 * @typedef {Object} PromptSelectInput
 * @property {string} message
 * @property {PromptChoice[]} choices Au moins un choix, valeurs uniques.
 * @property {string} [defaultValue] Valeur initiale, si elle existe parmi les choix.
 * @property {AbortSignal} [signal]
 */

/**
 * @typedef {Object} PromptConfirmInput
 * @property {string} message
 * @property {boolean} defaultValue Valeur par défaut ; `false` pour toute confirmation sensible.
 * @property {AbortSignal} [signal]
 */

/**
 * @typedef {Object} PromptInput
 * @property {string} message
 * @property {string} [defaultValue]
 * @property {AbortSignal} [signal]
 */

/**
 * @typedef {Object} Prompt
 * @property {boolean} isInteractive
 * @property {(input: PromptSelectInput) => Promise<string>} select
 * @property {(input: PromptConfirmInput) => Promise<boolean>} confirm
 * @property {(input: PromptInput) => Promise<string>} input
 */
```

**Invariants :**

- `isInteractive` vaut `false` lorsque l'entrée standard n'est pas un TTY ou lorsque le mode non interactif est forcé.
- Une méthode de prompt appelée alors que `isInteractive` vaut `false` lève `PROMPT_UNAVAILABLE` ; elle n'attend jamais stdin.
- `select` retourne exactement l'une des `value` fournies ; `confirm` retourne un booléen ; `input` retourne la chaîne saisie sans interprétation métier.
- Une confirmation sensible a toujours `defaultValue: false`. `--yes` ne remplace pas ce contrat et ne permet jamais de contourner un conflit de fichier ou une ambiguïté bloquante.
- Une annulation utilisateur (`Ctrl+C`, EOF) lève `PROMPT_CANCELLED` ; une interruption par `AbortSignal` lève `PROMPT_ABORTED`. Aucune n'est jamais convertie en valeur par défaut.
- Le prompt ne reçoit ni n'affiche de secret ; aucun mot de passe, jeton ou valeur `.env` n'est demandé par ce port en v1.0.
- Les valeurs retournées sont brutes ; la validation de domaine, de type et de format est effectuée par l'appelant.

**Adaptateur :** `TerminalPrompt` dans `presentation/prompts`. Il s'agit de l'unique exception à la règle « implémentations en Infrastructure » : la spécification CLI §13.2 impose que les prompts restent confinés à Presentation. Le bootstrap l'injecte derrière le port `Prompt`.

### 5.6 Port d'analyse du projet

Le port d'analyse correspond à la responsabilité D5 `ProjectDetector`. Pour éviter la collision de nom avec le détecteur spécialisé `ProjectDetector` défini dans [`project-context-detectors-spec-v1.0.md`](project-context-detectors-spec-v1.0.md), le contrat applicatif prend le nom `ProjectAnalyzer`, déjà utilisé par la spécification ProjectContext.

```js
/**
 * @typedef {Object} AnalyzeProjectOptions
 * @property {ProjectRootPath} rootPath
 * @property {'new' | 'existing' | 'unknown'} projectMode
 * @property {AbortSignal} [signal]
 */

/**
 * @typedef {Object} ProjectAnalyzer
 * @property {(options: AnalyzeProjectOptions) => Promise<ProjectContext>} analyze
 */
```

**Invariants :**

- `analyze` est strictement en lecture seule : aucun fichier, répertoire, package ou base de données n'est modifié.
- Le résultat est un `ProjectContext` validé par `ProjectContextValidator` ; un contexte invalide n'est jamais retourné.
- Les sept détecteurs spécialisés, le builder et le validator restent régis par [`project-context-spec-v1.0.md`](project-context-spec-v1.0.md) et [`project-context-detectors-spec-v1.0.md`](project-context-detectors-spec-v1.0.md).
- Une erreur technique d'un détecteur obligatoire lève `PROJECT_ANALYSIS_FAILED` ; une violation du contrat lève `PROJECT_CONTEXT_VALIDATION_FAILED`. Aucun contexte partiel n'est retourné.
- `projectMode` est fourni par le cas d'utilisation et n'est jamais déduit du seul manifeste.
- Le port ne résout aucune ambiguïté et ne pose aucune question ; les ambiguïtés sont représentées dans le contexte et traitées en aval.
- L'adaptateur d'analyse ne suit pas les liens hors racine et ne lit jamais les valeurs `.env`.

**Adaptateur :** l'implémentation est assemblée dans `infrastructure/project-detectors` à partir de `ProjectAnalyzer`, des sept détecteurs spécialisés, du builder et du validator. Les détecteurs peuvent dépendre du port `FileSystem` en lecture ; ils n'écrivent jamais.

### 5.7 `ManifestRepository`

Responsabilité : lire et valider le manifeste local, et produire le contenu canonique nécessaire à sa persistance transactionnelle. Le port ne réalise aucune écriture directe.

```js
/**
 * @typedef {Object} ManifestDiagnostic
 * @property {string} code Code `MANIFEST_*`, `MANIFEST_UNREADABLE` ou `MANIFEST_CANCELLED`.
 * @property {string} path Chemin JSON concerné, ou `""` pour le document.
 * @property {string} message Message non sensible.
 */

/**
 * @typedef {Object} ManifestReadInput
 * @property {ProjectRootPath} rootPath
 * @property {AbortSignal} [signal]
 */

/**
 * @typedef {Object} ManifestReadResult
 * @property {'absent' | 'valid' | 'invalid' | 'unreadable'} status
 * @property {string | null} manifestPath Chemin absolu du manifeste, ou null si absent.
 * @property {Manifest | null} manifest Manifeste validé, ou null.
 * @property {Sha256Hex | null} rawSha256 Empreinte des octets lus, ou null si aucune lecture complète.
 * @property {ManifestDiagnostic[]} diagnostics
 */

/**
 * @typedef {Object} ManifestWriteInput
 * @property {Manifest} manifest
 */

/**
 * @typedef {Object} ManifestWriteDescriptor
 * @property {ProjectRelativePath} path Toujours `authblueprint.manifest.json`.
 * @property {string} content JSON canonique UTF-8 avec retour à la ligne final.
 * @property {Sha256Hex} sha256
 */

/**
 * @typedef {Object} ManifestWriteResult
 * @property {boolean} ok
 * @property {ManifestWriteDescriptor | null} write
 * @property {ManifestDiagnostic[]} diagnostics
 */

/**
 * @typedef {Object} ManifestRepository
 * @property {(input: ManifestReadInput) => Promise<ManifestReadResult>} read
 * @property {(input: ManifestWriteInput) => ManifestWriteResult} prepareWrite
 */
```

**Invariants :**

- `read` distingue strictement `absent`, `valid`, `invalid` et `unreadable`, conformément à [`configuration-and-manifest-lifecycle.md`](configuration-and-manifest-lifecycle.md).
- `absent` n'est pas une erreur : `manifestPath`, `manifest` et `rawSha256` valent `null`, et `diagnostics` est vide.
- `invalid` contient les diagnostics `MANIFEST_*` de D2 ; `unreadable` contient `MANIFEST_UNREADABLE`. Aucune réparation, migration ou suppression de propriété n'est effectuée.
- `prepareWrite` valide le manifeste selon D2, produit exactement la sérialisation canonique D2 et son empreinte. Il ne lit ni n'écrit de fichier.
- Le descripteur de persistance est transformé en action de fichier par le planificateur B4, puis écrit exclusivement par `ChangeExecutor` dans la transaction. Ainsi, le manifeste n'est jamais écrit hors du moteur transactionnel.
- Aucune donnée de configuration, aucun secret et aucun contenu de fichier généré n'est ajouté au manifeste ou aux diagnostics.
- Le port ne décide ni du contenu métier du manifeste ni de la validité des fonctionnalités ; la construction du manifeste appartient au planificateur.

**Adaptateur :** `FileManifestRepository` dans `infrastructure/manifest`, qui compose `FileSystem` et les validateurs/sérialiseurs D2. Les tests unitaires utilisent un repository en mémoire.

### 5.8 Frontière de stockage de la configuration

Aucun huitième port de configuration n'est ajouté en v1.0. La configuration est lue et écrite par le service de cycle de vie D3 au moyen de `FileSystem`, du validateur D1 et du moteur transactionnel B4 :

- la lecture est une opération de service en lecture seule, qui retourne un statut `absent`, `valid`, `invalid` ou `unreadable` et les diagnostics `CONFIG_*` ;
- l'écriture est préparée comme une action de fichier `kind: authblueprint-config` du `ChangePlan`, puis appliquée par `ChangeExecutor` ;
- `ManifestRepository` ne lit ni n'écrit jamais la configuration, et le service de configuration ne lit ni n'écrit jamais le manifeste ;
- cette séparation préserve D3 et évite de dupliquer la responsabilité de `ManifestRepository`.

## 6. Adaptateurs et composition

### 6.1 Table de correspondance

| Port | Adaptateur(s) | Emplacement | Dépendances autorisées |
|---|---|---|---|
| `FileSystem` | `NodeFileSystem` | `infrastructure/filesystem/` | API Node.js `fs/promises`, `path` |
| `ProcessRunner` | `ChildProcessRunner` | `infrastructure/process/` | API Node.js `child_process` |
| `PackageManager` | `NpmPackageManager`, `PnpmPackageManager`, `YarnPackageManager` | `infrastructure/package-managers/` | `ProcessRunner`, `FileSystem` |
| `Logger` | `StructuredLogger` | `infrastructure/logging/` | sortie stderr ou fichier temporaire utilisateur |
| `Prompt` | `TerminalPrompt` | `presentation/prompts/` | entrées/sorties terminal, port `Prompt` |
| `ProjectAnalyzer` (port d'analyse) | assemblage des sept détecteurs, builder et validator | `infrastructure/project-detectors/` et composants ProjectContext | `FileSystem`, détecteurs spécialisés |
| `ManifestRepository` | `FileManifestRepository` | `infrastructure/manifest/` | `FileSystem`, validateurs et sérialiseur D2 |

Les sous-dossiers `infrastructure/process/` et les fichiers d'adaptateurs précisent l'arborescence de base D3 sans modifier les couches ni le sens des dépendances.

### 6.2 Règles de composition

- Le point de composition `bootstrap/container.js` instancie les adaptateurs concrets et les injecte dans les services applicatifs et cas d'utilisation.
- Les cas d'utilisation ne construisent jamais eux-mêmes un adaptateur, ne connaissent aucun module Node.js de bas niveau et n'importent jamais `infrastructure/*`.
- Le sélectionneur de `PackageManager` lit le gestionnaire depuis un `ProjectContext` et une configuration validés ; il ne relance pas de détection et ne bascule jamais vers un autre gestionnaire en cas d'échec.
- `ProjectAnalyzer` est l'unique porte d'entrée de l'analyse côté applicatif ; les services ne réimplémentent aucune détection.
- Les adaptateurs n'effectuent aucune écriture hors du périmètre autorisé par leur contrat : `FileSystem` par chemin confiné, `PackageManager` par les actions planifiées, `ManifestRepository` uniquement par descripteur destiné à B4.
- Toute mutation de fichier suit le moteur transactionnel B4 ; aucun adaptateur ne contourne le journal, le staging ou les empreintes.
- Les erreurs de port sont converties par la couche applicative en résultats ou codes CLI sans exposer les causes techniques brutes.

## 7. Invariants transverses

1. **Frontières de couches :** Domain ne dépend d'aucun port d'infrastructure ; Application dépend des contrats de port ; Infrastructure implémente ces contrats ; Presentation n'accède au projet que par les cas d'utilisation.
2. **Lecture seule par défaut :** `ProjectAnalyzer`, `Logger` et `Prompt` ne modifient jamais le projet. `FileSystem` en lecture et `ManifestRepository.read` ne modifient rien.
3. **Confinement :** toute opération de fichier est confinée à `ProjectRootPath` et refuse les traversées, chemins absolus passés en chemin relatif et liens symboliques.
4. **Déterminisme :** les listes de répertoire, packages et entrées d'inspection sont triées ; l'ordre d'achèvement de processus asynchrones n'influence pas les contrats.
5. **Sécurité :** aucun port ne retourne de secret, n'expose de contenu `.env` et ne journalise de sortie externe brute.
6. **Testabilité :** chaque port possède une implémentation fake/mock documentée pour les tests unitaires ; les adaptateurs sont testés séparément.
7. **Non-réparation :** aucun port ne migre un schéma, ne reconstruit un manifeste, ne recrée un fichier suivi manquant ou ne répare une transaction.
8. **Droits :** les refus d'accès sont des erreurs techniques explicites (`FS_IO_ERROR` avec cause système, `PROCESS_START_FAILED`, `PACKAGE_START_FAILED` selon le port) et ne sont jamais convertis en fichier absent.
9. **Une seule source de vérité :** `ProjectContext` fournit les observations du projet ; le manifeste et la configuration restent les sources de l'état géré et des paramètres.

## 8. Tests et critères d'acceptation

### 8.1 Stratégie

- Tests unitaires des services avec fakes en mémoire pour les sept ports.
- Tests de contrat par adaptateur : mêmes scénarios d'erreur, d'annulation, de tri et d'expurgation.
- Tests d'intégration avec `NodeFileSystem` et `ChildProcessRunner` dans des répertoires temporaires, sans réseau.
- Tests de non-régression de `Prompt` vérifiant qu'aucune méthode n'attend stdin lorsque `isInteractive` vaut `false`.
- Tests de sécurité vérifiant que les messages, détails, logs et diagnostics ne contiennent jamais de secret ni de contenu `.env`.

### 8.2 Scénarios d'acceptation

| Scénario | Résultat attendu |
|---|---|
| Lecture d'un fichier absent via `FileSystem.readFile` | Erreur `FS_NOT_FOUND`, aucun contenu inventé |
| `getMetadata` sur chemin absent | `null`, sans exception |
| Mutation via un chemin `../` ou un lien symbolique | Refus `FS_PATH_INVALID`, aucune mutation |
| `rename` avec `overwrite: false` vers une cible existante | Refus `FS_ALREADY_EXISTS`, cible intacte |
| Commande externe avec code de sortie non nul | `ProcessRunResult.exitCode` non nul, pas d'exception de port |
| Commande avec tentative d'injection shell dans un argument | Argument transmis littéralement, aucun shell interprété |
| `PackageManager.install` sur une version exacte | Versions exactes transmises au gestionnaire courant uniquement |
| `PackageManager` non sélectionné pour le projet | Adaptateur jamais instancié ; aucun changement de gestionnaire |
| Sortie de package contenant une donnée sensible | Jamais journalisée brute par l'adaptateur |
| Prompt en mode non interactif | `PROMPT_UNAVAILABLE`, aucune attente stdin |
| Confirmation sensible sans réponse | Valeur par défaut `false` |
| Analyse ProjectContext | Contexte validé, aucune écriture, aucune connexion réseau |
| Manifeste invalide | `ManifestReadResult.status = invalid` avec diagnostics `MANIFEST_*` |
| Manifeste illisible | `status = unreadable` avec `MANIFEST_UNREADABLE`, distinct de `invalid` |
| `ManifestRepository.prepareWrite` | Contenu canonique D2 et empreinte, aucune écriture disque |
| Configuration absente ou invalide | Statut et diagnostics D1 via le service D3, sans passer par `ManifestRepository` |

## 9. Compatibilité et évolution

- Les contrats sont la version 1.0 des ports internes CLI. Toute modification de signature, de code d'erreur ou de sémantique est une rupture de contrat et exige une nouvelle version documentaire, une revue d'impact et une validation explicite.
- L'ajout d'une méthode optionnelle compatible ne peut être effectué que s'il ne change pas les attentes des adaptateurs existants et après validation.
- L'ajout d'un huitième port, notamment un port de configuration dédié, nécessiterait une décision explicite distincte ; la présente proposition maintient les sept contrats D5.
- Les détails d'implémentation Node.js (API `fs`, `child_process`) peuvent évoluer sans changer ce contrat tant que les invariants du présent document restent satisfaits.

## 10. Décisions à valider

1. Les sept ports D5 sont conservés sans ajout : `FileSystem`, `ProcessRunner`, `PackageManager`, `Logger`, `Prompt`, port d'analyse et `ManifestRepository`.
2. Le port d'analyse D5 `ProjectDetector` est réalisé par le contrat `ProjectAnalyzer` déjà défini, sans créer de second port ; les sept détecteurs spécialisés restent des collaborateurs Infrastructure.
3. `Prompt` est l'unique adaptateur implémenté dans Presentation (`presentation/prompts`) et injecté par le bootstrap ; les autres adaptateurs sont en Infrastructure.
4. `FileSystem` est confiné à la racine, opère sur des chemins relatifs POSIX pour les cibles et refuse les liens symboliques pour les lectures/mutations suivies.
5. `ProcessRunner` est sans shell, retourne les codes non nuls comme résultat structuré et réserve les sorties brutes à un traitement expurgé.
6. `PackageManager` ne détecte ni ne change de gestionnaire ; `inspect` est local sans réseau ; `install`/`uninstall` utilisent des versions et noms exacts, et les fichiers de déclaration/lockfile candidats sont exposés pour la transaction.
7. `Logger` et `Prompt` ne fuient jamais de secret ; `Prompt` est inactif en non interactif et les confirmations sensibles ont `false` par défaut.
8. `ManifestRepository` distingue `absent`, `valid`, `invalid` et `unreadable`, et ne réalise aucune écriture directe : `prepareWrite` fournit le contenu canonique à intégrer par B4.
9. La configuration n'a pas de port dédié en v1.0 ; sa lecture/écriture relève du service de cycle de vie D3, de `FileSystem` et du moteur transactionnel B4.
10. Les erreurs de port utilisent des codes stables préfixés, ne contiennent jamais de secret et conservent les causes uniquement en mémoire expurgée.

---

**Fin de la proposition de contrats internes des ports et adaptateurs AuthBlueprint v1.0.**
