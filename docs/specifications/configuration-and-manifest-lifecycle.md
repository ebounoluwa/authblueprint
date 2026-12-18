# AuthBlueprint — Cycle de vie de la configuration et du manifeste

**Version :** 1.0  
**Statut :** PROPOSITION — À VALIDER  
**Périmètre :** états, création, lecture, validation, cohérence, mise à jour, corruption et récupération de `authblueprint.config.json` et `authblueprint.manifest.json`  
**Document propriétaire :** cycle de vie conjoint de la configuration et du manifeste local  
**Baseline documentaire :** 3.3 (proposition P1 — D3)

> Ce document complète [`authblueprint-config-schema-v1.0.md`](authblueprint-config-schema-v1.0.md), [`authblueprint-manifest-schema-v1.0.md`](authblueprint-manifest-schema-v1.0.md) et [`cli-specification-v1.0.md`](cli-specification-v1.0.md) (§8, §9 et §13.6). Il ne devient normatif qu'après validation explicite des décisions de la section 12.

---

## 1. Objectif et périmètre

Ce document définit le cycle de vie conjoint des deux artefacts locaux :

- `authblueprint.config.json` : paramètres de génération du projet, régi par [`authblueprint-config-schema-v1.0.md`](authblueprint-config-schema-v1.0.md) ;
- `authblueprint.manifest.json` : état géré par AuthBlueprint, régi par [`authblueprint-manifest-schema-v1.0.md`](authblueprint-manifest-schema-v1.0.md).

Il précise :

- les états possibles du couple config/manifeste ;
- les préconditions de `init`, `add`, `remove`, `update`, `config`, `list` et `doctor` ;
- la création, la lecture, la validation et la cohérence croisée ;
- les règles de mise à jour et de séparation des responsabilités ;
- le traitement de l'absence, de la corruption, de l'illisibilité et des sauvegardes ;
- la politique de compatibilité et de migration.

Sont exclus de ce document :

- le schéma détaillé des fichiers, défini par D1 et D2 ;
- le comportement fonctionnel détaillé des commandes, défini par la spécification CLI ;
- les contrats internes des ports et adaptateurs (B3) ;
- le plan de changement, le journal, le staging, le rollback et la reprise (B4) ;
- le catalogue et le rendu des templates (B5) ;
- les valeurs d'environnement et les secrets d'exécution, définis par [`configuration.md`](../product/configuration.md) et les spécifications de sécurité ultérieures.

## 2. Rôles et propriété des artefacts

| Artefact | Rôle | Écrit par | Propriétaire normatif |
|---|---|---|---|
| `authblueprint.config.json` | Paramètres de génération du projet cible | `init` puis `config` uniquement | D1 |
| `authblueprint.manifest.json` | État des fonctionnalités, fichiers, templates, empreintes et packages gérés | `init`, `add`, `remove` et `update` uniquement | D2 |

Règles de séparation :

- `add`, `remove` et `update` ne modifient jamais la configuration.
- `config` ne modifie jamais le manifeste ni les fichiers générés.
- Le manifeste ne contient pas les paramètres de configuration ; la configuration ne contient pas l'état généré.
- `doctor` et `list` ne créent, ne modifient et ne réparent aucun artefact.
- Les deux fichiers sont écrits à la racine du projet cible par le moteur transactionnel ; aucune écriture directe partielle n'est autorisée.
- Aucun secret, jeton, mot de passe, chaîne de connexion ou contenu `.env` n'est lu dans les journaux, ni copié dans l'un des deux fichiers.

## 3. États du couple config/manifeste

### 3.1 État individuel d'un artefact

Chaque artefact est classé dans l'un des états suivants :

| État | Signification |
|---|---|
| `absent` | Le fichier n'existe pas à l'emplacement attendu |
| `valid` | Le fichier est lisible, son JSON est strict et son schéma est valide et supporté |
| `invalid` | Le fichier est lisible mais viole le schéma, le format, les invariants ou une version supportée |
| `unreadable` | Le fichier existe mais une erreur d'accès ou de lecture empêche de le lire de manière fiable |

L'état `unreadable` ne doit jamais être assimilé à un contenu `invalid`. Pour le manifeste, cette distinction correspond à `manifestStatus: unknown` dans [`project-context-spec-v1.0.md`](project-context-spec-v1.0.md) (§11.10).

### 3.2 État du couple

L'état de cycle de vie est évalué à partir des deux états individuels et, si les deux sont `valid`, du contrôle de cohérence croisée :

| État du couple | Condition | Signification |
|---|---|---|
| `not_initialized` | `config: absent` et `manifest: absent` | Projet non initialisé avec AuthBlueprint |
| `partial` | exactement un artefact `valid` et l'autre `absent` | Initialisation incomplète ou artefact manquant |
| `invalid` | au moins un artefact `invalid` ou `unreadable` | État non fiable ; aucune écriture |
| `inconsistent` | les deux artefacts sont `valid` mais la cohérence croisée échoue | Schémas valides, combinaison incompatible |
| `ready` | les deux artefacts sont `valid` et cohérents | État autorisant les opérations d'écriture |

Un fichier suivi absent ou modifié manuellement n'est pas un état d'incohérence du couple : le manifeste reste valide et cohérent. Ces écarts relèvent du contrôle d'intégrité des fichiers par `doctor` et les plans de changement.

### 3.3 Modèle d'évaluation interne

Le résultat d'évaluation peut être représenté ainsi, sans devenir une section de `ProjectContext` :

```js
/**
 * @typedef {'absent' | 'valid' | 'invalid' | 'unreadable'} ArtifactStatus
 * @typedef {'not_initialized' | 'partial' | 'invalid' | 'inconsistent' | 'ready'} LifecycleStatus
 *
 * @typedef {Object} ConfigurationManifestState
 * @property {ArtifactStatus} configStatus
 * @property {ArtifactStatus} manifestStatus
 * @property {LifecycleStatus} lifecycleStatus
 * @property {Array<{ code: string, path: string | null, message: string }>} diagnostics
 */
```

Les diagnostics ne contiennent jamais de valeur secrète ni de contenu intégral de fichier. Le chemin JSON est renseigné lorsque le diagnostic porte sur une propriété d'un artefact valide ou invalide.

### 3.4 Projection vers `ProjectContext`

`ProjectContext.authblueprint.isInitialized` reste régi par le détecteur AuthBlueprint : il vaut `true` lorsqu'un manifeste valide existe, même si la configuration est absente ou invalide. Cette information ne remplace pas l'état de cycle de vie :

- `ready` exige un manifeste valide **et** une configuration valide **et** leur cohérence ;
- `ProjectContext` reste strictement en lecture seule et ne déclenche aucune réparation ;
- les opérations d'écriture évaluent l'état du couple avant toute planification.

## 4. Préconditions par commande

| Commande | `not_initialized` | `partial`, `invalid`, `unreadable`, `inconsistent` | `ready` |
|---|---|---|---|
| `init` | Autorisée après analyse et planification | Refusée : `PROJECT_INITIALIZATION_CONFLICT` | Refusée : projet déjà initialisé |
| `add` | Refusée : `PROJECT_NOT_INITIALIZED` | Refusée | Autorisée sous réserve du plan et des protections |
| `remove` | Refusée : `PROJECT_NOT_INITIALIZED` | Refusée | Autorisée sous réserve du plan et des protections |
| `update` | Refusée : `PROJECT_NOT_INITIALIZED` | Refusée | Autorisée sous réserve du plan et des protections |
| `config` (lecture) | Refusée : `PROJECT_NOT_INITIALIZED` | Lecture de la configuration uniquement si elle est valide | Autorisée |
| `config` (écriture) | Refusée : `PROJECT_NOT_INITIALIZED` | Refusée | Autorisée uniquement si la configuration résultante reste cohérente |
| `list` | Autorisée : aucune fonctionnalité installée | Autorisée si le manifeste est absent ou valide ; refusée avec code `3` si le manifeste est invalide ou illisible | Autorisée |
| `doctor` | Autorisée, en lecture seule | Autorisée, en lecture seule | Autorisée, en lecture seule |

Précisions :

- `add`, `remove` et `update` n'initialisent jamais implicitement un projet ; ils ne créent ni configuration ni manifeste.
- `init` ne répare ni ne remplace un artefact existant, même valide ou partiel.
- `config` ne déclenche aucune régénération de fichiers. Une modification qui rendrait le couple incohérent ou qui invaliderait les fichiers générés existants est refusée avant écriture.
- `list` ne dépend que du catalogue et du manifeste ; une configuration absente ou invalide n'empêche pas d'afficher les fonctionnalités installées lorsque le manifeste est valide.
- `doctor` continue de fonctionner dans tous les états et rapporte les diagnostics sans appliquer de correction.

## 5. Création et initialisation

### 5.1 Préconditions de `init`

`init` n'est autorisé que si les deux artefacts sont absents et si l'analyse du projet a produit un contexte exploitable. Une ambiguïté bloquante non résolue interrompt l'opération sans écriture, avec le code de sortie prévu par la spécification CLI.

Si l'un des deux fichiers existe, `init` s'arrête avant toute mutation et signale `PROJECT_INITIALIZATION_CONFLICT`. Aucun écrasement, import implicite ou remplacement de configuration existante n'est effectué.

### 5.2 Résolution de la configuration initiale

- Pour un dossier vide, les valeurs par défaut de D1 s'appliquent (`layered`, `javascript`, `commonjs`, `npm`, préfixe `/api/v1/auth`) ; `api.tokenTransport` reste absent tant qu'il n'est pas explicitement choisi.
- Pour un projet existant, les conventions détectées et confirmées sont utilisées ; aucune conversion automatique n'est effectuée.
- Les ambiguïtés de gestionnaire de paquets, de langage, de modules ou d'architecture sont résolues par clarification en mode interactif ou bloquent l'opération en mode non interactif.
- La configuration candidate est validée selon D1 avant toute écriture.

### 5.3 Manifeste initial

Le manifeste initial est créé avec :

- `schemaVersion: "1.0"` ;
- `authblueprintVersion` égal à la version SemVer de la CLI qui exécute `init` ;
- `features: []` ;
- les fichiers du socle effectivement créés ou modifiés, avec leur `origin`, leurs templates et leurs empreintes ;
- les packages requis par `core`, avec leur provenance `authblueprint-added` ou `preexisting`.

`init` ne génère aucune fonctionnalité d'authentification du catalogue MVP.

### 5.4 Atomicité de l'initialisation

Les fichiers du socle, la configuration et le manifeste sont préparés puis appliqués dans la même transaction. Un échec avant le commit ne doit laisser ni configuration ni manifeste partiellement écrits : le moteur transactionnel restaure l'état antérieur selon les règles de B4.

## 6. Lecture et validation

### 6.1 Ordre d'évaluation

Pour chaque artefact, la lecture applique l'ordre suivant :

1. vérifier l'existence à l'emplacement exact ;
2. si le fichier existe, le lire intégralement en UTF-8 sans BOM ; toute erreur d'accès produit `unreadable` ;
3. analyser le JSON strict : rejet des commentaires, virgules finales, contenus parasites et clés dupliquées ;
4. valider la structure et les invariants du schéma propriétaire (D1 ou D2) ;
5. vérifier que la version de schéma est supportée par la CLI ;
6. si les deux artefacts sont `valid`, exécuter les contrôles de cohérence croisée de la section 7.

Un artefact est classé `invalid` dès qu'une étape de format, de schéma, d'invariant ou de version échoue. Aucune réparation partielle ni suppression de propriété inconnue n'est effectuée.

### 6.2 Diagnostics individuels

Les codes des schémas propriétaires s'appliquent :

- `CONFIG_JSON_INVALID`, `CONFIG_SCHEMA_UNSUPPORTED`, `CONFIG_PROPERTY_UNKNOWN`, `CONFIG_TYPE_INVALID`, `CONFIG_VALUE_INVALID`, `CONFIG_PATH_INVALID`, `CONFIG_MAPPING_CONFLICT` ;
- `MANIFEST_JSON_INVALID`, `MANIFEST_SCHEMA_UNSUPPORTED`, `MANIFEST_PROPERTY_UNKNOWN`, `MANIFEST_TYPE_INVALID`, `MANIFEST_VALUE_INVALID`, `MANIFEST_PATH_INVALID`, `MANIFEST_DUPLICATE_ENTRY`, `MANIFEST_REFERENCE_INVALID`, `MANIFEST_DEPENDENCY_CYCLE`.

S'y ajoutent les codes de cycle de vie :

| Code | Cas |
|---|---|
| `PROJECT_NOT_INITIALIZED` | Opération nécessitant un projet initialisé alors que config et manifeste sont absents |
| `PROJECT_PARTIALLY_INITIALIZED` | Un seul des deux artefacts est présent et valide |
| `PROJECT_INITIALIZATION_CONFLICT` | `init` demandé alors qu'au moins un des deux artefacts existe déjà |
| `CONFIG_UNREADABLE` | Configuration existante mais inaccessible ou illisible |
| `MANIFEST_UNREADABLE` | Manifeste existant mais inaccessible ou illisible |
| `CONFIG_MANIFEST_INCONSISTENT` | Les deux artefacts sont valides mais une règle de cohérence croisée échoue |

Les codes `PROJECT_NOT_INITIALIZED`, `PROJECT_PARTIALLY_INITIALIZED`, `PROJECT_INITIALIZATION_CONFLICT`, `CONFIG_UNREADABLE`, `MANIFEST_UNREADABLE` et `CONFIG_MANIFEST_INCONSISTENT` entraînent le code de sortie `3` lorsqu'ils bloquent une opération, conformément à la spécification CLI (§10).

## 7. Cohérence croisée config/manifeste

Lorsque les deux artefacts sont individuellement valides, les contrôles suivants s'appliquent :

1. **Racines de chemins** : chaque fichier `kind: source` est situé sous `paths.sourceRoot` ; chaque fichier `kind: test` est situé sous `paths.testRoot`. Les fichiers `kind: config` restent soumis aux seules règles de chemin et de chemins réservés de D2.
2. **Transport des jetons** : si `features` contient `login` ou `refresh`, `api.tokenTransport` doit être défini.
3. **Gestionnaire de paquets** : chaque entrée de `packages` référence le gestionnaire `project.packageManager` de la configuration.
4. **Catalogue de fonctionnalités** : chaque fonctionnalité installée et sa version sont supportées par le catalogue de la CLI ; les dépendances déclarées dans `dependsOn` correspondent aux prérequis du catalogue.
5. **Compatibilité des templates** : chaque template enregistré dans `files[].templates` possède une variante compatible avec `project.language`, `project.moduleSystem` et `project.architecture`.
6. **Cohérence de génération** : le rendu déterministe des templates enregistrés avec la configuration effective reste compatible avec les fichiers et empreintes décrits par le manifeste ; une incompatibilité de variante ou de paramètre est signalée sans écriture.

Les écarts 1 à 6 produisent `CONFIG_MANIFEST_INCONSISTENT` et placent le couple dans l'état `inconsistent`. Le diagnostic précise la règle et le chemin JSON concernés, par exemple `files[2].path`, `api.tokenTransport` ou `packages[0].manager`.

Ne sont pas des incohérences de couple :

- un fichier suivi supprimé ou modifié manuellement ;
- un package déclaré dans `package.json` mais plus présent dans `node_modules` ;
- une dépendance environnementale incompatible détectée par les détecteurs.

Ces situations sont rapportées par `doctor` et traitées par les plans de changement avec les protections prévues par la CLI.

## 8. Mise à jour des artefacts

### 8.1 Règles générales

- Toute écriture de configuration ou de manifeste passe par le moteur transactionnel et le cycle `plan -> preview -> authorize -> stage -> apply -> verify -> commit`.
- Les fichiers modifiés sont vérifiés par empreinte avant remplacement ; une modification concurrente de la configuration ou du manifeste entre la planification et le commit annule l'opération sans écraser la modification externe.
- Les sauvegardes de configuration et de manifeste sont limitées à la transaction en cours et supprimées après commit réussi. En cas d'échec, elles sont conservées ou restaurées selon les règles de B4.
- Une opération échouée ne doit laisser ni manifeste mis à jour sans fichiers correspondants, ni configuration modifiée sans validation complète.

### 8.2 `add`, `remove` et `update`

- L'opération part d'un état `ready`.
- Le plan est calculé à partir de la configuration effective, du manifeste et du catalogue de templates.
- Le manifeste est mis à jour dans la même transaction que les fichiers générés, modifiés ou supprimés et les packages installés ou désinstallés.
- Les entrées `features`, `files` et `packages` sont ajoutées, modifiées ou retirées conformément à D2 et au résultat réellement commité.
- Les empreintes `generatedSha256` correspondent au contenu effectivement écrit après commit.
- Un fichier conservé pour cause de modification manuelle ou de conflit cesse d'être suivi plutôt que d'être supprimé ou attribué à tort.

### 8.3 `config`

- `config` ne peut modifier qu'une seule clé par invocation, selon la grammaire CLI.
- La configuration candidate est validée selon D1, puis comparée au manifeste courant selon la section 7.
- La modification est refusée avant écriture si elle rend le couple `inconsistent`, si elle contredit les templates ou fonctionnalités installées, ou si elle invaliderait les fichiers générés existants.
- Une modification refusée ne modifie ni la configuration ni le manifeste. Aucune régénération implicite n'est déclenchée par `config`.
- `config` ne met jamais à jour `generatedSha256`, les chemins, les templates ou les packages du manifeste.

### 8.4 Manifeste et configuration non modifiés par d'autres commandes

- `doctor` et `list` n'écrivent rien.
- `init` crée la paire ; `add`, `remove` et `update` ne mettent à jour que le manifeste et les fichiers générés ; `config` ne met à jour que la configuration.

## 9. Absence, corruption, sauvegarde et récupération

| Situation | Comportement attendu |
|---|---|
| Les deux fichiers sont absents | État `not_initialized` ; `init` peut créer la paire ; les autres écritures sont refusées |
| Configuration valide, manifeste absent | État `partial` ; `add`, `remove`, `update` et `init` sont refusés ; `doctor` signale `PROJECT_PARTIALLY_INITIALIZED` ; restauration explicite depuis une sauvegarde ou le gestionnaire de versions |
| Manifeste valide, configuration absente | État `partial` ; les écritures sont refusées ; `doctor` signale `PROJECT_PARTIALLY_INITIALIZED` ; aucune configuration n'est déduite du manifeste |
| JSON invalide, propriété inconnue ou version de schéma non supportée | État `invalid` ; code `3` ; aucune réparation ni migration automatique |
| Fichier existant illisible | État `invalid` avec diagnostic `*_UNREADABLE` ; distingué d'un contenu invalide ; aucune écriture |
| Schémas valides mais combinaison incohérente | État `inconsistent` ; code `3` ; `doctor` détaille les règles en échec ; aucune correction automatique |
| Fichier suivi supprimé ou modifié manuellement | Le couple reste `ready` ; `doctor` signale l'écart ; les protections CLI empêchent l'écrasement ou la recréation silencieuse |
| Transaction interrompue ou rollback incomplet | `doctor` signale la transaction incomplète ; la CLI propose une récupération explicite ; aucune réparation silencieuse |

### 9.1 Sauvegardes

- La CLI ne crée pas de copie de sauvegarde permanente de la configuration ou du manifeste dans le projet.
- Les sauvegardes nécessaires au rollback sont internes à la transaction et suivent le cycle de vie défini par B4.
- Il n'existe pas en v1.0 de commande de sauvegarde, de restauration ou de réinitialisation globale des artefacts.
- La restauration après corruption repose sur une sauvegarde externe ou le gestionnaire de versions, puis sur une nouvelle validation complète.

### 9.2 Aucune reconstruction automatique

- Un manifeste absent ou corrompu n'est jamais reconstruit à partir des fichiers présents sur le disque, car la provenance des fichiers, des templates et des packages ne serait pas garantie.
- Une configuration absente n'est jamais déduite du manifeste ou des fichiers générés.
- `doctor` ne corrige aucun artefact ; il explique l'état et recommande une action explicite.

## 10. Compatibilité et migration

- La CLI v1.0 accepte uniquement les schémas `schemaVersion: "1.0"` de la configuration et du manifeste.
- Toute version absente, inconnue ou non supportée produit un refus contrôlé avec code `3`.
- Les versions de la CLI, du schéma de configuration, du schéma du manifeste, des fonctionnalités et des templates sont distinctes et ne sont jamais confondues.
- Aucune migration implicite n'est exécutée lors de la lecture ou d'une opération d'écriture.
- Une future migration devra être une commande explicite, documentée dans une version ultérieure, avec sauvegarde préalable, transaction et validation des deux artefacts avant commit.
- Toute évolution de schéma suit la procédure de proposition, revue d'impact, validation explicite et publication d'une version documentaire.

## 11. Scénarios d'acceptation

| Scénario | Résultat attendu |
|---|---|
| `init` sur dossier vide | Configuration et manifeste valides créés dans la même transaction ; `features: []` ; état `ready` |
| `init` avec une configuration existante | Refus `PROJECT_INITIALIZATION_CONFLICT`, aucune écriture |
| `add` sans projet initialisé | Refus `PROJECT_NOT_INITIALIZED`, code `3`, aucun fichier créé |
| Configuration seule présente | État `partial` ; `add` refusé ; `doctor` signale l'état sans réparer |
| Manifeste JSON corrompu | État `invalid` ; code `3` ; aucune reconstruction automatique |
| Manifeste illisible | `unreadable`, distinct de `invalid` ; aucune écriture |
| `login` installé puis `api.tokenTransport` retiré | Modification refusée ; couple jamais `inconsistent` après commit |
| Changement de `packageManager` avec packages suivis | Modification refusée si elle contredit les packages enregistrés |
| Échec pendant `init` ou `add` | Aucun manifeste ni configuration partiellement commité ; rollback selon B4 |
| Fichier suivi modifié manuellement | Couple toujours `ready` ; `doctor` signale la divergence ; aucune récupération silencieuse |

## 12. Décisions à valider

1. États de cycle de vie `not_initialized`, `partial`, `invalid`, `inconsistent` et `ready`, avec distinction `invalid` / `unreadable`.
2. Préconditions par commande : `init` uniquement depuis `not_initialized` ; `add`, `remove`, `update` et `config` écriture uniquement depuis `ready` ; `list` et `doctor` en lecture seule.
3. Aucune initialisation implicite par `add`, `remove` ou `update`, et aucun écrasement par `init` en cas d'artefact existant.
4. Séparation stricte : `config` ne touche pas au manifeste ni aux fichiers générés ; le manifeste n'est pas modifié par `config` ; les paramètres de configuration ne sont pas modifiés par `add`/`remove`/`update`.
5. Règles de cohérence croisée de la section 7 : racines de chemins, transport des jetons, gestionnaire de paquets, catalogue de fonctionnalités, compatibilité des templates et cohérence de génération.
6. Validation stricte UTF-8 sans BOM, JSON sans clé dupliquée, refus de toute propriété inconnue et de tout schéma non supporté.
7. Codes de cycle de vie `PROJECT_*`, `CONFIG_UNREADABLE`, `MANIFEST_UNREADABLE` et `CONFIG_MANIFEST_INCONSISTENT`, avec code de sortie `3`.
8. Aucune réparation, reconstruction ou migration automatique ; sauvegardes limitées à la transaction ; restauration externe explicite en cas de corruption.
9. ProjectContext en lecture seule : `isInitialized` reste piloté par la validité du manifeste, tandis que l'état `ready` exige la cohérence complète config/manifeste.

---

**Fin de la proposition de cycle de vie configuration et manifeste AuthBlueprint v1.0.**
