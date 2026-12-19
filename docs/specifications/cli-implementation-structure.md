# AuthBlueprint — Structure d'implémentation de la CLI

**Version :** 1.0
**Statut :** PROPOSITION B6 — structure d'organisation soumise à revue ; les contrats hérités de D1 à D15, B1, B3, B4 et B5 restent normatifs et ne sont pas modifiés par ce document
**Périmètre :** arborescence cible, modules, responsabilités, points d'entrée, règles d'import, flux de collaboration entre modules, organisation des tests et conventions de modularité du code de la CLI
**Document propriétaire :** organisation du code de la CLI AuthBlueprint (B6)
**Baseline documentaire :** 3.6

> Ce document traduit les décisions [`cli-architecture-decisions-v1.0.md`](cli-architecture-decisions-v1.0.md) (D1 à D15) et les contrats B1, B3, B4, B5 et P1 en une organisation de code exploitable par une IA de codage. Il ne définit aucun nouveau comportement fonctionnel, aucune nouvelle signature de port, aucun nouvel invariant de plan ou de template. Les choix d'organisation propres à B6 sont des **propositions B6** : ils deviennent normatifs après revue et validation explicite de ce document et ne doivent pas être présentés comme déjà validés. Lorsqu'un point n'est pas tranché par une source normative, il est signalé en §12.

---

## 1. Objet, périmètre et hiérarchie normative

### 1.1 Rôle de B6

B6 répond à une seule question : **où placer quoi, et selon quelles règles de dépendance**, pour implémenter la CLI décrite par les documents normatifs existants.

Il définit :

- l'arborescence cible du dépôt, de `src/`, des ressources internes de templates et des tests ;
- la responsabilité de chaque module et les frontières public/privé entre modules ;
- la distinction entre point d'entrée npm, bootstrap, commandes Presentation et couches applicatives ;
- les règles d'import, la matrice de dépendances autorisées et la prévention des cycles ;
- les flux de collaboration entre modules à l'échelle du code, sans redéfinir les contrats B4 ou B5 ;
- l'organisation des tests, fakes et fixtures, sans réécrire la stratégie de tests D15/B3/B4/B5 ;
- les emplacements réservés aux sujets encore ouverts de B5 et les choix d'organisation restant à valider.

### 1.2 Ce que B6 ne définit pas

| Sujet | Document propriétaire |
|---|---|
| Comportement observable, commandes, options, grammaire, modes interactif/non interactif, prévisualisation et codes de sortie | [`cli-specification-v1.0.md`](cli-specification-v1.0.md) (B1) |
| Décisions d'architecture : couches, sens des dépendances, bootstrap séparé, analyse centralisée, planification, exécution transactionnelle, erreurs, tests | [`cli-architecture-decisions-v1.0.md`](cli-architecture-decisions-v1.0.md) (D1 à D15) |
| Schéma normalisé `ProjectContext`, builder, validator et invariants | [`project-context-spec-v1.0.md`](project-context-spec-v1.0.md) |
| Contrats des sept détecteurs spécialisés, priorités, snapshot et orchestration | [`project-context-detectors-spec-v1.0.md`](project-context-detectors-spec-v1.0.md) |
| Schéma de `authblueprint.config.json`, types, défauts, validation et sérialisation | [`authblueprint-config-schema-v1.0.md`](authblueprint-config-schema-v1.0.md) (D1) |
| Schéma de `authblueprint.manifest.json`, features, fichiers, empreintes, dépendances et provenance | [`authblueprint-manifest-schema-v1.0.md`](authblueprint-manifest-schema-v1.0.md) (D2) |
| États, préconditions, cohérence croisée, mise à jour et récupération du couple configuration/manifeste | [`configuration-and-manifest-lifecycle.md`](configuration-and-manifest-lifecycle.md) (D3) |
| Signatures JSDoc, erreurs et invariants des sept ports et de leurs adaptateurs | [`cli-internal-contracts-spec-v1.0.md`](cli-internal-contracts-spec-v1.0.md) (B3) |
| Schéma du `ChangePlan`, planification, prévisualisation, autorisation, journal, staging, revalidation, commit, rollback et reprise | [`change-plan-and-transaction-spec-v1.0.md`](change-plan-and-transaction-spec-v1.0.md) (B4) |
| Catalogue, identification, contexte de rendu, déterminisme, sécurité, staging et erreurs du système de templates | [`template-system-spec-v1.0.md`](template-system-spec-v1.0.md) (B5) |
| Architecture et conventions du **code généré dans le projet cible** | [`architecture-conventions.md`](../architecture/architecture-conventions.md) et futur `generated-auth-architecture-spec-v1.0.md` (E1) |
| Matrice des versions et combinaisons supportées | [`compatibility.md`](../product/compatibility.md) |

B6 ne doit pas être utilisé pour justifier une modification de D1 à D15, de B1, B3, B4 ou B5. En cas de divergence entre ce document et un contrat propriétaire, le contrat propriétaire prévaut et B6 doit être corrigé.

### 1.3 Hiérarchie normative applicable

L'ordre de lecture et de priorité est celui de [`docs/README.md`](../README.md) : documentation produit, spécification CLI fonctionnelle, décisions d'architecture CLI, contrats `ProjectContext` et détecteurs, contrats P1 (D1, D2, D3, B3, B4), contrat B5, puis présent document pour l'organisation du code. Les conventions d'architecture et le futur E1 décrivent le code généré et ne régissent pas l'organisation interne de la CLI.

### 1.4 Statut des énoncés

- **Hérité / normatif** : règle déjà imposée par un document propriétaire ; B6 ne fait que la localiser ou la rappeler avec renvoi.
- **Proposition B6** : choix d'organisation permettant d'implémenter les contrats existants. Ce choix n'est opposable qu'après validation de B6 ; il ne crée aucun contrat fonctionnel.
- **À VALIDER** : décision non tranchée par les sources, notamment les quatre décisions ouvertes de B5 (§12.1) ou un point d'organisation signalé en §12.2.

Dans le reste du document, les formulations normatives héritées (« doit », « ne doit jamais ») reprennent une exigence d'un document propriétaire ou une règle d'import nécessaire aux frontières de couches D2/D3. Les choix de fichiers et de sous-dossiers sont des propositions B6, sauf lorsqu'ils reprennent littéralement D3 ou B3.

---

## 2. Arborescence cible

### 2.1 Principes d'organisation

1. **Base D3 conservée.** Les quatre couches `presentation`, `application`, `domain`, `infrastructure` et le répertoire séparé `bootstrap` sont conservés. Les sous-dossiers ajoutés précisent la base D3 sans modifier les couches ni le sens des dépendances (D2, D3, B3 §6.1).
2. **Runtime CLI CommonJS.** Le code de la CLI est en JavaScript CommonJS avec JSDoc et vérification `checkJs` (D1, D4, D12). Les variantes JavaScript/TypeScript et CommonJS/ESM concernent le code généré, pas le runtime de la CLI.
3. **Ressources internes hors du code.** Les templates sont des ressources versionnées internes au package CLI (B5). Ils résident dans un répertoire dédié `templates/`, distinct du code exécutable et des tests, et sont chargés via `FileSystem` ou un chargeur interne dédié sans écriture dans le projet cible.
4. **Une responsabilité principale par fichier.** Un fichier porte un rôle identifiable ; les fichiers « fourre-tout » sont interdits (§11).
5. **Points d'entrée minces.** L'entrée npm et le bootstrap ne contiennent ni logique métier ni rendu d'interface ; ils délèguent aux modules spécialisés.
6. **Tests séparés du code de production.** `tests/` n'est jamais importé par `src/` ni par `bin/`.
7. **Adaptateurs aux emplacements B3.** `NodeFileSystem`, `ChildProcessRunner`, les gestionnaires de paquets, `StructuredLogger`, l'assemblage `ProjectAnalyzer`/détecteurs, `FileManifestRepository` et `TerminalPrompt` respectent les emplacements fixés en B3 §5–6.

### 2.2 Arborescence cible proposée

```text
authblueprint/
├── bin/
│   └── authblueprint.js                  # entrée npm exécutable (shebang, délègue au bootstrap)
├── src/
│   ├── presentation/
│   │   ├── commands/
│   │   │   ├── command-registry.js       # définition/enregistrement des commandes et options
│   │   │   ├── menu-command.js           # commande implicite de lancement sans argument
│   │   │   ├── init-command.js
│   │   │   ├── add-command.js
│   │   │   ├── list-command.js
│   │   │   ├── config-command.js
│   │   │   ├── doctor-command.js
│   │   │   ├── remove-command.js
│   │   │   └── update-command.js
│   │   ├── parsing/
│   │   │   ├── argument-parser.js        # analyse syntaxique argv selon B1 §13.1
│   │   │   └── argument-validator.js     # validation des options/valeurs selon B1
│   │   ├── adaptation/
│   │   │   ├── command-handler.js        # adaptation commande -> cas d'utilisation
│   │   │   └── exit-code-presentation.js # données de présentation liées aux issues
│   │   ├── interactive/
│   │   │   ├── interactive-menu.js       # menu TTY et aiguillage vers commandes
│   │   │   └── confirmation-flow.js      # orchestration des confirmations (via port Prompt)
│   │   ├── prompts/
│   │   │   └── terminal-prompt.js        # TerminalPrompt, adaptateur du port Prompt (B3)
│   │   └── output/
│   │       ├── output-writer.js          # sorties écran structurées, sans logique métier
│   │       ├── preview-renderer.js       # prévisualisation dérivée du seul ChangePlan
│   │       ├── result-renderer.js        # projection des résultats de cas d'utilisation
│   │       └── error-renderer.js         # messages d'erreur non sensibles
│   ├── application/
│   │   ├── use-cases/
│   │   │   ├── init-project.js
│   │   │   ├── add-feature.js
│   │   │   ├── list-features.js
│   │   │   ├── configure-project.js
│   │   │   ├── diagnose-project.js
│   │   │   ├── remove-feature.js
│   │   │   └── update-project.js
│   │   ├── services/
│   │   │   ├── configuration-lifecycle-service.js  # logique D3 sans port dédié
│   │   │   ├── feature-catalog-service.js          # sélection des features/prérequis
│   │   │   ├── change-planner.js                   # ChangePlanner B4
│   │   │   ├── change-executor.js                  # ChangeExecutor B4
│   │   │   └── template-integration-service.js     # intégration applicative B5
│   │   ├── ports/
│   │   │   ├── file-system.js
│   │   │   ├── process-runner.js
│   │   │   ├── package-manager.js
│   │   │   ├── logger.js
│   │   │   ├── prompt.js
│   │   │   ├── project-analyzer.js
│   │   │   └── manifest-repository.js
│   │   ├── results/
│   │   │   ├── use-case-result.js        # enveloppes de résultat métier attendu
│   │   │   └── result-codes.js           # codes de résultat non sensibles
│   │   └── errors/
│   │       └── application-error.js      # erreur technique applicative (code/message/cause, D14)
│   ├── domain/
│   │   ├── entities/
│   │   │   ├── feature.js                # entité de catalogue de fonctionnalité
│   │   │   ├── project-configuration.js  # modèle de configuration effective validée
│   │   │   └── manifest.js               # modèle de manifeste local
│   │   ├── value-objects/
│   │   │   ├── project-root-path.js
│   │   │   ├── relative-path.js
│   │   │   ├── feature-id.js
│   │   │   ├── template-id.js
│   │   │   └── sha256.js
│   │   ├── rules/
│   │   │   ├── config-rules.js           # validation/sérialisation pure D1
│   │   │   ├── manifest-rules.js         # validation/sérialisation pure D2
│   │   │   ├── lifecycle-rules.js        # transitions et cohérence D3
│   │   │   ├── feature-rules.js          # dépendances et prérequis de features
│   │   │   └── path-safety-rules.js      # règles de chemins B5 (sans I/O)
│   │   ├── errors/
│   │   │   └── domain-error-codes.js
│   │   └── types/
│   │       └── shared-types.js           # typedefs JSDoc transverses du cœur
│   ├── infrastructure/
│   │   ├── filesystem/
│   │   │   └── node-file-system.js       # NodeFileSystem
│   │   ├── process/
│   │   │   └── child-process-runner.js   # ChildProcessRunner
│   │   ├── package-managers/
│   │   │   ├── npm-package-manager.js
│   │   │   ├── pnpm-package-manager.js
│   │   │   ├── yarn-package-manager.js
│   │   │   └── package-manager-selector.js
│   │   ├── project-detectors/
│   │   │   ├── project-analyzer.js       # assemblage du port ProjectAnalyzer
│   │   │   ├── project-context-builder.js
│   │   │   ├── project-context-validator.js
│   │   │   ├── observation-snapshot.js
│   │   │   └── detectors/
│   │   │       ├── project-detector.js
│   │   │       ├── runtime-detector.js
│   │   │       ├── language-detector.js
│   │   │       ├── package-manager-detector.js
│   │   │       ├── framework-detector.js
│   │   │       ├── database-detector.js
│   │   │       └── authblueprint-detector.js
│   │   ├── manifest/
│   │   │   ├── file-manifest-repository.js
│   │   │   └── manifest-serializer.js    # délègue aux règles pures D2
│   │   ├── logging/
│   │   │   └── structured-logger.js
│   │   └── templates/
│   │       ├── template-catalog-loader.js
│   │       ├── template-resolver.js
│   │       ├── template-context-validator.js
│   │       ├── template-renderer.js       # emplacement du moteur de rendu (B5 §15.1)
│   │       ├── template-variant-resolver.js
│   │       ├── template-normalizer.js     # normalisation B5 §7.5/§10.2
│   │       └── template-metadata-generator.js
│   └── bootstrap/
│       ├── cli.js                        # démarrage, orchestration d'exécution, issue
│       ├── container.js                  # composition root et injection
│       ├── exit-codes.js                 # table centrale des codes de sortie B1 §10
│       └── error-exit-mapper.js          # projection technique -> code/message
├── templates/
│   ├── catalog.js                        # index logique des templates et métadonnées
│   ├── core/                             # ressources internes du socle
│   └── features/                         # ressources internes des fonctionnalités
├── tests/
│   ├── unit/
│   │   ├── domain/
│   │   ├── application/
│   │   ├── presentation/
│   │   └── infrastructure/               # composants purs sans I/O réelle
│   ├── integration/
│   │   ├── adapters/
│   │   ├── application/
│   │   └── cli/
│   ├── e2e/
│   ├── fixtures/
│   │   ├── projects/
│   │   ├── templates/
│   │   └── cli/
│   └── support/
│       ├── fakes/
│       └── helpers/
├── package.json
├── jsconfig.json                         # checkJs pour le code JavaScript
├── jest.config.js
├── README.md
├── CHANGELOG.md
└── docs/
```

### 2.3 Lecture de l'arborescence

- `bin/` contient uniquement le lanceur npm ; il ne porte aucune logique de commande.
- `src/presentation/` contient l'interface terminal : enregistrement des commandes, analyse syntaxique, menu, prompts et rendu des sorties, prévisualisations et erreurs.
- `src/application/` contient les cas d'utilisation, les services d'orchestration, les contrats de ports et les erreurs/résultats applicatifs. `ChangePlanner` et `ChangeExecutor` y sont placés comme services applicatifs utilisant les ports B3.
- `src/domain/` contient les entités, objets-valeurs, règles pures, codes d'erreur et types partagés ; il n'accède à aucun fichier, processus, terminal ou module Node.js.
- `src/infrastructure/` contient les adaptateurs concrets et les ressources logicielles internes, dont les détecteurs, le dépôt de manifeste et le système de templates.
- `src/bootstrap/` contient le point de composition et le démarrage ; il est le seul endroit qui assemble les implémentations concrètes et les cas d'utilisation.
- `templates/` héberge les ressources de templates versionnées ; leur chemin physique est indépendant des identifiants logiques B5.
- `tests/` regroupe les tests, fixtures et fakes ; aucun fichier de `tests/` n'est importé par le code de production.

### 2.4 Fichiers de configuration et d'outillage proposés

| Fichier | Rôle |
|---|---|
| `package.json` | Nom du package npm `authblueprint`, champ `bin` pointant vers `bin/authblueprint.js`, type de module CommonJS du runtime CLI, scripts de test/vérification ; ne contient aucun secret ni état de projet cible |
| `jsconfig.json` | Active `checkJs` et les types JSDoc du projet CLI, conformément à D4 |
| `jest.config.js` | Point de configuration Jest pour `tests/` ; ne définit aucune logique applicative |
| `bin/authblueprint.js` | Fichier exécutable déclaré par `package.json` ; contient le shebang et délègue à `src/bootstrap/cli.js` |

L'existence exacte de `jsconfig.json` et `jest.config.js` comme fichiers séparés est une proposition B6 ; la vérification `checkJs` et l'usage de Jest sont, eux, normatifs (D4, D15). Aucun autre outil de build ou de distribution n'est introduit par B6.

---

## 3. Organisation de Presentation

Presentation est la couche d'interface terminal. Elle connaît le comportement observable B1 et les cas d'utilisation applicatifs, mais ne connaît ni les adaptateurs concrets (sauf `TerminalPrompt`, injecté derrière le port `Prompt`), ni les détails de fichiers, de processus ou de transactions. Elle ne réalise aucune écriture projet et ne détient aucune règle de détection, de planification ou de cycle de vie.

### 3.1 Modules et responsabilités

| Module / dossier | Responsabilité | Ne doit pas faire |
|---|---|---|
| `bin/authblueprint.js` | Point d'entrée npm exécutable : shebang, invocation unique du bootstrap, aucune logique métier ni formatage d'erreur détaillé | Parser les commandes, créer les adaptateurs, appeler les cas d'utilisation directement |
| `presentation/commands/command-registry.js` | Déclarer et enregistrer les commandes, leurs noms, options et handlers ; résoudre `--help`, `--version` et la commande inconnue selon B1 | Exécuter les cas d'utilisation ou écrire dans le projet |
| `presentation/commands/<commande>-command.js` | Associer une commande (`init`, `add`, `list`, `config`, `doctor`, `remove`, `update`) à sa validation d'arguments, au cas d'utilisation adapté et au rendu de son résultat | Contenir des règles métier, des transactions ou des accès directs au système de fichiers |
| `presentation/commands/menu-command.js` | Traiter le lancement sans argument : en TTY, ouvrir le menu interactif ; hors TTY, appliquer le comportement B1 §4.1 sans inventer de mode implicite | Décider des opérations métier ou exécuter directement des mutations |
| `presentation/parsing/argument-parser.js` | Transformer `argv` en commande, options et paramètres selon la grammaire B1 §13.1 | Valider les règles métier, choisir un gestionnaire de paquets ou lire le projet |
| `presentation/parsing/argument-validator.js` | Vérifier les options, valeurs, combinaisons et préconditions d'argument ; signaler les erreurs de syntaxe/option avec le code de sortie `2` | Interpréter l'état du projet ou du manifeste au-delà des erreurs d'arguments |
| `presentation/adaptation/command-handler.js` | Adaptateur commun commande → cas d'utilisation : construit l'entrée du cas d'utilisation à partir des arguments validés et du contexte d'exécution (TTY, options), sans instancier de services | Appeler `infrastructure/*`, `FileSystem` ou `ChangeExecutor` directement |
| `presentation/adaptation/exit-code-presentation.js` | Exposer les informations de présentation associées aux issues (succès, annulation, erreur métier attendue, erreur technique) sans dupliquer la table centrale du bootstrap | Définir des codes de sortie divergents de B1 §10 |
| `presentation/interactive/interactive-menu.js` | Afficher le menu TTY (Initialize/Add/List/Manage config/Diagnostics/Remove/Update/Exit) et ré-aiguiller vers les mêmes commandes/handlers que l'usage direct | Réimplémenter les opérations dans le menu ou écrire dans le projet |
| `presentation/interactive/confirmation-flow.js` | Organiser les questions et confirmations utilisateur au-dessus du port `Prompt` ; appliquer le défaut sûr « Non » et les règles de mode non interactif B1 | Appeler `TerminalPrompt` en dur ou contenir des décisions de planification |
| `presentation/prompts/terminal-prompt.js` | Unique adaptateur de `Prompt` (`TerminalPrompt`), entrées/sorties terminal, fonctions pures de lecture de réponse | Accéder au projet, aux templates, aux logs ou au système de fichiers |
| `presentation/output/output-writer.js` | Écrire les sorties utilisateur sur les flux fournis par le bootstrap ; gérer la langue anglaise par défaut et les messages non sensibles | Écrire dans le projet ou journaliser des secrets |
| `presentation/output/preview-renderer.js` | Produire la prévisualisation affichée **exclusivement** à partir du `ChangePlan` : opération, fichiers, dépendances, tests, conflits, avertissements, résumé et mention « aucun fichier modifié » | Lire le disque pour compléter l'aperçu, exposer le contenu complet des fichiers ou des secrets |
| `presentation/output/result-renderer.js` | Projeter les résultats des cas d'utilisation (`list`, `doctor`, succès de `init/add/remove/update/config`) en sorties lisibles | Recalculer l'état du projet ou les actions du plan |
| `presentation/output/error-renderer.js` | Afficher un message d'erreur explicatif non sensible et, le cas échéant, l'aide pertinente | Exposer les causes brutes, valeurs d'environnement, chaînes de connexion ou secrets |

### 3.2 Séparation des responsabilités internes

- **Définition/enregistrement** : `command-registry.js` et les modules `<commande>-command.js` décrivent la surface CLI et l'associent aux handlers. Le registre est explicite et déterministe ; il ne fait pas de découverte dynamique de fichiers.
- **Analyse et validation syntaxique** : `argument-parser.js` puis `argument-validator.js` traitent uniquement les arguments. Une erreur d'argument produit une issue de code `2` et n'appelle aucun cas d'utilisation.
- **Adaptation vers les cas d'utilisation** : les commands ne contiennent pas la logique métier ; elles délèguent à un handler qui reçoit les cas d'utilisation par injection ou par conteneur bootstrap. L'entrée d'un cas d'utilisation est construite à partir des arguments validés et d'informations d'exécution (par exemple l'indicateur de TTY ou l'option `--yes`), jamais à partir d'une lecture directe du projet.
- **Menu interactif** : le lancement sans argument en TTY affiche le menu B1 §4.1 ; chaque entrée réutilise le même chemin commande → handler → cas d'utilisation que l'appel direct. Le menu n'est pas un second moteur fonctionnel.
- **Prompts** : `TerminalPrompt` implémente le port `Prompt` et reste confiné à `presentation/prompts/`. Les textes et l'orchestration des questions relèvent de Presentation ; les décisions métier restent dans Application/Domain. Le bootstrap injecte `TerminalPrompt` derrière le port `Prompt`.
- **Sortie, prévisualisation et erreurs** : la prévisualisation est une projection du `ChangePlan` (B4 §5.2) ; le rendu de résultat ne relit pas le projet. Les erreurs techniques remontent au bootstrap pour la projection centralisée en code de sortie (D14), tandis que Presentation fournit le rendu non sensible du message.

### 3.3 Règles de dépendance de Presentation

- Presentation peut importer `application/use-cases/*`, `application/ports/*`, `application/results/*`, `application/errors/*`, `domain/types/*`, `domain/errors/*` et ses propres sous-modules.
- Presentation **ne doit jamais** importer `infrastructure/*`, `bootstrap/*`, des modules Node.js d'accès disque/processus (`fs`, `child_process`, etc.), ni instancier `TerminalPrompt` directement en dehors du bootstrap.
- Les commandes reçoivent les cas d'utilisation et le port `Prompt` injectés ; elles ne construisent pas l'adaptateur de prompt.
- Les règles de grammaire, de mode interactif et de codes de sortie renvoient à B1 ; Presentation ne redéfinit pas la grammaire en dehors du parseur/validateur.

---

## 4. Organisation d'Application

Application orchestre les cas d'utilisation et les services métier à partir des ports B3 et des règles Domain. Elle ne connaît ni Node.js de bas niveau, ni les adaptateurs concrets, ni les détails d'interface terminal.

### 4.1 Modules et responsabilités

| Module / dossier | Responsabilité | Ne doit pas faire |
|---|---|---|
| `application/use-cases/init-project.js` | Orchestrer `init` : préconditions D3, mode `new|existing`, analyse, préparation du plan, prévisualisation/autorisation via session, exécution | Lire/écrire directement des fichiers, choisir un autre gestionnaire, construire un adaptateur |
| `application/use-cases/add-feature.js` | Orchestrer `add` : validation de la feature, prérequis, planification, autorisation et exécution | Modifier un fichier ou installer un package hors `ChangeExecutor` |
| `application/use-cases/list-features.js` | Retourner les fonctionnalités disponibles/installées selon les options de `list`, à partir du catalogue et du manifeste validé | Modifier l'état du projet ou installer quoi que ce soit |
| `application/use-cases/configure-project.js` | Orchestrer `config` : lecture/validation D1/D3, préparation de la configuration candidate, plan `authblueprint-config`, autorisation et exécution | Écrire la configuration hors `ChangeExecutor` ; toucher au manifeste hors plan |
| `application/use-cases/diagnose-project.js` | Orchestrer `doctor` : analyse en lecture seule, diagnostics D3, vérifications de transaction incomplète et rapport | Toute mutation, réparation ou récupération automatique |
| `application/use-cases/remove-feature.js` | Orchestrer `remove` : vérification des dépendances, actions `keep`/conflits, plan, autorisation, exécution | Supprimer un fichier ou un package directement |
| `application/use-cases/update-project.js` | Orchestrer `update` : comparaison manifeste/catalogue B5, conflits de fichiers modifiés, plan, autorisation, exécution | Écraser un fichier modifié manuellement ou migrer implicitement un schéma |
| `application/services/configuration-lifecycle-service.js` | Implémenter la logique D3 sans port dédié : lecture via `FileSystem`, validation D1, évaluation de l'état du couple et préparation d'une action `authblueprint-config` | Lire/écrire le manifeste à la place de `ManifestRepository` ; écrire directement la configuration |
| `application/services/feature-catalog-service.js` | Exposer les features du catalogue, leurs dépendances/prérequis et leur compatibilité déclarée avec la configuration/le contexte, sans dupliquer le catalogue B5 | Détecter le projet ou décider seule de l'architecture du code généré |
| `application/services/change-planner.js` | Implémenter `ChangePlanner` B4 : planification en lecture seule, préconditions D3, actions fichiers/dépendances/tests, conflits, avertissements, `ChangePlan` immuable | Écrire, créer un répertoire, installer un package, lancer une commande externe |
| `application/services/change-executor.js` | Implémenter `ChangeExecutor` B4 : recevoir un plan autorisé, appliquer le cycle `stage -> revalidate -> apply -> verify -> commit` via les ports, rollback/reprise selon B4 | Recalculer le plan, choisir un autre gestionnaire, écrire hors transaction |
| `application/services/template-integration-service.js` | Intégrer B5 côté applicatif : résoudre les templates requis, valider le contexte de rendu, obtenir contenus/métadonnées pour `ChangePlanner` | Écrire dans le projet, exposer des secrets, redéfinir les règles du moteur ou le mécanisme de composition ouvert |
| `application/ports/*` | Déclarer les sept contrats B3 (`FileSystem`, `ProcessRunner`, `PackageManager`, `Logger`, `Prompt`, `ProjectAnalyzer`, `ManifestRepository`) avec leurs typedefs JSDoc et erreurs rattachées | Contenir une implémentation concrète ou une importation `infrastructure/*` |
| `application/results/*` | Définir les enveloppes de résultats des cas d'utilisation pour les erreurs métier attendues (statut, code, données projetées, avertissements) | Lever des exceptions pour les situations métier attendues ou contenir des messages sensibles |
| `application/errors/application-error.js` | Fournir la classe d'erreur technique applicative de base (`code`, `message` non sensible, `cause`) et les aides de construction | Exposer des valeurs d'environnement, des chemins sensibles ou des secrets |

### 4.2 Orchestration de `ProjectAnalyzer`

- Le port `ProjectAnalyzer` est défini dans `application/ports/project-analyzer.js` ; son implémentation concrète est assemblée dans `infrastructure/project-detectors/project-analyzer.js` et injectée par le bootstrap.
- `ProjectAnalyzer.analyze({ rootPath, projectMode, signal? })` est **l'unique porte d'entrée** de l'analyse côté applicatif (D9, B3 §5.6). `projectMode` (`new`, `existing`, `unknown`) est fourni par le cas d'utilisation ; il n'est jamais déduit du seul manifeste.
- Aucun service applicatif ne réimplémente une détection, ne scanne un fichier de configuration ou ne lance les détecteurs. L'orchestration applicative se limite à choisir le `projectMode`, appeler le port, traiter les erreurs `PROJECT_ANALYSIS_FAILED` / `PROJECT_CONTEXT_VALIDATION_FAILED` et transmettre le `ProjectContext` validé aux services de planification et au service de cycle de vie D3.
- Les sept détecteurs spécialisés, le builder et le validator restent des collaborateurs internes de l'implémentation Infrastructure ; Application ne les importe pas directement.

### 4.3 Orchestration `ChangePlanner` / `ChangeExecutor` et intégration des templates

- `ChangePlanner.plan(input)` est le seul producteur de `ChangePlan` (B4 §5). Il lit l'état via les ports en lecture seule, vérifie les préconditions D3, interroge le catalogue/features B5, obtient les contenus rendus par l'intégration templates et inscrit les actions `create/replace/delete/keep`, `authblueprint-config`, `manifest`, dépendances, tests, conflits et avertissements. Il ne produit jamais plus qu'un plan non exécutable en cas de conflit bloquant.
- `ChangeExecutor` reçoit exclusivement un `ChangePlan` disposant d'une `PlanAuthorization` valide et applique le cycle transactionnel B4. Il est le seul composant autorisé à écrire dans le staging, créer/remplacer/supprimer des fichiers du projet, installer/désinstaller des packages et mettre à jour configuration/manifeste (B4 §6, B5 §12.6).
- L'intégration des templates côté Application (`template-integration-service.js`) ne crée pas de huitième port D5/B3. Elle déclare un collaborateur technique interne attendu (chargement du catalogue, validation du contexte, rendu, adaptation des variantes, normalisation et métadonnées B5) dont l'implémentation réside dans `infrastructure/templates/` et est injectée par le bootstrap. Ce collaborateur est un détail d'assemblage, pas un port externe B3.
- Le contenu rendu circule dans le plan comme contenu déjà rendu et validé ; `ChangeExecutor` ne relance pas le rendu. `template-integration-service` ne participe ni au staging, ni à l'application, ni au rollback (B5 §12).
- Pour `config`, le service de cycle de vie D3 prépare l'unique action `authblueprint-config` et le planificateur l'inscrit ; aucun fichier généré, aucune action manifeste et aucune dépendance ne sont ajoutés par cette commande.
- Pour `doctor`, les cas d'utilisation utilisent uniquement les ports en lecture et les services D3 en lecture ; aucune récupération ou réparation automatique n'est préparée.

### 4.4 Résultats, erreurs et annulation

- Les situations métier attendues (manifeste invalide, conflit de fichier, choix annulé, précondition de projet non satisfaite, échec fonctionnel d'une commande de gestionnaire de paquets, etc.) sont retournées comme **résultats typés** par les cas d'utilisation (B3 §3.2, D14). Elles ne lèvent pas d'exception de contrôle.
- Les erreurs techniques (échec d'E/S, échec d'un détecteur obligatoire, erreur de syntaxe de template, corruption de transaction, etc.) utilisent les classes d'erreur applicatives avec `code`, `message` non sensible et `cause` (D14). Les erreurs de port restent conformes à B3 §4.
- Les cas d'utilisation propagent `AbortSignal` aux ports qui l'acceptent (B3 §3.4) et distinguent annulation utilisateur (`ANNULATION`/code de sortie `5` selon B1) d'une erreur technique.
- Application ne journalise que via le port `Logger` injecté ; aucun `console.log`, `process.stdout` ou accès direct à `process.env` n'est autorisé dans les cas d'utilisation et services. Les messages ne contiennent jamais de secret ni de valeur d'environnement.

---

## 5. Organisation de Domain

Domain contient le cœur métier pur de la CLI : entités, objets-valeurs, règles de validation et de cohérence, codes d'erreur et types partagés. Il ne dépend d'aucune couche externe (D2), d'aucun port et d'aucun module Node.js.

### 5.1 Modules et responsabilités

| Module / dossier | Responsabilité | Contraintes |
|---|---|---|
| `domain/entities/feature.js` | Représenter une fonctionnalité du catalogue canonique (identifiant, métadonnées métier, dépendances déclarées) sans accès I/O | Aucune dépendance à Application, Infrastructure, Presentation ou Bootstrap |
| `domain/entities/project-configuration.js` | Représenter la configuration effective validée D1 et ses sections | Ne contient ni lecture/écriture de fichier ni sérialisation réseau |
| `domain/entities/manifest.js` | Représenter le manifeste local validé D2 (features, fichiers, templates, empreintes, dépendances, provenance) | Ne contient ni accès disque ni mutation transactionnelle |
| `domain/value-objects/project-root-path.js` | Normaliser et valider un chemin racine de projet absolu selon les règles de chemins B3/B5 | Aucune I/O ; ne résout pas les liens physiques |
| `domain/value-objects/relative-path.js` | Normaliser et valider un chemin relatif de fichier généré/cible | Refuse les traversées et chemins absolus selon les règles B5/D2 ; pas d'I/O |
| `domain/value-objects/feature-id.js` | Valider les identifiants de fonctionnalité (`registration`, `email-verification`, `login`, `refresh` en MVP) | Ensemble canonique piloté par le catalogue, sans détection |
| `domain/value-objects/template-id.js` | Valider le format d'identifiant logique stable de template (`^[a-z][a-z0-9]*(?:[.-][a-z0-9]+)*$`, longueur ≤ 128) conformément à B5 §4.2 | Ne connaît pas le chemin physique des ressources |
| `domain/value-objects/sha256.js` | Valider/format d'une empreinte SHA-256 hexadécimale | Aucun calcul cryptographique ici ; calcul via Infrastructure si nécessaire |
| `domain/rules/config-rules.js` | Valider et sérialiser canoniquement les données de configuration selon D1 (valeurs par défaut, contraintes, unicité, collisions) | Fonctions pures ; aucune lecture de fichier ni de `process.env` |
| `domain/rules/manifest-rules.js` | Valider et sérialiser canoniquement le manifeste selon D2 (champs, types, invariants, références, cohérence) | Fonctions pures ; aucune écriture ni migration implicite |
| `domain/rules/lifecycle-rules.js` | Déterminer les états et préconditions du couple configuration/manifeste selon D3 à partir de données validées | Aucune réparation ; ne porte pas les E/S de lecture |
| `domain/rules/feature-rules.js` | Appliquer les règles de dépendances/prérequis des fonctionnalités du catalogue MVP | Ne détecte pas le projet ; n'invente pas de feature hors catalogue |
| `domain/rules/path-safety-rules.js` | Appliquer les règles pures de résolution/validation de chemins B5 (traversée, chemins réservés, collisions) | Ne lit pas le disque ; ne remplace pas la revalidation B4 |
| `domain/errors/domain-error-codes.js` | Centraliser les codes d'erreur métier/domaine stables et non sensibles | Aucun message localisé, aucune donnée sensible |
| `domain/types/shared-types.js` | Définir les typedefs JSDoc partagés entre Application et Domain (identifiants, enums, structures communes) | Aucune dépendance runtime ; uniquement des types/constantes pures |

### 5.2 Règles de frontière

- Domain **ne doit jamais** importer Application, Infrastructure, Presentation, Bootstrap, les ports, ni les modules Node.js intégrés (`fs`, `path`, `child_process`, `process`, `console`, etc.). Il ne reçoit pas non plus de flux terminal ou de contexte d'exécution.
- Les fonctions Domain sont pures et déterministes : mêmes entrées, même résultat ; aucune mutation de singleton, aucun accès à l'horloge, au hasard, au réseau ou à l'environnement.
- La sérialisation canonique D1/D2 (format JSON exact, ordre, retour à la ligne final) est placée en règles Domain pures lorsque sa spécification est normative ; les adaptateurs Infrastructure (`FileManifestRepository`, chargement de configuration) l'appellent sans la redéfinir. Cette localisation exacte est une proposition B6 à confirmer (§12.2).
- Les erreurs Domain décrivent des violations de règles ou des états invalides ; les situations métier attendues remontent en résultats typés au niveau Application (D14). Les codes exposés restent stables et non sensibles.
- Domain ne connaît ni les templates physiques, ni le moteur de rendu, ni le mode interactif, ni les codes de sortie CLI. Il peut connaître les valeurs métier du catalogue MVP (features, dépendances, contraintes de chemins) sans détenir les contenus de templates.

---

## 6. Organisation d'Infrastructure

Infrastructure implémente les contrats définis côté Application (ports B3) et les collaborateurs techniques internes, à l'exception de `TerminalPrompt` placé en Presentation. Elle peut dépendre des contrats Application et de Domain, jamais de Presentation ni du Bootstrap.

### 6.1 Adaptateurs et emplacements normatifs (rappel B3)

| Port / collaborateur | Implémentation concrète | Emplacement | Dépendances autorisées |
|---|---|---|---|
| `FileSystem` | `NodeFileSystem` | `infrastructure/filesystem/node-file-system.js` | API Node.js `fs/promises`, `path` |
| `ProcessRunner` | `ChildProcessRunner` | `infrastructure/process/child-process-runner.js` | API Node.js `child_process` (`spawn` sans shell) |
| `PackageManager` | `NpmPackageManager`, `PnpmPackageManager`, `YarnPackageManager` | `infrastructure/package-managers/*.js` | `ProcessRunner`, `FileSystem` |
| `Logger` | `StructuredLogger` | `infrastructure/logging/structured-logger.js` | sortie stderr et/ou fichier temporaire utilisateur |
| `Prompt` | `TerminalPrompt` | `presentation/prompts/terminal-prompt.js` | entrées/sorties terminal, port `Prompt` |
| `ProjectAnalyzer` | assemblage des sept détecteurs, builder et validator | `infrastructure/project-detectors/` | `FileSystem`, détecteurs spécialisés |
| `ManifestRepository` | `FileManifestRepository` | `infrastructure/manifest/file-manifest-repository.js` | `FileSystem`, règles/validateurs D2, sérialiseur |

Les sous-dossiers `infrastructure/process/`, `infrastructure/package-managers/`, `infrastructure/project-detectors/` et `infrastructure/manifest/` sont conformes à B3 §6.1 ; aucun adaptateur d'un port B3 n'est déplacé hors de ces emplacements.

### 6.2 FileSystem et ProcessRunner

- `NodeFileSystem` encapsule toutes les opérations fichier via `fs/promises` et `path`, en respectant les modes, erreurs et chemins de B3 §5.1. Il ne prend aucune décision métier et n'écrit jamais hors des chemins demandés par un appelant autorisé.
- `ChildProcessRunner` encapsule `child_process.spawn` sans shell (B3 §5.2) et retourne les résultats/erreurs de port sans fuite de sortie brute sensible.
- Les écritures du projet ne sont jamais effectuées directement par un service ou un cas d'utilisation : seuls `ChangeExecutor` et ses collaborateurs autorisés les réalisent dans le cadre transactionnel B4, en s'appuyant sur `FileSystem`.

### 6.3 Gestionnaires de paquets

- `NpmPackageManager`, `PnpmPackageManager` et `YarnPackageManager` implémentent chacun le port `PackageManager` avec `kind` figé à l'instanciation et composent `ProcessRunner` + `FileSystem`, conformément à B3 §5.3. Aucun adaptateur ne bascule vers un autre gestionnaire en cas d'échec.
- `package-manager-selector.js` est un collaborateur de sélection/composition, pas un port. Il lit le gestionnaire depuis un `ProjectContext` et une configuration **validés** ; il ne lance aucune détection, n'installe aucun gestionnaire et ne choisit pas de repli en cas d'ambiguïté (une ambiguïté est traitée en conflit/erreur en amont). Son résultat est un adaptateur `PackageManager` conforme au `kind` validé.
- Le bootstrap est le seul à instancier et fournir les adaptateurs concrets ; Application reçoit le port `PackageManager` sans connaître `NpmPackageManager`, `PnpmPackageManager` ou `YarnPackageManager`. La modalité exacte d'injection paresseuse après analyse est un point d'organisation à valider (§12.2).

### 6.4 Détecteurs et `ProjectContext`

- `infrastructure/project-detectors/detectors/` contient les sept détecteurs spécialisés définis par `project-context-detectors-spec-v1.0.md` : `ProjectDetector`, `RuntimeDetector`, `LanguageDetector`, `PackageManagerDetector`, `FrameworkDetector`, `DatabaseDetector` et `AuthBlueprintDetector`. Chaque détecteur a un fichier dédié et n'écrit jamais.
- `observation-snapshot.js` porte la structure du snapshot intermédiaire des observations ; `project-context-builder.js` le transforme en `ProjectContext` normalisé sans inventer de valeur ; `project-context-validator.js` retourne le résultat structuré `{ isValid, issues }` sans exception pour les violations ordinaires (spécification `project-context-spec-v1.0.md` §7).
- `project-analyzer.js` assemble les sept détecteurs en parallèle, gère l'échec technique d'un détecteur obligatoire (`PROJECT_ANALYSIS_FAILED`) et la validation finale (`PROJECT_CONTEXT_VALIDATION_FAILED`), puis retourne le contexte validé. Il est strictement en lecture seule et ne lit jamais `.env` ni ne suit les liens hors racine (B3 §5.6).
- Les détecteurs dépendent du port `FileSystem` en lecture via injection ; ils ne connaissent ni les cas d'utilisation, ni les templates, ni le plan transactionnel.

### 6.5 Manifeste, configuration et journalisation

- `FileManifestRepository` implémente `read` et `prepareWrite` de B3 §5.7 : lecture/validation D2, distinction `absent`/`valid`/`invalid`/`unreadable`, production du contenu canonique et de son empreinte, sans aucune écriture directe. `manifest-serializer.js` encapsule la sérialisation canonique en s'appuyant sur les règles Domain D2.
- La configuration n'a **aucun port dédié** (B3 §5.8). Sa lecture, sa validation et la préparation de son contenu sont effectuées par le service de cycle de vie côté Application, via `FileSystem`, les règles D1 et le moteur transactionnel B4 pour l'écriture (`kind: authblueprint-config`). `infrastructure/filesystem/` fournit les primitives ; aucun `ConfigRepository` n'est créé.
- `StructuredLogger` implémente le port `Logger` avec événements structurés expurgés, clés sensibles supprimées et sans fichier de log permanent dans le projet cible (B3 §5.4). L'instance est injectée ; aucun module n'accède directement à la console système pour journaliser.

### 6.6 Système de templates et ressources internes

Le système de templates B5 est organisé en composants internes Infrastructure, sans créer de port B3 supplémentaire. Les composants restent remplaçables et ne tranchent pas les décisions ouvertes de B5 :

| Module proposé | Responsabilité bornée | Décision ouverte associée |
|---|---|---|
| `templates/` (racine) | Ressources internes versionnées : `catalog.js` et fichiers de templates ; identifiants logiques indépendants des chemins | Contenu exact des templates hors B6 ; syntaxe dépendante du moteur retenu, à adapter |
| `template-catalog-loader.js` | Charger et exposer le catalogue versionné, ses métadonnées et validations B5 ; ne détecte rien | Stratégie de cache éventuelle (§12.1.3) |
| `template-resolver.js` | Résoudre les templates requis par feature/version/compatibilité déclarée `compatibleWith` et prérequis ; signaler `TEMPLATE_NOT_FOUND`, `TEMPLATE_MISSING_DEPENDENCY` | Mécanisme de composition des fichiers partagés (§12.1.2) |
| `template-context-validator.js` | Valider le contexte de rendu avant chaque rendu selon B5 §6.5 ; refuser variables inconnues/manquantes/invalides et secrets | Aucune décision ouverte ; règles B5 normatives |
| `template-renderer.js` | Envelopper le moteur de rendu retenu, configuré strictement, avec helpers déterministes et échappement adapté | Choix du moteur de rendu (§12.1.1) |
| `template-variant-resolver.js` | Sélectionner/calculer les variantes JavaScript/TypeScript, CommonJS/ESM, Layered/Feature-based et chemins personnalisés sans I/O | Aucune décision ouverte ; règles B5 §8 |
| `template-normalizer.js` | Appliquer la normalisation post-rendu limitée normative (LF, suppression des espaces de fin de ligne, trailing newline unique) | Évolution indentation/formatage post-rendu (§12.1.4) |
| `template-metadata-generator.js` | Produire `fileId`, chemin relatif normalisé, `kind`, références de templates et `targetSha256` pour le plan | Aucune décision ouverte ; règles B5 §9–10 |

Règles de frontière :

- Les templates sont des ressources **internes au générateur**, jamais fournies par l'utilisateur, jamais téléchargées depuis un registre externe (B5 §11.4).
- Le système de templates ne reçoit jamais le `ProjectContext` brut en accès libre : il reçoit le contexte de rendu structuré et validé construit par l'intégration applicative à partir des sources autorisées B5 §6.2. Il n'accède jamais à `.env`, aux secrets ou aux variables d'environnement arbitraires.
- Il ne réalise aucune écriture directe dans le projet cible, ne crée ni ne supprime de fichier, ne modifie ni configuration ni manifeste (B5 §12.1). Les contenus rendus sont fournis au `ChangePlanner` puis écrits uniquement par `ChangeExecutor` dans le staging B4.
- `templates/` est référencé par des chemins relatifs au package CLI et chargé via les abstractions internes ; l'empaquetage npm devra inclure ces ressources, sans chemin absolu dépendant de la machine de développement (point d'implémentation à vérifier lors de la création du package, sans choix de distribution nouveau).

---

## 7. Bootstrap et points d'entrée

### 7.1 Trois niveaux distincts

| Niveau | Fichier | Rôle | Ne doit pas faire |
|---|---|---|---|
| Entrée npm | `bin/authblueprint.js` | Exécutable fourni par le package npm (nom `authblueprint`) ; shebang, chargement et appel du bootstrap avec l'environnement d'exécution courant | Parser `argv`, afficher l'aide, instancier des adaptateurs, contenir des règles métier |
| Bootstrap / lancement | `src/bootstrap/cli.js` | Orchestrer un lancement : recevoir `argv` et contexte d'exécution (TTY, flux, environnement), créer le conteneur, obtenir le registre de commandes, exécuter, projeter l'issue en code de sortie et message centralisé | Définir la grammaire des commandes ou la logique des cas d'utilisation |
| Composition | `src/bootstrap/container.js` | Point de composition (composition root) : instancier les adaptateurs concrets, assembler `ProjectAnalyzer`, `ChangePlanner`, `ChangeExecutor`, services et cas d'utilisation, injecter les dépendances | Être importé par Presentation, Application, Domain ou Infrastructure ; contenir de la logique métier |
| Presentation | `src/presentation/commands/*`, menu, parsing, sorties | Définir les commandes, parseur, handlers et rendus ; déléguer aux cas d'utilisation injectés | Créer les adaptateurs, gérer directement `process.exit` ou le cycle de vie du processus |

Le nom de l'exécutable, les modes d'utilisation (`npx authblueprint` recommandé, installation globale prise en charge) et l'absence d'un autre canal de distribution sont régis par B1 §3 ; B6 ne crée aucun autre point d'entrée de distribution.

### 7.2 Cycle de démarrage et cycle de vie du processus

1. `bin/authblueprint.js` est invoqué par Node.js (directement ou via `npx`/installation globale) et appelle une unique fonction d'entrée du bootstrap, en lui transmettant `process.argv.slice(2)` et un contexte d'exécution contrôlé (flux, TTY, `AbortSignal` éventuel).
2. `bootstrap/cli.js` construit ou récupère le conteneur de dépendances et résout la commande via le registre Presentation. Aucune analyse de projet ni instanciation de gestionnaire de paquets n'est déclenchée avant que le cas d'utilisation ne le requière.
3. Le handler Presentation exécute le cas d'utilisation adapté, rend les sorties et retourne une issue structurée (succès, résultat métier, erreur technique, annulation).
4. `bootstrap/cli.js` projette l'issue en code de sortie via `bootstrap/exit-codes.js` et `bootstrap/error-exit-mapper.js`. Les codes sont ceux de B1 §10 : `0` succès, `1` erreur générale/commande inconnue, `2` arguments invalides, `3` configuration/manifeste invalide ou incompatible, `4` environnement/dépendances incompatibles, `5` annulation/interruption, `6` échec de génération ou de restauration. Le processus définit son code de sortie sans appeler `process.exit` de façon dispersée dans les couches.
5. Les erreurs techniques inattendues sont interceptées à la frontière bootstrap, journalisées via `Logger` avec un message non sensible, puis présentées avec un message explicatif et un code de sortie stable. Aucune trace brute, valeur d'environnement ou chaîne de connexion n'est affichée.
6. Les signaux d'annulation/interruption sont traduits en code de sortie `5` lorsque l'opération est annulée sans application, ou en code `6` si une restauration échoue, conformément à B1 §9–10 et B4. Le bootstrap ne réalise lui-même aucune réparation de transaction.

### 7.3 Contenu du conteneur

`bootstrap/container.js` est le seul endroit qui connaît simultanément les ports et leurs implémentations concrètes. Il instancie ou fournit :

- `NodeFileSystem` derrière `FileSystem` ;
- `ChildProcessRunner` derrière `ProcessRunner` ;
- les trois adaptateurs de gestionnaire de paquets et le sélecteur associé, sans détection redondante ni repli ;
- `StructuredLogger` derrière `Logger` ;
- `TerminalPrompt` (`presentation/prompts/terminal-prompt.js`) derrière `Prompt` — unique adaptateur placé dans Presentation (B3 §5.5) ;
- l'assemblage `ProjectAnalyzer` avec les sept détecteurs, le builder et le validator ;
- `FileManifestRepository` derrière `ManifestRepository` ;
- l'implémentation Infrastructure du collaborateur technique de templates attendu par `template-integration-service` ;
- les services (`configuration-lifecycle-service`, `feature-catalog-service`, `change-planner`, `change-executor`, `template-integration-service`) et les cas d'utilisation avec leurs dépendances injectées ;
- le registre Presentation ou les fabriques de commandes, avec les cas d'utilisation et prompts injectés.

Les modules Application, Domain et Presentation ne doivent jamais importer `bootstrap/container.js` ni `bootstrap/cli.js`. Seul `bin/authblueprint.js` importe `bootstrap/cli.js` ; le bootstrap importe les autres modules dans le sens de la composition.

### 7.4 Aide, version, commande inconnue et menu

- `--help`/`-h` et `--version`/`-v` sont traités sans ouvrir le menu et sans exécuter de cas d'utilisation (B1 §4.2, §12.1). La version affichée est celle du package CLI, sans lecture du projet.
- Une commande inconnue produit le message d'erreur, l'indication d'aide et le code de sortie `1` (B1 §4.3) via la projection centralisée, sans exécuter de cas d'utilisation.
- Le lancement sans argument en TTY ouvre le menu interactif ; hors TTY, le comportement non interactif/réponse par défaut sûr suit B1 §4–5. Le mécanisme exact de sélection du mode non interactif renvoie à B1 et n'est pas redéfini par B6.
- Les confirmations ont pour défaut sûr « Non » et `--yes` n'autorise que les actions ordinaires selon B1 §5.3/B4 §5.3. Toute confirmation passe par le port `Prompt` (implémentation `TerminalPrompt` injectée) ; en mode non interactif, aucune attente sur stdin n'est permise.

---

## 8. Règles d'import et matrice de dépendances

### 8.1 Sens autorisé des dépendances

Le sens des dépendances est celui de D2 : Presentation → Application → Domain ; Infrastructure → Application (contrats de ports) et Domain ; Bootstrap → toutes les couches pour l'assemblage. Les dépendances vont vers l'intérieur : Application ne connaît que des contrats de ports et Domain, Domain ne connaît rien d'externe, Infrastructure implémente les contrats sans être importée par Application.

### 8.2 Matrice des imports autorisés

| Source \ Cible | `presentation` | `application` | `domain` | `infrastructure` | `bootstrap` | `bin` | Node.js bas niveau |
|---|---|---|---|---|---|---|---|
| `presentation` | ✅ interne | ✅ use-cases, ports, results, errors (types/contrats) | ✅ types, codes d'erreur purs | ❌ interdit | ❌ interdit | ❌ | ❌ interdit (`fs`, `child_process`, `process.env`, etc.) |
| `application` | ❌ interdit | ✅ interne | ✅ autorisé | ❌ interdit | ❌ interdit | ❌ | ❌ interdit |
| `domain` | ❌ interdit | ❌ interdit | ✅ interne | ❌ interdit | ❌ interdit | ❌ | ❌ interdit |
| `infrastructure` | ❌ interdit | ✅ ports (contrats) uniquement ; ❌ use-cases/services | ✅ autorisé (types/règles pures) | ✅ interne | ❌ interdit | ❌ | ✅ autorisé selon B3 (adaptateurs) |
| `bootstrap` | ✅ autorisé (assemblage/registre) | ✅ autorisé (use-cases/services/ports) | ✅ autorisé | ✅ autorisé (adaptateurs) | ✅ interne | ❌ (n'est importé que par bin) | ✅ autorisé (processus, flux) |
| `bin` | ❌ (sauf bootstrap) | ❌ | ❌ | ❌ | ✅ `bootstrap/cli.js` uniquement | — | ✅ minimal (shebang, invocation) |

Précisions :

- **Presentation → Infrastructure** : interdit, y compris pour le prompt. `TerminalPrompt` réside dans `presentation/prompts/` mais est instancié et injecté par le bootstrap derrière le port `Prompt` ; Presentation ne l'instancie pas directement.
- **Presentation → Application** : autorisé pour les contrats de cas d'utilisation, les ports (type `Prompt`), les résultats et erreurs applicatives. Presentation n'importe pas les implémentations internes des services (par exemple `change-planner.js` ou `change-executor.js`) ; elle reçoit les cas d'utilisation via le bootstrap.
- **Application → Infrastructure** : strictement interdit ; les cas d'utilisation ne construisent jamais d'adaptateur et ne connaissent aucun module Node.js bas niveau.
- **Application → Node.js** : interdit pour les modules système (`fs`, `path`, `child_process`, `os`, `process`, `console`, etc.). Les besoins sont exprimés par les ports et le collaborateur interne de templates injecté.
- **Domain → toute couche externe** : interdit, y compris les ports et les modules Node.js.
- **Infrastructure → Application** : uniquement les contrats de ports et les types/erreurs applicatifs nécessaires à leur implémentation ; Infrastructure ne doit jamais importer les cas d'utilisation ni les services d'orchestration applicatifs, afin d'éviter une dépendance inverse.
- **Bootstrap → Infrastructure** : autorisé pour l'instanciation et l'injection. Le bootstrap ne contient pas de règles métier et ne duplique pas les contrats de ports.

### 8.3 Règles de dépendances intra-couches

- Un module d'une couche ne doit pas importer un module d'un sous-dossier « privé » d'un autre sous-module sauf si ce fichier expose un contrat public explicitement nommé (par exemple `ports/*`, `results/*`, `use-cases/*`).
- Les services d'orchestration (`change-planner`, `change-executor`, `configuration-lifecycle-service`, `template-integration-service`) peuvent dépendre des ports et des règles Domain, mais pas des commandes Presentation ni du bootstrap.
- Les entités et objets-valeurs Domain ne dépendent pas des règles de sérialisation Infrastructure ; les règles Domain sont pures et partagées. Les adaptateurs appellent ces règles au lieu de réimplémenter les validations D1/D2.
- Les détecteurs spécialisés dépendent uniquement de leurs contrats internes et du port `FileSystem` en lecture ; ils n'appellent ni `ProjectAnalyzer`, ni le builder, ni le validator directement, sauf via l'orchestrateur `project-analyzer.js`.
- Les modules `templates/*` ne dépendent pas de `ChangePlanner` ni de `ChangeExecutor` ; c'est `template-integration-service` qui les invoque et transmet les résultats au planificateur.
- **CommonJS explicite** : tous les modules utilisent `require` et `module.exports` / `exports`, avec exports nommés explicites (un objet `module.exports = { ... }` par responsabilité), sans export dynamique ni réexport implicite d'un barrel non maîtrisé. Les imports circulaires entre fichiers sont interdits, y compris à l'intérieur d'une même couche. Une dépendance partagée passe par un module de contrat/type ou par injection, jamais par un cycle.
- **Pas de dépendance DNS/cycle via les types** : les typedefs partagés communs résident dans `domain/types/shared-types.js` ou dans le port concerné, jamais dans le bootstrap ou dans un module d'implémentation.

### 8.4 Exemples conceptuels autorisés et interdits

**Autorisés :**

```js
// src/presentation/commands/add-command.js
const { createAddHandler } = require('./command-registry');

// Reçoit le cas d'utilisation par injection fournie par le bootstrap ;
// aucun require('infrastructure/...') ni require('fs').
```

```js
// src/application/services/change-planner.js
const { validateManifest } = require('../../domain/rules/manifest-rules');
// Utilise les ports reçus par constructeur (fileSystem, projectAnalyzer,
// manifestRepository, logger), sans jamais importer infrastructure/*.
```

```js
// src/infrastructure/manifest/file-manifest-repository.js
const { serializeManifest } = require('../../domain/rules/manifest-rules');
// Implémente le port ManifestRepository ; compose FileSystem injecté.
```

**Interdits :**

```js
// src/application/use-cases/add-feature.js
const { NodeFileSystem } = require('../../infrastructure/filesystem/node-file-system');
// INTERDIT : Application ne construit pas d'adaptateur et n'importe pas Infrastructure.
```

```js
// src/presentation/commands/doctor-command.js
const fs = require('node:fs');
// INTERDIT : Presentation n'accède pas directement au système de fichiers.
```

```js
// src/domain/rules/path-safety-rules.js
const path = require('node:path');
const { FileSystem } = require('../../application/ports/file-system');
// INTERDIT : Domain ne dépend d'aucune couche externe ni d'un module Node.js.
```

```js
// src/bootstrap/container.js
// Autorisé : instancie NodeFileSystem, ProjectAnalyzer, FileManifestRepository,
// TerminalPrompt et injecte les cas d'utilisation ; ne contient aucune règle métier.
```

---

## 9. Flux de collaboration entre modules

Cette section décrit les enchaînements de modules, sans redéfinir les contrats fonctionnels B1, les décisions D1–D15 ni le cycle transactionnel B4. Chaque flux renvoie au document propriétaire pour les règles détaillées.

### 9.1 Lancement de la CLI

1. `bin/authblueprint.js` reçoit `argv` du processus et appelle `bootstrap/cli.js`.
2. `bootstrap/cli.js` crée le conteneur (`bootstrap/container.js`) ou utilise un conteneur préparé pour le contexte d'exécution (TTY, flux, version).
3. `bootstrap/cli.js` transmet `argv` à Presentation (`command-registry.js`), qui traite d'abord `--help`/`--version`, la commande inconnue ou le lancement sans argument (menu TTY ou comportement non interactif B1).
4. Pour une commande reconnue, `argument-parser.js` puis `argument-validator.js` produisent une requête valide ; une erreur d'argument est retournée directement comme issue `2` sans cas d'utilisation.
5. Le handler adapté appelle le cas d'utilisation ; `bootstrap/cli.js` intercepte l'issue finale et la projette en code de sortie et message centralisé.

### 9.2 Exécution d'une commande

1. La commande Presentation valide ses arguments et construit l'entrée du cas d'utilisation à partir des seules données validées et des options d'exécution (par exemple `projectRoot`, `--dry-run`, `--yes`, `--strict`, `--mode`, options de `list` ou de `config`).
2. Le cas d'utilisation orchestre le scénario et injecte session/options si nécessaire ; il choisit le `projectMode` (`new`, `existing` ou `unknown`) pour toute analyse.
3. Les résultats métier attendus remontent dans une enveloppe de résultat ; les erreurs techniques remontent par exception applicative.
4. Presentation projette le résultat via `result-renderer.js` ou l'erreur via `error-renderer.js` ; le bootstrap mappe l'issue en code de sortie B1 §10.
5. Aucune couche hors `ChangeExecutor` n'a écrit dans le projet pendant ce flux.

### 9.3 Analyse d'un projet

1. Un cas d'utilisation fournit `rootPath` et `projectMode` à `ProjectAnalyzer.analyze` via le port injecté.
2. L'implémentation `infrastructure/project-detectors/project-analyzer.js` lance les sept détecteurs spécialisés en parallèle avec le port `FileSystem` en lecture (D9, détecteurs spec).
3. Chaque détecteur produit ses observations ; `observation-snapshot.js` les regroupe.
4. `project-context-builder.js` construit le `ProjectContext` normalisé sans compléter arbitrairement les valeurs manquantes ; `project-context-validator.js` le valide et retourne `{ isValid, issues }`.
5. En cas de violation, `ProjectAnalyzer` lève `PROJECT_CONTEXT_VALIDATION_FAILED` ; en cas d'échec technique d'un détecteur obligatoire, `PROJECT_ANALYSIS_FAILED`. Aucun contexte partiel n'est retourné et aucun fichier n'a été modifié.
6. Le cas d'utilisation combine le contexte validé avec le service de cycle de vie D3 (lecture de la configuration et du manifeste via les ports/règles) pour déterminer l'état du couple et les actions possibles. `doctor` réutilise ce flux en lecture seule.

### 9.4 Planification d'un changement

1. Le cas d'utilisation transmet à `ChangePlanner.plan(input)` l'opération, `projectRoot`, le `ProjectContext` validé, la configuration effective validée D1, le manifeste validé (ou `null` pour `init`) et les paramètres de l'opération (B4 §5.1).
2. `ChangePlanner` vérifie les préconditions D3 et les règles de l'opération (par exemple `init` exige `not_initialized`, `add/remove/update/config` exigent `ready`).
3. Via le service de cycle de vie, le catalogue de features et l'intégration templates, il détermine les fichiers requis, les contenus rendus validés, les métadonnées, les dépendances, les tests, les conflits et avertissements. `ManifestRepository.prepareWrite` fournit le contenu canonique du manifeste ; le service D3 prépare l'action de configuration lorsque l'opération le requiert.
4. Le planificateur calcule les empreintes attendues (`targetSha256`), les empreintes courantes pertinentes, le résumé et `isExecutable`, puis retourne un `ChangePlan` immuable. Toute ambiguïté bloquante devient un conflit, jamais une supposition. Aucune écriture n'est effectuée.

### 9.5 Prévisualisation et autorisation

1. En mode interactif ou avec `--dry-run`, Presentation appelle `preview-renderer.js` avec le `ChangePlan` et affiche la prévisualisation dérivée exclusivement de ce plan : opération, fichiers, dépendances, tests, conflits, avertissements, résumé et mention qu'aucun fichier n'est modifié.
2. `--dry-run` s'arrête avant toute autorisation, création de répertoire de transaction, écriture ou installation (B4 §5.2).
3. Hors `--dry-run`, le flux de confirmation (`confirmation-flow.js`) sollicite l'utilisateur via le port `Prompt` (ou applique les règles non interactives/`--yes` de B1 §5). Une réponse négative ou une annulation n'entreprend aucune étape de staging et produit l'issue correspondante.
4. Après autorisation, une `PlanAuthorization` liée au plan est produite selon B4 §5.3 ; toute modification du plan l'invalide. Presentation ne crée aucune écriture et ne relit pas le disque pour compléter l'aperçu.

### 9.6 Rendu des templates

1. Au cours de la planification, `template-integration-service` résout les templates requis via le collaborateur interne Infrastructure (catalogue, version, compatibilité `compatibleWith`, dépendances).
2. Pour chaque fichier, il construit le contexte de rendu à partir des sources autorisées B5 §6.2 (configuration validée, `ProjectContext` validé, métadonnées de catalogue, paramètres validés) et le fait valider par `template-context-validator.js` avant tout rendu.
3. `template-renderer.js` produit le contenu brut selon le moteur retenu (décision ouverte B5 §15.1), `template-variant-resolver.js` adapte la variante de langage/module/architecture et les chemins, `template-normalizer.js` applique la normalisation limitée normative B5, puis `template-metadata-generator.js` calcule identifiant logique, chemin, kind, références et `targetSha256`.
4. `ChangePlanner` inscrit le contenu final, les métadonnées et l'empreinte dans l'action `create`/`replace` du `ChangePlan`. Le contenu n'est jamais écrit directement dans le projet ; `ChangeExecutor` le recevra déjà rendu.

### 9.7 Staging et exécution transactionnelle

1. Après autorisation valide, le cas d'utilisation transmet le `ChangePlan` autorisé à `ChangeExecutor` ; `ChangeExecutor` vérifie l'autorisation et l'usage unique conformément à B4 §5.3.
2. `ChangeExecutor` applique le cycle normatif B4 `stage -> revalidate -> apply -> verify -> commit` en utilisant `FileSystem`, `PackageManager`, `ManifestRepository.prepareWrite` et `Logger` selon B4 §6–9. Les étapes, le journal, les sauvegardes, la revalidation et le rollback sont ceux de B4 et ne sont pas redéfinis ici.
3. Le `PackageManager` utilisé est celui correspondant au gestionnaire validé du `ProjectContext`/de la configuration ; `ChangeExecutor` ne détecte pas et ne bascule jamais vers un autre gestionnaire. Si la sélection paresseuse du port est retenue, le bootstrap fournit l'adaptateur sélectionné sans que `ChangeExecutor` importe `infrastructure/*`.
4. En cas d'échec, `ChangeExecutor` déclenche le rollback ou laisse les éléments de récupération selon B4 ; le système de templates n'intervient ni dans le rollback ni dans la correction du plan. Le résultat (succès, échec fonctionnel de package, échec de restauration, interruption) est remonté au cas d'utilisation.

### 9.8 Projection du résultat

1. Le cas d'utilisation retourne un résultat typé (données non sensibles : résumé d'opération, listes, diagnostics, plan éventuel, avertissements) ou lève une erreur technique applicative.
2. Presentation choisit le rendu adapté : `preview-renderer.js` pour un plan, `result-renderer.js` pour un résultat de commande, `error-renderer.js` pour une erreur.
3. `bootstrap/cli.js` convertit l'issue en code de sortie via la table centrale (`exit-codes.js`) et le mappeur d'erreurs, journalise via `Logger` si nécessaire sans exposer de secret, puis termine le processus avec `process.exitCode`.
4. Le mapping des erreurs vers les codes de sortie reste centralisé et conforme à B1 §10/D14 ; aucun module métier ne fixe directement un code de sortie.

---

## 10. Organisation des tests, fixtures et fakes

Cette section organise les emplacements et la correspondance avec les sources. La stratégie, les scénarios obligatoires et les critères d'acceptation restent définis par D15, B3 §8, B4 §10.2, B5 §14 et B1 §12 ; B6 ne les réécrit pas et n'ajoute aucun test logiciel au dossier documentaire.

### 10.1 Principes d'organisation

- Les tests utilisent Jest (D4, D15). Les tests unitaires remplacent les ports par des fakes/mocks ; les tests d'intégration utilisent des répertoires temporaires ; les tests e2e exécutent la CLI dans un processus enfant sur des projets fixtures (D15).
- `tests/` n'est jamais importé par `src/` ni `bin/`.
- Un test ne remplace pas une règle normative : il vérifie un contrat existant et porte un nom descriptif ; les fixtures sont des données de test contrôlées, jamais des projets réels ni des secrets.
- Les tests d'intégration et e2e ne dépendent pas du réseau ; les commandes de packages sont simulées ou exécutées avec des fakes/processus adaptés selon les contrats existants. Toute vérification nécessitant un environnement externe reste hors périmètre des tests par défaut.

### 10.2 Arborescence des tests et correspondance avec les sources

| Dossier de test | Cible principale | Type | Remarques |
|---|---|---|---|
| `tests/unit/domain/` | `src/domain/entities/`, `value-objects/`, `rules/`, `errors/` | Unitaires purs | Validation D1/D2/D3, objets-valeurs, chemins, dépendances de features ; aucune I/O |
| `tests/unit/application/use-cases/` | `src/application/use-cases/` | Unitaires avec fakes | Fakes des sept ports et collaborateur templates ; vérifie orchestration, préconditions, résultats typés, propagation d'annulation |
| `tests/unit/application/services/` | `configuration-lifecycle-service`, `feature-catalog-service`, `change-planner`, `change-executor`, `template-integration-service` | Unitaires avec fakes | Préconditions D3, plan en lecture seule, refus d'écriture hors exécuteur, intégration templates sans écriture |
| `tests/unit/presentation/` | `src/presentation/commands/`, `parsing/`, `adaptation/`, `interactive/`, `prompts/`, `output/` | Unitaires avec flux/fakes | Parseur/validateur, registre, menu, prévisualisation dérivée du plan, rendu d'erreurs non sensibles ; `TerminalPrompt` avec flux simulés |
| `tests/unit/infrastructure/` | Composants Infrastructure sans I/O réelle ou avec fakes injectés | Unitaires | Builder/validator ProjectContext, règles de variantes/contexte templates, sérialiseur, mapping d'erreurs de port |
| `tests/integration/adapters/` | `infrastructure/filesystem`, `process`, `package-managers`, `project-detectors`, `manifest`, `templates` | Intégration sur répertoires temporaires | `NodeFileSystem`, `ChildProcessRunner` sans réseau, détecteurs sur fixtures, `FileManifestRepository` sur fichiers temporaires, chargement/rendu de templates sur fixtures de catalogue |
| `tests/integration/application/` | `ChangePlanner` + `ChangeExecutor` + adaptateurs réels sur répertoire temporaire | Intégration | Staging/revalidation/commit/rollback et injection de pannes selon B4 §10.2 ; vérifie empreintes et préservation des modifications concurrentes |
| `tests/integration/cli/` | `bootstrap/cli.js` + Presentation + Application avec adaptateurs réels/fakes selon besoin | Intégration de flux | Lancement, parsing, sortie structurée, mapping des codes sans processus enfant |
| `tests/e2e/` | `bin/authblueprint.js` dans un processus enfant | End-to-end | Commandes réelles sur projets fixtures : aide/version, init, add, list, config, doctor, remove, update, modes interactif/non interactif simulés, cas d'erreur et restauration ; vérifie codes de sortie et effets sur la copie fixture |
| `tests/fixtures/projects/` | Projets cibles de test | Données | Projets vides, Node.js, Express JS/TS, CommonJS/ESM, Layered/Feature-based, ambiguïtés de gestionnaire, états D3 (`not_initialized`, `partial`, `invalid`, `inconsistent`, `ready`), fichiers modifiés manuellement, transactions incomplètes |
| `tests/fixtures/templates/` | Catalogues et templates de test | Données | Catalogues valides/invalides, variantes, collisions de chemins, helpers déterministes, cas de sécurité B5 ; aucun secret |
| `tests/fixtures/cli/` | Entrées/sorties attendues de commandes | Données | Scénarios de grammaire, sorties non sensibles, cas d'erreur |
| `tests/support/fakes/` | Implémentations simulées des ports et collaborateurs | Support | `InMemoryFileSystem`, `FakeProcessRunner`, `FakePackageManager`, `MemoryLogger`, `ScriptedPrompt`, `InMemoryManifestRepository`, `FakeProjectAnalyzer`, `FakeTemplateEngine` |
| `tests/support/helpers/` | Utilitaires de test | Support | Création de répertoires temporaires, copie de fixtures, capture de flux, horloge/identifiants contrôlés ; aucune règle métier dupliquée |

### 10.3 Règles de correspondance et de non-duplication

- Un module de production avec logique propre a un fichier de test unitaire correspondant ou un test ciblé dans le dossier de même domaine ; les modules purement déclaratifs (par exemple typedefs seuls) n'exigent pas de test dédié.
- Les tests d'intégration couvrent les frontières entre adaptateurs et Application (par exemple `ChangePlanner`/`ChangeExecutor` avec `FileSystem` réel, `ProjectAnalyzer` avec fixtures, templates avec chargeur réel) ; les tests unitaires ne remplacent pas ces vérifications.
- Les fakes partagés vivent dans `tests/support/fakes/` et respectent les contrats B3 (erreurs, invariants, annulation) ; ils ne contiennent pas de comportement métier caché qui masquerait une régression.
- Les fixtures de projets sont des modèles minimaux ; chaque scénario e2e travaille sur une copie temporaire pour ne jamais muter les fixtures sources.
- Les tests ne sont pas ajoutés ou exécutés dans le cadre de la publication documentaire B6 : le dépôt reste documentaire et ne contient aucune implémentation CLI à ce stade.

---

## 11. Conventions de modularité

### 11.1 Taille et responsabilité

- Un module a une responsabilité principale exprimée par son nom ; il ne mélange pas parsing d'arguments, accès fichiers, règles métier et rendu de sortie.
- Les fichiers « fourre-tout » (par exemple `utils.js`, `helpers.js` génériques sans propriétaire clair) sont interdits dans `src/`. Un utilitaire partagé doit avoir un propriétaire de couche et un nom métier précis (ex. `domain/rules/path-safety-rules.js`, `presentation/parsing/argument-validator.js`).
- Si un module dépasse une taille raisonnable ou cumule plusieurs raisons de changer, il est scindé par responsabilité ou par flux, sans créer de fragmentation prématurée.
- Une abstraction n'est introduite que lorsqu'elle correspond à une frontière déjà normative (port, couche, collaborateur interne B5, frontière de test) ou lorsqu'elle isole une décision ouverte ; pas d'abstraction spéculative.

### 11.2 Exports et frontières publiques/privées

- Chaque module exporte explicitement un objet nommé ou des fonctions/classes nommées via `module.exports = { ... }` ; les exports par défaut implicites, mutations d'exports partagés et réexports dynamiques sont évités (D4).
- Les symboles non nécessaires à l'extérieur du module restent privés (non exportés). Un export public correspond à une responsabilité documentée par JSDoc et, pour les ports/services, au contrat B3/B4/B5.
- Les sous-dossiers exposant un contrat public sont : `application/ports/` (sept ports B3), `application/use-cases/` (contrats appelés par Presentation via bootstrap), `application/results/` et `application/errors/`, `domain/types/` et `domain/errors/`. Les fichiers internes d'implémentation ne sont pas importés directement par une autre couche.
- Les barrels `index.js` ne sont pas ajoutés par défaut ; lorsqu'un point d'entrée de registre explicite existe (`presentation/commands/command-registry.js`, `templates/catalog.js`), il est nommé et limité à son rôle de registre/contrat.

### 11.3 Dépendances entre fichiers et nommage

- Nommage conforme à D4 : dossiers et fichiers en `kebab-case`, classes en `PascalCase`, fonctions/variables en `camelCase`, constantes globales en `UPPER_SNAKE_CASE`. Les suffixes de rôle (`-rules`, `-service`, `-detector`, `-renderer`, `-repository`, `-command`, `-mapper`) clarifient la responsabilité sans introduire de convention contradictoire.
- Les imports relatifs entre fichiers internes d'une même couche sont autorisés ; les imports traversant les couches respectent strictement §8. Aucun cycle de `require` n'est toléré, y compris temporaire.
- Les modules n'accèdent pas aux variables d'environnement directement : l'environnement est fourni/encapsulé par le bootstrap ou les adaptateurs autorisés, et jamais journalisé. Les secrets ne transitent jamais dans les résultats, plans, logs ou sorties.
- Les erreurs sont typées avec les classes/codes prévus (D14, B3, B4, B5) ; les messages sont non sensibles et les causes techniques restent internes au diagnostic expurgé.
- Les modules communiquent par arguments/retours explicites et injection de dépendances ; les singletons mutables globaux et l'état partagé caché entre modules sont interdits, sauf constantes immuables (par exemple table des codes de sortie).

### 11.4 Séparation des préoccupations

- **Presentation** ne fait que de l'interface, de la validation d'arguments, de l'adaptation vers les cas d'utilisation et du rendu ; elle ne décide ni de l'état du projet, ni du plan, ni des transactions.
- **Application** orchestre et coordonne les contrats, sans I/O bas niveau, sans formatage terminal et sans implémentation de ports.
- **Domain** reste pur et sans dépendance externe ; il ne connaît ni fichiers, ni processus, ni prompts, ni templates physiques.
- **Infrastructure** adapte le monde extérieur (fichiers, processus, packages, détecteurs, manifeste, logs, templates) et ne porte pas les règles d'orchestration des cas d'utilisation.
- **Bootstrap** assemble et démarre ; il est mince, unique point de composition, et ne contient aucune règle métier.
- Chaque document propriétaire reste la référence : un module qui aurait besoin d'une règle non définie doit renvoyer au contrat existant ou déclencher une clarification documentaire, sans inventer localement un comportement.

### 11.5 Évolution et dette

- Toute ajout de module respecte la matrice §8 et la propriété unique des contrats ; un besoin transversal qui ne trouve pas de place dans les frontières existantes est signalé comme point à valider avant implémentation.
- Les choix d'organisation propres à B6 restent des propositions jusqu'à validation de ce document ; leur mise en œuvre anticipée ne doit pas être présentée comme un contrat validé.
- Les commentaires et JSDoc décrivent les responsabilités, types et invariants utiles ; ils ne remplacent pas les références normatives et ne recopient pas les catalogues de templates.

---

## 12. Points ouverts et limites

### 12.1 Décisions ouvertes de B5 à ne pas trancher par B6

B6 localise et borne les composants concernés pour permettre l'implémentation ultérieure, mais **ne choisit aucune** des quatre décisions restant À VALIDER dans [`template-system-spec-v1.0.md`](template-system-spec-v1.0.md) §15. Tant qu'elles ne sont pas validées, le socle normatif B5 (normalisation limitée, déterminisme, sécurité, staging) s'applique et aucune hypothèse d'implémentation ne doit être codée en dur.

| # | Décision ouverte B5 | Emplacement borné par B6 | Ce que B6 ne décide pas |
|---|---|---|---|
| 1 | Choix du moteur de rendu (§7.1, §15.1) : Handlebars recommandé, Nunjucks/Mustache/EJS ou autre | Uniquement `infrastructure/templates/template-renderer.js` derrière le collaborateur interne appelé par `template-integration-service` ; les templates et helpers restent dans les ressources internes | Le moteur, la syntaxe définitive des templates, la bibliothèque ou l'adaptation exacte des helpers au-delà du socle déterministe B5 |
| 2 | Mécanisme de composition pour fichiers partagés (§4.6, §4.7, §15.2) | `infrastructure/templates/` (résolveur/composeur de fichiers partagés à créer ou compléter) et `template-integration-service` côté Application ; `ChangePlanner` reste seul producteur du plan | Le mécanisme de composition (fichiers dédiés, fusion, responsable de l'agrégation) et toute spécification `file-composition-spec-v1.0.md` éventuelle |
| 3 | Stratégie de cache des templates (§15.3) | `infrastructure/templates/template-catalog-loader.js` et éventuel cache en mémoire interne au système de templates ; aucune dépendance des autres couches à un cache | Présence/absence de cache, durée de vie, invalidation ; aucun cache persistant dans le projet cible n'est supposé |
| 4 | Gestion de l'indentation et du formatage post-rendu (§7.5, §15.4) | `infrastructure/templates/template-normalizer.js` comme unique emplacement de transformation post-rendu ; les conventions détectées restent des entrées de contexte B5 §8.5 | Formatage externe (Prettier/ESLint), réécriture stylistique, réindentation ou changement des règles de normalisation limitée actuellement normatives |

B6 ne crée aucune interface publique supplémentaire pour ces décisions et ne doit pas être invoqué pour les modifier. La décision ouverte n° 2 pourra nécessiter un document dédié selon B5 ; B6 se limite à réserver son emplacement sans préempter son contenu.

### 12.2 Propositions d'organisation B6 restant à valider

Les points suivants sont des choix d'organisation introduits par B6 faute de localisation déjà fixée par les contrats existants. Ils sont soumis à revue avec le reste du document et ne créent aucun engagement fonctionnel :

| ID | Point d'organisation proposé | Alternative / raison de l'ouverture |
|---|---|---|
| B6-OPEN-01 | Statut de proposition globale de B6 et validation de l'arborescence cible complète (`bin/`, `templates/`, sous-dossiers applicatifs, `tests/`) | La base D3 fixe les couches et certains sous-dossiers ; les ajouts précis restent une proposition à approuver |
| B6-OPEN-02 | Placement des validateurs/sérialiseurs purs D1/D2 en `domain/rules/` et du sérialiseur de manifeste en `infrastructure/manifest/manifest-serializer.js` déléguant aux règles Domain | Alternative : conserver les validateurs D1/D2 en Infrastructure ou dans un module partagé dédié ; à confirmer pour ne pas dupliquer les règles |
| B6-OPEN-03 | Modalité exacte d'injection du `PackageManager` sélectionné après analyse : fournisseur/callback fourni par le bootstrap, adaptateur délégué ou sélection dans le point de composition, sans que `ChangeExecutor` importe `infrastructure/*` | B3 impose que le bootstrap injecte l'adaptateur correspondant au gestionnaire validé et que le sélecteur lise `ProjectContext`/configuration validés, sans fixer le mécanisme d'injection paresseuse |
| B6-OPEN-04 | Découpage exact des modules Presentation (`presentation/adaptation/`, `interactive/confirmation-flow.js`) et du menu interactif autour des commandes | Les responsabilités sont déduites de B1/D3, mais le nombre exact de fichiers et l'endroit de l'orchestration des confirmations peuvent varier |
| B6-OPEN-05 | Emplacement et forme du collaborateur technique interne de templates (`template-integration-service` côté Application + implémentation `infrastructure/templates/`) sans huitième port D5/B3 | B5 définit des composants internes et `TemplateEngine` ; B3 ferme la liste des sept ports. La qualification exacte de cette frontière interne est proposée par B6 |
| B6-OPEN-06 | Découpage des tests (`tests/unit`, `integration`, `e2e`, `support/fakes`) et fichier `jest.config.js` séparé | D15/B3/B4/B5 imposent les types de tests et fixtures ; le rangement précis et les helpers partagés sont des choix d'organisation |
| B6-OPEN-07 | Ajout éventuel d'un outil de vérification automatique des frontières d'import (par exemple test d'architecture ou outil dédié) lors de l'implémentation | B6 fixe les règles ; l'outil de contrôle reste à choisir lors de l'implémentation et ne fait pas partie de la présente publication documentaire |

### 12.3 Articulation B6 / P2 / E1 (rappel de cadrage)

- **B6** organise le **code interne de la CLI** : arborescence, modules, responsabilités, points d'entrée, règles d'import, tests. Il ne définit pas l'architecture du code généré dans le projet cible.
- **P2**, dans la feuille de route, regroupe des livrables documentaires distincts : le système de templates de la CLI (B5, publié avec quatre décisions ouvertes), l'organisation d'implémentation de la CLI (B6, présent document proposé) et la définition de l'architecture du code généré et du modèle de données partagé (notamment E1 et F4, non produites par B6).
- **E1** (`generated-auth-architecture-spec-v1.0.md`) reste un document du domaine E, complémentaire de [`architecture-conventions.md`](../architecture/architecture-conventions.md) ; B6 ne le remplace pas et ne déplace pas son rattachement. La clarification de la formulation P2 et de la place de B6/B5 est consignée dans la feuille de route documentaire ; toute décision de rattachement de phase restant ambiguë doit être validée sans modifier les décisions produit.

### 12.4 Limites de B6

- B6 est un document d'organisation : il ne constitue pas une implémentation, ne fournit aucun code exécutable, aucun test logiciel et ne prouve pas que la CLI fonctionne.
- Aucun paquet npm, aucune dépendance runtime (moteur de templates, Prettier, etc.) n'est sélectionné ou installé par B6.
- Aucune conclusion ne doit être tirée de B6 pour modifier les quatre spécifications CLI v1.0 figées, B3, B4, B5 ou les schémas D1–D3 ; toute évolution de contrat suit le protocole documentaire.
- La présente publication est soumise à revue : B6 n'est pas déclaré validé avant revue du diff et validation explicite.

---

**Fin de la spécification d'organisation de la CLI AuthBlueprint (B6).**
