# AuthBlueprint CLI — Décisions d’architecture

**Statut :** FINAL — décisions architecturales normatives  
**Version :** 1.0  
**Périmètre :** conception technique de la CLI AuthBlueprint  
**Langue de travail :** français

## 1. Objectif du document

Ce document définit les décisions architecturales normatives de la CLI AuthBlueprint v1.0. Il complète les spécifications fonctionnelles et techniques référencées en fin de document.

Les décisions marquées **VALIDÉE** ne doivent pas être redemandées. Toute évolution ultérieure doit être présentée comme une proposition de modification et explicitement validée.

Les décisions et contrats décrits ici constituent la référence d’architecture pour l’implémentation de la première version.

## 2. Décisions architecturales validées

### D1 — Langage et environnement

**Statut : VALIDÉE**

- JavaScript avec CommonJS pour la première version.
- JSDoc pour documenter les types et contrats.
- Vérification statique avec `checkJs`.
- Pas de TypeScript pour la première version et pas de mélange JavaScript/TypeScript.
- Une migration ultérieure vers TypeScript reste possible si le besoin est établi.
- Node.js constitue l’environnement d’exécution.
- Jest est retenu pour les tests.

### D2 — Architecture en couches et sens des dépendances

**Statut : VALIDÉE**

La CLI adopte quatre couches :

1. `presentation`
2. `application`
3. `domain`
4. `infrastructure`

Les dépendances sont orientées vers le cœur :

- Presentation dépend d’Application.
- Application dépend de Domain et de contrats/ports définis côté cœur.
- Domain ne dépend d’aucune couche externe.
- Infrastructure implémente les contrats du cœur et peut dépendre de ces contrats et du Domain.
- Le raccordement des implémentations concrètes se fait par injection de dépendances.
- Aucun appel direct du Domain vers Infrastructure.
- Le point de composition assemble les dépendances.

### D3 — Bootstrap séparé et organisation des répertoires

**Statut : VALIDÉE**

Le répertoire `bootstrap` est séparé des quatre couches. Il contient le démarrage de la CLI et l’assemblage des dépendances.

Arborescence initiale validée comme base :

```text
src/
├── presentation/
│   ├── commands/
│   ├── prompts/
│   └── output/
├── application/
│   ├── use-cases/
│   ├── services/
│   └── ports/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── rules/
│   └── errors/
├── infrastructure/
│   ├── filesystem/
│   ├── package-managers/
│   ├── project-detectors/
│   ├── manifest/
│   └── logging/
└── bootstrap/
    ├── container.js
    └── cli.js
```

Cette arborescence constitue une base de conception ; les sous-dossiers pourront être précisés sans remettre en cause la séparation des couches.

### D4 — Conventions de code

**Statut : VALIDÉE**

| Élément | Convention |
|---|---|
| Dossiers | `kebab-case` |
| Fichiers | `kebab-case.js` |
| Classes | `PascalCase` |
| Fonctions et variables | `camelCase` |
| Constantes globales | `UPPER_SNAKE_CASE` |
| Modules | CommonJS (`require`, `module.exports`) |
| Documentation des types | JSDoc |
| Vérification statique | `checkJs` |
| Tests | Jest |

Principes complémentaires :
- Un fichier par responsabilité principale.
- Exports explicites.
- Éviter les exports dynamiques ou implicites.

### D5 — Contrats internes

**Statut : VALIDÉE**

Les sept contrats suivants sont retenus comme base :

| Contrat | Responsabilité |
|---|---|
| `FileSystem` | Lire, écrire, déplacer, supprimer et inspecter les fichiers |
| `ProcessRunner` | Exécuter des commandes système et récupérer leurs résultats |
| `PackageManager` | Installer et inspecter les dépendances npm, pnpm ou Yarn |
| `Logger` | Produire les logs structurés |
| `Prompt` | Recueillir les choix et confirmations utilisateur |
| `ProjectDetector` | Détecter le type et les conventions du projet |
| `ManifestRepository` | Lire et persister le manifeste AuthBlueprint |

Les contrats sont définis côté cœur ; leurs implémentations concrètes résident dans Infrastructure. Les tests peuvent injecter des implémentations simulées (fakes ou mocks).

Cette liste constitue la base retenue ; les signatures précises, erreurs et types de retour sont définis dans les spécifications techniques v1.0 et les JSDoc des ports.

### D6 — Analyse centralisée du projet

**Statut : VALIDÉE**

- L’analyse du projet est centralisée.
- Elle est en lecture seule : elle ne modifie aucun fichier.
- Elle produit un objet `ProjectContext` normalisé.
- Toutes les commandes réutilisent ce contexte plutôt que de développer leurs propres mécanismes de détection.
- Le contexte fournit les informations nécessaires aux cas d’usage, sans effectuer lui-même les opérations de génération.

Le schéma de `ProjectContext` est défini dans `project-context-spec-v1.0.md`.

### D7 — Stratégie de détection

**Statut : VALIDÉE**

La détection s’appuie sur des indices explicites et hiérarchisés, notamment :

1. Fichiers de configuration (`package.json`, configurations Express et Prisma).
2. Lockfiles.
3. Dépendances déclarées et leurs versions.
4. Structure et conventions du code.
5. Manifeste AuthBlueprint.

Les indices contradictoires ne sont pas résolus arbitrairement. La détection conserve les indices utilisés et les avertissements.

Trois états sont retenus :

- `compatible` : indices cohérents et prérequis satisfaits.
- `incompatible` : une contrainte technique empêche l’opération.
- `ambiguous` : plusieurs interprétations restent possibles et nécessitent une clarification.

En mode non interactif, une ambiguïté non résolue provoque un arrêt explicite plutôt qu’une supposition.

### D8 — Séparation planification et exécution

**Statut : VALIDÉE**

La préparation des changements et leur application sont confiées à deux responsabilités distinctes :

- `ChangePlanner` construit un plan sans effectuer d’écriture.
- Un moteur d’exécution distinct applique ce plan après les contrôles, la preview et l’autorisation requise.

Le `ChangePlan` doit notamment décrire :
- les fichiers à créer, modifier ou supprimer ;
- les dépendances à installer ;
- les tests à générer ;
- les conflits et avertissements ;
- un résumé des changements.

Le planificateur identifie les prérequis absents, les composants partagés et les fichiers manuellement modifiés. Il est conçu pour être réutilisable par `init`, `add`, `remove` et `update`.

Les contrats détaillés du plan et du rollback sont arrêtés dans les décisions D10 et D11 ci-dessous.

## 3. Principes fonctionnels de référence

Les éléments suivants proviennent du cadrage fonctionnel CLI et doivent rester cohérents avec la conception technique :

- Le menu interactif et les commandes directes déclenchent les mêmes cas d’usage.
- L’analyse du projet précède toute opération qui dépend de son état.
- Les changements sont prévisualisés avant application.
- Aucun fichier modifié manuellement ne doit être écrasé silencieusement.
- Une ambiguïté ou une information obligatoire manquante ne doit pas être devinée.
- Le mode non interactif ne doit pas affaiblir les protections.
- L’initialisation prépare le socle nécessaire, sans générer automatiquement toutes les fonctionnalités d’authentification.
- Les opérations `remove` et `update` font partie du périmètre initial de la CLI.

La spécification fonctionnelle `cli-specification-v1.0.md` est la source de référence pour les comportements détaillés.

## 4. Décisions complémentaires finales

### D9 — Analyse et détection du projet

`ProjectAnalyzer.analyze({ rootPath, projectMode })` est le seul point d'entrée d'analyse. `projectMode` vaut `new`, `existing` ou `unknown` et est fourni par le cas d'utilisation. Les sept détecteurs spécialisés sont exécutés en parallèle ; un échec technique d'un détecteur obligatoire fait échouer l'analyse complète. Les détails des observations, priorités et catalogues sont définis dans `project-context-detectors-spec-v1.0.md`.

### D10 — Plan de changement

`ChangePlanner.plan(input)` est asynchrone uniquement si la collecte préalable des données l'exige ; il ne réalise aucune écriture ni installation. Il retourne un `ChangePlan` immuable avec :

- `id`, `operation`, `createdAt`, `projectRoot` ;
- `actions.files[]` : `create | replace | delete | keep`, chemin relatif, contenu cible ou référence template, empreinte attendue et raison ;
- `actions.dependencies[]` : `install | uninstall | keep`, nom, version, gestionnaire, provenance et dépendants ;
- `actions.tests[]` : fichiers de tests concernés ;
- `conflicts[]` : code, chemin/ressource, cause, gravité et résolution requise ;
- `warnings[]` ;
- `summary` : nombres d'actions et `isExecutable`.

Un plan est exécutable uniquement si aucun conflit bloquant ne subsiste, les prérequis sont déterminés et l'opération est autorisée. Le plan ne contient jamais de secret ni de contenu `.env`.

### D11 — Exécution transactionnelle

Le `ChangeExecutor` applique exclusivement un `ChangePlan` autorisé. Le cycle normatif est `stage -> revalidate -> apply -> verify -> commit`, avec rollback en cas d'échec. Les sauvegardes et le journal de transaction sont conservés jusqu'au commit. Les fichiers sont revérifiés par empreinte avant mutation pour prévenir les courses et écrasements concurrents. Les garanties et limites des installations de packages sont précisées dans `cli-specification-v1.0.md`.

### D12 — Templates et génération

Les templates sont des ressources versionnées, identifiées par un ID logique stable et une version. La génération est déterministe pour un même template, contexte et configuration. Les variables sont validées avant rendu ; un template ne peut lire ni interpoler arbitrairement les secrets du projet. Les fichiers rendus sont d'abord produits en staging, puis intégrés par `ChangeExecutor`. Les variantes JavaScript/TypeScript et CommonJS/ESM concernent le code généré, pas le runtime de la CLI, qui reste JavaScript/CommonJS.

### D13 — Gestionnaires de paquets

Les adaptateurs npm, pnpm et Yarn implémentent le port `PackageManager`. La détection est effectuée à la racine ; lockfiles de gestionnaires différents rendent le choix ambigu. Aucun gestionnaire n'est installé ou substitué automatiquement. Les versions de packages sont résolues explicitement par le catalogue de templates, et les commandes sont exécutées sans shell interpolation lorsque l'API du processus le permet.

### D14 — Erreurs et observabilité

Les erreurs techniques utilisent des classes d'erreur applicatives avec `code`, `message` non sensible et `cause`. Les erreurs métier attendues sont retournées comme résultats de cas d'utilisation et projetées en codes de sortie CLI. `Logger` est injecté ; les logs sont structurés et expurgés de secrets. Les erreurs ne doivent jamais exposer les valeurs d'environnement ou les chaînes de connexion.

### D15 — Tests

Jest est utilisé pour les tests unitaires et d'intégration. Les ports sont remplacés par des fakes/mocks en unit tests. Les tests d'intégration utilisent des répertoires temporaires. Les tests de transaction injectent les points de panne (avant staging, pendant apply, pendant rollback, interruption) et vérifient les empreintes et la préservation des changements concurrents. Les tests end-to-end exécutent la CLI dans un processus enfant sur des projets fixtures.

## 5. Règles d'implémentation

- Les couches et le bootstrap conservent les frontières D2/D3.
- Les ports sont définis côté application ; les adaptateurs concrets sont dans Infrastructure.
- Les signatures JSDoc et les erreurs des ports sont documentées dans le code et testées.
- L'analyse ProjectContext est la source unique de vérité pour les informations de projet.
- Aucun use case ne réalise directement des écritures filesystem ou des commandes package manager ; il passe par le planificateur puis l'exécuteur.
- Les templates ne contiennent pas de logique métier de détection ou de planification.
- Le code généré appartient au projet utilisateur et ne dépend d'aucun service AuthBlueprint en production.

## 6. Références normatives

- `cli-specification-v1.0.md` : contrat fonctionnel, sécurité des écritures, transactions et codes de sortie.
- `project-context-spec-v1.0.md` : modèle ProjectContext, builder et validator.
- `project-context-detectors-spec-v1.0.md` : contrats des sept détecteurs et règles de compatibilité.
- Documentation produit AuthBlueprint v1.2 : vision, MVP, configuration et compatibilité.

En cas de divergence, les contrats techniques spécialisés régissent leur domaine ; la matrice produit v1.2 régit les versions officiellement supportées. Une modification ultérieure doit faire l'objet d'une nouvelle version documentaire et d'une revue croisée.

## 7. Historique des décisions

| Identifiant | Sujet | Statut |
|---|---|---|
| D1 | Langage et environnement | VALIDÉE |
| D2 | Architecture en couches et dépendances | VALIDÉE |
| D3 | Bootstrap et organisation des répertoires | VALIDÉE |
| D4 | Conventions de code | VALIDÉE |
| D5 | Contrats internes | VALIDÉE |
| D6 | Analyse centralisée du projet | VALIDÉE |
| D7 | Stratégie de détection | VALIDÉE |
| D8 | Séparation planification/exécution | VALIDÉE |
