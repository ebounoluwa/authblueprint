# AuthBlueprint CLI — Spécification technique des détecteurs de ProjectContext

**Version :** 1.0  
**Statut :** FINAL — contrats normatifs des détecteurs  
**Périmètre :** analyse centralisée d'un projet, collecte des observations par sept détecteurs spécialisés et construction du `ProjectContext`

---

## 1. Objectif

Cette spécification définit les contrats normatifs des détecteurs spécialisés utilisés par `ProjectAnalyzer`, la structure du snapshot intermédiaire, les règles de construction des indicateurs et avertissements, ainsi que les règles d'orchestration nécessaires à la production d'un `ProjectContext` valide.

Le dispositif fournit aux cas d'utilisation AuthBlueprint une représentation normalisée et traçable de l'état du projet. L'analyse est strictement en lecture seule : elle ne modifie aucun fichier, n'installe aucune dépendance et ne se connecte à aucune base de données.

Cette version complète le contrat général de `ProjectContext` défini dans `project-context-spec-v1.0.md`. Elle est normative pour les sept détecteurs et leur orchestration.

## 2. Références et hiérarchie

Les références de cadrage sont :

- `project-context-spec-v1.0.md` : contrat des neuf sections de `ProjectContext`, nullabilité, invariants et responsabilités de l'analyzer, du builder et du validator.
- `cli-architecture-decisions-v1.0.md` : architecture en couches, ports, analyse centralisée, stratégie de détection et séparation planification/exécution.
- `cli-specification-v1.0.md` : comportement fonctionnel de la CLI, notamment détection, clarification, protection des fichiers et diagnostic.
- Documentation AuthBlueprint v1.2, `compatibility.md` : matrice officielle de compatibilité MVP.

En cas de divergence, la matrice de compatibilité AuthBlueprint v1.2 prévaut pour les versions supportées ; le contrat ProjectContext v1.0 prévaut pour la forme du contexte ; le présent document prévaut pour les observations des détecteurs.

## 3. Périmètre

### 3.1 Inclus

- Les sept détecteurs spécialisés et leurs contrats d'entrée/sortie.
- Le mode de projet transmis à l'analyse.
- L'enveloppe commune des résultats de détection.
- Les identifiants locaux et globaux des indicateurs.
- Le snapshot intermédiaire `ProjectAnalysisSnapshot`.
- L'orchestration parallèle et l'agrégation déterministe.
- Les règles propres à chaque domaine de détection.
- Les catalogues de catégories et de sources initialement retenus.
- Le catalogue normatif des avertissements de détection et leur distinction des incompatibilités produit.
- La stratégie de tests des détecteurs et de l'orchestration.

### 3.2 Exclus

- La résolution complète des monorepos et workspaces.
- L'analyse approfondie de tous les gestionnaires ou outils de build possibles.
- La connexion à une base de données ou la validation de credentials.
- L'installation, la mise à jour ou la migration de Node.js, npm ou des dépendances.
- La génération et la modification de fichiers.
- Le calcul du `ChangePlan` et l'exécution des changements.
- Le schéma détaillé du manifeste AuthBlueprint au-delà des champs nécessaires à sa détection.
- La taxonomie définitive de tous les codes d'avertissement et d'incompatibilité.

## 4. Principes communs

1. **Lecture seule :** aucun détecteur ne crée, modifie ou supprime de fichier.
2. **Responsabilité spécialisée :** chaque détecteur collecte les observations de son domaine ; il ne construit pas le `ProjectContext` complet.
3. **Pas de conclusion inventée :** une information indéterminée est représentée explicitement (`null`, `unknown` ou tableau vide selon le contrat).
4. **Conservation des contradictions :** des indices contradictoires ne sont ni supprimés ni arbitrés silencieusement.
5. **Séparation observation/compatibilité :** les détecteurs observent l'environnement ; l'évaluation globale de compatibilité est construite en aval.
6. **Traçabilité :** chaque avertissement peut référencer les indicateurs qui le motivent.
7. **Déterminisme :** l'ordre d'achèvement asynchrone des détecteurs ne doit pas changer l'ordre logique des résultats construits.
8. **Aucune fuite de secrets :** les valeurs sensibles provenant de variables d'environnement ou de fichiers de configuration ne sont jamais exposées dans les observations, indicateurs, avertissements ou logs.
9. **Aucune mutation du contexte :** le builder construit un nouvel objet ; le validator contrôle sans corriger les données.

## 5. Mode de projet transmis à l'analyse

Le mode de projet est fourni par la couche applicative. Il ne doit pas être inféré uniquement à partir de la présence ou de l'absence du manifeste AuthBlueprint.

```js
/**
 * @typedef {'new' | 'existing' | 'unknown'} ProjectMode
 */

/**
 * @typedef {Object} ProjectAnalysisOptions
 * @property {string} rootPath Chemin absolu du projet à analyser.
 * @property {ProjectMode} projectMode Mode d'opération choisi par la couche applicative.
 */
```

Sémantique :

- `new` : le projet est destiné à recevoir une nouvelle installation AuthBlueprint.
- `existing` : AuthBlueprint intervient dans une application déjà constituée.
- `unknown` : le mode n'est pas établi au moment de l'analyse.

Le `projectMode` est transmis aux détecteurs dont l'interprétation de la compatibilité dépend du contexte, notamment `FrameworkDetector` et `DatabaseDetector`. Il représente le mode d'opération choisi, pas une conclusion calculée par un détecteur.

## 6. Enveloppe commune des résultats

Chaque détecteur retourne un résultat comprenant :

- `observations` : données typées propres au domaine du détecteur ;
- `indicators` : indices bruts qui justifient les observations ;
- `warnings` : avertissements locaux portant sur la qualité, l'incertitude ou les contradictions des observations.

Les détecteurs ne génèrent pas les identifiants globaux définitifs du `ProjectContext`.

### 6.1 Indicateur brut

```js
/**
 * @typedef {Object} RawDetectionIndicator
 * @property {string} localId Identifiant non vide, unique dans le détecteur émetteur.
 * @property {string} category Catégorie racine de l'indicateur.
 * @property {string} source Source normalisée de l'observation.
 * @property {string} value Valeur descriptive non sensible de l'indice.
 * @property {'high' | 'medium' | 'low'} confidence Niveau de confiance.
 */
```

`localId` permet à un avertissement du même détecteur de désigner précisément un indicateur avant l'attribution des identifiants globaux.

### 6.2 Avertissement brut

```js
/**
 * @typedef {Object} RawDetectionWarning
 * @property {string} code Code d'avertissement candidat.
 * @property {string} message Message descriptif.
 * @property {string[]} relatedIndicatorLocalIds Identifiants locaux des indicateurs concernés.
 */
```

Chaque référence de `relatedIndicatorLocalIds` doit désigner un `localId` présent dans le résultat du même détecteur. Une référence locale inexistante constitue une erreur de construction : elle ne doit être ni supprimée silencieusement ni transformée en référence globale incorrecte.

### 6.3 Résultat générique

```js
/**
 * @template TObservations
 * @typedef {Object} DetectorResult
 * @property {TObservations} observations
 * @property {RawDetectionIndicator[]} indicators
 * @property {RawDetectionWarning[]} warnings
 */
```

Les types d'observations sont propres à chaque détecteur et définis dans les sections suivantes.

## 7. Identifiants et agrégation des indicateurs

Le cycle de vie des identifiants est le suivant :

1. Chaque détecteur attribue un `localId` à chacun de ses indicateurs.
2. Les `localId` sont uniques au sein du résultat du détecteur concerné.
3. Les avertissements bruts référencent uniquement ces identifiants locaux.
4. Le `ProjectContextBuilder` attribue un identifiant global unique à chaque indicateur destiné à `detection.indicators`.
5. Le builder construit une correspondance entre chaque couple détecteur/`localId` et son identifiant global.
6. Le builder convertit `relatedIndicatorLocalIds` en `relatedIndicators` dans le `DetectionWarning` final.
7. Toute référence locale non résolue provoque une erreur de construction.

L'identifiant global doit être non vide et unique dans l'ensemble du `ProjectContext`. Sa forme exacte reste un détail d'implémentation tant que ces propriétés sont garanties.

```js
/**
 * @typedef {Object} DetectionIndicator
 * @property {string} id Identifiant global non vide et unique dans l'analyse.
 * @property {string} category
 * @property {string} source
 * @property {string} value
 * @property {'high' | 'medium' | 'low'} confidence
 */

/**
 * @typedef {Object} DetectionWarning
 * @property {string} code
 * @property {string} message
 * @property {string[]} relatedIndicators Identifiants globaux existants.
 */
```

## 8. Contrats des détecteurs spécialisés

Les sept détecteurs sont :

1. `ProjectDetector`
2. `RuntimeDetector`
3. `LanguageDetector`
4. `PackageManagerDetector`
5. `FrameworkDetector`
6. `DatabaseDetector`
7. `AuthBlueprintDetector`

Aucun détecteur structurel supplémentaire n'est prévu : les observations structurelles sont intégrées à `ProjectDetector`. Aucun détecteur générique de dépendances n'est retenu à ce stade ; les dépendances pertinentes sont inspectées par les détecteurs métier concernés.

### 8.1 ProjectDetector

**Entrée :**

```js
/** @typedef {{ rootPath: string }} ProjectDetectorInput */
```

**Observations :**

```js
/**
 * @typedef {'single' | 'monorepo' | 'unknown'} ProjectStructure
 * @typedef {Object} ProjectObservations
 * @property {string} rootPath Chemin absolu normalisé.
 * @property {'layered' | 'feature-based' | 'mixed' | 'unknown'} applicationArchitecture
 * @property {string[]} architectureEvidence Chemins relatifs non sensibles.
 * @property {string | null} name Nom lu depuis un package.json valide, sinon null.
 * @property {ProjectStructure} structure
 * @property {boolean} isEmpty Résultat de l'analyse du répertoire.
 * @property {string | null} packageJsonPath Chemin absolu, sinon null.
 */
```

**Règles :**

- `rootPath` doit être absolu et normalisé.
- `name` est extrait d'un `package.json` valide ; l'absence de fichier donne `null` et n'est pas, à elle seule, une erreur.
- Un `package.json` invalide produit un avertissement ; il ne doit pas être traité comme un manifeste valide.
- `structure` repose sur des indices structurels suffisamment probants. La présence de plusieurs dossiers ou fichiers ne suffit pas à conclure `monorepo`.
- `isEmpty` résulte de l'analyse du contenu du répertoire, pas uniquement de l'absence de `package.json`.
- Le détecteur ne modifie pas le projet.
- Une racine invalide, inaccessible ou techniquement illisible peut entraîner une erreur d'analyse.

**Tests minimaux :** répertoire vide, projet non-Node, projet Node, `package.json` absent, `package.json` invalide, structure `single`, structure `monorepo`, structure indéterminée, racine invalide/inaccessible, absence d'écriture.

Les exclusions, règles de classification de l’architecture applicative et règles de vacuité sont normées au §15.1.

### 8.2 RuntimeDetector

**Entrée :** `{ rootPath: string }`.

**Observations :**

```js
/**
 * @typedef {Object} RuntimeObservations
 * @property {string | null} nodeVersion Version réellement exécutée.
 * @property {string | null} nodeVersionRequirement Valeur engines.node déclarée par le projet.
 * @property {boolean | null} isNodeCompatible Compatibilité du runtime réel avec les exigences Node.js AuthBlueprint applicables.
 * @property {string | null} npmVersion Version npm réellement détectée.
 * @property {string | null} runtimePath Chemin absolu du runtime, si déterminable.
 */
```

**Sémantique validée de `isNodeCompatible` :**

- `true` : la version réelle de Node.js satisfait les exigences Node.js AuthBlueprint applicables au `projectMode`.
- `false` : la version réelle ne satisfait pas ces exigences.
- `null` : la version réelle ou les informations nécessaires ne permettent pas de conclure.

`nodeVersionRequirement` représente séparément la déclaration `engines.node` du projet. Cette déclaration ne détermine pas, à elle seule, la compatibilité du runtime avec AuthBlueprint.

**Règles :**

- `nodeVersion` et `npmVersion` décrivent les versions réellement exécutées/détectées, pas les versions déclarées dans les fichiers du projet.
- L'absence de `engines.node` ne signifie pas une incompatibilité.
- Le détecteur ne tente aucune installation ou mise à jour de Node.js/npm.
- La comparaison de versions doit respecter SemVer et les plages de versions, en tenant compte des prereleases.
- Une exigence `engines.node` invalide ou une version réelle non interprétable ne doit pas être transformée en conclusion arbitraire.
- La valeur `isNodeCompatible` ne doit pas être confondue avec la conformité du projet à sa propre déclaration `engines.node`.

**Matrice AuthBlueprint v1.2 :** Node.js 22 LTS minimum pour les nouveaux projets et les projets existants. Une version antérieure à 22 n'est pas officiellement supportée.

**Règles finales :** les prereleases Node.js et les versions invalides sont traitées conformément au §15.7 : une prerelease n'est pas considérée comme une version stable supportée ; une chaîne SemVer invalide ou non interprétable produit `null` et un warning de détection.

### 8.3 LanguageDetector

**Entrée :** `{ rootPath: string }`.

**Observations :**

```js
/**
 * @typedef {'javascript' | 'typescript' | 'unknown'} PrimaryLanguage
 * @typedef {'commonjs' | 'esm' | 'mixed' | 'unknown'} ModuleSystem
 * @typedef {Object} LanguageObservations
 * @property {PrimaryLanguage} primary
 * @property {ModuleSystem} moduleSystem
 * @property {string[]} sourceExtensions
 * @property {string[]} configFiles Chemins relatifs à rootPath.
 * @property {boolean | null} isConsistent
 */
```

**Règles :**

- JavaScript est identifié notamment par `.js`, `.cjs`, `.mjs`.
- TypeScript est identifié notamment par `.ts`, `.cts`, `.mts`, `.tsx`.
- Un projet contenant les deux familles peut être identifié comme mixte au niveau des extensions ; `primary` demeure `javascript`, `typescript` ou `unknown` selon la prépondérance des sources fiables.
- Aucun fichier source pertinent implique `primary: 'unknown'`.
- La seule présence d'un `tsconfig` ne prouve pas que le projet utilise TypeScript.
- `moduleSystem` est évalué à partir de `package.json`, des extensions, des configurations et du code observé ; les contradictions sont conservées.
- `isConsistent` vaut `true` si les indices sont cohérents, `false` si une incohérence est établie, `null` si les informations sont insuffisantes.
- Le détecteur ne convertit pas le projet d'un langage ou système de modules à un autre.

Le périmètre exact du scan, la profondeur et les exclusions sont normés au §15.2.

### 8.4 PackageManagerDetector

**Entrée :** `{ rootPath: string }`.

**Observations :**

```js
/**
 * @typedef {'npm' | 'pnpm' | 'yarn' | 'unknown'} PackageManagerName
 * @typedef {Object} LockfileInfo
 * @property {string} name Nom du fichier.
 * @property {string} path Chemin relatif à rootPath.
 * @property {PackageManagerName} packageManager
 * @property {boolean} isPrimary
 * @typedef {Object} PackageManagerObservations
 * @property {PackageManagerName} name
 * @property {string | null} version Version réellement détectée.
 * @property {LockfileInfo[]} lockfiles
 * @property {boolean} multipleLockfiles
 * @property {boolean | null} isConsistent
 */
```

**Règles :**

- La première version inspecte les lockfiles à la racine du projet uniquement ; les lockfiles des workspaces sont hors périmètre.
- Fichiers reconnus : `package-lock.json`, `npm-shrinkwrap.json`, `pnpm-lock.yaml`, `yarn.lock`.
- Plusieurs lockfiles sont conservés dans les observations ; le détecteur ne supprime pas les indices contradictoires.
- `multipleLockfiles` doit être égal à `lockfiles.length > 1`.
- Au plus un lockfile peut avoir `isPrimary === true`.
- Le gestionnaire n'est `npm`, `pnpm` ou `yarn` que si les indices permettent une identification fiable ; sinon `unknown`.
- La version doit être réellement détectée ; à défaut, `null`.
- `isConsistent` vaut `null` si les informations ne suffisent pas à évaluer la cohérence.
- Le détecteur ne convertit pas le gestionnaire d'un projet existant.

**Priorité :** aucun choix arbitraire ne doit être effectué entre plusieurs gestionnaires concurrents sans indice de priorité fiable. `npm-shrinkwrap.json` et `package-lock.json` correspondent tous deux à npm ; leur coexistence ne doit pas être assimilée automatiquement à deux gestionnaires différents.

**Règles finales :** pour npm, `npm-shrinkwrap.json` est primaire devant `package-lock.json` conformément au §15.3. Les deux sont conservés et un warning `PACKAGE_MANAGER_REDUNDANT_LOCKFILES` est émis. Un lockfile pnpm ou Yarn avec un lockfile npm constitue un conflit de gestionnaires.

### 8.5 FrameworkDetector

**Entrée :** `{ rootPath: string, projectMode: ProjectMode }`.

**Observations :**

```js
/**
 * @typedef {Object} FrameworkInfo
 * @property {string} name
 * @property {string | null} version Version détectée.
 * @property {string | null} declaredVersion Version déclarée.
 * @property {string[]} detectionSources
 * @typedef {Object} FrameworkObservations
 * @property {string | null} primary
 * @property {string | null} version
 * @property {string | null} declaredVersion
 * @property {FrameworkInfo[]} detectedFrameworks
 * @property {boolean | null} isSupported
 */
```

**Règles :**

- Tous les frameworks identifiés sont conservés dans `detectedFrameworks`.
- Une dépendance déclarée dans `package.json` ne prouve pas, à elle seule, que le framework est effectivement utilisé.
- Les sources peuvent inclure `package.json`, les packages installés, les configurations de framework et le code source.
- `version` représente une version détectée ; `declaredVersion` représente une version déclarée. Elles ne doivent pas être confondues.
- Une version non déterminable vaut `null`.
- La coexistence de plusieurs frameworks est autorisée et doit être représentée.
- Si aucun framework n'est identifié, `primary` vaut `null` et `detectedFrameworks` vaut `[]`.
- `primary`, lorsqu'il est renseigné, doit correspondre à un élément de `detectedFrameworks`.

**Règle validée de sélection de `primary` :**

1. Priorité à un framework dont l'utilisation effective est confirmée par une configuration réellement utilisée ou une intégration dans le code.
2. À défaut, priorité aux indices structurels et au code source.
3. À défaut, une dépendance installée peut contribuer à l'identification.
4. Une simple déclaration dans `package.json` ne suffit pas à confirmer l'utilisation.
5. Si plusieurs frameworks restent à égalité ou si les indices se contredisent sans permettre une décision fiable, `primary` vaut `null`.

Cette règle ne supprime aucun élément de `detectedFrameworks`.

**Compatibilité :** la prise en charge dépend du `projectMode` et de la matrice AuthBlueprint v1.2. Express 5.x est la cible des nouveaux projets ; Express 4.x et 5.x sont pris en charge pour les projets existants. Les autres versions Express ne sont pas officiellement supportées dans le MVP.

**Avertissements normatifs :**

- `FRAMEWORK_VERSION_UNDETERMINED`
- `FRAMEWORK_VERSION_CONFLICT`
- `MULTIPLE_FRAMEWORKS_DETECTED`
- `FRAMEWORK_USAGE_UNCONFIRMED`

Ces codes constituent le catalogue normatif v1.0 du domaine concerné.

**Règles finales :** conformément au §15.4, les champs top-level `primary`, `version` et `declaredVersion` se rapportent exclusivement au framework primaire. Sans primaire fiable, les trois champs sont `null`. Tous les frameworks identifiés restent dans `detectedFrameworks`.

### 8.6 DatabaseDetector

**Entrée :** `{ rootPath: string, projectMode: ProjectMode }`.

**Observations :**

```js
/**
 * @typedef {Object} DatabaseObservations
 * @property {string | null} provider Fournisseur détecté.
 * @property {string | null} declaredProvider Fournisseur déclaré.
 * @property {string | null} orm ORM détecté.
 * @property {string | null} ormVersion Version détectée.
 * @property {string | null} declaredOrmVersion Version déclarée.
 * @property {boolean | null} isSupported Compatibilité selon projectMode et la matrice AuthBlueprint.
 * @property {string[]} detectionSources
 */
```

**Règles :**

- `provider` représente le fournisseur détecté ; `declaredProvider` représente le fournisseur déclaré. Les deux ne sont pas interchangeables.
- Les versions réelles/détectées et déclarées restent séparées.
- Une dépendance seule ne prouve pas que l'ORM ou le fournisseur est effectivement utilisé.
- Les sources peuvent inclure `package.json`, packages installés, schéma Prisma, configuration d'environnement et fichiers de configuration de base de données.
- Les valeurs sensibles d'environnement ne doivent jamais être exposées. Seule l'information non sensible nécessaire à l'identification peut être conservée.
- Aucune connexion à la base de données n'est effectuée.
- Les contradictions entre fournisseur déclaré et détecté sont conservées et signalées.
- PostgreSQL est le seul fournisseur officiellement supporté dans le MVP ; une autre base peut être détectée, mais `isSupported` doit refléter l'absence de support.
- Prisma 7.x est la cible des nouveaux projets ; Prisma 6.x et 7.x sont pris en charge pour les projets existants.
- Les versions Prisma autres que 6.x et 7.x ne sont pas officiellement supportées dans le MVP.

**Avertissements normatifs :**

- `DATABASE_PROVIDER_UNDETERMINED`
- `DATABASE_PROVIDER_CONFLICT`
- `DATABASE_ORM_VERSION_CONFLICT`
- `DATABASE_PROVIDER_UNSUPPORTED`
- `DATABASE_ORM_UNSUPPORTED`

Ces codes constituent le catalogue normatif v1.0 du domaine concerné. Les incompatibilités officielles doivent être projetées dans `compatibility.issues` ou `compatibility.warnings` par la construction aval, et non confondues automatiquement avec des avertissements de qualité de détection.

**Règles finales :** conformément au §15.5, la hiérarchie des preuves est : configuration ORM/schema active, configuration de connexion non sensible, fichier de configuration DB dédié, package installé, déclaration package. Les noms de variables d'environnement peuvent être inspectés, jamais leurs valeurs.

### 8.7 AuthBlueprintDetector

**Entrée :** `{ rootPath: string }`.

**Observations :**

```js
/**
 * @typedef {'valid' | 'invalid' | 'missing' | 'unknown'} ManifestStatus
 * @typedef {Object} InstalledFeatureInfo
 * @property {string} id
 * @property {string} version
 * @typedef {Object} AuthBlueprintObservations
 * @property {boolean} isInitialized
 * @property {string | null} manifestPath
 * @property {boolean} manifestExists
 * @property {string | null} schemaVersion
 * @property {string | null} authblueprintVersion
 * @property {InstalledFeatureInfo[]} installedFeatures
 * @property {ManifestStatus} manifestStatus
 */
```

**Règles :**

- Le manifeste AuthBlueprint est la référence principale pour reconnaître une initialisation.
- La seule présence de fichiers générés ou de fichiers d'authentification ne suffit pas à conclure `isInitialized: true`.
- `manifestExists` reflète l'existence réelle du manifeste.
- Si le manifeste est absent : `manifestExists` vaut `false`, `manifestPath` vaut `null` et `manifestStatus` vaut `missing`.
- Si le manifeste existe : `manifestPath` est renseigné et `manifestStatus` ne vaut pas `missing`.
- `invalid` signifie que le contenu du manifeste a pu être lu mais ne respecte pas le format/contrat attendu ou présente une incohérence structurelle détectable.
- `unknown` signifie que l'analyse ne peut pas déterminer le statut de manière fiable, notamment en cas d'impossibilité technique d'accès ou de lecture ; une impossibilité de lecture ne doit pas être assimilée automatiquement à un contenu invalide.
- Les versions absentes ou non déterminables valent `null`.
- Les incohérences entre manifeste et fichiers générés sont signalées sans réparation.
- `InstalledFeatureInfo` reste limité aux propriétés `id` et `version` dans cette version. Aucun champ supplémentaire n'est ajouté sans évolution explicite du contrat.
- Le détecteur est strictement en lecture seule.

**Avertissements normatifs :**

- `AUTHBLUEPRINT_MANIFEST_INVALID`
- `AUTHBLUEPRINT_MANIFEST_VERSION_UNKNOWN`
- `AUTHBLUEPRINT_MANIFEST_INCONSISTENT`
- `AUTHBLUEPRINT_FEATURE_FILES_MISSING`
- `AUTHBLUEPRINT_FEATURE_PATH_INVALID`

**Règles finales :** conformément au §15.6, la table de vérité normative est établie : `manifestExists: false` → `manifestStatus: missing` et `isInitialized: false` ; `manifestExists: true` et `manifestStatus: valid` → `isInitialized: true` ; `manifestExists: true` et `manifestStatus: invalid` ou `unknown` → `isInitialized: false`. Les features sont projetées en `{ id, version }` uniquement.

## 9. Snapshot intermédiaire

Le snapshot est une structure interne distincte de `ProjectContext`. Il contient les observations brutes des détecteurs avant normalisation et agrégation.

```js
/**
 * @typedef {Object} ProjectAnalysisSnapshot
 * @property {ProjectObservations} project
 * @property {RuntimeObservations} runtime
 * @property {LanguageObservations} language
 * @property {PackageManagerObservations} packageManager
 * @property {FrameworkObservations} framework
 * @property {DatabaseObservations} database
 * @property {AuthBlueprintObservations} authblueprint
 * @property {RawDetectionIndicator[]} indicators
 * @property {RawDetectionWarning[]} warnings
 */
```

Le snapshot ne contient pas de section `compatibility`. L'évaluation de compatibilité globale est produite par le `ProjectContextBuilder` à partir des observations et des exigences AuthBlueprint applicables.

Les indicateurs et avertissements agrégés doivent conserver leur provenance logique de détecteur pendant la construction afin de résoudre les références locales.

## 10. Orchestration par ProjectAnalyzer

### 10.1 Responsabilité

`ProjectAnalyzer` orchestre les sept détecteurs, assemble le snapshot, appelle le builder puis le validator.

```js
/**
 * @typedef {Object} ProjectAnalyzer
 * @property {(options: ProjectAnalysisOptions) => Promise<ProjectContext>} analyze
 */
```

### 10.2 Exécution

- Les sept détecteurs sont lancés en parallèle avec `Promise.all()`.
- Les résultats attendus sont collectés avant la construction du snapshot.
- L'analyzer attend la fin de tous les détecteurs avant de transmettre les observations au builder.
- Une erreur technique provenant d'un détecteur obligatoire entraîne l'échec global de l'analyse ; aucun `ProjectContext` partiel n'est transmis.
- Les résultats sont associés à leur domaine de façon explicite et déterministe, indépendamment de l'ordre de résolution des promesses.
- L'ordre logique des sections et des résultats ne doit pas dépendre de la vitesse relative des détecteurs.

### 10.3 Flux

```text
ProjectAnalyzer.analyze({ rootPath, projectMode })
                 |
                 +--> ProjectDetector
                 +--> RuntimeDetector
                 +--> LanguageDetector
                 +--> PackageManagerDetector
                 +--> FrameworkDetector
                 +--> DatabaseDetector
                 +--> AuthBlueprintDetector
                          |
                          v
             Collecte de tous les résultats
                          |
                          v
             ProjectAnalysisSnapshot
                          |
                          v
             ProjectContextBuilder.build()
                          |
                          v
             ProjectContextValidator.validate()
                          |
               +----------+----------+
               |                     |
           invalide                valide
               |                     |
       erreur validation       ProjectContext
```

## 11. Responsabilités aval

### 11.1 ProjectContextBuilder

Le builder :

- assemble les neuf sections du contexte ;
- normalise les valeurs et les chemins ;
- applique les conventions de nullabilité ;
- conserve les observations contradictoires ;
- attribue les identifiants globaux aux indicateurs ;
- résout les références locales des avertissements vers les identifiants globaux ;
- échoue explicitement lorsqu'une référence locale est inexistante ;
- construit `detection.status`, `compatibility.status`, `compatibility.issues` et `compatibility.warnings` selon leurs sémantiques respectives.

Le builder ne doit pas inventer de valeur ni supprimer une contradiction pour produire artificiellement un résultat compatible.

### 11.2 ProjectContextValidator

Le validator contrôle sans mutation :

- la présence des neuf sections et propriétés obligatoires ;
- les types, énumérations et nullabilités ;
- les tableaux et identifiants globaux uniques ;
- les références de `detection.warnings[].relatedIndicators` ;
- les invariants entre sections ;
- la cohérence des chemins et des statuts du manifeste ;
- les contraintes `multipleLockfiles` et `isPrimary` ;
- la cohérence entre `framework.primary` et `framework.detectedFrameworks`.

Le validator retourne un résultat structuré et ne corrige jamais silencieusement les données.

### 11.3 Distinction des avertissements et de la compatibilité

Les avertissements de détection décrivent la qualité, la fiabilité ou la cohérence des observations : valeur indéterminée, conflit de sources, utilisation non confirmée, manifeste illisible, etc.

Les incompatibilités avec les exigences AuthBlueprint sont représentées dans `compatibility.issues` ou `compatibility.warnings` selon leur criticité. Un code candidat contenant `UNSUPPORTED` ne doit donc pas être classé automatiquement comme `detection.warning` si le problème est une incompatibilité produit établie.

Une issue `blocking` implique `compatibility.status === 'incompatible'`. Une issue `non-blocking` ne rend pas automatiquement le statut incompatible. Les avertissements de compatibilité ne modifient pas à eux seuls le statut.

## 12. Catalogues

### 12.1 Catégories racines validées

Les sept catégories racines sont :

- `project`
- `runtime`
- `language`
- `package-manager`
- `framework`
- `database`
- `authblueprint`

Aucune sous-catégorie supplémentaire n'est autorisée dans cette version.

### 12.2 Sources initiales validées

| Catégorie | Sources |
|---|---|
| `project` | `filesystem`, `package-json` |
| `runtime` | `process-runtime`, `package-json`, `runtime-path` |
| `language` | `filesystem`, `package-json`, `typescript-config`, `source-file` |
| `package-manager` | `lockfile`, `package-json`, `package-manager-runtime` |
| `framework` | `package-json`, `installed-package`, `framework-config`, `source-file` |
| `database` | `package-json`, `installed-package`, `prisma-schema`, `environment-config`, `database-config` |
| `authblueprint` | `manifest-file`, `manifest-validation`, `manifest` |

### 12.3 Codes d'avertissement

La convention des codes est validée : `UPPER_SNAKE_CASE`, identifiant stable, unique et porteur d'une seule signification. Les catalogues doivent être centralisés par domaine.

Les codes individuels listés dans les contrats des détecteurs sont normatifs pour la v1.0. Les codes de compatibilité sont émis dans `compatibility.issues` ou `compatibility.warnings`, jamais comme simples avertissements de détection.

## 13. Matrice de compatibilité AuthBlueprint v1.2

La matrice suivante est reprise de la documentation AuthBlueprint v1.2 et utilisée pour l'évaluation de compatibilité en fonction de `projectMode`.

| Composant | Nouveau projet (`new`) | Projet existant (`existing`) |
|---|---|---|
| Node.js | 22 LTS minimum | 22 LTS minimum pour support officiel |
| Express | 5.x | 4.x et 5.x |
| Prisma | 7.x | 6.x et 7.x |
| PostgreSQL | 15+ | 15+ |

Règles associées :

- PostgreSQL 15+ est le seul moteur officiellement supporté dans le MVP.
- Les versions Express autres que 4.x et 5.x ne sont pas dans la matrice MVP.
- Les versions Prisma autres que 6.x et 7.x ne sont pas dans la matrice MVP.
- Une version non prise en charge doit produire un avertissement explicite ou un refus contrôlé selon le niveau d'incompatibilité.
- Aucune migration majeure implicite ne doit être tentée.
- `unknown` comme `projectMode` ne choisit jamais arbitrairement une colonne : Node.js et PostgreSQL sont évalués car leurs exigences sont identiques dans les deux modes ; Express et Prisma restent indéterminés (`isSupported: null`) jusqu’à clarification, avec `PROJECT_MODE_REQUIRED` et un statut global `ambiguous`.

La version exacte des gestionnaires de paquets est détectée à l’exécution ; aucune version minimale distincte n’est ajoutée au contrat AuthBlueprint v1.2.

## 14. Stratégie de tests

Les tests sont écrits avec Jest et utilisent des dépendances injectées, mocks et fakes. Les tests unitaires des détecteurs ne doivent pas dépendre du filesystem réel ; les tests d'intégration peuvent utiliser des projets temporaires contrôlés.

### 14.1 Tests communs

- entrée invalide et racine inaccessible ;
- absence d'écriture pendant toute l'analyse ;
- tableaux vides plutôt que `null` ;
- distinction entre absence, valeur inconnue et contradiction ;
- génération de `localId` uniques dans chaque détecteur ;
- avertissement référençant des indicateurs existants ;
- référence locale inexistante provoquant une erreur de construction ;
- attribution d'identifiants globaux uniques ;
- résolution correcte des références locales ;
- stabilité de l'agrégation malgré un ordre d'achèvement différent des détecteurs.

### 14.2 ProjectDetector

- projet vide ;
- projet non-Node ;
- projet Node ;
- `package.json` absent ou invalide ;
- structure single, monorepo ou unknown ;
- racine invalide/inaccessible ;
- calcul de `isEmpty` indépendant de la seule présence de `package.json`.

### 14.3 RuntimeDetector

- version réelle Node/npm détectée ;
- `engines.node` présent, absent ou invalide ;
- runtime conforme/non conforme à Node.js 22 LTS minimum ;
- version réelle indéterminable ;
- plages SemVer et prereleases ;
- distinction entre compatibilité AuthBlueprint et déclaration `engines.node`.

### 14.4 LanguageDetector

- JavaScript seul ;
- TypeScript seul ;
- projet mixte ;
- aucun fichier source ;
- `tsconfig` sans source TypeScript ;
- CommonJS, ESM, mixed et unknown ;
- indices contradictoires ;
- exclusions du scan une fois leur liste définie.

### 14.5 PackageManagerDetector

- chacun des lockfiles reconnus ;
- aucun lockfile ;
- plusieurs lockfiles du même gestionnaire ;
- plusieurs gestionnaires concurrents ;
- version runtime détectée ou inconnue ;
- cohérence et statut primaire ;
- lockfiles présents dans un workspace hors périmètre.

### 14.6 FrameworkDetector

- framework configuré et utilisé ;
- framework déclaré mais usage non confirmé ;
- package installé sans preuve d'usage ;
- plusieurs frameworks ;
- égalité entre candidats ;
- contradiction entre configuration et code ;
- version détectée et version déclarée distinctes ;
- Express 4/5 selon `projectMode` ;
- `projectMode: unknown`.

### 14.7 DatabaseDetector

- PostgreSQL détecté/déclaré ;
- fournisseur déclaré différent du fournisseur détecté ;
- Prisma 6/7 selon `projectMode` ;
- ORM déclaré mais usage non confirmé ;
- fournisseur non supporté ;
- absence de connexion DB ;
- absence de fuite de secrets depuis les variables d'environnement ;
- `projectMode: unknown`.

### 14.8 AuthBlueprintDetector

- manifeste absent ;
- manifeste valide ;
- manifeste invalide ;
- manifeste inaccessible ou impossible à lire ;
- versions absentes ;
- fichiers générés présents sans manifeste ;
- manifeste et fichiers générés incohérents ;
- fonctionnalités installées projetées sous forme `{ id, version }`.

### 14.9 ProjectAnalyzer

- lancement des sept détecteurs ;
- collecte de tous les résultats avant construction ;
- échec technique d'un détecteur obligatoire ;
- association correcte résultat/domaine ;
- agrégation déterministe ;
- erreur du builder ;
- contexte rejeté par le validator ;
- projet incompatible ou ambigu représenté par un contexte valide lorsque le contrat le permet.

## 15. Règles finales complémentaires

### 15.1 ProjectDetector

- La racine est analysée sans suivre les liens symboliques hors de cette racine.
- Exclusions du scan et du calcul de vacuité : `.git`, `node_modules`, `.next`, `dist`, `build`, `coverage`, `.turbo`, `.cache`, `vendor` et répertoires temporaires système.
- Un `package.json` seul rend le projet non vide.
- La structure `monorepo` est détectée uniquement à partir de marqueurs explicites (workspace déclaré dans `package.json` ou configuration reconnue). Sinon `single`, ou `unknown` si la lecture est insuffisante.
- `applicationArchitecture` est `layered`, `feature-based`, `mixed` ou `unknown`. Une classification exige au moins deux indices structurels concordants. `architectureEvidence` conserve les chemins relatifs des preuves.

### 15.2 LanguageDetector

Le scan examine les fichiers source sous les répertoires applicatifs conventionnels et les fichiers de configuration à la racine, avec profondeur maximale de 8 niveaux. Les exclusions communes du §15.1 s'appliquent. Les extensions reconnues sont `.js`, `.cjs`, `.mjs`, `.jsx`, `.ts`, `.cts`, `.mts`, `.tsx`. La présence d'un `tsconfig` seul ne prouve pas l'utilisation de TypeScript. `primary` est `typescript` si les fichiers TypeScript représentent au moins la moitié des fichiers source reconnus, sinon `javascript` si des fichiers JavaScript sont présents ; en cas de mélange sans majorité, `unknown` et `isConsistent: false`. CommonJS/ESM est déterminé par `type` du package, extensions et syntaxe de modules ; contradictions non résolues donnent `mixed`.

### 15.3 PackageManagerDetector

Seuls les lockfiles à la racine sont pris en compte en v1.0. Pour npm, `npm-shrinkwrap.json` est primaire devant `package-lock.json` ; les deux sont conservés et un warning `PACKAGE_MANAGER_REDUNDANT_LOCKFILES` est émis. Un lockfile pnpm ou Yarn avec un lockfile npm constitue un conflit de gestionnaires : `name: unknown`, aucun lockfile primaire, `isConsistent: false`, avertissement `PACKAGE_MANAGER_LOCKFILE_CONFLICT`. Plusieurs lockfiles du même gestionnaire ne rendent pas le gestionnaire ambigu s'ils sont des formats reconnus redondants.

### 15.4 FrameworkDetector

`detectedFrameworks` est trié par nom normalisé. Les champs top-level `primary`, `version` et `declaredVersion` se rapportent exclusivement au framework primaire. Sans primaire fiable, les trois champs sont `null`. La hiérarchie reste : usage confirmé, configuration/code, indices structurels/code, dépendance installée ; déclaration seule insuffisante. En cas de conflit non résolu, `primary` vaut `null` et tous les candidats sont conservés.

### 15.5 DatabaseDetector

Hiérarchie des preuves : configuration ORM/schema active, configuration de connexion non sensible, fichier de configuration DB dédié, package installé, déclaration package. Le fournisseur est `provider` seulement si son usage est étayé ; `declaredProvider` est la déclaration. Les noms de variables d'environnement peuvent être inspectés, jamais leurs valeurs. Aucune connexion DB n'est effectuée. Les codes normatifs de détection sont `DATABASE_PROVIDER_UNDETERMINED`, `DATABASE_PROVIDER_CONFLICT` et `DATABASE_ORM_VERSION_CONFLICT`. Les incompatibilités de support sont projetées dans `compatibility`.

### 15.6 AuthBlueprintDetector

La table de vérité normative est :

| manifestExists | manifestStatus | isInitialized |
|---|---|---|
| false | missing | false |
| true | valid | true |
| true | invalid | false |
| true | unknown | false |

Toute autre combinaison est invalide. Un manifeste absent donne `manifestPath: null`. Un manifeste existant donne un chemin absolu. `installedFeatures` vaut `[]` si le manifeste n'est pas valide. Les features sont projetées en `{ id, version }` uniquement.

### 15.7 Compatibilité et mode inconnu

La matrice AuthBlueprint v1.2 est la seule source de compatibilité. `projectMode: unknown` ne choisit jamais implicitement `new` ou `existing`. Pour une règle dont les deux colonnes donnent le même résultat (Node.js 22+, PostgreSQL 15+), l'évaluation reste possible. Pour Express ou Prisma, dont les plages diffèrent, `isSupported` vaut `null`, une issue/warning de compatibilité `PROJECT_MODE_REQUIRED` est produite et le statut global est `ambiguous` jusqu'à clarification. Une prerelease n'est pas considérée comme une version stable supportée. Une chaîne SemVer invalide ou non interprétable produit `null` et un warning de détection.

### 15.8 Horodatage, ordre et permissions

`analyzedAt` est UTC ISO 8601 avec `Z`. Les sections et résultats sont sérialisés dans l'ordre du snapshot : project, runtime, language, packageManager, framework, database, authblueprint. Dans chaque domaine, les indicateurs sont triés par `localId` et les warnings par `code`, puis `message`. Les erreurs de permission sur un fichier facultatif produisent un warning et laissent l'observation correspondante indéterminée ; une permission refusée sur la racine ou un fichier indispensable provoque une erreur d'analyse. Aucun secret n'est placé dans les diagnostics.

### 15.9 Catalogue normatif des codes

Les codes ci-dessous sont stables pour la v1.0 :

| Domaine | Codes |
|---|---|
| Project | `PROJECT_STRUCTURE_UNDETERMINED`, `PROJECT_ARCHITECTURE_UNDETERMINED`, `PROJECT_PACKAGE_JSON_INVALID` |
| Runtime | `NODE_VERSION_UNDETERMINED`, `NODE_VERSION_INVALID`, `NODE_VERSION_UNSUPPORTED`, `NODE_VERSION_PRERELEASE` |
| Language | `LANGUAGE_UNDETERMINED`, `LANGUAGE_MIXED`, `MODULE_SYSTEM_MIXED`, `LANGUAGE_CONFIG_CONFLICT` |
| Package manager | `PACKAGE_MANAGER_UNDETERMINED`, `PACKAGE_MANAGER_LOCKFILE_CONFLICT`, `PACKAGE_MANAGER_REDUNDANT_LOCKFILES`, `PACKAGE_MANAGER_VERSION_UNDETERMINED` |
| Framework | `FRAMEWORK_VERSION_UNDETERMINED`, `FRAMEWORK_VERSION_CONFLICT`, `MULTIPLE_FRAMEWORKS_DETECTED`, `FRAMEWORK_USAGE_UNCONFIRMED` |
| Database | `DATABASE_PROVIDER_UNDETERMINED`, `DATABASE_PROVIDER_CONFLICT`, `DATABASE_ORM_VERSION_CONFLICT` |
| AuthBlueprint | `AUTHBLUEPRINT_MANIFEST_INVALID`, `AUTHBLUEPRINT_MANIFEST_VERSION_UNKNOWN`, `AUTHBLUEPRINT_MANIFEST_INCONSISTENT`, `AUTHBLUEPRINT_FEATURE_FILES_MISSING`, `AUTHBLUEPRINT_FEATURE_PATH_INVALID` |

Les codes de compatibilité `*_UNSUPPORTED` et `PROJECT_MODE_REQUIRED` sont réservés aux objets `compatibility.issues`/`warnings` et ne sont pas émis comme `DetectionWarning`.

## 16. Historique des décisions

### Décisions conservées des versions et spécifications précédentes

- `ProjectContext` conserve ses neuf sections et leurs contrats structurels.
- Le traitement est centralisé dans `ProjectAnalyzer`, `ProjectContextBuilder` et `ProjectContextValidator`.
- Les détecteurs sont spécialisés et l'analyse est read-only.
- Les situations métier ambiguës ou incompatibles peuvent être représentées dans un contexte valide.
- Les tests utilisent Jest, mocks/fakes et projets temporaires pour les tests d'intégration.
- Les sept catégories racines et les sources initiales sont conservées.
- Les codes utilisent la convention `UPPER_SNAKE_CASE` et le catalogue normatif défini au §15.9.

### Décisions validées pour cette version 0.2

1. `ProjectAnalysisOptions` contient `rootPath` et `projectMode: 'new' | 'existing' | 'unknown'`, fourni par la couche applicative.
2. Chaque `RawDetectionIndicator` possède un `localId` unique au sein de son détecteur.
3. Chaque `RawDetectionWarning` référence les indicateurs du même détecteur par `relatedIndicatorLocalIds`.
4. Le builder attribue les identifiants globaux et résout les références locales ; toute référence inexistante provoque une erreur de construction.
5. `RuntimeObservations.isNodeCompatible` évalue la compatibilité du runtime Node.js réel avec les exigences AuthBlueprint applicables au `projectMode` ; `nodeVersionRequirement` reste la déclaration `engines.node` du projet.
6. La comparaison des versions Node.js repose sur SemVer, y compris les plages et prereleases ; les cas limites restent à formaliser.
7. La sélection de `FrameworkObservations.primary` suit une hiérarchie déterministe : usage confirmé par configuration/code, puis indices structurels/code, puis dépendance installée ; une simple déclaration ne suffit pas.
8. En cas d'égalité ou de contradiction non résolue entre frameworks candidats, `primary` vaut `null` et tous les frameworks restent dans `detectedFrameworks`.

## 17. Statut de la spécification

Cette version définit les contrats normatifs des sept détecteurs, leur orchestration, les priorités de détection, les règles de compatibilité et les catalogues de codes. Aucun point de conception de ce périmètre n’est laissé ouvert. Les évolutions ultérieures nécessitent une nouvelle version et une revue croisée.
