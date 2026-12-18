# AuthBlueprint CLI — Spécification technique de ProjectContext

**Version :** 1.0  
**Statut :** FINAL — contrat technique normatif  
**Périmètre :** Analyse centralisée du projet et construction du contexte normalisé utilisé par la CLI

---

## 1. Objectif

Cette spécification définit le contrat technique de `ProjectContext`, ainsi que les responsabilités du dispositif chargé de l'analyser, de le construire et de le valider.

`ProjectContext` fournit aux cas d'utilisation AuthBlueprint une représentation normalisée de l'état du projet. Les commandes qui dépendent de l'état du projet réutilisent ce contexte au lieu de développer chacune leurs propres mécanismes de détection.

L'analyse est en lecture seule : elle ne modifie aucun fichier du projet.

## 2. Périmètre

### 2.1 Inclus

- La structure des neuf sections de `ProjectContext`.
- Les types JSDoc des données exposées.
- Les conventions de nullabilité et les invariants.
- Les responsabilités de `ProjectAnalyzer`, `ProjectContextBuilder` et `ProjectContextValidator`.
- Le flux de construction et de validation.
- Les familles d'erreurs et leur traitement général.
- La stratégie de tests unitaires et d'intégration.

### 2.2 Exclus

Les éléments suivants relèvent de spécifications techniques distinctes :

- Les signatures complètes des sept ports internes.
- Les algorithmes détaillés et l'ordre de priorité de chaque détecteur spécialisé.
- La résolution complète des projets multi-packages et workspaces.
- La grammaire CLI et les contrats des prompts.
- Le schéma détaillé du manifeste et de la configuration.
- Le `ChangePlan`, le moteur de génération et le moteur transactionnel.
- Les spécifications du code d'authentification généré.

Cette séparation ne réduit pas le périmètre fonctionnel de la CLI. Les commandes `remove` et `update` restent prévues dans la première version de la CLI.

## 3. Principes architecturaux

1. **Analyse centralisée :** un mécanisme commun produit le `ProjectContext`.
2. **Lecture seule :** l'analyse n'effectue aucune écriture dans le projet.
3. **Réutilisation :** les cas d'utilisation consomment le même contexte normalisé.
4. **Séparation des responsabilités :** collecte, construction et validation sont distinctes.
5. **Traçabilité :** les indices contradictoires sont conservés et les avertissements peuvent les référencer.
6. **Pas de supposition silencieuse :** une information indéterminée n'est pas inventée pour compléter le contexte.
7. **Séparation détection/compatibilité :** la fiabilité de l'analyse et la compatibilité avec AuthBlueprint sont deux évaluations distinctes.
8. **Pas de décision d'exécution dans le contexte :** la possibilité d'exécuter une opération est évaluée par le planificateur et son `ChangePlan`, pas par un champ `canProceed` de `ProjectContext`.

## 4. Modèle de données

### 4.1 Objet racine

```js
/**
 * @typedef {Object} ProjectContext
 * @property {ProjectInfo} project
 * @property {RuntimeInfo} runtime
 * @property {LanguageInfo} language
 * @property {PackageManagerInfo} packageManager
 * @property {FrameworkContext} framework
 * @property {DatabaseInfo} database
 * @property {AuthBlueprintInfo} authblueprint
 * @property {DetectionInfo} detection
 * @property {CompatibilityInfo} compatibility
 */
```

### 4.2 Projet

```js
/**
 * @typedef {'single' | 'monorepo' | 'unknown'} ProjectStructure
 */

/**
 * @typedef {Object} ProjectInfo
 * @property {string} rootPath Chemin absolu de la racine du projet.
 * @property {string | null} name
 * @property {ProjectStructure} structure
 * @property {'layered' | 'feature-based' | 'mixed' | 'unknown'} applicationArchitecture
 * @property {string[]} architectureEvidence Chemins relatifs non sensibles justifiant la classification.
 * @property {boolean} isEmpty État calculé à partir de l'analyse du répertoire.
 * @property {string | null} packageJsonPath Chemin absolu, ou null si absent.
 */
```

### 4.3 Runtime

```js
/**
 * @typedef {Object} RuntimeInfo
 * @property {string | null} nodeVersion Version de Node.js réellement exécutée.
 * @property {string | null} nodeVersionRequirement Exigence engines.node déclarée.
 * @property {boolean | null} isNodeCompatible
 * @property {string | null} npmVersion
 * @property {string | null} runtimePath Chemin absolu du runtime, si déterminable.
 */
```

### 4.4 Langage

```js
/**
 * @typedef {'javascript' | 'typescript' | 'unknown'} PrimaryLanguage
 */

/**
 * @typedef {'commonjs' | 'esm' | 'mixed' | 'unknown'} ModuleSystem
 */

/**
 * @typedef {Object} LanguageInfo
 * @property {PrimaryLanguage} primary
 * @property {ModuleSystem} moduleSystem
 * @property {string[]} sourceExtensions Extensions normalisées, avec leur point initial.
 * @property {string[]} configFiles Chemins relatifs à la racine du projet.
 * @property {boolean | null} isConsistent
 */
```

### 4.5 Gestionnaire de paquets

```js
/**
 * @typedef {'npm' | 'pnpm' | 'yarn' | 'unknown'} PackageManagerName
 */

/**
 * @typedef {Object} LockfileInfo
 * @property {string} name
 * @property {string} path Chemin relatif à la racine du projet.
 * @property {PackageManagerName} packageManager
 * @property {boolean} isPrimary
 */

/**
 * @typedef {Object} PackageManagerInfo
 * @property {PackageManagerName} name
 * @property {string | null} version
 * @property {LockfileInfo[]} lockfiles
 * @property {boolean} multipleLockfiles
 * @property {boolean | null} isConsistent
 */
```

### 4.6 Framework

```js
/**
 * @typedef {Object} FrameworkInfo
 * @property {string} name
 * @property {string | null} version Version détectée.
 * @property {string | null} declaredVersion Version déclarée.
 * @property {string[]} detectionSources
 */

/**
 * @typedef {Object} FrameworkContext
 * @property {string | null} primary
 * @property {string | null} version
 * @property {string | null} declaredVersion
 * @property {FrameworkInfo[]} detectedFrameworks
 * @property {boolean | null} isSupported
 */
```

### 4.7 Base de données

```js
/**
 * @typedef {Object} DatabaseInfo
 * @property {string | null} provider
 * @property {string | null} declaredProvider
 * @property {string | null} orm
 * @property {string | null} ormVersion
 * @property {string | null} declaredOrmVersion
 * @property {boolean | null} isSupported
 * @property {string[]} detectionSources
 */
```

### 4.8 État AuthBlueprint

```js
/**
 * @typedef {Object} InstalledFeatureInfo
 * @property {string} id Identifiant logique stable et non vide.
 * @property {string} version
 */

/**
 * @typedef {'valid' | 'invalid' | 'missing' | 'unknown'} ManifestStatus
 */

/**
 * @typedef {Object} AuthBlueprintInfo
 * @property {boolean} isInitialized
 * @property {string | null} manifestPath Chemin absolu, ou null si absent.
 * @property {boolean} manifestExists
 * @property {string | null} schemaVersion
 * @property {string | null} authblueprintVersion
 * @property {InstalledFeatureInfo[]} installedFeatures
 * @property {ManifestStatus} manifestStatus
 */
```

### 4.9 Détection

```js
/**
 * @typedef {'compatible' | 'incompatible' | 'ambiguous'} DetectionStatus
 */

/**
 * @typedef {'high' | 'medium' | 'low'} DetectionConfidence
 */

/**
 * @typedef {Object} DetectionIndicator
 * @property {string} id Identifiant non vide et unique dans l'analyse.
 * @property {string} category
 * @property {string} source
 * @property {string} value
 * @property {DetectionConfidence} confidence
 */

/**
 * @typedef {Object} DetectionWarning
 * @property {string} code
 * @property {string} message
 * @property {string[]} relatedIndicators Identifiants des indicateurs concernés.
 */

/**
 * @typedef {Object} DetectionInfo
 * @property {DetectionStatus} status
 * @property {DetectionIndicator[]} indicators
 * @property {DetectionWarning[]} warnings
 * @property {string} analyzedAt Date et heure au format ISO 8601.
 */
```

### 4.10 Compatibilité

```js
/**
 * @typedef {'compatible' | 'incompatible' | 'ambiguous'} CompatibilityStatus
 */

/**
 * @typedef {'blocking' | 'non-blocking'} CompatibilitySeverity
 */

/**
 * @typedef {Object} CompatibilityIssue
 * @property {string} code
 * @property {string} category
 * @property {CompatibilitySeverity} severity
 * @property {string} description
 * @property {string | null} resolution
 */

/**
 * @typedef {Object} CompatibilityWarning
 * @property {string} code
 * @property {string} category
 * @property {string} description
 * @property {string | null} recommendedAction
 */

/**
 * @typedef {Object} CompatibilityInfo
 * @property {CompatibilityStatus} status
 * @property {CompatibilityIssue[]} issues
 * @property {CompatibilityWarning[]} warnings
 */
```

## 5. Conventions de nullabilité et de représentation

Les conventions suivantes s'appliquent à toutes les sections :

- Une propriété nullable reçoit `null` lorsqu'une valeur est indisponible ou ne peut pas être déterminée.
- Un tableau sans élément reçoit `[]`, jamais `null`.
- Un booléen nullable (`boolean | null`) distingue `false` d'une situation indéterminée.
- `unknown` signifie que l'analyse a été effectuée, mais qu'aucune valeur suffisamment fiable n'a pu être établie.
- Une propriété obligatoire ne doit pas être omise.
- `null`, `[]` et `unknown` ne sont pas interchangeables.

Les chemins sont représentés selon les conventions propres à chaque propriété :
- `project.rootPath` est absolu.
- `project.packageJsonPath`, `authblueprint.manifestPath` et `runtime.runtimePath` sont absolus lorsqu'ils sont renseignés.
- `language.configFiles` et `packageManager.lockfiles[].path` sont relatifs à `project.rootPath`.

## 6. Invariants et cohérence

### 6.1 Invariants structurels

1. Les neuf sections de `ProjectContext` sont toujours présentes.
2. `project.rootPath` est un chemin absolu.
3. `project.isEmpty` résulte de l'analyse du répertoire, et non uniquement de l'absence de `package.json`.
4. Tous les tableaux sont initialisés, même lorsqu'ils sont vides.
5. Les propriétés nullable utilisent `null` en l'absence de valeur fiable.

### 6.2 Invariants inter-sections

1. `packageManager.multipleLockfiles` est égal à `packageManager.lockfiles.length > 1`.
2. Au plus un élément de `packageManager.lockfiles` possède `isPrimary === true`.
3. `framework.primary`, lorsqu'il est renseigné, correspond à un framework suffisamment identifié dans `framework.detectedFrameworks`.
4. `authblueprint.manifestExists` correspond à l'existence réelle du manifeste.
5. Si `manifestExists` vaut `false`, `manifestPath` vaut `null` et `manifestStatus` vaut `missing`.
6. Si le manifeste existe, `manifestPath` est renseigné et `manifestStatus` ne vaut pas `missing`.
7. `authblueprint.isInitialized` signifie qu'une initialisation AuthBlueprint est reconnue, pas simplement que des fichiers d'authentification existent.
8. Les identifiants de `detection.indicators` sont non vides et uniques.
9. Chaque identifiant de `detection.warnings[].relatedIndicators` référence un indicateur existant.
10. Une contradiction significative empêchant une conclusion fiable implique `detection.status === 'ambiguous'`.

### 6.3 Sémantique des statuts

`detection.status` exprime la cohérence et la fiabilité des observations recueillies sur le projet.

`compatibility.status` exprime le résultat de l'évaluation des exigences techniques d'AuthBlueprint à partir des informations détectées.

Ces statuts ont des valeurs communes, mais des significations différentes. Un projet peut être détecté de manière fiable (`detection.status === 'compatible'`) tout en étant incompatible avec AuthBlueprint (`compatibility.status === 'incompatible'`).

Une issue de compatibilité de sévérité `blocking` implique un statut `incompatible`. Une issue `non-blocking` ne bloque pas automatiquement. Les avertissements de compatibilité ne changent pas à eux seuls le statut.

La capacité d'exécuter une opération n'est pas stockée dans `ProjectContext`. Elle relève du `ChangePlanner` et de `ChangePlan.summary.isExecutable`.

## 7. Composants de traitement

### 7.1 `ProjectAnalyzer`

`ProjectAnalyzer` est le point d'entrée de l'analyse. Il coordonne les détecteurs, le builder et le validator.

Contrat conceptuel :

```js
/**
 * @typedef {Object} AnalyzeProjectOptions
 * @property {string} rootPath Chemin absolu du projet à analyser.
 * @property {'new' | 'existing' | 'unknown'} projectMode Mode fourni par le cas d'utilisation.
 */

/**
 * @typedef {Object} ProjectAnalyzer
 * @property {(options: AnalyzeProjectOptions) => Promise<ProjectContext>} analyze
 */
```

Responsabilités :

1. Recevoir la racine du projet et le `projectMode`.
2. Déclencher les détecteurs nécessaires.
3. Collecter les résultats de détection.
4. Transmettre les résultats au `ProjectContextBuilder`.
5. Faire valider le contexte construit par le `ProjectContextValidator`.
6. Retourner le contexte uniquement si sa validation réussit.

L'analyse ne modifie aucun fichier du projet. Le détail de l'ordre des détecteurs et de leurs algorithmes relève de leur spécification propre.

### 7.2 `ProjectContextBuilder`

Le builder transforme les résultats bruts des détecteurs en un `ProjectContext` normalisé.

Contrat conceptuel :

```js
/**
 * @typedef {Object} ProjectContextBuilder
 * @property {(input: ProjectAnalysisSnapshot) => ProjectContext} build
 */
```

`ProjectAnalysisSnapshot` est la structure interne définie dans `project-context-detectors-spec-v1.0.md`. Il contient les observations des sept domaines ainsi que les indicateurs et avertissements bruts ; il ne contient pas la section `compatibility`.

Responsabilités :

1. Assembler les neuf sections.
2. Normaliser les valeurs et les chemins.
3. Appliquer les conventions de nullabilité.
4. Conserver les indices contradictoires.
5. Construire les avertissements et leurs références.
6. Déterminer les statuts de détection et de compatibilité selon leurs sémantiques respectives.

Le builder ne doit pas inventer de valeurs pour compléter artificiellement le contexte. Il ne modifie pas le projet.

### 7.3 `ProjectContextValidator`

Le validator contrôle la conformité du contexte sans le modifier.

Contrat conceptuel :

```js
/**
 * @typedef {Object} ProjectContextValidator
 * @property {(context: ProjectContext) => ProjectContextValidationResult} validate
 */

/**
 * @typedef {Object} ProjectContextValidationResult
 * @property {boolean} isValid
 * @property {ProjectContextValidationIssue[]} issues
 */

/**
 * @typedef {Object} ProjectContextValidationIssue
 * @property {string} code
 * @property {string} path
 * @property {string} message
 */
```

Le validator vérifie au minimum :

- la présence des neuf sections et des propriétés obligatoires ;
- les types, énumérations et règles de nullabilité ;
- les tableaux et identifiants uniques ;
- les références entre indicateurs et avertissements ;
- les invariants entre sections ;
- la cohérence des chemins et des statuts.

Il retourne un résultat structuré. Une violation du contrat ne provoque pas, à elle seule, une exception dans le validator. Celui-ci ne corrige jamais silencieusement les données.

## 8. Flux d'analyse

```text
ProjectAnalyzer.analyze(options)
          |
          v
Collecte des résultats des détecteurs
          |
          v
ProjectContextBuilder.build(snapshot)
          |
          v
ProjectContextValidator.validate(context)
          |
          +---- isValid = false
          |          |
          |          v
          |   Erreur de validation
          |
          +---- isValid = true
                     |
                     v
               ProjectContext
                     |
                     v
             Cas d'utilisation CLI
```

Un projet incompatible ou ambigu peut produire un `ProjectContext` valide. Le contexte représente fidèlement les observations et les évaluations ; le cas d'utilisation décide ensuite de la conduite à tenir.

## 9. Gestion des erreurs

Trois familles de situations sont distinguées.

### 9.1 Erreurs d'analyse

Elles correspondent à un échec technique empêchant l'analyse fiable, par exemple :
- racine inaccessible ;
- erreur de lecture d'un fichier indispensable ;
- échec technique d'un détecteur obligatoire ;
- accès filesystem indisponible.

Elles interrompent l'analyse lorsqu'un contexte fiable ne peut pas être produit.

### 9.2 Erreurs de validation du contexte

Elles indiquent que le contexte construit viole son contrat, par exemple :
- section obligatoire absente ;
- type ou énumération invalide ;
- identifiant dupliqué ;
- référence d'indicateur inexistante ;
- incohérence entre l'existence du manifeste et son statut.

Elles empêchent la transmission du contexte aux cas d'utilisation.

### 9.3 Situations métier détectées

Une incompatibilité, une ambiguïté, une dépendance incompatible ou un manifeste invalide ne sont pas automatiquement des erreurs techniques d'analyse. Ces situations sont représentées dans les sections `detection` et `compatibility`. Le contexte peut rester valide.

### 9.4 Codes d'erreur conceptuels

```js
/**
 * @typedef {
 *   'PROJECT_ANALYSIS_FAILED' |
 *   'PROJECT_CONTEXT_VALIDATION_FAILED'
 * } ProjectContextErrorCode
 */

/**
 * @typedef {Error & {
 *   code: ProjectContextErrorCode,
 *   cause?: Error
 * }} ProjectContextError
 */
```

`ProjectAnalyzer` propage les erreurs techniques avec leur cause d'origine. Lorsque la validation retourne `isValid === false`, l'orchestrateur signale `PROJECT_CONTEXT_VALIDATION_FAILED` en conservant les anomalies détaillées.

Le validator continue de retourner un résultat structuré et ne transforme pas les violations ordinaires en exceptions.

## 10. Stratégie de tests

Les tests utilisent Jest et des dépendances injectées afin de permettre l'emploi de mocks et de fakes.

### 10.1 Tests unitaires du builder

Couvrir notamment :
- projet vide ;
- projet Node.js avec Express ;
- projet TypeScript ;
- gestionnaire de paquets indéterminé ;
- lockfiles multiples et contradictoires ;
- manifeste absent, valide ou invalide ;
- plusieurs frameworks détectés ;
- conservation des indices contradictoires ;
- application correcte de `null`, `[]` et `unknown`.

### 10.2 Tests unitaires du validator

Couvrir notamment :
- contexte entièrement valide ;
- section ou propriété obligatoire absente ;
- type incorrect ;
- énumération invalide ;
- identifiants dupliqués ;
- référence d'indicateur inexistante ;
- chemin incohérent ;
- incohérence entre existence et statut du manifeste ;
- violation d'un invariant inter-sections.

### 10.3 Tests d'intégration de l'analyzer

Couvrir notamment :
- analyse réussie ;
- erreur de lecture filesystem ;
- échec technique d'un détecteur obligatoire ;
- erreur de construction ;
- contexte rejeté par le validator ;
- projet incompatible avec contexte valide ;
- absence de toute opération d'écriture pendant l'analyse.

Les tests unitaires ne doivent pas dépendre du filesystem réel. Les tests d'intégration peuvent utiliser des projets temporaires contrôlés.

## 11. Règles normatives complémentaires

### 11.1 Snapshot et orchestration

`ProjectAnalyzer.analyze({ rootPath, projectMode })` lance les sept détecteurs définis dans `project-context-detectors-spec-v1.0.md` avec `Promise.all`. Le résultat est associé à son domaine par sa position contractuelle, jamais par l'ordre d'achèvement. Toute erreur technique d'un détecteur obligatoire fait échouer l'analyse complète ; aucun contexte partiel n'est transmis. Le snapshot est un objet interne distinct du contexte final.

### 11.2 Horodatage et chemins

`detection.analyzedAt` est un timestamp UTC au format ISO 8601 avec suffixe `Z` (ex. `2026-12-18T10:15:30.000Z`). Tous les chemins du contexte sont normalisés ; `rootPath`, `packageJsonPath`, `runtimePath` et `manifestPath` sont absolus. Les chemins dans les tableaux de fichiers de configuration et preuves d'architecture sont relatifs à `rootPath`, avec séparateur `/`.

### 11.3 Architecture applicative

`project.applicationArchitecture` décrit uniquement les conventions observables : `layered`, `feature-based`, `mixed` ou `unknown`. Il ne décrit pas la structure de dépôt `single`/`monorepo`. Une classification n'est attribuée que si au moins deux indices structurels indépendants concordent (par exemple organisation des répertoires et regroupement des responsabilités). Sinon, `unknown`. `architectureEvidence` liste les chemins relatifs non sensibles utilisés. Cette classification est informative et ne rend pas à elle seule un projet incompatible.

### 11.4 Détection des versions

Les versions sont normalisées en SemVer lorsque cela est possible. Les plages déclarées restent des chaînes déclaratives. Une version absente, invalide ou impossible à déterminer donne `null` et un avertissement de détection ; elle n'est jamais convertie en version supposée. Les prereleases ne satisfont pas une exigence LTS stable, sauf si la matrice de compatibilité de référence les autorise explicitement (ce qui n'est pas le cas dans la v1.2).

### 11.5 Erreurs de validation

`ProjectContextValidator.validate(context)` retourne `{ isValid, issues }`. Chaque issue contient `code`, `path`, `message`. Le validator n'effectue aucune mutation et ne transforme pas les violations en corrections automatiques. `ProjectAnalyzer` lève `PROJECT_CONTEXT_VALIDATION_FAILED` si `isValid` vaut `false`, en conservant la liste des issues dans les détails d'erreur.

### 11.6 Périmètre filesystem

L'analyse du projet est limitée à la racine fournie et aux fichiers directement pertinents. Les répertoires suivants sont exclus du calcul de vacuité et des scans de code : `.git`, `node_modules`, `.next`, `dist`, `build`, `coverage`, `.turbo`, `.cache`, `vendor` et les répertoires temporaires système. Les fichiers `.env*` sont exclus des scans de contenu ; seuls les noms de variables explicitement autorisés peuvent être considérés, sans lecture ni conservation de leurs valeurs. Les symlinks ne sont pas suivis hors de la racine.

`isEmpty` vaut `true` si, après exclusions, aucun fichier ni répertoire utilisateur significatif n'est présent. Un `package.json` seul est significatif et rend `isEmpty` faux.

### 11.7 Workspace et lockfiles

La détection des lockfiles s'effectue à la racine du projet uniquement en v1.0. La résolution des lockfiles propres à chaque workspace est hors périmètre. `npm-shrinkwrap.json` est primaire devant `package-lock.json` lorsque les deux coexistent ; les deux sont conservés dans `lockfiles` et un avertissement de redondance est émis. Plusieurs gestionnaires différents produisent `multipleLockfiles: true`, `isConsistent: false` et une détection `ambiguous`, sans choisir arbitrairement un gestionnaire primaire.

### 11.8 Frameworks multiples

`detectedFrameworks` contient chaque framework reconnu, trié par nom normalisé. Les champs top-level `primary`, `version` et `declaredVersion` ne décrivent que le framework sélectionné comme primaire. Si aucun primaire fiable n'est établi, les trois champs valent `null`. Un framework est primaire selon la hiérarchie usage confirmé, configuration/code, indices structurels, dépendance installée ; déclaration seule insuffisante. Une égalité non résolue donne `primary: null`.

### 11.9 Fournisseur de base de données

La hiérarchie de preuve est : configuration ORM/schema active, configuration de connexion non sensible, fichier de configuration dédié, dépendance installée, déclaration package. Le fournisseur `provider` est renseigné uniquement si un indice d'utilisation effective existe. `declaredProvider` reflète la déclaration. Une variable d'environnement peut contribuer via son nom (ex. `DATABASE_URL`) et une analyse locale de son format si celle-ci ne nécessite pas d'enregistrer sa valeur ; la valeur, même masquée, n'est jamais placée dans le contexte ou les logs. Aucune connexion réseau ou base n'est effectuée.

### 11.10 Manifeste AuthBlueprint

| manifestExists | manifestStatus | isInitialized | Interprétation |
|---|---|---|---|
| false | missing | false | Non initialisé |
| true | valid | true | Initialisé |
| true | invalid | false | Présence détectée, initialisation non reconnue |
| true | unknown | false | Lecture/statut indéterminé, initialisation non reconnue |

Toute autre combinaison est invalide. `manifestPath` est null si absent, sinon absolu. `installedFeatures` est toujours `[]` si aucun manifeste valide ne permet de les lire. Les fonctionnalités sont projetées sous la forme minimale `{ id, version }` ; les métadonnées détaillées restent dans le manifeste et ne sont pas dupliquées dans ProjectContext.

### 11.11 Catalogues

Les catégories racines et sources sont celles définies dans `project-context-detectors-spec-v1.0.md`. Les codes sont en `UPPER_SNAKE_CASE`, stables et uniques par domaine. Les codes de détection et de compatibilité sont distincts ; une incompatibilité produit une `compatibility.issue` ou `compatibility.warning`, pas un avertissement de qualité de détection.

## 12. Historique des décisions

Les décisions suivantes ont été validées pendant le cadrage :

- Les neuf sections de `ProjectContext` et leurs contrats structurels.
- Les conventions communes de nullabilité.
- Les invariants de cohérence et la traçabilité des indices.
- La distinction sémantique entre `detection.status` et `compatibility.status`.
- La séparation entre `ProjectAnalyzer`, `ProjectContextBuilder` et `ProjectContextValidator`.
- Les contrats généraux d'entrée et de sortie de ces trois composants.
- La séparation des résultats bruts de détection et du contexte normalisé.
- La validation sans mutation du contexte.
- La distinction entre erreur technique, violation du contrat et situation métier.
- La stratégie de tests unitaires et d'intégration avec Jest.

---

## Références normatives

- `cli-architecture-decisions-v1.0.md` — décisions architecturales et responsabilités des couches.
- `cli-specification-v1.0.md` — contrat fonctionnel et exigences de sécurité.
- `project-context-detectors-spec-v1.0.md` — observations et contrats des détecteurs.

**Fin de la spécification ProjectContext v1.0 — document final de référence pour l’implémentation.**
