# AuthBlueprint — Système de templates

**Version :** 1.0  
**Statut :** FINAL pour le socle normatif validé — quatre décisions restent À VALIDER (§15)  
**Périmètre :** catalogue de templates, identification, versionnement, variables de rendu, mécanisme de rendu, variantes de génération, fichiers générés, déterminisme, intégrité, validation, sécurité, staging et intégration transactionnelle  
**Document propriétaire :** système de templates AuthBlueprint  
**Baseline documentaire :** 3.5

> Ce document précise la décision D12 de [`cli-architecture-decisions-v1.0.md`](cli-architecture-decisions-v1.0.md), les règles d'intégration avec `ChangePlanner` et `ChangeExecutor` définies dans `change-plan-and-transaction-spec-v1.0.md` (B4), les contrats du manifeste [`authblueprint-manifest-schema-v1.0.md`](authblueprint-manifest-schema-v1.0.md) (D2) et de la configuration [`authblueprint-config-schema-v1.0.md`](authblueprint-config-schema-v1.0.md) (D1), ainsi que les conventions de code généré décrites dans [`architecture-conventions.md`](../architecture/architecture-conventions.md). Les règles normatives listées en section 16 sont validées pour la baseline documentaire 3.5 ; les quatre décisions de la section 15 restent À VALIDER.

---

## 1. Objectif et périmètre

Ce document définit le contrat complet du système de templates d'AuthBlueprint :

- le catalogue de templates et sa structure logique ;
- l'identification stable et le versionnement des templates ;
- les métadonnées obligatoires et facultatives ;
- la structure du contexte de rendu et les sources de données autorisées ;
- le mécanisme de rendu, sa syntaxe et ses règles de validation ;
- la prise en charge des variantes JavaScript/TypeScript, CommonJS/ESM et architectures ;
- la résolution des chemins, l'identification logique des fichiers et la prévention des collisions ;
- le déterminisme, l'intégrité et la reproductibilité du rendu ;
- les règles de validation et de sécurité ;
- l'intégration avec le staging et le moteur transactionnel ;
- les catégories d'erreurs et l'observabilité ;
- les exigences de tests et critères d'acceptation.

Sont exclus de ce document :

- les contrats détaillés du `ChangePlan`, du journal, du staging et du rollback, définis dans `change-plan-and-transaction-spec-v1.0.md` (B4) ;
- les schémas de configuration et de manifeste, définis dans [`authblueprint-config-schema-v1.0.md`](authblueprint-config-schema-v1.0.md) (D1) et [`authblueprint-manifest-schema-v1.0.md`](authblueprint-manifest-schema-v1.0.md) (D2) ;
- les états et préconditions du couple configuration/manifeste, définis dans [`configuration-and-manifest-lifecycle.md`](configuration-and-manifest-lifecycle.md) (D3) ;
- les contrats des ports `FileSystem`, `PackageManager`, `Logger`, définis dans `cli-internal-contracts-spec-v1.0.md` (B3) ;
- les grammaires de commandes et options CLI, définies dans [`cli-specification-v1.0.md`](cli-specification-v1.0.md) ;
- l'implémentation concrète du moteur dans Node.js ;
- le contenu exact des templates du catalogue MVP (ceux-ci relèvent de l'implémentation).

## 2. Références et principes

Références normatives par priorité :

1. [`cli-specification-v1.0.md`](cli-specification-v1.0.md) pour le comportement observable, les protections et les codes de sortie ;
2. `change-plan-and-transaction-spec-v1.0.md` (B4) pour le staging, la revalidation, l'application et le rollback ;
3. [`authblueprint-manifest-schema-v1.0.md`](authblueprint-manifest-schema-v1.0.md) (D2) pour les fichiers suivis, identifiants logiques et empreintes ;
4. [`authblueprint-config-schema-v1.0.md`](authblueprint-config-schema-v1.0.md) (D1) pour les paramètres de projet et de génération ;
5. [`configuration-and-manifest-lifecycle.md`](configuration-and-manifest-lifecycle.md) (D3) pour les états et préconditions ;
6. [`architecture-conventions.md`](../architecture/architecture-conventions.md) pour les conventions du code généré ;
7. [`compatibility.md`](../product/compatibility.md) pour la matrice de compatibilité ;
8. [`cli-architecture-decisions-v1.0.md`](cli-architecture-decisions-v1.0.md) pour D12 et les couches ;
9. le présent document pour le système de templates.

Principes :

- **Pas de logique métier :** les templates ne contiennent ni détection de projet, ni décision de compatibilité, ni règle de planification.
- **Pas d'écriture directe :** un template ne modifie jamais directement le projet cible ; il produit uniquement un contenu destiné au staging transactionnel.
- **Déterminisme strict :** pour un même template, contexte et configuration, le rendu produit toujours le même contenu exact.
- **Variables validées :** toutes les variables sont validées avant le rendu ; aucune variable inconnue, manquante ou invalide ne peut être interpolée.
- **Pas d'accès aux secrets :** les templates ne peuvent pas lire les fichiers `.env`, accéder aux variables d'environnement arbitraires ni interpoler de secrets.
- **Identification stable :** chaque template et chaque fichier généré possède un identifiant logique stable indépendant du chemin physique.
- **Versionnement SemVer :** les templates suivent le versionnement sémantique et déclarent leur compatibilité avec les versions du générateur et du manifeste.
- **Intégration transactionnelle :** les contenus rendus sont préparés dans le staging B4 et appliqués par `ChangeExecutor` selon le cycle normatif.

## 3. Périmètre et responsabilités

### 3.1 Rôle du système de templates

Le système de templates est responsable de :

- fournir un catalogue de templates versionnés et identifiés ;
- valider les métadonnées et les variables de rendu ;
- générer les contenus de fichiers de façon déterministe ;
- adapter les sorties aux variantes JavaScript/TypeScript, CommonJS/ESM et architectures Layered/Feature-based ;
- fournir les identifiants logiques, chemins relatifs, empreintes et métadonnées nécessaires au `ChangePlan` et au manifeste.

Le système de templates **ne doit pas** :

- détecter l'environnement du projet (rôle de `ProjectAnalyzer` et des détecteurs) ;
- décider de la compatibilité ou des versions de dépendances (rôle du planificateur et de la configuration) ;
- créer, modifier ou supprimer directement des fichiers du projet cible (rôle de `ChangeExecutor`) ;
- installer ou désinstaller des packages (rôle de `PackageManager` via `ChangeExecutor`) ;
- journaliser les décisions métier (rôle de `Logger`) ;
- contenir la logique de rollback, de sauvegarde ou de revalidation (rôle du moteur transactionnel B4).

### 3.2 Frontières avec les autres composants

| Composant | Responsabilité | Frontière avec le système de templates |
|---|---|---|
| `ProjectAnalyzer` | Détecte l'environnement, les conventions et l'état du projet | Fournit `ProjectContext` au planificateur ; les templates reçoivent uniquement les variables extraites et validées |
| `ChangePlanner` | Construit le plan de changement et identifie les actions nécessaires | Invoque le système de templates pour obtenir les contenus rendus ; reçoit identifiants logiques, chemins, empreintes et métadonnées |
| `ChangeExecutor` | Applique les changements de façon transactionnelle | Reçoit le plan contenant les contenus déjà rendus ; écrit dans le staging puis applique les mutations |
| `ManifestRepository` | Lit et valide le manifeste ; prépare son contenu canonique | Les templates fournissent les métadonnées nécessaires au manifeste (identifiants, versions, empreintes) |
| Configuration D1 | Fournit les paramètres de projet et de génération | Les templates reçoivent les paramètres validés via le contexte de rendu |
| Manifeste D2 | Conserve l'état géré par AuthBlueprint | Les templates fournissent les identifiants logiques stables qui deviennent les `files[].id` du manifeste |
| Moteur transactionnel B4 | Staging, revalidation, application, rollback | Les templates produisent les contenus exacts attendus ; B4 les prépare, les vérifie et les applique |

### 3.3 Composants internes du système

Le système de templates comprend au minimum :

- **Catalogue de templates :** index des templates disponibles, métadonnées, versions et dépendances.
- **Résolveur de templates :** identifie et charge les templates requis par une fonctionnalité.
- **Validateur de contexte :** valide les variables de rendu avant invocation du moteur.
- **Moteur de rendu :** interpole les variables dans les templates et produit les contenus finaux.
- **Adaptateur de variantes :** sélectionne ou adapte les templates selon les variantes détectées.
- **Générateur de métadonnées :** calcule les identifiants logiques, chemins relatifs, empreintes SHA-256 et références de templates.

Ces composants sont internes au système ; leur implémentation concrète reste libre tant que le contrat externe est respecté.

## 4. Catalogue et identification

### 4.1 Structure logique du catalogue

Le catalogue est l'inventaire de tous les templates disponibles dans une version donnée d'AuthBlueprint.

Il contient :

- les templates de fonctionnalités (par exemple `registration`, `email-verification`, `login`, `refresh`) ;
- les templates du socle `core` nécessaires à l'initialisation et à l'intégration ;
- les templates partagés entre plusieurs fonctionnalités ;
- les templates de tests associés à chaque fonctionnalité.

Le catalogue est **figé par version** : pour une version donnée de la CLI, le catalogue contient un ensemble stable de templates avec des versions fixes.

### 4.2 Identifiant stable d'un template

Chaque template possède un **identifiant logique stable** qui ne change jamais, indépendamment du chemin physique du template dans les ressources internes du générateur.

Format : chaîne ASCII conforme à `^[a-z][a-z0-9]*(?:[.-][a-z0-9]+)*$`, longueur maximale 128 caractères.

Exemples :
- `auth.routes`
- `email-verification.controller`
- `email-verification.service`
- `email-verification.controller.test`
- `core.app`
- `core.error-handler`

Règles :

- l'identifiant commence par une lettre minuscule ;
- il peut contenir des lettres minuscules, des chiffres, des points et des tirets ;
- il ne contient ni espaces, ni slashes, ni caractères spéciaux ;
- il est unique dans le catalogue ;
- il reste stable d'une version à l'autre tant que le template conserve la même responsabilité logique.

### 4.3 Version d'un template

Chaque template possède une **version SemVer 2.0.0** exacte, sans préfixe `v` ni opérateur de plage.

La version d'un template suit les règles :

- **MAJOR** : rupture de contrat (changement de schéma de variables, suppression de variable obligatoire, modification incompatible du contenu généré) ;
- **MINOR** : ajout compatible (nouvelle variable optionnelle, amélioration du contenu sans rupture, ajout de support de variante) ;
- **PATCH** : correction de bug, amélioration de déterminisme, correction de typo sans impact de contrat.

Règles de compatibilité :

- la compatibilité d'un template avec la CLI et avec le schéma de manifeste est **déclarée normativement** par `compatibleWith` (§4.4, §5.2) ; elle n'est jamais déduite de l'alignement des numéros de version majeure du template, de la CLI ou du manifeste ;
- un template est utilisable si la version courante de la CLI satisfait `compatibleWith.cli`, si la version courante du schéma de manifeste satisfait `compatibleWith.manifest` et si ce schéma peut représenter toutes les métadonnées exigées par le template (§5.3) ;
- la version SemVer du template décrit l'évolution de son propre contrat ; elle ne constitue pas, à elle seule, une contrainte de compatibilité avec la CLI ou le manifeste ;
- à titre de baseline documentaire, le catalogue de la CLI v1.0 contient exclusivement des templates `1.0.0` déclarant `compatibleWith: { cli: "^1.0.0", manifest: "1.0" }`. Ces valeurs sont un exemple de baseline, pas une règle universelle liant une version majeure de template à une version majeure de CLI ou de manifeste.

### 4.4 Métadonnées obligatoires

Chaque template du catalogue expose au minimum :

| Métadonnée | Type | Description |
|---|---|---|
| `id` | string | Identifiant logique stable |
| `version` | string | Version SemVer 2.0.0 exacte |
| `kind` | string | `source`, `test` ou `config` |
| `targetPath` | function | Fonction qui calcule le chemin relatif cible selon le contexte |
| `requiredVariables` | string[] | Variables obligatoires attendues dans le contexte de rendu |
| `optionalVariables` | string[] | Variables facultatives avec valeurs par défaut |
| `compatibleWith` | object | Plages normatives de compatibilité `{ cli, manifest }` ; source de vérité pour la compatibilité (§5.2) |

### 4.5 Métadonnées facultatives

Les métadonnées suivantes sont facultatives et dépendent du template :

| Métadonnée | Type | Description |
|---|---|---|
| `description` | string | Description courte de la responsabilité du template |
| `featureId` | string | Identifiant de la fonctionnalité propriétaire, ou `null` pour `core` |
| `dependsOn` | string[] | Identifiants de templates dont celui-ci dépend logiquement |
| `sharedBy` | string[] | Identifiants de fonctionnalités qui partagent ce template |
| `variants` | object | Déclaration des variantes prises en charge |

### 4.6 Relations entre templates, composants et fonctionnalités

- **Template → Fichier :** un template génère un seul fichier cible.
- **Fonctionnalité → Templates :** une fonctionnalité référence un ensemble de templates nécessaires à sa génération (controllers, services, repositories, validators, tests, etc.).
- **Template → Dépendances :** un template peut déclarer qu'il dépend logiquement d'autres templates (par exemple, un controller dépend du service correspondant).
- **Fichier partagé :** un fichier généré peut être référencé par plusieurs fonctionnalités (par exemple, les routes principales, le middleware d'erreurs, le logger).

**Mécanisme de composition pour fichiers partagés : À VALIDER**

Les fichiers partagés (par exemple, `auth.routes`) doivent être mis à jour lorsqu'une fonctionnalité est ajoutée ou retirée. Le mécanisme exact de composition (remplacement complet, fusion par sections, transformation programmée) n'est **pas encore défini**.

Options possibles :
1. **Remplacement complet :** le template `auth.routes` génère l'intégralité du fichier en tenant compte de toutes les fonctionnalités actives (manifeste `manifest.features[]`).
2. **Fusion déclarative :** le template déclare des points d'insertion (anchors) et chaque fonctionnalité fournit un fragment.
3. **Transformation programmée :** un « template d'intégration » lit le fichier existant, analyse sa structure (AST) et applique des transformations.

Contraintes vérifiées dans B4 et D2 :
- B4 : le `ChangePlan` supporte les actions `create`, `replace`, `delete` et `keep`.
- D2 : un fichier partagé liste dans `files[].templates[]` tous les templates contributeurs ; `files[].featureIds[]` liste toutes les fonctionnalités le requérant.

**Décision requise :** le mécanisme de composition doit être défini dans une révision ultérieure de ce document ou dans un document dédié (par exemple, `file-composition-spec-v1.0.md`) avant l'implémentation des fichiers partagés.

### 4.7 Distinction template / fichier généré / composant logique

- **Template :** ressource interne du générateur contenant le contenu source, les métadonnées et les règles de rendu.
- **Fichier généré :** résultat du rendu d'un template, écrit dans le projet cible et suivi par le manifeste.
- **Composant logique :** unité fonctionnelle du code généré (par exemple, `EmailVerificationController`), implémentée par un ou plusieurs fichiers.

Un composant logique peut nécessiter plusieurs fichiers (source + test + configuration) ; chaque fichier provient d'un template dédié.

**Note :** un fichier partagé (§4.6) peut être généré en tenant compte de plusieurs fonctionnalités actives, mais le mécanisme exact de composition reste **À VALIDER**.

### 4.8 Règles d'unicité et de résolution

- Chaque `id` de template est unique dans le catalogue.
- Chaque `targetPath` calculé pour un contexte donné est unique parmi les fichiers générés par une opération.
- Si deux templates calculent le même `targetPath`, le planificateur détecte la collision et la signale comme conflit bloquant.
- La résolution d'un template par `id` retourne exactement un template ou une erreur `TEMPLATE_NOT_FOUND`.
- La résolution d'une fonctionnalité retourne l'ensemble des templates requis, triés selon leurs dépendances logiques.

### 4.9 Comportement face à un identifiant inconnu ou ambigu

| Cas | Comportement |
|---|---|
| Template `id` inconnu | Erreur `TEMPLATE_NOT_FOUND` ; le plan ne peut pas être construit |
| Template `id` ambigu (implémentation défectueuse) | Erreur `TEMPLATE_RESOLUTION_AMBIGUOUS` ; arrêt immédiat |
| Fonctionnalité inconnue | Détectée en amont par la validation des arguments CLI ; code de sortie `2` |
| Template requis absent du catalogue | Erreur `TEMPLATE_MISSING_DEPENDENCY` ; le plan ne peut pas être construit |

Aucune supposition, substitution ou génération partielle n'est autorisée.

## 5. Versionnement et compatibilité

### 5.1 Sémantique des versions de templates

Chaque template suit SemVer 2.0.0 :

- **MAJOR :** rupture de contrat (changement de signature de variables, suppression de variable obligatoire, modification incompatible du schéma de sortie).
- **MINOR :** ajout compatible (nouvelle variable optionnelle, amélioration du contenu sans rupture, ajout de support de variante).
- **PATCH :** correction (bug, typo, amélioration de déterminisme, clarification de code sans changement de comportement observable).

Les templates d'une même fonctionnalité partagent généralement la même version majeure pour garantir leur cohérence. Cette cohérence de version ne détermine pas la compatibilité avec la CLI ou le manifeste, qui est déclarée par `compatibleWith` (§5.2).

### 5.2 Compatibilité déclarée par `compatibleWith`

La compatibilité réelle d'un template est déterminée par les plages déclarées dans son champ obligatoire `compatibleWith` et vérifiées par le planificateur. Elle n'est pas déduite de l'alignement des numéros de version majeure entre le template, la CLI et le schéma de manifeste.

Le champ `compatibleWith` d'un template déclare :

```js
{
  compatibleWith: {
    cli: "^1.0.0",     // plage SemVer des versions de CLI compatibles
    manifest: "1.0"    // version exacte ou plage de versions de schéma de manifeste
  }
}
```

Règles :

- `compatibleWith.cli` est une plage SemVer 2.0.0 valide ; la version courante de la CLI doit la satisfaire ;
- `compatibleWith.manifest` est une version exacte (`"1.0"`) ou une plage de versions de schéma (`">=1.0 <2.0"`), les versions de schéma étant exprimées sous la forme `MAJOR.MINOR` définie par D2 ; la version `schemaVersion` courante doit satisfaire cette plage ;
- la compatibilité avec le manifeste exige en outre que le schéma concerné puisse représenter toutes les métadonnées exigées par le template (§5.3) ; une plage déclarée ne peut pas contourner une capacité absente du schéma ;
- si l'une des deux plages n'est pas satisfaite, le template est refusé avec `TEMPLATE_VERSION_INCOMPATIBLE` ou `TEMPLATE_MANIFEST_INCOMPATIBLE` selon le cas (§5.4) ;
- la version SemVer du template ne détermine pas à elle seule la compatibilité : un template `1.1.0` peut rester compatible avec un schéma `1.0` si ses métadonnées sont représentables et si `compatibleWith.manifest` inclut `1.0` ; un template `2.0.0` n'exige une CLI `2.x` ou un manifeste `2.0` que si son `compatibleWith` le déclare ;
- à titre de baseline, le catalogue de la CLI v1.0 contient exclusivement des templates `1.0.0` avec `compatibleWith: { cli: "^1.0.0", manifest: "1.0" }`. Ces valeurs illustrent la baseline et ne constituent pas une contrainte universelle pour les versions futures.

### 5.3 Compatibilité avec les versions de schéma du manifeste

La compatibilité avec un schéma de manifeste n'est pas déduite de la version du template. Elle est vérifiée en deux temps :

1. la version `schemaVersion` du manifeste doit satisfaire `compatibleWith.manifest` ;
2. le schéma concerné doit pouvoir représenter toutes les métadonnées exigées par le template.

Un template `1.1.0` peut donc rester compatible avec `schemaVersion: "1.0"` si ses métadonnées sont représentables et si `compatibleWith.manifest` inclut `1.0`. Inversement, un template `1.0.0` qui exigerait une métadonnée absente du schéma `1.0` serait incompatible, quel que soit son numéro de version. Dans la baseline, les templates `1.0.0` déclarent `manifest: "1.0"` et le schéma `1.0` peut représenter leurs métadonnées ; il s'agit d'un exemple de baseline, pas d'une contrainte universelle.

Les métadonnées nécessaires au manifeste sont :

- `id` logique du fichier (dérivé de `template.id` et du contexte) ;
- `path` relatif normalisé ;
- `kind` (`source`, `test`, `config`) ;
- `origin` (`created` ou `existing`) ;
- `templates[]` : tableau de `{ id, version }` des templates ayant contribué ;
- `generatedSha256` : empreinte SHA-256 du contenu rendu ;
- `featureIds[]` : fonctionnalités qui requièrent ce fichier.

Toute évolution qui exige des métadonnées non représentables dans le schéma courant exige une nouvelle version de `schemaVersion` et une mise à jour de `compatibleWith.manifest`.

### 5.4 Détection des templates absents, obsolètes ou incompatibles

| Cas | Détection | Conséquence |
|---|---|---|
| Template absent du catalogue | Résolution échoue | Erreur `TEMPLATE_NOT_FOUND` ; code de sortie `6` |
| Template incompatible avec la CLI (hors plage `compatibleWith.cli`) | Vérification de `compatibleWith.cli` | Erreur `TEMPLATE_VERSION_INCOMPATIBLE` ; code de sortie `6` |
| Template incompatible avec le manifeste (hors plage `compatibleWith.manifest`) | Vérification de `compatibleWith.manifest` | Erreur `TEMPLATE_MANIFEST_INCOMPATIBLE` ; code de sortie `6` |
| Template exigeant des métadonnées non représentables par le schéma | Vérification des capacités du schéma D2 | Erreur `TEMPLATE_MANIFEST_INCOMPATIBLE` ; code de sortie `6` |
| Dépendance de template manquante | Résolution des dépendances | Erreur `TEMPLATE_MISSING_DEPENDENCY` ; code de sortie `6` |

### 5.5 Comportement lors d'une mise à jour

La commande `update` examine les versions de templates enregistrées dans le manifeste et les compare aux versions disponibles dans le catalogue de la CLI courante.

Règles :

- si le manifeste indique `email-verification.controller` version `1.0.0` et que le catalogue contient `1.0.1`, la mise à jour PATCH est proposée ;
- si le manifeste indique `1.0.0` et que le catalogue contient `1.1.0`, la mise à jour MINOR est proposée avec aperçu des changements ;
- si le manifeste indique `1.0.0` et que le catalogue contient `2.0.0`, la mise à jour MAJOR est signalée comme rupture potentielle et nécessite confirmation explicite ;
- un fichier modifié manuellement n'est jamais remplacé automatiquement, quelle que soit la version du template.

**Note :** la mise à jour de templates n'implique pas la migration automatique du manifeste. Le schéma du manifeste (`schemaVersion`) reste `"1.0"` tant qu'aucune rupture de schéma n'est introduite. Toute migration de schéma de manifeste doit être explicite et suivre les règles définies dans D2 et D3.

### 5.6 Conservation de la traçabilité des versions réellement utilisées

Le manifeste `files[].templates[]` conserve pour chaque fichier suivi :

```json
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
  "generatedSha256": "...",
  "featureIds": ["email-verification"]
}
```

Cette traçabilité permet :

- de détecter les divergences de versions entre manifeste et catalogue ;
- de calculer les mises à jour disponibles ;
- de vérifier la compatibilité des fichiers générés avec la CLI courante ;
- de diagnostiquer les incohérences (`doctor`).

### 5.7 Relation avec la commande `update`

`update` suit le workflow :

1. lit le manifeste et extrait les versions de templates utilisées ;
2. compare avec le catalogue de la CLI courante ;
3. identifie les fichiers pouvant être mis à jour ;
4. détecte les modifications manuelles via les empreintes ;
5. présente un aperçu des changements (versions, contenus différents) ;
6. demande confirmation ;
7. applique uniquement les mises à jour autorisées selon les règles de protection de fichiers (§8 de CLI specification).

Un fichier dont `generatedSha256` ne correspond pas à l'empreinte actuelle est protégé et ne peut être remplacé sans confirmation explicite.

## 6. Variables et contexte de rendu

### 6.1 Structure du contexte de rendu

Le contexte de rendu est un objet JavaScript structuré et validé fourni au moteur de templates.

Structure :

```js
/**
 * @typedef {Object} RenderContext
 * @property {ProjectInfo} project
 * @property {ConfigInfo} config
 * @property {FeatureInfo} feature
 * @property {ArchitectureInfo} architecture
 * @property {DependenciesInfo} dependencies
 * @property {ManifestInfo} manifest
 * @property {EnvironmentInfo} environment
 */
```

Chaque sous-objet regroupe des variables cohérentes et validées.

### 6.2 Sources de données autorisées

Les variables du contexte de rendu proviennent exclusivement de :

| Source | Données extraites | Validation |
|---|---|---|
| `ProjectContext` | Racine, gestionnaire, runtime, langage, système de modules, architecture | Validé par `ProjectContextValidator` |
| Configuration D1 | Paramètres de projet, chemins personnalisés, préfixes, conventions | Validé par le schéma D1 |
| Manifeste D2 | Fonctionnalités installées, fichiers suivis, packages gérés | Validé par le schéma D2 |
| Paramètres d'opération | Identifiant de fonctionnalité, mode d'opération | Validés par le planificateur |
| Catalogue de templates | Métadonnées de templates, dépendances, versions | Validées par le catalogue |

**Interdictions strictes :**

- aucun accès direct à `process.env` ;
- aucune lecture arbitraire de fichiers du projet ;
- aucune invocation de commandes système ;
- aucune résolution réseau ;
- aucune interpolation de secrets, tokens, mots de passe ou valeurs `.env`.

### 6.3 Variables obligatoires et facultatives

Chaque template déclare ses variables obligatoires et facultatives.

Exemple pour `email-verification.controller` :

```js
{
  id: 'email-verification.controller',
  version: '1.0.0',
  kind: 'source',
  requiredVariables: [
    'project.language',
    'project.moduleSystem',
    'architecture.style',
    'architecture.paths.controllers',
    'config.api.prefix'
  ],
  optionalVariables: [
    'config.api.version',
    'feature.customName'
  ]
}
```

### 6.4 Types, contraintes, valeurs par défaut et nullabilité

Chaque variable possède :

- un **type** : `string`, `boolean`, `number`, `object`, `array` ;
- des **contraintes** : énumération, format, plage, longueur ;
- une **valeur par défaut** si la variable est facultative ;
- une **nullabilité** : certaines variables peuvent valoir `null` explicitement.

Exemples de contraintes :

| Variable | Type | Contraintes | Valeur par défaut |
|---|---|---|---|
| `project.language` | string | `'javascript'` ou `'typescript'` | — (obligatoire) |
| `project.moduleSystem` | string | `'commonjs'` ou `'esm'` | — (obligatoire) |
| `architecture.style` | string | `'layered'` ou `'feature-based'` | — (obligatoire) |
| `config.api.version` | string | `^v[0-9]+$` | `'v1'` |
| `config.api.prefix` | string | chemin relatif valide | `'/api/v1/auth'` |
| `feature.customName` | string ou null | nom valide ou `null` | `null` |

### 6.5 Validation avant rendu

Avant d'invoquer le moteur de rendu, le validateur de contexte vérifie :

1. toutes les variables obligatoires sont présentes ;
2. les types correspondent aux déclarations ;
3. les contraintes sont respectées (énumérations, formats, plages) ;
4. les valeurs par défaut sont appliquées aux variables facultatives absentes ;
5. les références croisées sont cohérentes (par exemple, `architecture.paths.controllers` existe) ;
6. aucune variable inconnue n'est présente (sauf si explicitement autorisée pour extensibilité future).

Une validation échouée lève une erreur `TEMPLATE_CONTEXT_INVALID` avec le détail de la violation (chemin de variable, contrainte, valeur reçue).

### 6.6 Variables inconnues, manquantes ou invalides

| Cas | Comportement |
|---|---|
| Variable obligatoire manquante | Erreur `TEMPLATE_VARIABLE_MISSING` ; code de sortie `6` |
| Variable de type invalide | Erreur `TEMPLATE_VARIABLE_TYPE_INVALID` ; code de sortie `6` |
| Variable hors contraintes | Erreur `TEMPLATE_VARIABLE_CONSTRAINT_VIOLATED` ; code de sortie `6` |
| Variable inconnue non déclarée | Avertissement si extensibilité activée, sinon erreur `TEMPLATE_VARIABLE_UNKNOWN` |

Aucune supposition, conversion implicite dangereuse ou valeur inventée n'est autorisée.

### 6.7 Séparation entre données de configuration, ProjectContext, métadonnées et valeurs calculées

Le contexte de rendu sépare clairement :

- **`project`** : provient de `ProjectContext` (détecté par les analyseurs) ;
- **`config`** : provient de `authblueprint.config.json` (configuré par l'utilisateur) ;
- **`feature`** : paramètres de l'opération courante (fournis par le planificateur) ;
- **`architecture`** : conventions et chemins (hybride entre détection et configuration) ;
- **`dependencies`** : versions de packages (provient du catalogue et de la configuration) ;
- **`manifest`** : état géré (provient du manifeste D2) ;
- **`environment`** : métadonnées de génération (CLI version, schéma version, **horodatage UTC de transaction**).

**Le champ `environment.generatedAt` contient l'horodatage UTC de début de transaction**, mais **ce champ n'est jamais utilisé dans les templates** pour interpolation. Il est réservé exclusivement aux métadonnées de journal et de manifeste. Aucune valeur volatile ne doit affecter le contenu rendu (voir §7.6, §10.1, §10.3).

Chaque source est validée indépendamment avant assemblage du contexte final.

### 6.8 Interdiction d'accès arbitraire aux variables d'environnement, secrets et fichiers sensibles

Les templates **ne peuvent pas** :

- lire `process.env` ;
- invoquer `fs.readFile` ou équivalent ;
- exécuter de commandes système ;
- interpoler des valeurs provenant de `.env`, `.env.*`, `authblueprint.config.json` (secrets), tokens, mots de passe ou chaînes de connexion.

Les secrets nécessaires au code généré (par exemple, `JWT_ACCESS_SECRET`) sont déclarés dans le fichier `.env` du projet cible par le moteur de configuration, **jamais interpolés dans les templates**.

Les templates peuvent référencer les **noms** de variables d'environnement (par exemple, `process.env.JWT_ACCESS_SECRET`), mais jamais leurs **valeurs réelles**.

## 7. Mécanisme de rendu

### 7.1 Moteur de rendu proposé

**Décision À VALIDER** : le moteur de rendu proposé est **Handlebars** (ou alternative équivalente : Nunjucks, Mustache, EJS).

**Problème à résoudre :**

Choisir un moteur de templates capable de :
- interpoler des variables ;
- gérer des conditions simples ;
- supporter des répétitions (boucles) ;
- permettre l'échappement sûr ;
- garantir le déterminisme ;
- être largement adopté, maintenu et documenté.

**Alternatives pertinentes :**

| Moteur | Avantages | Inconvénients |
|---|---|---|
| **Handlebars** | Logicless, sûr par défaut, extensions possibles, widely adopted | Nécessite des helpers pour logique complexe |
| **Nunjucks** | Riche, filters puissants, héritage de templates | Plus permissif, peut autoriser code arbitraire si mal configuré |
| **Mustache** | Très simple, strictement logicless | Limité pour des conditions ou répétitions avancées |
| **EJS** | JavaScript natif, très flexible | Autorise code arbitraire, moins sûr par défaut |
| **Template literals ES6** | Natif, aucune dépendance | Pas de validation, pas de sécurité, pas de logique déclarative |

**Recommandation argumentée :**

Handlebars est recommandé pour :
- sa simplicité et son caractère logicless (séparation stricte logique/présentation) ;
- son adoption large et sa maintenance active ;
- sa sécurité par défaut (échappement HTML automatique, désactivable pour code source) ;
- sa compatibilité avec des helpers personnalisés pour conditions métier ;
- son déterminisme strict.

Nunjucks est une alternative viable si des filtres avancés sont nécessaires, à condition de désactiver l'exécution de code arbitraire.

**Conséquences sur les autres contrats :**

- les templates doivent être écrits en syntaxe Handlebars (ou Nunjucks) ;
- les helpers personnalisés doivent être déterministes, sans effet de bord et sans accès aux secrets ;
- le moteur doit être configuré en mode strict (pas d'évaluation de code arbitraire) ;
- la validation du contexte reste obligatoire avant rendu.

**Statut : À VALIDER**

### 7.2 Syntaxe et règles d'interpolation (Handlebars)

**Note préliminaire :** Cette section décrit la syntaxe Handlebars en supposant que ce moteur soit validé comme décision finale. Si un autre moteur est retenu, la syntaxe devra être adaptée. Les règles de sécurité contextuelle et d'encodage de cette section restent normatives quel que soit le moteur retenu.

Syntaxe de base Handlebars :

```handlebars
{{! Interpolation simple d'un identifiant}}
{{project.language}}

{{! Condition - Handlebars n'accepte pas d'expressions JavaScript}}
{{! Les helpers doivent être utilisés pour les comparaisons}}
{{#if config.api.version}}
const version = '{{escapeJsString config.api.version}}';
{{else}}
const version = 'v1';
{{/if}}

{{! Répétition - distinction nom de package npm / identifiant local JS}}
{{#each dependencies.packages}}
const {{this.localId}} = require('{{escapeJsString this.packageName}}');
{{/each}}

{{! Helper personnalisé pour construction de chemin, encodé pour une chaîne JS}}
const controllerPath = '{{escapeJsString (pathJoin architecture.paths.controllers feature.name)}}';

{{! Helper personnalisé pour comparaison}}
{{#eq project.language 'typescript'}}
import { Request, Response } from 'express';
{{else}}
/** @typedef {import('express').Request} Request */
{{/eq}}
```

**Note de sécurité :** l'exemple `const version = '{{escapeJsString config.api.version}}';` illustre l'interpolation obligatoire via `escapeJsString` pour les chaînes littérales. L'exemple de dépendances distingue le nom réel du package npm (`this.packageName`), interpolé avec `escapeJsString` dans la chaîne littérale passée à `require()`, de l'identifiant local JavaScript (`this.localId`), validé comme identifiant par le contexte. Cette distinction est nécessaire car un nom de package npm (par exemple, `lodash-es` ou `@scope/package`) n'est pas nécessairement un identifiant JavaScript valide. Le `localId` est obtenu par transformation déterministe du `packageName` (voir §7.4 pour la règle complète) et garanti unique dans l'ensemble des dépendances.

La validation d'un chemin par le planificateur (§9.3) ne dispense **jamais** de `escapeJsString` : un chemin relatif normalisé peut contenir une apostrophe (`'`), un guillemet (`"`) ou un antislash, caractères qui termineraient ou altéreraient une chaîne littérale JavaScript/TypeScript. La validation physique du chemin et son encodage dans le code source sont deux étapes distinctes (§7.3).

Règles :

- les variables sont référencées par leur chemin dans le contexte (`project.language`, `config.api.prefix`) ;
- les conditions utilisent `{{#if variable}}`, `{{else}}`, `{{/if}}` pour tester la véracité d'une variable ;
- **Handlebars n'accepte pas d'expressions JavaScript** (`===`, `||`, etc.) dans les blocs de condition ;
- les comparaisons nécessitent des helpers dédiés (par exemple, `{{#eq a b}}` pour tester l'égalité) ;
- les répétitions utilisent `{{#each}}`, `{{/each}}` avec accès à `{{this}}`, `{{@index}}`, `{{@key}}` ;
- les helpers personnalisés sont invoqués par `{{helperName arg1 arg2}}` ;
- l'échappement HTML est désactivé pour les templates de code source via triple-stache `{{{variable}}}` ou configuration globale ;
- les commentaires Handlebars `{{! comment }}` ne sont pas inclus dans la sortie.

**Contextes d'interpolation et règles de sécurité :**

L'interpolation d'une variable dans un template peut se produire dans différents contextes syntaxiques du code généré. Chaque contexte exige des règles de validation et d'échappement spécifiques.

| Contexte | Exemple | Validation requise | Échappement/Helper |
|---|---|---|---|
| **Identifiant** (variable, fonction, classe) | `const {{featureName}} = ...` | Format `^[a-zA-Z_$][a-zA-Z0-9_$]*$` ; rejet déterministe des mots réservés JS/TS selon la liste de §7.4 étape 6 | Aucun (validation seule ; aucun renommage implicite) |
| **Chemin de fichier dans une chaîne littérale** | `import { ... } from '{{escapeJsString modulePath}}'` | Validation physique du chemin par le planificateur (§9.3) **puis** encodage pour le contexte syntaxique | `escapeJsString` obligatoire dans `'...'` ou `"..."` |
| **Chaîne littérale JS/TS** | `const msg = '{{escapeJsString description}}'` | Type `string` validé ; aucune hypothèse sur les caractères | Helper `escapeJsString` obligatoire |
| **Valeur numérique** | `const timeout = {{config.timeout}}` | Type `number` validé par contexte (§6.5) | Aucun (validation de type) |
| **Valeur booléenne** | `const enabled = {{config.enabled}}` | Type `boolean` validé par contexte (§6.5) | Aucun (validation de type) |
| **Tableau ou objet JSON** | `const opts = {{json config.options}}` | Structure validée par contexte ; sérialisation JSON déterministe | Helper `json` si nécessaire |

**Validation physique d'un chemin et encodage dans le code source :**

Un chemin relatif normalisé est un chemin physique valide ; il n'est pas pour autant sûr dans une chaîne littérale. Les caractères autorisés par le système de fichiers — notamment l'apostrophe (`'`) et, selon les plateformes, le guillemet (`"`) — peuvent terminer la chaîne ou introduire des échappements. La validation du planificateur (§9.3) ne protège que contre le path traversal, les chemins absolus et les fichiers réservés ; elle ne constitue **pas** une protection contre l'injection dans une chaîne JavaScript/TypeScript.

Par conséquent, tout chemin interpolé dans une chaîne littérale — argument de `require()` en CommonJS, spécificateur de `import`, `export ... from` ou `import()` en ESM — **doit** passer par `escapeJsString`. Cette règle s'applique après la validation physique du chemin et ne la remplace pas.

**Responsabilités par acteur :**

- **Validateur de contexte (§6.5)** : valide les types, formats et contraintes des variables **avant** le rendu ; refuse toute variable ne respectant pas son schéma déclaré.
- **Helpers d'échappement** : transforment les valeurs validées pour garantir leur insertion sûre dans le contexte cible (par exemple, `escapeJsString` pour chaînes littérales et chemins interpolés dans une chaîne).
- **Moteur de rendu** : applique les helpers invoqués ; **ne réalise aucune validation de sécurité** ; dépend entièrement du contexte validé et des helpers fournis.
- **Planificateur (§9.3)** : valide et normalise les chemins de fichiers **avant** de les fournir au contexte ; refuse tout chemin absolu, traversal ou hors racine. Cette validation physique ne dispense jamais de l'encodage contextuel (`escapeJsString`) lorsque le chemin est inséré dans une chaîne littérale.

**Principe fondamental :**

La désactivation de l'échappement HTML ne signifie **jamais** que les valeurs peuvent être interpolées sans validation ni protection contextuelle. Chaque variable interpolée doit respecter les règles du contexte syntaxique où elle apparaît.

**Helpers personnalisés obligatoires :**

Le système de templates doit fournir au minimum les helpers suivants :

| Helper | Signature | Rôle | Déterministe |
|---|---|---|---|
| `eq a b` | Teste l'égalité stricte `a === b` | Comparaisons | Oui |
| `ne a b` | Teste la non-égalité `a !== b` | Comparaisons | Oui |
| `and a b` | Retourne `a && b` | Logique | Oui |
| `or a b` | Retourne `a \|\| b` | Logique | Oui |
| `not a` | Retourne `!a` | Négation | Oui |
| `pathJoin ...segments` | Joint des segments de chemin POSIX | Construction de chemins | Oui |
| `escapeJsString str` | Échappe les caractères spéciaux pour chaînes JS/TS | Échappement de chaînes littérales | Oui |
| `json value` | Sérialise en JSON avec ordre de clés stable | Structures complexes | Oui |

**Contraintes sur les helpers personnalisés :**

- chaque helper est **déterministe** : même entrées → même sortie ;
- aucun helper ne peut lire `process.env`, invoquer `fs`, exécuter des commandes système ou accéder à des sources externes ;
- aucun helper ne peut exécuter de code arbitraire fourni par le contexte (`eval`, `Function()`, etc.) ;
- les helpers ne peuvent accéder qu'aux arguments explicitement fournis lors de l'invocation ;
- les helpers ne peuvent pas modifier le contexte de rendu ni avoir d'effets de bord observables.

**Validation des arguments de helpers :**

Les arguments fournis aux helpers proviennent exclusivement du contexte validé. Aucun argument ne peut contenir :
- de secret, token, mot de passe ou valeur `.env` ;
- de code JavaScript arbitraire destiné à être évalué ;
- de chemin absolu ou traversal non normalisé.

### 7.3 Échappement et prévention des injections

Les templates génèrent du **code source** (JavaScript, TypeScript), **pas du HTML**. L'échappement HTML par défaut d'Handlebars (`{{variable}}` échappe `<`, `>`, `&`, `"`, `'`) n'est **pas adapté** à la génération de code source.

**Principe fondamental :**

La désactivation de l'échappement HTML ne signifie **jamais** que les valeurs peuvent être interpolées directement sans validation ni protection contextuelle. Chaque variable doit respecter les contraintes du contexte syntaxique où elle est interpolée.

**Règles d'échappement pour la génération de code :**

1. **Désactivation de l'échappement HTML :** les templates de code source utilisent la triple-stache `{{{variable}}}` ou configurent Handlebars en mode « no escape » global.

2. **Validation en amont obligatoire :** toutes les valeurs interpolées proviennent exclusivement du contexte validé (§6) ; le validateur refuse toute variable ne respectant pas son schéma déclaré (type, format, contraintes).

3. **Échappement contextuel obligatoire pour chaînes littérales :** toute interpolation dans une chaîne littérale JavaScript/TypeScript **doit** utiliser le helper `escapeJsString` pour prévenir les injections.

   ```handlebars
   {{! INCORRECT — injection possible si description contient ' ou " }}
   const message = '{{feature.description}}';
   
   {{! CORRECT — échappement contextuel appliqué }}
   const message = '{{escapeJsString feature.description}}';
   ```

4. **Pas d'échappement pour identifiants validés :** les identifiants (noms de variables, fonctions, classes) sont validés par le contexte : format `^[a-zA-Z_$][a-zA-Z0-9_$]*$` et absence de mot réservé JavaScript/TypeScript au sens de la liste exhaustive de §7.4 étape 6 (comparaison exacte, sensible à la casse). Un identifiant qui ne satisfait pas ces règles est refusé avec `TEMPLATE_VARIABLE_CONSTRAINT_VIOLATED` ; le validateur ne le renomme pas implicitement. Les identifiants dérivés (`localId`) suivent la transformation déterministe de §7.4, qui préfixe les mots réservés par `_`.

   ```handlebars
   {{! Identifiant validé en amont — interpolation directe sûre }}
   const {{featureName}}Service = ...
   ```

5. **Chemins : validation physique et encodage contextuel distincts :** les chemins de fichiers sont normalisés et validés par le planificateur (§9.3) avant d'être fournis au contexte. Cette validation garantit qu'un chemin reste sous la racine et ne cible pas de fichier réservé ; elle **ne garantit pas** qu'il est sûr dans une chaîne littérale. Tout chemin interpolé dans une chaîne JavaScript/TypeScript — argument de `require()` en CommonJS, spécificateur de `import`, `export ... from` ou `import()` en ESM — **doit** utiliser `escapeJsString`.

   ```handlebars
   {{! CommonJS — chemin encodé pour la chaîne littérale }}
   const controller = require('{{escapeJsString modulePath}}');

   {{! ESM — chemin encodé pour la chaîne littérale }}
   import { Controller } from '{{escapeJsString modulePath}}';
   ```

6. **Pas d'échappement pour valeurs typées :** les valeurs numériques et booléennes sont validées par le contexte (§6.5) et interpolées directement.

   ```handlebars
   {{! Valeur numérique validée — interpolation directe sûre }}
   const timeout = {{config.timeout}};
   
   {{! Valeur booléenne validée — interpolation directe sûre }}
   const enabled = {{config.enabled}};
   ```

**Helper `escapeJsString` : spécification détaillée**

**Type accepté :** `string` uniquement. Si la valeur n'est pas une chaîne, le helper lève une erreur `TEMPLATE_HELPER_TYPE_ERROR`.

**Comportement :**

- Échappe les caractères suivants pour garantir que le résultat peut être inséré dans une chaîne littérale JavaScript/TypeScript délimitée par `'` ou `"` sans en sortir :
  - `'` → `\'`
  - `"` → `\"`
  - `\` → `\\`
  - `\n` (line feed) → `\n`
  - `\r` (carriage return) → `\r`
  - `\t` (tab) → `\t`
  - `\b` (backspace) → `\b`
  - `\f` (form feed) → `\f`
  - Caractères de contrôle Unicode (U+0000 à U+001F, U+007F à U+009F) → `\uXXXX`
  - Séparateurs de ligne Unicode U+2028 et U+2029 → `\u2028` et `\u2029`

**Garanties :**

- Le résultat ne contient jamais de guillemet simple ou double non échappé.
- Le résultat ne contient jamais d'antislash non échappé.
- Le résultat ne contient jamais de retour à la ligne, de séparateur de ligne Unicode ou de caractère de contrôle non échappé.
- Le résultat peut être inséré dans `'...'` ou `"..."` sans altérer la structure syntaxique.

**Contexte d'utilisation :** `escapeJsString` produit une valeur destinée à être placée **entre** des délimiteurs `'...'` ou `"..."` déjà présents dans le template. Il ne produit pas les délimiteurs et ne doit pas être utilisé pour construire un template literal (backticks), contexte non supporté pour l'interpolation de valeurs non contrôlées.

**Limitation :** `escapeJsString` ne protège **pas** contre les injections dans d'autres contextes (expressions régulières, noms de propriétés dynamiques, template literals, `eval`, `Function()`). Ces contextes doivent être évités ou protégés par d'autres moyens.

**Pas de double échappement :** si une valeur a déjà été échappée en amont, elle ne doit **pas** être passée à `escapeJsString`, sous peine de double échappement ambigu. Le contexte validé ne doit fournir que des valeurs brutes.

**Règles de sécurité générales :**

- les valeurs interpolées proviennent exclusivement du contexte validé ;
- aucune interpolation de chaîne non contrôlée provenant d'une entrée utilisateur arbitraire ;
- les chemins de fichiers sont normalisés et validés avant interpolation, puis encodés avec `escapeJsString` lorsqu'ils apparaissent dans une chaîne littérale ;
- les noms de variables, fonctions et identifiants respectent les conventions JavaScript/TypeScript et sont validés par le contexte, y compris le rejet des mots réservés selon §7.4 étape 6 ;
- les helpers personnalisés ne permettent jamais l'injection de code arbitraire.

**Prévention des injections par type :**

- **Injection de code JavaScript :** les variables sont validées avant rendu ; aucune `eval`, `Function()` ou équivalent n'est autorisé dans les helpers ; les chaînes littérales, y compris les chemins de fichiers interpolés, utilisent `escapeJsString` obligatoirement.
- **Path traversal :** les chemins sont normalisés et validés par le planificateur avant d'être fournis au contexte (§9.3). Cette validation physique est distincte de l'encodage `escapeJsString` dans une chaîne littérale (§7.2, §9.3).
- **SQL injection :** non applicable (les templates ne génèrent pas de requêtes SQL directes ; Prisma et les query builders sont utilisés).
- **Command injection :** les templates ne génèrent pas de commandes shell ; `ProcessRunner` et `PackageManager` utilisent des APIs sans shell.
- **Template injection :** les templates sont des ressources internes du générateur (§11.4), jamais fournis par l'utilisateur ni téléchargés depuis un registre externe.

### 7.4 Gestion des conditions, répétitions, fragments et composants partagés

**Conditions :**

```handlebars
{{#eq project.language 'typescript'}}
import { Request, Response } from 'express';
{{else}}
/** @typedef {import('express').Request} Request */
/** @typedef {import('express').Response} Response */
{{/eq}}
```

**Répétitions avec validation contextuelle :**

```handlebars
{{! Chaque élément du tableau dependencies.packages est validé par le contexte }}
{{! this.packageName : nom réel du package npm (peut contenir -, @, /) }}
{{! this.localId : identifiant local JavaScript valide dérivé du packageName }}
{{#each dependencies.packages}}
const {{this.localId}} = require('{{escapeJsString this.packageName}}');
{{/each}}
```

**Note de sécurité :** les valeurs proviennent du contexte validé où `dependencies.packages` est un tableau de structures contrôlées. Le validateur garantit que :
- `packageName` est le nom réel du package npm (par exemple, `lodash-es`, `@types/node`) ;
- `localId` est un identifiant JavaScript valide (`^[a-zA-Z_$][a-zA-Z0-9_$]*$`), obtenu par transformation déterministe du `packageName` et garanti unique dans l'ensemble des dépendances.

**Règle de transformation `packageName` → `localId` :**

L'algorithme suivant est appliqué de façon déterministe pour transformer chaque `packageName` en `localId` valide. Deux implémentations conformes produisent exactement le même résultat pour le même ensemble de packages.

**Algorithme de transformation (appliqué séquentiellement) :**

1. **Normalisation du préfixe scope :**
   - Si `packageName` commence par `@` suivi d'au moins un caractère puis `/` : supprimer tout jusqu'à et incluant le premier `/`.
   - Exemple : `@types/node` → `node`, `@babel/core` → `core`, `@scope/sub/package` → `sub/package`.
   - Sinon : conserver `packageName` tel quel.

2. **Découpage en segments :**
   - Découper la chaîne résultante en segments en utilisant comme séparateurs : `-`, `/`, `.`, `@`, et tout caractère non-ASCII (Unicode > U+007F).
   - Les séparateurs consécutifs produisent des segments vides qui sont ignorés.
   - Exemple : `lodash-es` → `['lodash', 'es']`, `some--name` → `['some', 'name']`, `a.b/c-d` → `['a', 'b', 'c', 'd']`.

3. **Conversion en camelCase :**
   - Le premier segment est converti en minuscules (ASCII lowercase : `A-Z` → `a-z`).
   - Chaque segment suivant : première lettre en majuscule (ASCII uppercase), reste en minuscules.
   - Les segments vides sont ignorés.
   - Les caractères non-ASCII restants dans les segments sont supprimés.
   - Exemple : `['lodash', 'es']` → `lodashEs`, `['my', 'lib', 'v2']` → `myLibV2`.

4. **Validation du premier caractère :**
   - Si la chaîne résultante est vide ou commence par un caractère qui n'est ni lettre ASCII (`a-z`, `A-Z`), ni `_`, ni `$` : préfixer par `_`.
   - Exemple : `2048` → `_2048`, `123abc` → `_123abc`, chaîne vide → `_`.

5. **Validation des caractères suivants :**
   - Supprimer tout caractère qui n'est ni lettre ASCII (`a-z`, `A-Z`), ni chiffre ASCII (`0-9`), ni `_`, ni `$`.
   - Exemple : `my-id` (si `-` subsiste) → `myid`.

6. **Exclusion des mots réservés JavaScript/TypeScript :**
   - Liste exhaustive des mots réservés (ECMAScript 2023 + TypeScript 5.x) :
     `abstract`, `arguments`, `await`, `boolean`, `break`, `byte`, `case`, `catch`, `char`, `class`, `const`, `continue`, `debugger`, `default`, `delete`, `do`, `double`, `else`, `enum`, `eval`, `export`, `extends`, `false`, `final`, `finally`, `float`, `for`, `function`, `goto`, `if`, `implements`, `import`, `in`, `instanceof`, `int`, `interface`, `let`, `long`, `native`, `new`, `null`, `package`, `private`, `protected`, `public`, `return`, `short`, `static`, `super`, `switch`, `synchronized`, `this`, `throw`, `throws`, `transient`, `true`, `try`, `typeof`, `var`, `void`, `volatile`, `while`, `with`, `yield`, `as`, `any`, `async`, `constructor`, `declare`, `get`, `is`, `keyof`, `module`, `namespace`, `never`, `readonly`, `require`, `number`, `object`, `set`, `string`, `symbol`, `type`, `undefined`, `unique`, `unknown`, `from`, `of`, `target`.
   - Cette liste est la **référence normative unique** pour la détection des mots réservés dans le présent document, y compris pour la validation des identifiants génériques (§7.2, §7.3).
   - Si le résultat correspond exactement (comparaison sensible à la casse) à une entrée de cette liste : préfixer par `_`.
   - Exemple : `import` → `_import`, `const` → `_const`, `type` → `_type`.

7. **Résolution des collisions :**
   - Construire un ensemble (set) `usedIds` initialement vide.
   - Pour chaque package dans le tableau `dependencies.packages` trié par ordre lexicographique croissant de `packageName` (comparaison octet par octet, Unicode code points croissants, sans considération de locale) :
     - Appliquer les étapes 1 à 6 pour obtenir un candidat `localId`.
     - Si `candidat` existe déjà dans `usedIds` :
       - Initialiser `suffix = 2`.
       - Tant que `candidat_suffix` existe dans `usedIds` : incrémenter `suffix`.
       - Utiliser `candidat_suffix` comme `localId` final (suffixe concaténé directement sans séparateur).
     - Ajouter le `localId` final à `usedIds`.
   - Exemple : `@scope/lodash` → `lodash` (après suppression du préfixe) et `lodash` → `lodash` produisent le même candidat. Après tri lexicographique (`@scope/lodash` vient avant `lodash`), le premier conserve `lodash`, le second devient `lodash2`.

**Garantie d'unicité :** chaque `localId` est garanti unique dans l'ensemble des dépendances. Le tri lexicographique de `packageName` assure que l'ordre de traitement est déterministe et indépendant de l'environnement ou de la locale.

**Comportement en cas de collision :** aucune erreur bloquante n'est levée ; la résolution par suffixe garantit qu'un `localId` unique est toujours produit pour chaque package.

**Exemples de transformation :**

| `packageName` | Étape 1 | Étape 2 | Étape 3 | Étapes 4-5 | Étape 6 | Étape 7 (si collision) | `localId` final |
|---|---|---|---|---|---|---|---|
| `lodash-es` | `lodash-es` | `['lodash', 'es']` | `lodashEs` | `lodashEs` | `lodashEs` | — | `lodashEs` |
| `@types/node` | `node` | `['node']` | `node` | `node` | `node` | — | `node` |
| `@babel/core` | `core` | `['core']` | `core` | `core` | `core` | — | `core` |
| `import` | `import` | `['import']` | `import` | `import` | `_import` | — | `_import` |
| `2048-game` | `2048-game` | `['2048', 'game']` | `2048Game` | `_2048Game` | `_2048Game` | — | `_2048Game` |
| `const` | `const` | `['const']` | `const` | `const` | `_const` | — | `_const` |
| `my--lib` | `my--lib` | `['my', 'lib']` | `myLib` | `myLib` | `myLib` | — | `myLib` |
| `@scope/lodash` (traité en premier) | `lodash` | `['lodash']` | `lodash` | `lodash` | `lodash` | — | `lodash` |
| `lodash` (collision avec ci-dessus) | `lodash` | `['lodash']` | `lodash` | `lodash` | `lodash` | `lodash2` | `lodash2` |
| `a.b/c-d` | `a.b/c-d` | `['a', 'b', 'c', 'd']` | `aBCD` | `aBCD` | `aBCD` | — | `aBCD` |
| `` (chaîne vide) | `` | `[]` | `` | `_` | `_` | — | `_` |

**Fragments (partials) :**

Les fragments sont des sous-templates réutilisables :

```handlebars
{{> jsdoc-header}}

function verifyEmail(req, res) {
  // ...
}
```

Le partial `jsdoc-header` est défini séparément et inclus via `{{> partialName}}`.

**Composants partagés :**

Les composants partagés entre fonctionnalités (par exemple, `auth.routes`, `error-handler.middleware`) utilisent des templates dédiés identifiés par `sharedBy: ['registration', 'login', 'email-verification']`.

### 7.5 Encodage et normalisation des contenus

**Encodage :** les templates sources et les contenus générés sont encodés en UTF-8 sans BOM. Un BOM dans un template source est une erreur de template (`TEMPLATE_SYNTAX_ERROR`) ; il n'est jamais transmis au staging.

**Principe :** en attendant la validation de la décision ouverte §15.4 sur l'indentation et le formatage post-rendu, la normalisation post-rendu de la v1.0 est volontairement limitée à des transformations **lexicalement sûres et déterministes**. Elle ne parse pas le code généré et ne réécrit ni la syntaxe ni la sémantique. Les conventions stylistiques détectées (guillemets, virgules finales, indentation) sont fournies aux templates comme entrées de contexte, mais ne sont pas appliquées par une réécriture générique.

**Transformations appliquées (dans cet ordre) :**

1. **Fins de ligne :** toutes les séquences CRLF (`\r\n`) et CR (`\r`) sont converties en LF (`\n`). La sortie de la v1.0 est toujours en LF ; aucun CRLF n'est émis, même si la convention détectée par `ProjectContext` est CRLF. La priorité est : LF canonique > convention détectée.
2. **Espaces de fin de ligne :** les espaces (`U+0020`) et tabulations (`U+0009`) en fin de ligne sont supprimés. Les templates ne doivent pas dépendre d'espaces de fin de ligne significatifs ; une telle dépendance est un défaut de template. Si un template doit produire une chaîne contenant des espaces de fin de ligne significatifs, il doit les encoder explicitement (`\x20`, `\t`, `\n`, `\r\n`) plutôt que de les placer littéralement en fin de ligne.
3. **Trailing newline :** le contenu se termine par exactement un LF. Si le contenu ne se termine pas par LF, un LF est ajouté ; les LF excédentaires en fin de fichier sont ramenés à un seul.

**Transformations explicitement exclues de la v1.0 :**

- **Indentation :** l'indentation est produite par les templates et **conservée telle quelle** ; le normaliseur ne réindente pas le contenu. Un template peut adapter son indentation pendant le rendu à partir de `ProjectContext.conventions.indentation`, de façon déterministe, mais aucune transformation post-rendu ne modifie l'indentation.
- **Guillemets :** aucune unification générique de `'` vers `"` ou inversement. Les templates doivent produire le style attendu ; une réécriture globale pourrait modifier des chaînes, des clés ou des expressions et n'est pas autorisée.
- **Virgules finales :** aucun ajout ou suppression générique. Les templates doivent produire la forme attendue ; une réécriture pourrait modifier la sémantique (par exemple, dans les littéraux de tableau ou d'objet) et n'est pas autorisée.
- **Formatage syntaxique externe :** Prettier, ESLint `--fix` et tout autre formateur ne font pas partie du contrat v1.0. Leur invocation éventuelle relève de la décision ouverte §15.4.

**Conséquences :**

- La normalisation garantit un encodage et des fins de ligne déterministes, ainsi que l'absence d'espaces de fin de ligne et un trailing newline unique.
- Elle **ne garantit pas** la conformité stylistique complète du code généré (guillemets, virgules finales, indentation). Cette conformité relève de la rédaction des templates et des tests de variantes (§14.5).
- L'empreinte SHA-256 est calculée sur les octets UTF-8 exacts du contenu **après** ces transformations, c'est-à-dire sur les octets exactement transmis au staging (§10.2, §10.4).

### 7.6 Déterminisme du rendu

Le rendu est **strictement déterministe** : pour un même template, contexte et configuration, le contenu généré est toujours identique bit à bit.

Garanties :

- aucune source d'aléatoire (`Math.random`, `crypto.randomBytes`) ;
- **aucune valeur horodatée** : les timestamps, `Date.now()`, `new Date()` sont interdits dans les templates et les helpers ;
- les tableaux sont triés selon un ordre stable avant interpolation ;
- les objets sont sérialisés avec un ordre de clés stable ;
- les helpers personnalisés sont déterministes et sans effet de bord ;
- le moteur de rendu n'introduit aucune variabilité (par exemple, ordre d'évaluation asynchrone).

**Le contexte de rendu ne contient aucune valeur volatile :**

- le champ `environment.generatedAt` (§6.7) contient un horodatage UTC, mais **ce champ n'est jamais interpolé dans les templates** ; il est réservé aux métadonnées de transaction (journal, manifeste) et n'affecte pas le contenu généré.
- les identifiants générés (UUIDs, secrets) ne proviennent **jamais** des templates. Ils sont générés par la configuration initiale et écrits dans `.env` par le moteur de configuration, **en dehors du système de templates**.

Cette garantie permet la reproductibilité stricte (§10.1) et le calcul fiable des empreintes SHA-256 (§10.4).

### 7.7 Comportement face aux variables inutilisées, références inconnues ou erreurs de syntaxe

| Cas | Comportement |
|---|---|
| Variable déclarée mais non utilisée dans le template | Toléré ; aucune erreur |
| Référence à une variable absente du contexte | Erreur `TEMPLATE_VARIABLE_UNDEFINED` ; rendu avorté |
| Erreur de syntaxe Handlebars | Erreur `TEMPLATE_SYNTAX_ERROR` ; rendu aborté |
| Helper inconnu | Erreur `TEMPLATE_HELPER_UNKNOWN` ; rendu aborté |
| Erreur d'exécution dans un helper | Erreur `TEMPLATE_HELPER_EXECUTION_FAILED` ; rendu aborté |

Aucune sortie partielle ou corrompue n'est produite en cas d'erreur.

## 8. Variantes de génération

Les templates prennent en charge les variantes validées par [`compatibility.md`](../product/compatibility.md) et [`architecture-conventions.md`](../architecture/architecture-conventions.md).

### 8.1 JavaScript et TypeScript

Les templates adaptent leur sortie selon `project.language` :

| Élément | JavaScript | TypeScript |
|---|---|---|
| Imports | `const express = require('express');` | `import express from 'express';` (selon système de modules) |
| Types | JSDoc `/** @typedef {import('express').Request} Request */` | Types natifs `req: Request` |
| Extensions | `.js` | `.ts` |
| Configuration | Pas de `tsconfig.json` | Génération ou mise à jour de `tsconfig.json` |

### 8.2 CommonJS et ESM

Les templates adaptent leur sortie selon `project.moduleSystem` :

| Élément | CommonJS | ESM |
|---|---|---|
| Imports | `const express = require('express');` | `import express from 'express';` |
| Exports | `module.exports = { ... };` | `export { ... };` ou `export default ...;` |
| Extensions | `.js` (ou `.cjs` explicite si `package.json` a `"type": "module"`) | `.mjs` ou `.js` si `package.json` a `"type": "module"` |
| Chargement dynamique | `require()` | `await import()` |

**Note :** la dépendance `jose` est ESM-first. Les templates CommonJS utilisent `await import('jose')` si nécessaire.

### 8.3 Architecture Layered et Feature-based

Les templates adaptent les chemins selon `architecture.style` :

**Layered :**

```text
src/
  controllers/
    email-verification.controller.js
  services/
    email-verification.service.js
  repositories/
    email-verification.repository.js
```

**Feature-based :**

```text
src/
  modules/
    auth/
      controllers/
        email-verification.controller.js
      services/
        email-verification.service.js
      repositories/
        email-verification.repository.js
```

Les chemins sont calculés par la fonction `targetPath` du template selon le contexte.

### 8.4 Conventions de nommage et chemins personnalisables

Les conventions suivent [`architecture-conventions.md`](../architecture/architecture-conventions.md) §6 :

- **Format de fichier :** `nomFonctionnel.nomCouche.ext`
- **Dossiers :** pluriels (`controllers/`, `services/`)
- **Suffixe de couche :** singulier (`.controller.js`, `.service.js`)

Les chemins sont personnalisables via `config.paths.*` dans D1 :

```json
{
  "paths": {
    "controllers": "src/controllers",
    "services": "src/services",
    "tests": "tests"
  }
}
```

Les templates utilisent `architecture.paths.controllers`, `architecture.paths.services`, etc., fournis par le contexte validé.

### 8.5 Configuration et conventions du projet cible

Les conventions détectées sont fournies par `ProjectContext.conventions` et servent d'**entrées** aux templates :

- indentation (espaces ou tabulations, taille) ;
- quote style (`'` ou `"`) ;
- trailing comma (activé ou désactivé) ;
- trailing newline (présent ou absent) ;
- line endings (LF ou CRLF détectés).

La v1.0 applique uniquement les transformations post-rendu limitées de §7.5 et §10.2 : fins de ligne LF, suppression des espaces de fin de ligne et trailing newline unique. L'indentation, le style de guillemets et les virgules finales ne sont **pas** réécrits par le normaliseur ; les templates doivent produire les conventions attendues lors du rendu. Les conventions détectées de fins de ligne CRLF ou d'absence de trailing newline ne sont pas appliquées en v1.0 ; elles restent des entrées informatives et leur prise en charge éventuelle relève de la décision ouverte §15.4. Aucun formateur externe n'est invoqué.

### 8.6 Cohérence avec `architecture-conventions.md` et `compatibility.md`

Les variantes générées doivent respecter :

- les responsabilités des couches (§4 de `architecture-conventions.md`) ;
- les interdictions de branches métier dans les services (§4) ;
- les graphes de dépendances acycliques (§5) ;
- les conventions de nommage (§6) ;
- les enveloppes JSON de succès et d'erreur (§9, §10) ;
- les versions de runtime, gestionnaires et dépendances (§1 à §5 de `compatibility.md`).

Toute divergence constitue un bug de template.

## 9. Fichiers générés et chemins

### 9.1 Identification logique des fichiers produits

Chaque fichier généré possède un **identifiant logique stable** dérivé de l'identifiant du template et du contexte.

Format : chaîne ASCII conforme à `^[a-z][a-z0-9]*(?:[.-][a-z0-9]+)*$`, longueur maximale 128 caractères.

Exemples :
- `email-verification.controller`
- `email-verification.service`
- `email-verification.controller.test`
- `auth.routes`
- `app.entry`

Règles :

- l'identifiant logique reste stable même si le chemin physique change (par exemple, refactoring de `src/controllers/` vers `src/modules/auth/controllers/`) ;
- il est unique parmi tous les fichiers suivis par le manifeste ;
- il devient le `files[].id` du manifeste D2 ;
- il permet de retrouver un fichier suivi indépendamment de sa localisation physique.

### 9.2 Résolution des chemins physiques

Le chemin physique est calculé par la fonction `targetPath` du template :

```js
{
  id: 'email-verification.controller',
  targetPath: (context) => {
    const { architecture, feature } = context;
    if (architecture.style === 'layered') {
      return `${architecture.paths.controllers}/${feature.name}.controller.${architecture.extension}`;
    } else { // feature-based
      return `${architecture.paths.modules}/auth/controllers/${feature.name}.controller.${architecture.extension}`;
    }
  }
}
```

Le chemin retourné est :

- **relatif** à la racine du projet (`ProjectContext.project.rootPath`) ;
- **normalisé** : séparateur POSIX `/`, sans slash initial ni final, sans segment vide, `.` ou `..` ;
- **unique** parmi les fichiers générés par l'opération courante ;
- **validé** avant d'être inscrit dans le plan.

La normalisation du chemin physique est indépendante de son encodage dans le code source : un chemin valide peut contenir une apostrophe et doit être encodé avec `escapeJsString` lorsqu'il est inséré dans une chaîne littérale (§7.2, §7.3).

### 9.3 Règles de construction et validation des chemins

Règles de construction :

- les chemins sont construits à partir de variables validées du contexte ;
- les chemins ne contiennent ni caractères de contrôle, ni caractères interdits par les systèmes de fichiers courants (`\0`, `<`, `>`, `:`, `"`, `|`, `?`, `*` sur Windows) ;
- les segments ne commencent ni ne finissent par un point (sauf extension) ;
- les noms respectent les conventions du projet (casse, séparateurs).

Règles de validation (effectuées par le planificateur) :

- le chemin reste sous la racine du projet (pas de `..` permettant de sortir) ;
- le chemin ne cible pas les répertoires interdits : `.git/`, `node_modules/`, `.authblueprint/` ;
- le chemin ne cible pas les fichiers réservés : `authblueprint.manifest.json`, `authblueprint.config.json`, `.env`, `.env.*`, `package.json`, lockfiles ;
- le chemin n'entre pas en collision avec un autre fichier généré par la même opération ;
- le chemin ne traverse pas de lien symbolique.

La validation physique du chemin ne restreint pas les caractères au-delà de ce qui est nécessaire au système de fichiers : notamment, une apostrophe (`'`) peut être valide dans un nom de fichier POSIX. Elle ne doit donc jamais être considérée comme une protection contre l'injection dans une chaîne littérale. Tout chemin interpolé dans une chaîne JavaScript/TypeScript doit passer par `escapeJsString`, en CommonJS comme en ESM (§7.2, §7.3).

Une validation échouée lève `TEMPLATE_PATH_INVALID` ou `TEMPLATE_PATH_COLLISION`.

### 9.4 Prévention des traversées de répertoires (path traversal)

Les chemins sont normalisés et validés **avant** toute écriture.

Protections :

- les segments `..` sont interdits ;
- les chemins absolus sont refusés ;
- les liens symboliques ne sont jamais suivis pour les mutations ;
- les chemins calculés sont comparés avec la racine du projet : un chemin résolu hors racine est refusé.

Exemple de chemin refusé :

```text
src/../../../etc/passwd
```

Normalisation : `etc/passwd` (hors racine) → Erreur `TEMPLATE_PATH_INVALID`.

### 9.5 Protection des chemins réservés

Les chemins suivants sont réservés et ne peuvent jamais être ciblés par un template :

- `.git/` et tout sous-chemin ;
- `node_modules/` et tout sous-chemin ;
- `.authblueprint/` et tout sous-chemin ;
- `authblueprint.manifest.json` ;
- `authblueprint.config.json` ;
- `.env`, `.env.local`, `.env.*` ;
- `package.json` ;
- `package-lock.json`, `npm-shrinkwrap.json`, `pnpm-lock.yaml`, `yarn.lock`.

Les fichiers `authblueprint.config.json` et `authblueprint.manifest.json` sont gérés par des actions dédiées du plan (D1/D2), **pas par des templates de fichiers générés**.

### 9.6 Gestion des collisions de chemins

Une collision survient lorsque deux templates calculent le même `targetPath` pour un contexte donné.

Détection :

- le planificateur collecte tous les `targetPath` calculés ;
- il détecte les doublons ;
- il signale une collision comme conflit bloquant.

Résolution :

- soit l'utilisateur modifie la configuration pour personnaliser les chemins ;
- soit les templates sont corrigés pour éviter la collision ;
- aucune écriture partielle n'est autorisée.

Codes d'erreur :

- `TEMPLATE_PATH_COLLISION` : deux templates ciblent le même chemin.
- `TEMPLATE_PATH_AMBIGUOUS` : un chemin est ambigu (par exemple, casse différente sur un système insensible à la casse).

### 9.7 Relation entre identifiant logique, chemin physique, template source et manifeste

| Élément | Rôle | Stabilité |
|---|---|---|
| Identifiant logique (`files[].id`) | Identifie un fichier suivi indépendamment de son chemin | Stable ; ne change jamais sauf refactoring majeur |
| Chemin physique (`files[].path`) | Localise le fichier dans le projet | Peut changer (refactoring, personnalisation) |
| Template source (`files[].templates[]`) | Identifie les templates ayant contribué au contenu | Stable tant que le fichier provient des mêmes templates |
| Empreinte (`files[].generatedSha256`) | Détecte les modifications manuelles | Change à chaque génération |

Le manifeste conserve ces quatre métadonnées pour permettre :

- la détection de fichiers déplacés (identifiant logique stable) ;
- la détection de modifications manuelles (empreinte) ;
- la traçabilité des versions de templates (templates source) ;
- la résolution des chemins personnalisés (chemin physique).

### 9.8 Gestion des fichiers partagés entre plusieurs fonctionnalités

Un fichier partagé est référencé par plusieurs fonctionnalités dans `files[].featureIds[]`.

Règles :

- un fichier partagé ne peut être supprimé que si plus aucune fonctionnalité installée ne le référence ;
- lors d'un `remove`, le planificateur vérifie `featureIds[]` et conserve le fichier si d'autres fonctionnalités le requièrent encore ;
- un fichier partagé modifié manuellement est protégé comme tout autre fichier suivi.

Exemple :

```json
{
  "id": "auth.routes",
  "path": "src/modules/auth/routes/auth.routes.js",
  "kind": "source",
  "origin": "created",
  "templates": [{"id": "auth.routes", "version": "1.0.0"}],
  "generatedSha256": "...",
  "featureIds": ["registration", "login", "email-verification", "refresh"]
}
```

Lors du retrait de `email-verification`, `auth.routes` reste suivi et conserve `featureIds: ["registration", "login", "refresh"]`.

## 10. Déterminisme et intégrité

### 10.1 Garanties de reproductibilité

Le système de templates garantit qu'un même template, contexte et configuration produisent **toujours** le même contenu exact, bit à bit.

Garanties :

- **Ordre stable des opérations :** les templates sont rendus dans un ordre déterministe (trié par identifiant logique).
- **Absence de dépendance à l'ordre d'exécution asynchrone :** le rendu est synchrone ou les promesses sont résolues dans un ordre stable.
- **Normalisation des contenus :** transformations lexicalement sûres et limitées de §10.2 (fins de ligne LF, suppression des espaces de fin de ligne, trailing newline unique) ; aucune réécriture de l'indentation, des guillemets, des virgules finales ou de la syntaxe.
- **Pas de métadonnées non déterministes dans le contenu généré :** aucun timestamp, UUID ou valeur aléatoire n'est interpolé dans les fichiers générés (§10.3).
- **Helpers déterministes :** les helpers personnalisés sont purs, sans effet de bord, sans accès à l'horloge ou au hasard (§7.2).
- **Contexte déterministe :** le contexte de rendu ne contient aucune valeur volatile affectant le contenu généré ; l'horodatage `environment.generatedAt` est réservé aux métadonnées de transaction (§6.7, §7.6).

Ces garanties permettent le calcul fiable des empreintes SHA-256 et la détection des modifications manuelles (§10.4).

### 10.2 Normalisation des contenus

Après le rendu, chaque contenu passe par la normalisation limitée définie en §7.5, en attendant la validation de la décision ouverte §15.4 sur l'indentation et le formatage post-rendu. L'ordre est normatif :

1. **Rendu** → contenu brut, encodé en UTF-8 sans BOM.
2. **Fins de ligne :** conversion de toute séquence CRLF ou CR en LF.
3. **Espaces de fin de ligne :** suppression des espaces et tabulations en fin de ligne.
4. **Trailing newline :** réduction à exactement un LF final (ajout si absent, suppression des LF excédentaires).
5. **Contenu normalisé** → octets UTF-8 exacts.
6. **Calcul SHA-256** sur ces octets exacts.
7. **Écriture dans le staging** de ces mêmes octets, sans transformation supplémentaire.

Règles :

- la sortie est toujours en LF en v1.0 ; CRLF n'est jamais émis ;
- l'indentation produite par les templates est conservée ; le normaliseur ne réindente pas ;
- les guillemets et les virgules finales ne sont pas réécrits ;
- aucun formateur syntaxique externe (Prettier, ESLint `--fix`) n'intervient dans ce pipeline ;
- aucune transformation n'est appliquée entre le calcul de l'empreinte et l'écriture dans le staging.

La normalisation garantit un résultat déterministe au niveau des octets et l'absence d'espaces de fin de ligne, mais **ne garantit pas** la conformité stylistique complète (indentation, guillemets, virgules finales). Cette conformité relève des templates et des tests de variantes.

L'empreinte SHA-256 est calculée sur les **octets UTF-8 exacts transmis au staging**, après normalisation complète (voir §10.4).

### 10.3 Gestion des métadonnées non déterministes

Les métadonnées non déterministes (timestamps, UUIDs, secrets) **ne doivent jamais** être interpolées dans les templates.

Règles :

- **Timestamps :** aucun `Date.now()`, `new Date()` ou équivalent dans les templates ou helpers. L'horodatage `environment.generatedAt` existe dans le contexte mais **n'est jamais utilisé pour interpolation** ; il est réservé aux métadonnées de journal et de manifeste (§6.7, §7.6).
- **UUIDs :** aucun `crypto.randomUUID()` ou équivalent dans les templates.
- **Secrets :** les secrets (JWT secrets, OTP hash secret) sont générés par le moteur de configuration lors de `init` et écrits dans `.env`, **jamais dans les templates**.

Les templates peuvent référencer les **noms** de variables d'environnement, pas leurs valeurs :

```js
// Correct :
const jwtSecret = process.env.JWT_ACCESS_SECRET;

// Incorrect :
const jwtSecret = '{{secrets.JWT_ACCESS_SECRET}}'; // Interdit
```

Cette séparation stricte garantit que le contenu généré reste déterministe et reproductible (§10.1).

### 10.4 Empreintes des contenus rendus

Chaque contenu rendu est suivi par son **empreinte SHA-256**.

Calcul :

- l'empreinte est calculée sur les octets UTF-8 exacts du contenu **après normalisation** (§7.5, §10.2), sans transformation ultérieure ;
- elle est calculée avant écriture dans le staging ;
- elle correspond exactement aux octets qui seront transmis au staging (`.authblueprint/transactions/<transactionId>/staged/`) ;
- elle est vérifiée après écriture (l'empreinte du fichier écrit doit correspondre) ;
- elle est inscrite dans le plan (`PlannedFileAction.targetSha256`) et le manifeste (`files[].generatedSha256`).

Rôle :

- détecte les modifications manuelles (empreinte actuelle ≠ empreinte attendue) ;
- garantit l'intégrité du staging (empreinte du fichier staged = empreinte calculée) ;
- permet la revalidation avant application (empreinte actuelle = empreinte attendue du plan).

### 10.5 Distinction entre identité du template et empreinte du fichier produit

| Élément | Identifie | Stabilité |
|---|---|---|
| Identifiant de template (`template.id`) | La ressource template dans le catalogue | Stable |
| Version de template (`template.version`) | La version du template | Incrémente selon SemVer |
| Identifiant logique de fichier (`files[].id`) | Le fichier suivi dans le manifeste | Stable |
| Empreinte de fichier (`files[].generatedSha256`) | Le contenu exact du fichier | Change à chaque génération |

Deux fichiers générés par des templates différents peuvent avoir la même empreinte (contenu identique), mais leurs identifiants logiques et leurs templates source diffèrent.

### 10.6 Alignement avec les contrats du manifeste et du ChangePlan

Le système de templates fournit au `ChangePlan` :

- `actionId` : identifiant unique de l'action dans le plan ;
- `type` : `create`, `replace`, `delete` ou `keep` ;
- `path` : chemin relatif normalisé ;
- `kind` : `source`, `test` ou `config` ;
- `content` : contenu UTF-8 exact rendu (ou `null` pour `delete`/`keep`) ;
- `templates` : tableau de `{ id, version }` des templates ayant contribué ;
- `expectedCurrentSha256` : empreinte de l'état actuel attendu (ou `null` pour `create`) ;
- `targetSha256` : empreinte du contenu cible (ou `null` pour `delete`/`keep`) ;
- `reasonCode` : code stable expliquant l'action.

Ces métadonnées sont ensuite transmises au manifeste par `ChangePlanner` selon le schéma D2.

## 11. Validation et sécurité

### 11.1 Validation des métadonnées du catalogue

Avant toute utilisation, le catalogue est validé :

- chaque `id` de template est unique et respecte le format requis ;
- chaque `version` est une version SemVer 2.0.0 exacte ;
- chaque `kind` vaut `source`, `test` ou `config` ;
- chaque `targetPath` est une fonction retournant un chemin valide ;
- chaque `requiredVariables` et `optionalVariables` est un tableau de chaînes non vides ;
- chaque `compatibleWith` contient des plages `cli` et `manifest` valides et non vides, sources normatives de la compatibilité (§5.2).

Une validation échouée lève `TEMPLATE_CATALOG_INVALID` et empêche le démarrage de la CLI.

### 11.2 Validation des variables et du contexte

Le validateur de contexte vérifie, **avant** chaque rendu :

- toutes les variables obligatoires sont présentes ;
- les types correspondent aux déclarations ;
- les contraintes sont respectées ;
- les valeurs par défaut sont appliquées ;
- aucune variable sensible (secrets, tokens) n'est présente.

Une validation échouée lève `TEMPLATE_CONTEXT_INVALID` avec le détail de la violation.

### 11.3 Validation des chemins et sorties

Le planificateur valide chaque `targetPath` calculé :

- le chemin est relatif, normalisé et sous la racine du projet ;
- le chemin ne traverse pas de lien symbolique ;
- le chemin ne cible pas les répertoires ou fichiers réservés ;
- le chemin ne présente pas de collision avec un autre fichier de l'opération ;
- la validation physique du chemin ne dispense pas de l'encodage `escapeJsString` lors de son interpolation dans une chaîne littérale (§7.2, §7.3).

Une validation échouée lève `TEMPLATE_PATH_INVALID` ou `TEMPLATE_PATH_COLLISION`.

### 11.4 Interdiction d'exécution arbitraire de code provenant des templates

Les templates sont des **ressources internes du générateur**, jamais fournis par l'utilisateur ni téléchargés depuis un registre externe.

Protections :

- les templates sont lus depuis le système de fichiers local du package CLI ;
- aucun template ne peut être fourni dynamiquement par l'utilisateur via une option CLI ;
- les helpers Handlebars sont déclarés statiquement dans le code du générateur ;
- aucun helper ne peut exécuter de code arbitraire fourni par le contexte de rendu.

### 11.5 Protection contre l'accès aux secrets

Les templates **ne peuvent jamais** :

- lire les fichiers `.env`, `.env.*` ;
- accéder à `process.env` directement ;
- interpoler des valeurs provenant de `authblueprint.config.json` marquées comme sensibles (clés commençant par `secret`, `password`, `token`, `key`, `auth`) ;
- accéder aux variables d'environnement arbitraires via un helper.

Les secrets nécessaires au code généré sont **référencés par nom**, jamais interpolés :

```js
// Correct :
const secret = process.env.JWT_ACCESS_SECRET;

// Incorrect :
const secret = '{{config.secrets.JWT_ACCESS_SECRET}}'; // Interdit
```

### 11.6 Protection contre les injections et écritures hors du répertoire cible

**Injection de code :**

- les variables sont validées avant rendu ;
- les chaînes littérales, y compris les chemins de fichiers interpolés en CommonJS comme en ESM, utilisent `escapeJsString` ;
- les helpers ne permettent pas l'évaluation de code arbitraire ;
- aucun `eval`, `Function()`, `new Function()` ou équivalent dans les helpers.

**Path traversal :**

- les chemins sont normalisés et validés avant écriture ;
- les segments `..` sont interdits ;
- les chemins absolus sont refusés ;
- les liens symboliques ne sont jamais suivis pour les mutations.

**Écriture hors du répertoire cible :**

- tous les chemins sont relatifs à `ProjectContext.project.rootPath` ;
- les chemins calculés sont vérifiés avant staging ;
- le moteur transactionnel B4 garantit que seuls les chemins autorisés sont écrits.

### 11.7 Limites de taille et de ressources

**Taille des templates :**

- un template ne doit pas excéder 1 MiB de contenu source (limite arbitraire pour détecter les templates anormalement volumineux).

**Taille des contenus générés :**

- un fichier généré ne doit pas excéder 10 MiB (limite arbitraire pour détecter les générations anormales).

**Nombre de templates par fonctionnalité :**

- une fonctionnalité ne doit pas déclarer plus de 100 templates (limite arbitraire pour détecter une configuration défectueuse).

Ces limites sont des garde-fous contre les bugs ; elles ne constituent pas des limites fonctionnelles strictes et peuvent être ajustées selon les besoins réels.

### 11.8 Gestion des templates invalides ou altérés

| Cas | Détection | Conséquence |
|---|---|---|
| Template manquant dans le catalogue | Résolution échoue | Erreur `TEMPLATE_NOT_FOUND` ; code de sortie `6` |
| Template avec métadonnées invalides | Validation du catalogue | Erreur `TEMPLATE_CATALOG_INVALID` ; CLI refuse de démarrer |
| Template avec syntaxe Handlebars invalide | Rendu échoue | Erreur `TEMPLATE_SYNTAX_ERROR` ; code de sortie `6` |
| Template altéré (empreinte modifiée) | Comparaison d'empreinte (si implémentée) | Avertissement ou erreur selon la gravité |

Les templates étant des ressources internes, leur altération relève d'un problème d'intégrité du package CLI et doit être signalée comme corruption.

## 12. Staging et intégration transactionnelle

### 12.1 Principe : le moteur de templates ne modifie jamais directement le projet cible

Le système de templates produit uniquement des **contenus rendus** destinés au staging B4.

Workflow :

1. `ChangePlanner` invoque le système de templates pour chaque fichier à générer.
2. Le système de templates rend le contenu et calcule son empreinte.
3. `ChangePlanner` inscrit le contenu dans une action `create` ou `replace` du plan.
4. `ChangeExecutor` écrit le contenu dans le staging B4.
5. `ChangeExecutor` vérifie l'empreinte du fichier staged.
6. `ChangeExecutor` applique les changements de façon transactionnelle.

Le système de templates **ne doit jamais** :

- écrire directement dans le projet via `FileSystem.writeFile` ;
- créer ou supprimer directement des fichiers ;
- modifier le manifeste ou la configuration.

### 12.2 Contenus rendus préparés dans le staging

Le moteur transactionnel B4 crée un répertoire de staging sous `.authblueprint/transactions/<transactionId>/staged/`.

Pour chaque action `create` ou `replace` :

1. le contenu rendu est écrit dans `staged/<actionId>` ;
2. l'empreinte SHA-256 est calculée et vérifiée contre `targetSha256` du plan ;
3. une divergence d'empreinte lève une erreur `TRANSACTION_STAGING_INTEGRITY_FAILED`.

Une fois tous les contenus staged et vérifiés, la phase de staging est terminée et le moteur passe à la revalidation.

### 12.3 Fichiers produits représentés dans les actions du ChangePlan

Chaque fichier généré par un template devient une action de type `create` ou `replace` dans `ChangePlan.actions.files[]`.

Schéma d'une action :

```js
{
  actionId: 'email-verification-controller-create',
  type: 'create',
  path: 'src/modules/auth/controllers/email-verification.controller.js',
  kind: 'source',
  content: '...', // Contenu UTF-8 exact rendu
  templates: [
    { id: 'email-verification.controller', version: '1.0.0' }
  ],
  expectedCurrentSha256: null,
  targetSha256: '9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08',
  reasonCode: 'FEATURE_CREATE'
}
```

Le planificateur remplit ces champs à partir des métadonnées fournies par le système de templates.

### 12.4 Validation et revalidation

**Validation lors de la planification :**

- le contexte de rendu est validé avant chaque appel au moteur de templates ;
- les chemins calculés sont validés avant inscription dans le plan ;
- les empreintes sont calculées et vérifiées lors du staging.

**Revalidation avant application :**

- le moteur transactionnel B4 relit l'état actuel des fichiers cibles ;
- il compare les empreintes actuelles avec `expectedCurrentSha256` du plan ;
- une divergence empêche l'application et déclenche le rollback.

### 12.5 Responsabilités respectives

| Composant | Responsabilité |
|---|---|
| Système de templates | Rend les contenus, calcule les empreintes, fournit les métadonnées |
| `ChangePlanner` | Construit le plan, inscrit les actions, valide les chemins |
| `ChangeExecutor` | Écrit dans le staging, revalide, applique, commit, rollback |
| Moteur transactionnel B4 | Garantit l'atomicité, la durabilité et la récupération |

### 12.6 ChangeExecutor : unique responsable de l'application des changements

Seul `ChangeExecutor` peut :

- écrire dans le staging ;
- créer, remplacer ou supprimer des fichiers du projet cible ;
- installer ou désinstaller des packages ;
- mettre à jour le manifeste et la configuration.

Le système de templates ne possède **aucun accès direct** à ces opérations.

### 12.7 Rollback et restauration régis par B4

En cas d'échec, d'interruption ou d'erreur de validation :

- `ChangeExecutor` déclenche le rollback selon les règles B4 §7 ;
- les fichiers sont restaurés à partir des sauvegardes conservées dans `.authblueprint/transactions/<transactionId>/backups/` ;
- le journal de transaction est consulté pour identifier les mutations effectuées ;
- seules les mutations de la transaction courante sont annulées.

Le système de templates **ne participe pas** au rollback : il a déjà fourni les contenus rendus au moment de la planification.

### 12.8 Échanges entre composants sans redéfinir le cycle transactionnel

Le système de templates expose une interface de rendu :

```js
/**
 * @typedef {Object} TemplateRenderInput
 * @property {string} templateId
 * @property {RenderContext} context
 */

/**
 * @typedef {Object} TemplateRenderOutput
 * @property {string} fileId Identifiant logique du fichier
 * @property {string} path Chemin relatif normalisé
 * @property {string} kind 'source', 'test' ou 'config'
 * @property {string} content Contenu UTF-8 exact
 * @property {Array<{id: string, version: string}>} templates
 * @property {string} targetSha256 Empreinte SHA-256 du contenu
 */

/**
 * @typedef {Object} TemplateEngine
 * @property {(input: TemplateRenderInput) => TemplateRenderOutput} render
 * @property {(featureId: string) => TemplateMetadata[]} getTemplatesForFeature
 */
```

`ChangePlanner` appelle `TemplateEngine.render` pour chaque fichier nécessaire, récupère les métadonnées et les inscrit dans le plan.

`ChangeExecutor` reçoit le plan contenant les contenus déjà rendus et les applique selon B4.

## 13. Erreurs et observabilité

### 13.1 Catégories d'erreurs propres au système de templates

| Code | Catégorie | Description |
|---|---|---|
| `TEMPLATE_NOT_FOUND` | Template inconnu | L'identifiant de template demandé n'existe pas dans le catalogue |
| `TEMPLATE_VERSION_INCOMPATIBLE` | Version incompatible | La version du template est incompatible avec la CLI ou le manifeste |
| `TEMPLATE_MANIFEST_INCOMPATIBLE` | Manifeste incompatible | Le template exige un schéma de manifeste non supporté |
| `TEMPLATE_MISSING_DEPENDENCY` | Dépendance manquante | Un template requis par une dépendance est absent |
| `TEMPLATE_CATALOG_INVALID` | Catalogue invalide | Les métadonnées du catalogue sont invalides |
| `TEMPLATE_METADATA_INVALID` | Métadonnées invalides | Les métadonnées d'un template sont invalides |
| `TEMPLATE_CONTEXT_INVALID` | Contexte invalide | Le contexte de rendu ne satisfait pas les exigences |
| `TEMPLATE_VARIABLE_MISSING` | Variable manquante | Une variable obligatoire est absente du contexte |
| `TEMPLATE_VARIABLE_TYPE_INVALID` | Type invalide | Une variable a un type incorrect |
| `TEMPLATE_VARIABLE_CONSTRAINT_VIOLATED` | Contrainte violée | Une variable ne respecte pas ses contraintes |
| `TEMPLATE_VARIABLE_UNKNOWN` | Variable inconnue | Une variable non déclarée est présente |
| `TEMPLATE_VARIABLE_UNDEFINED` | Référence indéfinie | Un template référence une variable absente |
| `TEMPLATE_SYNTAX_ERROR` | Erreur de syntaxe | La syntaxe Handlebars est invalide |
| `TEMPLATE_HELPER_UNKNOWN` | Helper inconnu | Un helper invoqué n'existe pas |
| `TEMPLATE_HELPER_EXECUTION_FAILED` | Erreur d'exécution | Un helper a levé une erreur |
| `TEMPLATE_RENDER_FAILED` | Erreur de rendu | Le rendu a échoué pour une raison technique |
| `TEMPLATE_PATH_INVALID` | Chemin invalide | Le chemin calculé est invalide ou hors racine |
| `TEMPLATE_PATH_COLLISION` | Collision de chemins | Deux templates ciblent le même chemin |
| `TEMPLATE_PATH_AMBIGUOUS` | Chemin ambigu | Le chemin présente une ambiguïté (casse, etc.) |
| `TEMPLATE_INTEGRITY_FAILED` | Intégrité échouée | L'empreinte du contenu rendu ne correspond pas |
| `TEMPLATE_DETERMINISM_VIOLATED` | Déterminisme violé | Le rendu a produit des contenus différents pour des entrées identiques |

### 13.2 Informations utiles par catégorie

Chaque erreur inclut :

- `code` : code stable en UPPER_SNAKE_CASE ;
- `message` : message non sensible destiné à l'utilisateur ;
- `details` : objet contenant des informations contextuelles :
  - `templateId` : identifiant du template concerné ;
  - `path` : chemin relatif concerné (si applicable) ;
  - `variable` : nom de la variable concernée (si applicable) ;
  - `constraint` : contrainte violée (si applicable) ;
  - `expected` : valeur attendue (si applicable) ;
  - `received` : valeur reçue (si applicable).

Exemple :

```js
{
  code: 'TEMPLATE_VARIABLE_MISSING',
  message: 'Required variable is missing from render context',
  details: {
    templateId: 'email-verification.controller',
    variable: 'project.language',
    requiredBy: 'template declaration'
  }
}
```

### 13.3 Conséquences par catégorie

| Catégorie | Conséquence | Code de sortie |
|---|---|---|
| Template inconnu/incompatible | Planification échoue, aucun plan généré | `6` |
| Métadonnées/catalogue invalides | CLI refuse de démarrer | `1` |
| Contexte/variables invalides | Planification échoue, aucun plan généré | `6` |
| Erreur de rendu | Planification échoue, aucun plan généré | `6` |
| Chemin invalide/collision | Planification échoue, aucun plan généré | `6` |
| Intégrité/déterminisme violé | Staging échoue, rollback déclenché | `6` |

Toutes ces erreurs sont **bloquantes** : aucun plan non exécutable n'est autorisé, aucune écriture partielle n'est effectuée.

### 13.4 Règles de non-divulgation

Les erreurs ne doivent **jamais** contenir :

- le contenu complet des fichiers générés ;
- les valeurs de secrets, tokens, mots de passe ou variables d'environnement ;
- les chemins absolus du système de fichiers de l'utilisateur (sauf la racine du projet pour contexte) ;
- les sorties brutes de processus externes ;
- les stack traces internes non expurgées en production.

Les messages d'erreur et `details` sont **publics** et peuvent être journalisés, affichés et transmis sans risque de fuite.

### 13.5 Correspondances avec les contrats d'erreurs B3 et B4

Le système de templates utilise les codes d'erreur B3 lorsqu'il invoque les ports :

- `FS_*` pour les erreurs de `FileSystem` ;
- `MANIFEST_*` pour les erreurs de `ManifestRepository` ;
- `LOGGER_*` pour les erreurs de `Logger`.

Les erreurs `TEMPLATE_*` sont spécifiques au système de templates et ne chevauchent pas les codes B3/B4.

Le planificateur traduit les erreurs de templates en conflits du plan lorsque cela est approprié (par exemple, `TEMPLATE_PATH_COLLISION` → conflit `PATH_COLLISION` dans le plan).

## 14. Tests et critères d'acceptation

### 14.1 Validation du catalogue

Tests requis :

- chaque template du catalogue est valide (métadonnées conformes, `id` unique, version SemVer) ;
- chaque template déclare ses variables obligatoires et facultatives ;
- chaque template calcule un `targetPath` valide pour tous les contextes supportés ;
- aucun identifiant de template n'est dupliqué ;
- les dépendances entre templates sont acycliques.

### 14.2 Validation des métadonnées

Tests requis :

- un template avec `id` invalide est refusé ;
- un template avec `version` invalide est refusé ;
- un template avec `kind` inconnu est refusé ;
- un template sans `requiredVariables` est refusé ;
- un template avec `compatibleWith` invalide est refusé.

### 14.3 Validation des variables

Tests requis :

- une variable obligatoire manquante lève `TEMPLATE_VARIABLE_MISSING` ;
- une variable de type invalide lève `TEMPLATE_VARIABLE_TYPE_INVALID` ;
- une variable hors contraintes lève `TEMPLATE_VARIABLE_CONSTRAINT_VIOLATED` ;
- une variable inconnue lève `TEMPLATE_VARIABLE_UNKNOWN` (ou avertissement selon configuration) ;
- les valeurs par défaut sont appliquées aux variables facultatives absentes.

### 14.4 Tests de déterminisme

Tests requis :

- pour un contexte identique, le même template produit toujours le même contenu exact ;
- les empreintes SHA-256 sont identiques pour des rendus successifs ;
- l'ordre des fichiers générés est déterministe (trié par identifiant logique) ;
- les helpers personnalisés sont déterministes et produisent les mêmes sorties pour les mêmes entrées.

### 14.5 Tests de variantes

Tests requis :

- JavaScript et TypeScript : les imports, types et extensions sont adaptés ;
- CommonJS et ESM : les exports et imports sont adaptés ;
- Layered et Feature-based : les chemins sont adaptés ;
- les conventions de nommage sont respectées ;
- les contenus générés sont syntaxiquement valides pour chaque variante.

### 14.6 Tests de chemins et collisions

Tests requis :

- un chemin absolu est refusé avec `TEMPLATE_PATH_INVALID` ;
- un chemin contenant `..` est refusé ;
- un chemin ciblant `.git/`, `node_modules/`, `.authblueprint/` est refusé ;
- un chemin ciblant un fichier réservé est refusé ;
- deux templates calculant le même `targetPath` lèvent `TEMPLATE_PATH_COLLISION` ;
- les chemins personnalisés via `config.paths.*` sont respectés.

### 14.7 Tests de sécurité

Tests requis :

- aucune variable du contexte ne contient de secret, token ou mot de passe ;
- les templates ne peuvent pas lire `.env` ou `process.env` directement ;
- les helpers ne permettent pas l'exécution de code arbitraire ;
- les chemins ne permettent pas de path traversal hors de la racine ;
- un chemin contenant une apostrophe, un guillemet ou un antislash est correctement échappé par `escapeJsString` dans `require()` (CommonJS) et dans les spécificateurs `import`/`export ... from`/`import()` (ESM) ;
- un identifiant générique correspondant à un mot réservé de §7.4 étape 6 est rejeté ; un `localId` dérivé correspondant à un mot réservé est préfixé par `_` ;
- les liens symboliques ne sont jamais suivis pour les mutations.

### 14.8 Tests d'intégration avec ChangePlanner et staging

Tests requis :

- `ChangePlanner` invoque le système de templates pour chaque fichier nécessaire ;
- les contenus rendus sont inscrits dans le plan avec les métadonnées correctes ;
- les empreintes SHA-256 du plan correspondent aux contenus ;
- le staging B4 écrit les contenus dans `.authblueprint/transactions/<transactionId>/staged/` ;
- les empreintes des fichiers staged correspondent aux empreintes du plan ;
- une divergence d'empreinte lève une erreur et déclenche le rollback.

### 14.9 Tests de non-écriture directe dans le projet cible

Tests requis :

- le système de templates ne possède aucun accès direct à `FileSystem.writeFile` ;
- aucun fichier du projet cible n'est créé, modifié ou supprimé par le système de templates ;
- seuls `ChangePlanner` et `ChangeExecutor` modifient le projet.

### 14.10 Tests de compatibilité des versions

Tests requis :

- un template dont `compatibleWith.cli` inclut la version courante de la CLI est accepté ;
- un template dont `compatibleWith.cli` exclut la version courante est refusé avec `TEMPLATE_VERSION_INCOMPATIBLE` (par exemple, un template `2.0.0` déclarant `cli: "^2.0.0"` face à la CLI `1.0.x`) ;
- un template dont `compatibleWith.manifest` exclut le `schemaVersion` courant est refusé avec `TEMPLATE_MANIFEST_INCOMPATIBLE` ;
- un template exigeant des métadonnées non représentables par le schéma courant est refusé avec `TEMPLATE_MANIFEST_INCOMPATIBLE`, même si sa plage `compatibleWith.manifest` est satisfaite ;
- un template `1.1.0` déclarant `manifest: "1.0"` est accepté avec `schemaVersion: "1.0"` si ses métadonnées sont représentables ;
- `update` détecte les mises à jour disponibles (PATCH, MINOR, MAJOR) ;
- les fichiers modifiés manuellement ne sont jamais remplacés automatiquement.

### 14.11 Scénarios représentatifs

**Scénario 1 : génération de `email-verification` en JavaScript/CommonJS/Layered**

Entrées :
- Template : `email-verification.controller`
- Contexte : `{ project: { language: 'javascript', moduleSystem: 'commonjs' }, architecture: { style: 'layered', paths: { controllers: 'src/controllers' } }, ... }`

Résultat attendu :
- Contenu généré valide JavaScript/CommonJS
- Chemin : `src/controllers/email-verification.controller.js`
- Empreinte SHA-256 déterministe
- Métadonnées inscrites dans le plan

**Scénario 2 : génération de `email-verification` en TypeScript/ESM/Feature-based**

Entrées :
- Template : `email-verification.controller`
- Contexte : `{ project: { language: 'typescript', moduleSystem: 'esm' }, architecture: { style: 'feature-based', paths: { modules: 'src/modules' } }, ... }`

Résultat attendu :
- Contenu généré valide TypeScript/ESM
- Chemin : `src/modules/auth/controllers/email-verification.controller.ts`
- Empreinte SHA-256 déterministe
- Métadonnées inscrites dans le plan

**Scénario 3 : collision de chemins**

Entrées :
- Deux templates calculant `src/controllers/auth.controller.js`

Résultat attendu :
- Erreur `TEMPLATE_PATH_COLLISION`
- Aucun plan généré
- Code de sortie `6`

**Scénario 4 : variable obligatoire manquante**

Entrées :
- Template : `email-verification.controller`
- Contexte : `{ project: { moduleSystem: 'commonjs' } }` (manque `language`)

Résultat attendu :
- Erreur `TEMPLATE_VARIABLE_MISSING`
- Aucun plan généré
- Code de sortie `6`

## 15. Décisions laissées À VALIDER

### 15.1 Choix du moteur de rendu

**Décision À VALIDER :** Handlebars vs Nunjucks vs autre.

**Enjeux :**
- simplicité vs puissance ;
- sécurité par défaut vs flexibilité ;
- adoption et maintenance.

**Recommandation :** Handlebars (voir §7.1).

**Statut : À VALIDER**

### 15.2 Mécanisme de composition pour fichiers partagés

**Problème :** comment mettre à jour un fichier partagé (par exemple, `auth.routes`) lorsqu'une fonctionnalité est ajoutée ou retirée ?

**Alternatives :**
1. **Remplacement complet :** le template génère l'intégralité du fichier en tenant compte de toutes les fonctionnalités actives.
2. **Fusion déclarative :** le template déclare des points d'insertion et chaque fonctionnalité fournit un fragment.
3. **Transformation programmée :** un « template d'intégration » lit le fichier existant, analyse sa structure (AST) et applique des transformations.

**Contraintes vérifiées :** B4 supporte les actions `create`, `replace`, `delete` et `keep` ; D2 liste les templates contributeurs et les fonctionnalités requérantes.

**Statut : À VALIDER** (voir §4.6, §4.7)

### 15.3 Stratégie de cache des templates

**Problème :** faut-il mettre en cache les templates compilés entre plusieurs opérations ?

**Alternatives :**
- **Pas de cache :** simplicité, pas d'état persistant.
- **Cache en mémoire :** amélioration des performances pour les opérations successives.
- **Cache sur disque :** persistance entre redémarrages de la CLI (complexité élevée).

**Recommandation :** pas de cache pour v1.0 (simplicité) ; cache en mémoire pour v1.1 si les performances l'exigent.

**Statut : À VALIDER**

### 15.4 Gestion de l'indentation et du formatage

**Problème :** faut-il appliquer un formatage syntaxique post-rendu (Prettier, ESLint `--fix`) ou une réécriture stylistique (indentation, guillemets, virgules finales) ?

**Alternatives :**
- **Normalisation interne limitée (recommandée) :** seules les transformations lexicalement sûres de §7.5 et §10.2 (LF, espaces de fin de ligne, trailing newline unique) ; les templates produisent l'indentation, les guillemets et les virgules finales.
- **Réécriture stylistique interne :** réindentation et unification des guillemets et virgules par le générateur ; risque de modifier la sémantique sans parseur complet, garanties insuffisantes en v1.0.
- **Formateur externe :** invocation de Prettier ou ESLint `--fix` ; dépendance externe, résultat dépendant de la configuration et de la version de l'outil, hors contrat v1.0.

**Recommandation :** normalisation interne limitée pour v1.0 (§7.5, §10.2) ; toute réécriture stylistique ou invocation d'un formateur externe reste hors du contrat v1.0 et devra faire l'objet d'une décision ultérieure explicite.

**Statut : À VALIDER**

## 16. Règles normatives validées et statut du document

Les règles suivantes sont considérées comme **validées** et constituent le socle normatif de ce document :

1. Identification stable des templates par `id` ASCII, versionnement SemVer 2.0.0.
2. Catalogue figé par version CLI ; compatibilité déclarée et vérifiée par `compatibleWith` (`cli`, `manifest`), sans déduction à partir des numéros de version majeure. La baseline v1.0 utilise des templates `1.0.0` avec `compatibleWith: { cli: "^1.0.0", manifest: "1.0" }`.
3. Contexte de rendu structuré et validé avant chaque invocation du moteur.
4. Variables obligatoires et facultatives déclarées par template ; validation stricte.
5. Interdiction d'accès aux secrets, variables d'environnement arbitraires et fichiers `.env`.
6. Déterminisme strict : même template, contexte et configuration produisent toujours le même contenu (§7.6, §10.1).
7. Contexte de rendu déterministe : aucune valeur volatile n'affecte le contenu généré ; `environment.generatedAt` réservé aux métadonnées de transaction (§6.7).
8. Support des variantes JavaScript/TypeScript, CommonJS/ESM, Layered/Feature-based.
9. Identification logique des fichiers indépendante du chemin physique.
10. Validation des chemins : relatifs, normalisés, sous la racine, pas de path traversal, pas de fichiers réservés ; l'encodage dans une chaîne littérale (`escapeJsString`) est une étape distincte et obligatoire (§7.2, §7.3, §9.3).
11. Détection et refus des collisions de chemins.
12. Normalisation post-rendu limitée aux transformations lexicalement sûres : LF, suppression des espaces de fin de ligne et trailing newline unique ; aucune réécriture de l'indentation, des guillemets, des virgules finales ou de la syntaxe (§7.5, §8.5, §10.2).
13. Empreintes SHA-256 calculées sur les octets UTF-8 exacts transmis au staging, après normalisation et sans transformation ultérieure (§7.5, §10.2, §10.4).
14. Pas d'écriture directe dans le projet cible : staging transactionnel B4 obligatoire.
15. Codes d'erreur `TEMPLATE_*` stables, messages non sensibles, code de sortie `6` pour échecs de planification.
16. Tests de validation du catalogue, des métadonnées, des variables, du déterminisme, des variantes, des chemins, de la sécurité et de l'intégration avec le moteur transactionnel.
17. Traitement déterministe des mots réservés : rejet des identifiants génériques réservés et préfixation par `_` des `localId` dérivés correspondant à un mot réservé (§7.2, §7.3, §7.4).

**Statut global du document :** le socle normatif validé est constitué des règles 1 à 17 ci-dessus. Quatre décisions restent **À VALIDER** (§15) :

1. choix du moteur de rendu (§7.1, §15.1) ;
2. mécanisme de composition pour fichiers partagés (§4.6, §4.7, §15.2) ;
3. stratégie de cache des templates (§15.3) ;
4. gestion de l'indentation et du formatage post-rendu (§15.4).

Les recommandations présentées en section 15 (Handlebars comme moteur, absence de cache pour v1.0, recours éventuel à une réécriture stylistique ou à un formateur externe) sont des propositions et ne deviennent normatives qu'après validation explicite de la décision correspondante. Les règles 1 à 17 ci-dessus constituent le socle normatif déjà validé : la décision §15.4 reste ouverte pour l'évolution de l'indentation et du formatage post-rendu, dans le respect des limites normatives fixées par les règles 12 et 13. Le présent document n'est donc pas intégralement finalisé : son socle normatif est validé, mais les quatre décisions ci-dessus restent ouvertes.

---

**Dernière mise à jour :** 19 décembre 2026
