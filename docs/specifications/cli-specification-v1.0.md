# AuthBlueprint — Spécification de la CLI

> **Document :** `cli-specification-v1.0.md`  
> **Version :** 1.0  
> **Statut :** FINAL — référence normative fonctionnelle de la CLI  
> **Date :** 16 décembre 2026  
> **Références normatives :** documentation produit AuthBlueprint v1.2 ; `cli-architecture-decisions-v1.0.md` ; `project-context-spec-v1.0.md` ; `project-context-detectors-spec-v1.0.md`  
> **Langue de l'interface CLI :** anglais par défaut

---

## 1. Objectif du document

Ce document définit le comportement fonctionnel attendu de l'interface en ligne de commande (CLI) d'AuthBlueprint : modes d'exécution, commandes, interactions, gestion des erreurs, prévisualisation, opérations sur les fichiers et codes de sortie.

Il formalise les décisions fonctionnelles et les contrats techniques normatifs de la CLI v1.0, notamment les commandes, le plan de changement, la génération, les transactions, les protections de fichiers et la gestion des erreurs. Les schémas détaillés du manifeste et de configuration sont régis par leurs contrats dédiés dans la documentation AuthBlueprint v1.2 et par les décisions complémentaires de ce document.

## 2. Principes directeurs

La CLI doit respecter les principes suivants :

1. **Terminal-first :** toutes les interactions de la CLI ont lieu dans le terminal.
2. **Génération à la demande :** seules la fonctionnalité demandée et ses dépendances techniques absentes sont générées.
3. **Respect du projet :** l'outil détecte l'environnement existant et respecte les conventions confirmées du développeur.
4. **Non-destruction :** aucun fichier existant ni aucune modification manuelle ne sont écrasés silencieusement.
5. **Transparence :** les changements proposés sont prévisualisés avant application.
6. **Traçabilité :** un manifeste local permet de suivre les composants générés et leurs dépendances.
7. **Cohérence des parcours :** le menu interactif et les commandes directes utilisent les mêmes opérations sous-jacentes.
8. **Automatisation contrôlée :** un mode non interactif est disponible sans affaiblir les protections des fichiers.
9. **Code généré autonome :** AuthBlueprint génère du code appartenant au projet utilisateur ; l'application ne dépend pas d'un service AuthBlueprint en production.

## 3. Distribution et exécution

### 3.1. Nom de l'exécutable

Le nom de l'exécutable fourni par le package npm est :

```bash
authblueprint
```

### 3.2. Modes d'utilisation

Deux modes d'installation et d'exécution sont pris en charge.

**Exécution sans installation globale — mode recommandé :**

```bash
npx authblueprint
npx authblueprint --help
npx authblueprint --version
```

**Installation globale :**

```bash
npm install -g authblueprint
authblueprint
```

`npx` est le moyen d'exécuter le package sans installation globale préalable. `authblueprint` est le nom de la commande exposée par le package.

### 3.3. Langue

L'anglais est la langue par défaut de l'interface CLI, notamment pour :

- les menus et libellés ;
- les questions et confirmations ;
- les messages de succès ;
- les avertissements et erreurs ;
- les instructions d'utilisation.

La langue de la documentation du projet peut être différente de celle de l'interface CLI.

## 4. Comportement général

### 4.1. Lancement sans argument

La commande :

```bash
npx authblueprint
```

ouvre le menu interactif dans le terminal.

Le menu propose les opérations principales :

```text
◆ AuthBlueprint

What would you like to do?

❯ Initialize project
  Add authentication feature
  List available features
  Manage configuration
  Run project diagnostics
  Remove authentication feature
  Update generated components
  Exit
```

Le menu permet de déclencher les mêmes opérations que les sous-commandes `init`, `add`, `list`, `config`, `doctor`, `remove` et `update`. Il ne doit pas exister d'implémentation métier distincte pour le menu.

La navigation s'effectue au clavier. Les choix sont validés avec Entrée. Les champs nécessitant une valeur sont saisis dans le terminal.

### 4.2. Options d'aide et de version

Les options suivantes sont disponibles :

| Option longue | Alias | Comportement |
|---|---|---|
| `--help` | `-h` | Affiche l'aide et les commandes disponibles |
| `--version` | `-v` | Affiche la version du package CLI |

Elles fonctionnent directement et ne déclenchent pas le menu interactif.

Exemples :

```bash
npx authblueprint --help
npx authblueprint -h
npx authblueprint --version
npx authblueprint -v
```

### 4.3. Commandes inconnues

Une commande inconnue doit :

1. afficher un message d'erreur explicite ;
2. indiquer la commande inconnue ;
3. proposer de consulter l'aide ;
4. terminer avec le code de sortie `1`.

Elle ne doit pas ouvrir le menu interactif.

Exemple :

```text
Error: Unknown command 'unknown-command'.

Run 'authblueprint --help' to see available commands.
```

## 5. Modes d'interaction

### 5.1. Mode interactif

Le mode interactif est le comportement par défaut lorsque la CLI est lancée dans un terminal interactif.

Il permet notamment :

- d'afficher des menus ;
- de demander les informations impossibles à détecter ;
- de demander une clarification lorsqu'une détection est ambiguë ;
- de présenter les changements prévus ;
- de demander une confirmation avant une opération sensible.

### 5.2. Mode non interactif

La CLI prend également en charge un mode non interactif destiné aux scripts, à l'automatisation et aux pipelines CI/CD.

Dans ce mode, les informations nécessaires doivent être fournies par les arguments et options de la commande. La CLI ne doit pas attendre une saisie utilisateur. Le mode non interactif doit également être activé lorsqu'aucun terminal interactif (TTY) n'est disponible, sauf si une règle de commande documentée prévoit explicitement un autre comportement. Le mécanisme exact d'activation explicite sera arrêté dans la grammaire CLI détaillée.

Exemple illustratif :

```bash
npx authblueprint add email-verification --yes
```

L'option `--yes` confirme les opérations ordinaires qui peuvent être confirmées de manière sûre. Elle ne permet jamais d'écraser silencieusement un fichier modifié manuellement, ni de contourner les protections contre la perte de données.

Si une information obligatoire manque ou si une ambiguïté ne peut pas être résolue sans intervention, la CLI doit interrompre l'opération avec un message explicite plutôt que deviner.

### 5.3. Confirmations

Toute opération susceptible de créer, modifier, remplacer ou supprimer des fichiers doit être précédée d'une présentation des changements concernés et d'une autorisation conforme aux règles de l'opération.

Dans le mode interactif, la réponse par défaut à une confirmation sensible est négative (`No`). Appuyer sur Entrée sans choisir explicitement l'accord ne doit pas autoriser l'opération.

## 6. Commandes

### 6.1. Vue d'ensemble

| Commande | Responsabilité |
|---|---|
| `authblueprint` | Ouvre le menu interactif |
| `authblueprint init` | Analyse et prépare le projet |
| `authblueprint add` | Ajoute une fonctionnalité et ses prérequis absents |
| `authblueprint list` | Liste les fonctionnalités disponibles et installées |
| `authblueprint config` | Consulte et modifie la configuration |
| `authblueprint doctor` | Diagnostique le projet sans le modifier |
| `authblueprint remove` | Retire une fonctionnalité générée |
| `authblueprint update` | Recherche et applique des mises à jour de composants générés |

Les commandes `remove` et `update` font partie du périmètre initial de la CLI.

### 6.2. `init` — Initialisation du projet

Commande :

```bash
npx authblueprint init
```

La commande commence par analyser le répertoire courant et adapte son comportement au contexte détecté.

| Contexte détecté | Comportement attendu |
|---|---|
| Dossier vide | Initialise le socle minimal nécessaire |
| Projet Node.js existant | Détecte l'environnement et les conventions existantes |
| Projet Express existant | Détecte Express et prépare l'intégration compatible |
| Projet ambigu ou incompatible | Présente les éléments détectés et demande une clarification avant toute modification |

L'initialisation ne génère pas automatiquement toutes les fonctionnalités d'authentification. Elle prépare uniquement le socle nécessaire pour permettre les ajouts ultérieurs.

La CLI ne doit pas réinitialiser un projet existant ni remplacer silencieusement ses fichiers, scripts, dépendances ou configurations.



L'analyse doit également détecter, lorsque possible, le langage (JavaScript ou TypeScript), le système de modules (CommonJS ou ESM), l'organisation architecturale (Layered ou Feature-based) et le gestionnaire de paquets. Pour un projet neuf, les valeurs par défaut sont JavaScript, CommonJS et npm. Pour un projet existant, les conventions détectées sont respectées ; aucune conversion automatique n'est effectuée. Si plusieurs lockfiles sont présents, la CLI demande une clarification avant toute installation.
### 6.3. `add` — Ajout d'une fonctionnalité

Commande illustrative :

```bash
npx authblueprint add email-verification
```

La commande suit le processus suivant :

1. Vérifier que le projet a été initialisé avec AuthBlueprint ou qu'il est compatible.
2. Analyser les fonctionnalités et composants déjà présents.
3. Identifier la fonctionnalité demandée et ses seuls prérequis techniques absents.
4. Vérifier les dépendances et leur compatibilité.
5. Présenter les fichiers à créer ou modifier, les dépendances et les tests concernés.
6. Obtenir l'autorisation nécessaire.
7. Générer la fonctionnalité demandée et les prérequis absents.
8. Générer les tests associés.
9. Mettre à jour le manifeste.

Une fonctionnalité indépendante non demandée ne doit jamais être ajoutée automatiquement.

#### Dépendances manquantes

Lorsqu'une dépendance nécessaire est absente, la CLI doit :

1. l'identifier ;
2. déterminer le gestionnaire de paquets du projet ;
3. présenter les packages et versions qui seront installés ;
4. demander confirmation ;
5. utiliser le gestionnaire détecté, sans en changer automatiquement ;
6. vérifier le résultat de l'installation avant de poursuivre la génération.

Si l'installation échoue, la CLI doit interrompre la génération, afficher l'erreur, préserver l'état antérieur des fichiers de gestion des dépendances (notamment `package.json` et le lockfile) dans la mesure où le gestionnaire permet de le restaurer sans écraser des changements concurrents, et indiquer les dépendances qui n'ont pas pu être installées. Elle doit proposer une commande d'installation manuelle adaptée au gestionnaire détecté. Les effets résiduels possibles dans le répertoire d'installation des packages doivent être signalés plutôt que masqués.

### 6.4. `list` — Liste des fonctionnalités

Commande :

```bash
npx authblueprint list
```

La commande affiche les fonctionnalités disponibles dans AuthBlueprint et leur statut dans le projet courant.

Exemple :

```text
AuthBlueprint features

AVAILABLE
  [ ] registration
  [ ] email-verification
      - verify-otp
      - resend-otp
  [ ] login
  [ ] refresh

INSTALLED
  (Illustrative: only features present in the local manifest are listed.)
```

Le catalogue MVP livré comprend exactement `registration`, `email-verification` (opérations `verify-otp` et `resend-otp`), `login` et `refresh`. `password-reset`, `two-factor-authentication` et le rate limiting sont hors MVP. `remove` et `update` sont des commandes de gestion CLI, pas des features d'authentification. La commande est informative et ne modifie aucun fichier.

### 6.5. `config` — Configuration du projet

Commande :

```bash
npx authblueprint config
```

La commande permet de :

1. consulter la configuration actuelle ;
2. modifier les paramètres pris en charge ;
3. restaurer une valeur par défaut ;
4. afficher le chemin du fichier de configuration.

Le fichier de configuration du projet est :

```text
authblueprint.config.json
```

Toute modification doit être présentée et confirmée avant son enregistrement. Le schéma complet, les clés et les règles de validation de ce fichier seront définis dans la spécification de configuration correspondante.

### 6.6. `doctor` — Diagnostic du projet

Commande :

```bash
npx authblueprint doctor
```

La commande effectue un diagnostic sans modifier le projet.

Les contrôles comprennent notamment :

- version de Node.js ;
- gestionnaire de paquets et fichiers lock ;
- présence et compatibilité d'Express ;
- présence et version de Prisma ;
- présence, version et compatibilité de PostgreSQL ;
- validité de `authblueprint.config.json` ;
- cohérence et compatibilité du manifeste AuthBlueprint ;
- intégrité des fichiers générés ;
- dépendances manquantes ou incompatibles.

Exemple :

```text
AuthBlueprint Doctor

[OK] Node.js version
[OK] Package manager
[OK] Express compatibility
[OK] Prisma compatibility
[WARN] Configuration issue
[ERROR] Modified generated file

2 issues found.
```

Les avertissements et erreurs doivent être accompagnés d'explications et, lorsque cela est possible, de recommandations de correction.

`doctor` ne corrige rien automatiquement et ne modifie aucun fichier.

### 6.7. `remove` — Retrait d'une fonctionnalité

Commande illustrative :

```bash
npx authblueprint remove email-verification
```

La commande doit :

1. identifier les composants associés à la fonctionnalité à partir du manifeste ;
2. détecter les fichiers modifiés manuellement ;
3. identifier les dépendances partagées avec d'autres fonctionnalités ;
4. présenter les fichiers et dépendances concernés ;
5. demander confirmation ;
6. supprimer uniquement les éléments dont la suppression est sûre ;
7. préserver les éléments encore utilisés ou protégés.

Un fichier modifié manuellement ou dont la propriété ne peut pas être établie ne doit pas être supprimé silencieusement. La CLI doit signaler le conflit et demander une autorisation explicite lorsque la suppression peut être proposée sans risque de toucher à des données étrangères à AuthBlueprint.

#### Dépendances partagées

La suppression d'une fonctionnalité ne doit pas supprimer un composant commun encore requis par une autre fonctionnalité installée.

Les dépendances npm ne peuvent être désinstallées par `remove` que si :

- aucune fonctionnalité restante ne les utilise ;
- leur installation par AuthBlueprint est connue et traçable ;
- leur retrait ne risque pas de supprimer une dépendance préexistante du projet.

Le rapport final doit distinguer les éléments supprimés et ceux conservés.

### 6.8. `update` — Mise à jour des composants générés

Commande :

```bash
npx authblueprint update
```

La commande doit :

1. comparer les versions des templates enregistrées avec celles disponibles dans la version actuelle d'AuthBlueprint ;
2. identifier les fichiers pouvant être mis à jour ;
3. détecter les modifications manuelles ;
4. présenter un aperçu des changements ;
5. demander confirmation ;
6. appliquer uniquement les mises à jour autorisées.

Aucun fichier modifié manuellement ne doit être écrasé automatiquement. Les conflits doivent être présentés et résolus avec l'accord explicite du développeur.

## 7. Prévisualisation des changements

### 7.1. Principe

Avant toute génération ou modification de fichiers, AuthBlueprint doit présenter une prévisualisation claire des changements prévus.

En mode interactif, cette prévisualisation est obligatoire avant l'application des changements.

En mode non interactif, la prévisualisation doit rester consultable. Une option dédiée permettant de produire uniquement l'aperçu, sans écriture, devra être définie dans la conception détaillée des options CLI.

### 7.2. Contenu minimal

La prévisualisation doit présenter, selon l'opération :

- la fonctionnalité concernée ;
- les fichiers à créer ;
- les fichiers à modifier ;
- les fichiers à supprimer ;
- les conflits ou fichiers protégés ;
- les dépendances à installer ou désinstaller ;
- les tests à générer ou mettre à jour ;
- les composants partagés conservés ;
- les éventuelles actions manuelles restant à effectuer.

Exemple :

```text
AuthBlueprint - Generation Preview

FEATURE
  email-verification

FILES TO CREATE
  src/modules/auth/controllers/verify-email.controller.js
  src/modules/auth/services/verify-email.service.js
  src/modules/auth/validators/verify-email.validator.js

FILES TO MODIFY
  src/modules/auth/routes/auth.routes.js

DEPENDENCIES
  joi

TESTS
  tests/auth/verify-email.test.js

No files have been modified yet.

Proceed with generation? (y/N)
```

La prévisualisation doit être calculée avant l'application des écritures. Elle ne doit pas annoncer qu'une opération a été effectuée alors qu'elle n'a pas encore été autorisée ou exécutée.

## 8. Protection des fichiers et intégrité

### 8.1. Règle générale

Aucune opération ne doit écraser silencieusement un fichier existant ou une modification manuelle.

La CLI doit distinguer au minimum :

1. fichier absent : génération possible ;
2. fichier existant et identique à l'état attendu : aucune modification nécessaire ;
3. fichier existant avec différence attribuable à une version précédente du générateur : aperçu et confirmation avant mise à jour ;
4. fichier modifié manuellement : protection et résolution explicite du conflit ;
5. fichier suivi par le manifeste mais supprimé manuellement : ne pas le recréer sans confirmation.

### 8.2. Manifeste

Le manifeste local est notamment utilisé par `add`, `remove`, `update` et `doctor`.

Il doit contenir au minimum :

- la version du schéma du manifeste ;
- la version d'AuthBlueprint ayant généré les composants ;
- les fonctionnalités installées et leurs versions ;
- les identifiants logiques stables des fichiers générés ;
- les chemins physiques des fichiers ;
- les empreintes nécessaires à la détection des changements ;
- les dépendances entre fonctionnalités et composants ;
- les métadonnées nécessaires aux opérations de génération, retrait et mise à jour.

Les identifiants logiques doivent rester indépendants des noms et chemins physiques personnalisables.

### 8.3. Compatibilité du manifeste

Avant toute opération qui dépend du manifeste, la CLI doit vérifier la compatibilité de son schéma.

Si le schéma est inconnu ou incompatible, l'opération doit être interrompue. La CLI ne doit pas tenter une migration ou une interprétation hasardeuse qui pourrait corrompre le projet.

La stratégie détaillée de migration des versions de manifeste sera définie dans la conception du manifeste.

## 9. Annulation, interruption et restauration

### 9.1. Annulation avant application

Avant le début des écritures, l'utilisateur peut répondre `No` ou choisir `Cancel`. Dans ce cas, aucun fichier du projet ne doit être modifié.

### 9.2. Interruption pendant l'application

Si l'utilisateur interrompt une opération en cours, notamment avec `Ctrl+C`, AuthBlueprint doit arrêter les écritures et tenter de restaurer l'état antérieur aux changements de cette opération.

La stratégie de génération doit donc prévoir :

1. une phase de préparation des changements ;
2. la conservation des sauvegardes nécessaires ;
3. l'application contrôlée des écritures ;
4. une procédure de rollback en cas d'interruption ou d'échec.

Le périmètre transactionnel couvre tous les changements effectués par l'opération AuthBlueprint, y compris les fichiers générés, les fichiers de configuration du projet et, lorsqu'une installation de dépendances est engagée, `package.json` et le ou les lockfiles concernés. Le rollback ne doit restaurer que les changements attribuables à l'opération courante. Il ne doit pas écraser des modifications préexistantes ou concurrentes du développeur. Les changements internes à `node_modules` et les garanties de restauration propres à chaque gestionnaire de paquets devront être spécifiés techniquement ; si leur restauration complète n'est pas garantie, la CLI doit le signaler clairement.

Si la restauration échoue, la CLI doit le signaler explicitement, préserver les éléments de récupération disponibles et terminer avec le code de sortie correspondant à un échec de génération ou de restauration.

Les garanties exactes face à une panne brutale du processus ou du système de fichiers devront être précisées dans la conception technique du moteur de génération.

## 10. Codes de sortie

Les codes de sortie sont standardisés afin de permettre l'utilisation fiable d'AuthBlueprint dans les scripts et pipelines CI/CD.

| Code | Signification |
|---:|---|
| `0` | Opération réussie |
| `1` | Erreur générale ou commande inconnue |
| `2` | Arguments ou options invalides |
| `3` | Configuration ou manifeste invalide/incompatible |
| `4` | Environnement ou dépendances incompatibles |
| `5` | Opération annulée ou interrompue |
| `6` | Échec de génération ou de restauration |

Ces codes doivent être documentés et stables. Le message affiché doit préciser la cause de l'échec ; le code de sortie ne remplace pas le message explicatif.

## 11. Exigences de cohérence entre les interfaces

Le menu interactif et les commandes directes doivent déclencher les mêmes cas d'usage.

Par exemple, choisir « Add authentication feature » dans le menu doit appeler le même flux fonctionnel que :

```bash
npx authblueprint add <feature>
```

Les validations, règles de sécurité, protections de fichiers, prévisualisations et mécanismes de rollback doivent être communs aux deux modes.

Le mode non interactif ne doit pas constituer un chemin alternatif moins sûr.

## 12. Exigences de test et critères d'acceptation

La CLI sera considérée conforme à cette spécification lorsque les comportements suivants seront couverts par des tests automatisés.

### 12.1. Démarrage et interface

- Le lancement sans argument ouvre le menu interactif dans un terminal interactif.
- Le menu expose les opérations principales prévues.
- Le menu expose toutes les opérations principales : initialisation, ajout, liste, configuration, diagnostic, retrait et mise à jour.
- Les choix du menu déclenchent les mêmes cas d'usage que les sous-commandes.
- L'interface est en anglais par défaut.
- `--help`, `-h`, `--version` et `-v` fonctionnent sans ouvrir le menu.
- Une commande inconnue affiche une erreur, propose l'aide et retourne `1`.

### 12.2. Modes d'exécution

- Le mode interactif permet les clarifications et confirmations nécessaires.
- Le mode non interactif ne bloque pas en attente d'une saisie.
- Une information obligatoire manquante provoque une erreur explicite.
- `--yes` ne contourne jamais la protection des fichiers modifiés manuellement.
- Les confirmations sensibles sont négatives par défaut.

### 12.3. Commandes

- `init` distingue dossier vide, projet Node.js, projet Express et contexte ambigu/incompatible.
- `init` ne génère pas toutes les fonctionnalités d'authentification.
- `add` génère uniquement la fonctionnalité demandée et ses prérequis absents.
- `add` génère les tests et met à jour le manifeste.
- `list` distingue les fonctionnalités disponibles et installées sans modifier le projet.
- `config` présente les modifications et demande confirmation avant enregistrement.
- `doctor` réalise ses contrôles sans modifier le projet.
- `remove` préserve les composants partagés encore utilisés.
- `update` ne remplace pas automatiquement les fichiers modifiés manuellement.

### 12.4. Dépendances

- Les dépendances manquantes sont présentées avant installation.
- Le gestionnaire détecté est utilisé sans substitution automatique.
- Une installation échouée arrête la génération.
- Les fichiers du projet sont préservés si l'installation échoue.
- Une commande manuelle de résolution est proposée.

### 12.5. Prévisualisation, protection et restauration

- La prévisualisation est présentée avant les écritures en mode interactif.
- Une annulation avant écriture ne modifie aucun fichier.
- Les fichiers modifiés manuellement sont protégés.
- Les fichiers supprimés manuellement ne sont pas recréés sans confirmation.
- Une interruption déclenche l'arrêt et la procédure de rollback.
- Le rollback ne touche pas aux modifications antérieures à l'opération.
- Un manifeste incompatible provoque l'arrêt de l'opération concernée.

### 12.6. Codes de sortie

Chaque classe de résultat définie à la section 10 doit être testée, y compris les annulations, erreurs d'arguments, incompatibilités et échecs de restauration.

## 13. Contrats normatifs complémentaires

### 13.1 Grammaire CLI

Syntaxe de référence :

```text
authblueprint [--help|-h] [--version|-v]
authblueprint init [--mode new|existing]
authblueprint add <feature-id> [--yes] [--dry-run]
authblueprint list [--available|--installed]
authblueprint config [<key> [<value>]] [--reset <key>]
authblueprint doctor [--strict]
authblueprint remove <feature-id> [--yes] [--dry-run]
authblueprint update [<feature-id>] [--yes] [--dry-run]
```

- `--dry-run` calcule et affiche le plan sans aucune écriture ni installation.
- `--yes` confirme uniquement les actions ordinaires explicitement confirmables ; il ne neutralise jamais les protections de fichiers, les conflits manuels ou une ambiguïté bloquante.
- `--mode` fixe le mode métier lorsqu'il ne peut pas être déduit du parcours. À défaut, le cas d'utilisation fournit `unknown` et demande une clarification en interactif ; en non-interactif, l'opération dépendante du mode échoue avec le code `2`.
- Les options inconnues, les options dupliquées incompatibles et les arguments surnuméraires retournent `2`.
- `list` sans filtre affiche les fonctionnalités disponibles et leur état d'installation.
- `config <key> <value>` et `config --reset <key>` modifient une seule clé par invocation ; `config` sans argument affiche la configuration.
- `update` sans identifiant examine toutes les fonctionnalités installées ; avec identifiant, seulement celle-ci.

### 13.2 Interactivité et prompts

La CLI utilise des prompts terminal accessibles au clavier. Les prompts sont confinés à Presentation et derrière le port `Prompt`. Une entrée non-TTY active le mode non-interactif automatiquement. Dans ce mode, aucune question ne peut attendre stdin : les informations manquantes provoquent une erreur explicite. Toute confirmation sensible a `No` comme valeur par défaut.

### 13.3 Détection des projets et ambiguïtés

Les détecteurs spécialisés et leurs priorités sont définis dans `project-context-detectors-spec-v1.0.md`. Le CLI ne duplique pas les heuristiques. Les indices contradictoires sont conservés. Une ambiguity qui change le choix du gestionnaire, le mode du projet, la cible d'écriture ou la compatibilité bloque l'application tant qu'elle n'est pas résolue.

### 13.4 Gestionnaires de paquets

- Les gestionnaires pris en charge sont npm, pnpm et Yarn.
- La détection examine les lockfiles à la racine du projet uniquement dans cette version ; les workspaces internes ne déterminent pas un gestionnaire différent.
- `npm-shrinkwrap.json` est prioritaire sur `package-lock.json` pour npm ; leur coexistence est signalée comme redondance, pas comme deux gestionnaires.
- Un seul gestionnaire primaire est retenu. Des lockfiles appartenant à des gestionnaires différents produisent une ambiguïté et exigent une clarification.
- En dossier vide, npm est sélectionné.
- Aucune conversion automatique de gestionnaire n'est autorisée.

### 13.5 Catalogue MVP

Le catalogue disponible est exactement : `registration`, `email-verification`, `login`, `refresh`. `verify-otp` et `resend-otp` sont des opérations de `email-verification`. `password-reset`, `two-factor-authentication` et le rate limiting sont hors MVP. Les commandes `remove` et `update` ne sont pas des fonctionnalités d'authentification.

### 13.6 Configuration et manifeste

`authblueprint.config.json` reste soumis au schéma de configuration de la documentation AuthBlueprint v1.2 (`configuration.md`). Les valeurs inconnues, types invalides et propriétés non prises en charge sont rejetés avec un diagnostic de chemin précis ; aucune clé inconnue n'est supprimée automatiquement.

Le manifeste est versionné séparément de la CLI. Toute opération qui l'utilise doit refuser un schéma inconnu ou non supporté. Une migration de schéma n'est jamais implicite : elle relève d'une commande de migration explicitement documentée dans une version ultérieure. Le manifeste conserve les identifiants logiques stables, chemins relatifs normalisés, versions de templates, empreintes SHA-256, dépendances entre composants et provenance d'installation des packages.

### 13.7 Transaction et restauration

Toute opération d'écriture suit le cycle `plan -> preview -> authorize -> stage -> apply -> verify -> commit`. Les contenus sont préparés dans un répertoire temporaire situé sur le même volume que la cible lorsque cela est possible. Chaque fichier cible est vérifié à nouveau immédiatement avant remplacement. Les fichiers existants sont sauvegardés avant modification ; les créations, remplacements et suppressions sont journalisés dans un journal de transaction.

Les remplacements de fichiers utilisent un renommage atomique lorsque le système de fichiers le permet. En cas d'échec, le moteur restaure uniquement les chemins dont la mutation par l'opération courante est prouvée et dont l'empreinte correspond à l'état écrit par cette opération. Une modification concurrente est préservée et signalée comme conflit de récupération. Le journal et les sauvegardes nécessaires sont conservés si le rollback échoue.

Une installation de packages constitue une phase externe non pleinement transactionnelle. AuthBlueprint sauvegarde `package.json` et les lockfiles concernés, puis tente leur restauration si l'installation échoue. Les mutations internes de `node_modules` ne sont pas garanties restaurables ; la CLI doit l'indiquer et fournir les commandes de réparation/reinstallation. Une panne brutale peut laisser un journal de transaction ; au prochain lancement, `doctor` signale une transaction incomplète et la CLI propose une récupération explicite, sans appliquer de réparation silencieuse.

### 13.8 Mise à jour et propriété des fichiers

Une mise à jour automatique n'est permise que si l'empreinte actuelle correspond à l'empreinte de la version générée enregistrée dans le manifeste. Si elle diffère, le fichier est considéré comme modifié manuellement ou par un tiers et est protégé. Aucun merge textuel automatique n'est effectué en v1.0. La résolution manuelle consiste à conserver le fichier, exporter le nouveau template en fichier de comparaison, ou demander explicitement son remplacement après sauvegarde.

Un package ne peut être désinstallé que si le manifeste établit qu'AuthBlueprint l'a ajouté, qu'aucune feature installée restante ne le référence et qu'il n'était pas déclaré avant l'opération initiale. Si une de ces preuves manque, le package est conservé.

### 13.9 Diagnostic PostgreSQL

`doctor` vérifie statiquement le fournisseur déclaré/détecté, le schéma Prisma, la configuration non sensible et la conformité de la cible PostgreSQL 15+. L'analyse ProjectContext ne se connecte jamais à une base. `doctor` n'effectue pas non plus de connexion réseau implicite et ne prétend pas avoir vérifié la version réelle du serveur. Si celle-ci n'est pas fournie par une source locale fiable, le résultat indique « server version not verified ». La vérification de connexion/version réelle est hors périmètre de la première version.

### 13.10 Journalisation et confidentialité

Les logs sont structurés et produits via le port `Logger`. Ils peuvent contenir les chemins de fichiers, identifiants d'opération, codes d'erreur et résumés d'actions. Ils ne contiennent jamais les valeurs de secrets, contenus `.env`, tokens, mots de passe, chaînes de connexion complètes ou données personnelles lues dans le projet. Les logs de diagnostic sont écrits dans le répertoire temporaire utilisateur ou affichés sur stderr ; aucun fichier de log permanent dans le projet n'est créé par défaut.

## 14. Rapport de revue de cohérence

La revue de cohérence finale v1.0 a été effectuée contre la documentation produit AuthBlueprint v1.2 et les trois spécifications techniques associées.

Résultat et corrections :
1. Le catalogue MVP est limité à `registration`, `email-verification`, `login` et `refresh`.
2. `verify-otp` et `resend-otp` sont des opérations de `email-verification`, et non des fonctionnalités autonomes.
3. `password-reset`, `two-factor-authentication` et le rate limiting sont exclus du MVP.
4. `remove` et `update` restent des commandes de gestion CLI de première version.
5. Le rollback transactionnel est défini à la section 13.7 ; les limites de restauration de `node_modules` sont explicitement documentées.
6. `init` doit détecter les conventions de langage, de modules, d'architecture et de gestionnaire de paquets ; aucun changement de convention ne doit être imposé silencieusement.
7. `doctor` doit vérifier la compatibilité PostgreSQL.
8. Les fichiers `.env`, les secrets existants et les modifications manuelles restent protégés.

Le rapport de revue de référence est `../reviews/FINAL-CROSS-DOCUMENT-REVIEW.md`. Cette revue ne modifie aucune des 25 décisions CLI validées.

## 15. Historique des décisions validées

Les décisions suivantes ont été validées pendant le cadrage de la CLI :

| Nº | Décision |
|---:|---|
| 1 | La commande principale est `authblueprint`. |
| 2 | Le lancement sans argument ouvre un menu interactif dans le terminal. |
| 3 | L'anglais est la langue par défaut de l'interface CLI. |
| 4 | L'exécution via `npx authblueprint` est le mode recommandé. |
| 5 | L'installation globale est également prise en charge. |
| 6 | Les options `--help` / `-h` et `--version` / `-v` sont disponibles et ne déclenchent pas le menu. |
| 7 | Une commande inconnue produit une erreur explicite, propose l'aide et retourne `1`. |
| 8 | Les opérations sensibles nécessitent une confirmation explicite ; la réponse par défaut est négative. |
| 9 | La CLI prend en charge un mode interactif et un mode non interactif ; `--yes` ne contourne pas la protection des fichiers modifiés manuellement. |
| 10 | Les commandes principales sont `init`, `add`, `list`, `config` et `doctor`. |
| 11 | `init` adapte son comportement au type de projet détecté et demande une clarification en cas d'ambiguïté. |
| 12 | `add` génère la fonctionnalité demandée, ses seuls prérequis absents, les tests et met à jour le manifeste. |
| 13 | `list` affiche les fonctionnalités disponibles et installées sans modifier le projet. |
| 14 | `config` permet de consulter, modifier, restaurer les valeurs par défaut et afficher le chemin de configuration ; les changements sont confirmés. |
| 15 | `doctor` diagnostique l'environnement et le projet sans effectuer de correction automatique. |
| 16 | Le menu et les sous-commandes utilisent les mêmes opérations sous-jacentes. |
| 17 | Les dépendances manquantes sont présentées et installées avec le gestionnaire détecté, après confirmation. |
| 18 | Un échec d'installation arrête la génération, préserve les fichiers et propose une commande manuelle. |
| 19 | Une prévisualisation des changements précède toute génération ou modification ; elle est obligatoire en mode interactif et consultable en mode non interactif. |
| 20 | Une opération peut être annulée avant écriture ; une interruption pendant l'application déclenche une procédure de rollback. |
| 21 | La commande `remove` est incluse dès la première version. |
| 22 | Les composants et dépendances partagés encore utilisés sont conservés lors d'un retrait. |
| 23 | La commande `update` est incluse dès la première version et protège les modifications manuelles. |
| 24 | Le manifeste versionne son schéma, trace les composants et dépendances ; un schéma inconnu ou incompatible bloque l'opération. |
| 25 | Les codes de sortie `0` à `6` sont standardisés selon la section 10. |

---

**Fin de la spécification CLI v1.0 — document final de référence.**
