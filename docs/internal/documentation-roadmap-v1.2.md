# AuthBlueprint — Plan directeur documentaire

**Document :** `docs/internal/documentation-roadmap-v1.2.md`
**Version :** 1.2
**Statut :** feuille de route de travail — approuvée comme méthode de constitution du dossier documentaire
**Baseline documentaire du dépôt :** 3.6
**Dernière mise à jour :** 19 décembre 2026
**Périmètre :** documentation nécessaire pour préparer l'implémentation du MVP AuthBlueprint par une IA de codage travaillant dans le dépôt GitHub du projet.

---

## 1. Objectif

Ce document constitue la feuille de route documentaire centrale du projet AuthBlueprint. Il sert à suivre les documents existants, les documents à compléter, les documents à créer, les décisions encore ouvertes et les critères permettant de considérer le dossier comme prêt pour l'implémentation du MVP.

L'objectif immédiat n'est pas de développer le code du MVP. Il est de produire un ensemble de spécifications cohérent, suffisamment précis, traçable et exploitable par une IA de codage qui interviendra ultérieurement dans le dépôt GitHub privé.

Cette feuille de route est maintenue comme Source du projet ChatGPT et versionnée dans le dépôt GitHub. **Le fichier versionné dans le dépôt GitHub constitue la version publiée de référence.** La Source ChatGPT est synchronisée avec ce fichier à chaque version validée ; en cas de divergence, le contenu du dépôt fait foi jusqu'à resynchronisation. La feuille de route doit être mise à jour à chaque validation importante ou évolution du périmètre documentaire.

## 2. Principes de pilotage documentaire

1. Les décisions explicitement validées ne sont pas rouvertes sans raison documentée.
2. Une proposition de conception ne devient pas une décision validée sans accord explicite.
3. Les documents normatifs spécialisés prévalent dans leur domaine, selon la hiérarchie de références qu'ils déclarent.
4. Les spécifications doivent rester cohérentes entre elles ; toute modification significative déclenche une revue d'impact documentaire.
5. Les exigences doivent être vérifiables : contrats, exemples, cas limites, erreurs et critères d'acceptation sont décrits lorsque pertinents.
6. Les secrets, credentials et données sensibles ne doivent jamais être inclus dans les exemples, journaux ou artefacts de planification.
7. Aucun document ne doit laisser entendre qu'une fonctionnalité hors MVP est incluse dans la première version.
8. La documentation destinée à l'IA de codage doit distinguer les exigences obligatoires, les choix déjà validés, les points encore ouverts et les éléments explicitement hors périmètre.
9. Un contenu normatif a un seul document propriétaire ; les autres documents doivent y renvoyer plutôt que de le redéfinir.

## 3. Référentiel documentaire existant

Le référentiel actif a été aligné sur l'état réel du dépôt à la baseline documentaire 3.6. Le référentiel produit n'est pas un fichier unique : il est réparti entre `docs/product/` et `docs/architecture/`, complété par les quatre spécifications CLI/ProjectContext, les contrats P1 de configuration, de manifeste, de cycle de vie, des ports/adaptateurs et de transaction, le contrat de templates B5, la proposition d'organisation B6, la revue finale et le protocole interne.

| Document existant | Version | Rôle | État documentaire |
|---|---:|---|---|
| `docs/README.md` | 3.6 | Index actif, hiérarchie des références et politique de version | Disponible ; index de référence |
| `docs/product/vision.md` | 1.2 (baseline 3.1) | Vision, principes, public cible et frontière runtime | Disponible ; référence produit |
| `docs/product/mvp.md` | 1.2 (baseline 3.1) | Périmètre MVP, catalogue canonique, flux OTP, JWT, modèles et routes | Disponible ; référence produit |
| `docs/product/compatibility.md` | 1.2 (baseline 3.1) | Matrice des versions, gestionnaires de paquets, langages et modules | Disponible ; référence compatibilité |
| `docs/product/configuration.md` | 1.1 (baseline 3.1) | Variables d'environnement, secrets, cookies et configuration du projet | Disponible ; référence configuration, dette de schéma explicite |
| `docs/architecture/architecture-conventions.md` | 1.2 (baseline 3.1) | Architecture et conventions du code généré dans le projet cible | Disponible ; référence architecture générée |
| `docs/architecture/technical-decisions.md` | 1.2 (baseline 3.1) | Registre des décisions produit et techniques (ADR-001 à ADR-034) | Disponible ; référence décisions |
| `docs/specifications/cli-specification-v1.0.md` | 1.0 | Contrat fonctionnel et comportement de la CLI | Disponible ; référence normative CLI |
| `docs/specifications/cli-architecture-decisions-v1.0.md` | 1.0 | Décisions d'architecture interne de la CLI et règles d'implémentation | Disponible ; référence normative architecture CLI |
| `docs/specifications/project-context-spec-v1.0.md` | 1.0 | Contrat du modèle `ProjectContext`, construction et validation | Disponible ; référence normative ProjectContext |
| `docs/specifications/project-context-detectors-spec-v1.0.md` | 1.0 | Contrats des sept détecteurs et de l'orchestration | Disponible ; référence normative détecteurs |
| `docs/specifications/authblueprint-config-schema-v1.0.md` | 1.0 (baseline 3.2) | Schéma exact de `authblueprint.config.json`, types, défauts, validation et exemples | Disponible ; référence normative configuration |
| `docs/specifications/authblueprint-manifest-schema-v1.0.md` | 1.0 (baseline 3.2) | Schéma exact du manifeste local, fichiers, empreintes, dépendances et provenance | Disponible ; référence normative manifeste |
| `docs/specifications/configuration-and-manifest-lifecycle.md` | 1.0 (baseline 3.3) | États du couple, préconditions par commande, cohérence croisée, mise à jour, corruption et récupération | Disponible ; référence normative cycle de vie |
| `docs/specifications/cli-internal-contracts-spec-v1.0.md` | 1.0 (baseline 3.4) | Signatures JSDoc, contrats des sept ports internes, erreurs, entrées/sorties et invariants | Disponible ; référence normative ports/adaptateurs |
| `docs/specifications/change-plan-and-transaction-spec-v1.0.md` | 1.0 (baseline 3.4) | Schéma complet du `ChangePlan`, journal de transaction, staging, revalidation, commit, rollback, limites de restauration et reprise | Disponible ; référence normative moteur |
| `docs/specifications/template-system-spec-v1.0.md` | 1.0 (baseline 3.5) | Catalogue, identification, contexte de rendu, déterminisme, sécurité, normalisation et intégration transactionnelle des templates | Disponible ; socle normatif validé, quatre décisions À VALIDER (§15) |
| `docs/specifications/cli-implementation-structure.md` | 1.0 (baseline 3.6) | Arborescence cible, modules, responsabilités, points d'entrée, règles d'import, flux et organisation des tests de la CLI | Disponible ; proposition d'organisation soumise à revue, à valider |
| `docs/reviews/FINAL-CROSS-DOCUMENT-REVIEW.md` | 1.0 | Revue finale interdocumentaire de la baseline CLI | Disponible ; rapport de revue |
| `docs/internal/ai-update-protocol.md` | 3.4 | Workflow Git, intégration, version documentaire, commits et checklist | Disponible ; processus interne actif |
| `docs/internal/documentation-roadmap-v1.2.md` | 1.2 (baseline 3.6) | Feuille de route directrice documentaire et état d'avancement | Disponible ; document de pilotage |
| `docs/archive/README.md` | — | Archive en lecture seule des documents remplacés | Historique non normatif |

### 3.1 État global

Ces documents définissent déjà une base importante : vision produit, limites du MVP, compatibilité technique, comportement CLI, architecture en couches, analyse du projet, `ProjectContext`, détecteurs, planification et exécution transactionnelle.

Ils ne décrivent toutefois pas encore tous les contrats nécessaires à une implémentation complète et autonome. En particulier, la proposition B6 organise le code de la CLI sans fermer les quatre décisions encore ouvertes de B5, l'architecture du code généré (E1) et le modèle de données partagé (F4) restent à formaliser, et les quatre fonctionnalités d'authentification du MVP nécessitent des spécifications de comportement et de génération plus détaillées.

## 4. Dossier documentaire cible

Le dossier final est organisé en sept domaines. Les noms de fichiers proposés sont des conventions de travail ; ils pourront être adaptés à l'organisation réelle du dépôt sans changer le contenu attendu. Les nouveaux documents actifs doivent être placés dans les sous-dossiers de `docs/` (`docs/specifications/`, `docs/architecture/`, `docs/internal/`, `docs/reviews/` ou `docs/product/` selon leur nature) ; aucun nouveau fichier actif ne doit être ajouté à la racine hors `README.md`, `CONTRIBUTING.md` et `CHANGELOG.md`.

### Domaine A — Référentiel produit et gouvernance

| ID | Document cible | Action | Contenu attendu | Priorité |
|---|---|---|---|---|
| A1 | Référentiel produit et architecture actifs (`docs/product/`, `docs/architecture/`) | Conserver | Vision, MVP, compatibilité, configuration, conventions du code généré et décisions produit | Existant |
| A2 | `docs/internal/documentation-roadmap-v1.2.md` | Maintenir | Inventaire documentaire, ordre de travail, dépendances, décisions ouvertes, critères de sortie | Immédiate |
| A3 | `documentation-governance.md` | À évaluer ; ne pas dupliquer le protocole | Compléter le protocole existant ou créer un index qui y renvoie : convention de version, statuts, hiérarchie normative, journal des changements et processus de revue | Moyenne |

### Domaine B — CLI et architecture du générateur

| ID | Document cible | Action | Contenu attendu | Priorité |
|---|---|---|---|---|
| B1 | `cli-specification-v1.0.md` | Conserver ; compléter seulement si revue d'écart le justifie | Commandes, options, interactions, preview, non-interactif, erreurs, protections, transactions | Existant |
| B2 | `cli-architecture-decisions-v1.0.md` | Conserver ; compléter seulement si revue d'écart le justifie | Couches, bootstrap, ports, planificateur, exécuteur, templates, gestionnaires de paquets, tests | Existant |
| B3 | `cli-internal-contracts-spec-v1.0.md` | Créé et validé | Signatures JSDoc, contrats des ports/adaptateurs, erreurs, entrées/sorties et invariants | Résolue |
| B4 | `change-plan-and-transaction-spec-v1.0.md` | Créé et validé | Schéma complet du `ChangePlan`, journal de transaction, staging, revalidation, commit, rollback, limites et reprise | Résolue |
| B5 | `template-system-spec-v1.0.md` | Créé et publié (socle normatif validé ; quatre décisions restent À VALIDER) | Catalogue des templates, identifiants et versions, variables, rendu déterministe, validation, staging et compatibilité | Haute ; quatre décisions À VALIDER |
| B6 | `cli-implementation-structure.md` | Créé — proposition d'organisation à valider | Arborescence cible, modules, responsabilités, points d'entrée npm/bootstrap/Presentation, règles d'import, flux de collaboration, tests et modularité ; hérite des contrats sans les modifier | Haute — revue requise |

### Domaine C — ProjectContext et détection

| ID | Document cible | Action | Contenu attendu | Priorité |
|---|---|---|---|---|
| C1 | `project-context-spec-v1.0.md` | Conserver | Schéma, nullabilité, invariants, builder, validator et erreurs | Existant |
| C2 | `project-context-detectors-spec-v1.0.md` | Conserver ; nettoyer les formulations obsolètes repérées lors de la revue | Sept détecteurs, observations, indices, avertissements, orchestration et tests | Existant / nettoyage éditorial |
| C3 | `project-context-fixtures-and-test-matrix.md` | Créer | Projets fixtures, scénarios positifs/négatifs/ambigus, versions et résultats attendus | Haute |

### Domaine D — Configuration, manifeste et persistance locale

| ID | Document cible | Action | Contenu attendu | Priorité |
|---|---|---|---|---|
| D1 | `authblueprint-config-schema-v1.0.md` | Créé et validé | Schéma exact de `authblueprint.config.json`, champs, types, valeurs par défaut, validation, compatibilité et exemples | Résolue |
| D2 | `authblueprint-manifest-schema-v1.0.md` | Créé et validé | Schéma exact du manifeste local, version de schéma, features, fichiers, templates, empreintes, dépendances, provenance et relations | Résolue |
| D3 | `configuration-and-manifest-lifecycle.md` | Créé et validé | Création, lecture, validation, migration de schéma, corruption, absence, sauvegarde et cohérence config/manifeste | Résolue |

### Domaine E — Fonctionnalités d'authentification générées (MVP)

Les fonctionnalités MVP sont exactement `registration`, `email-verification`, `login` et `refresh`. `verify-otp` et `resend-otp` sont des opérations de `email-verification`, et non des fonctionnalités autonomes. `password-reset`, 2FA et rate limiting restent hors MVP.

| ID | Document cible | Action | Contenu attendu | Priorité |
|---|---|---|---|---|
| E1 | `generated-auth-architecture-spec-v1.0.md` | Créer en complément de `architecture-conventions.md` | Détails d'architecture du code généré, intégration au projet cible et déclinaisons propres aux features ; ne pas réécrire les conventions générales | Haute |
| E2 | `registration-feature-spec-v1.0.md` | Créer | Parcours, validation, règles métier, persistance, hachage, erreurs, sécurité, tests et fichiers générés | Haute |
| E3 | `email-verification-feature-spec-v1.0.md` | Créer | Création/stockage/validation OTP, expiration, consommation, renvoi, limites, atomicité et concurrence | Bloquante |
| E4 | `login-feature-spec-v1.0.md` | Créer | Identifiants, vérification du mot de passe, état du compte, émission des tokens, erreurs et tests | Haute |
| E5 | `refresh-feature-spec-v1.0.md` | Créer | Vérification et usage du refresh token existant, émission d'un nouvel access token, absence de rotation et d'expiration glissante en v1.0, session persistée, contrôles d'expiration/révocation/`tokenVersion`, réponses et tests | Haute |
| E6 | `auth-feature-dependencies-and-generation-order.md` | Créer | Dépendances entre features, prérequis partagés, ordre de génération, ajout isolé et comportement si prérequis déjà présents | Haute |

### Domaine F — Sécurité, intégrations et qualité

| ID | Document cible | Action | Contenu attendu | Priorité |
|---|---|---|---|---|
| F1 | `security-requirements-and-threat-model.md` | Créer | Actifs, frontières de confiance, menaces, contrôles, secrets, mots de passe, OTP, JWT, refresh tokens, logs et fichiers | Haute |
| F2 | `environment-and-secrets-spec.md` | Créer en complément de `configuration.md` | Règles d'implémentation des variables d'environnement et secrets, validation centralisée, protection et absence de fuite ; `configuration.md` reste propriétaire des clés et valeurs par défaut | Haute |
| F3 | `email-provider-integration-spec.md` | Créer | Contrat du port d'envoi d'e-mail SMTP/Nodemailer validé, configuration, adaptateur, mode de développement/test, erreurs et tests | Haute |
| F4 | `database-and-prisma-generation-spec.md` | Créer | Modèles Prisma, PostgreSQL, migrations, contraintes, transactions, compatibilité Prisma et stratégie de test | Haute |
| F5 | `testing-strategy-and-acceptance.md` | Créer | Pyramide de tests, unitaires/intégration/E2E, fixtures, couverture des erreurs, critères d'acceptation MVP | Haute |
| F6 | `error-catalog.md` | Créer ou compléter dans les contrats concernés | Codes d'erreur stables, catégories, messages non sensibles, HTTP/CLI mapping et comportement attendu | Moyenne à haute |

### Domaine G — Dossier de transfert à l'IA de codage

| ID | Document cible | Action | Contenu attendu | Priorité |
|---|---|---|---|---|
| G1 | `AI-CODING-GUIDELINES.md` | Créer | Instructions impératives à l'agent : lire les docs, respecter les décisions, ne pas inventer, demander clarification, règles de code et sécurité | Haute |
| G2 | `MVP-IMPLEMENTATION-PLAN.md` | Créer après les spécifications | Lots de travail ordonnés, dépendances, livrables, fichiers visés, tests et conditions de validation | Bloquante avant codage |
| G3 | `MVP-IMPLEMENTATION-TASKS.md` | Créer | Tâches atomiques et traçables avec contexte, exigences, fichiers, tests et définition of done | Bloquante avant codage |
| G4 | `MVP-DEFINITION-OF-DONE.md` | Créer | Critères de sortie globaux, vérifications de sécurité, compatibilité, documentation, tests et publication | Haute |
| G5 | `AI-HANDOFF-PACKAGE.md` | Créer | Point d'entrée de l'agent, ordre de lecture, sources normatives, état des décisions, limites et procédure de compte rendu | Bloquante avant codage |

## 5. Décisions techniques à fermer avant le dossier de transfert

Les éléments suivants ont été identifiés lors de la revue des Sources. Ils ne doivent pas être traités comme des décisions déjà validées tant qu'une décision explicite n'a pas été prise.

| ID | Sujet à fermer | Pourquoi c'est nécessaire | Document de destination | Statut |
|---|---|---|---|---|
| OPEN-01 | Schéma complet de `authblueprint.config.json` | La CLI doit lire, valider et faire évoluer une configuration stable | D1, D3 | Fermé — D1 et D3 validés |
| OPEN-02 | Schéma complet du manifeste local | `add`, `remove` et `update` dépendent d'une traçabilité fiable des fichiers, templates et dépendances | D2, D3 | Fermé — D2 et D3 validés |
| OPEN-03 | Unicité et concurrence des OTP | Une règle fonctionnelle d'OTP actif doit être traduite en garantie technique atomique | E3, F4 | À concevoir |
| OPEN-04 | Journal, reprise et limites de restauration | Le cycle transactionnel et le rollback sont déjà encadrés par la spec CLI (§9 et §13.7) et D10/D11 ; le journal, la reprise après panne et les garanties des gestionnaires de paquets sont consolidés par B4 | B4 | Fermé — B4 validé |
| OPEN-05 | Contrat d'envoi d'e-mail | SMTP via Nodemailer est déjà validé (ADR-024) ; restent à définir le contrat d'adaptateur, les erreurs et le mode de développement/test | F3, E3 | Partiellement couvert — contrat d'adaptateur à concevoir |
| OPEN-06 | Contrats précis des ports et adaptateurs | Les responsabilités, les signatures, erreurs et retours des sept ports internes sont maintenant exhaustifs dans B3 | B3 | Fermé — B3 validé |
| OPEN-07 | Contraintes, migrations et transactions Prisma/PostgreSQL | Les modèles initiaux et les versions sont déjà définis ; restent à fermer les contraintes exactes, l'unicité OTP, les migrations et les transactions | F4, E2–E5 | Partiellement couvert — contrats détaillés à concevoir |
| OPEN-08 | Contrats techniques détaillés des tokens et sessions | Les formats, durées, contrôles de session et l'absence de rotation en v1.0 sont validés ; restent à formaliser les contrats d'émission, de validation et de renouvellement de l'access token | E4, E5, F1 | Partiellement couvert — contrats détaillés à formaliser |
| OPEN-09 | Choix du moteur de rendu, mécanisme de composition des fichiers partagés, stratégie de cache des templates et gestion de l'indentation/formatage post-rendu | Le socle normatif B5 est validé, mais ces quatre décisions conditionnent l'implémentation complète du système de templates ; B6 en borne les emplacements sans les trancher | B5 (§15), complément éventuel `file-composition-spec-v1.0.md` | Ouvert — quatre décisions À VALIDER |

Les choix proposés pendant la conception devront être présentés avec leurs alternatives, conséquences et impacts. Ils ne seront ajoutés au registre des décisions validées qu'après accord explicite.

## 6. Ordre de travail recommandé

L'ordre ci-dessous tient compte des dépendances documentaires. Il ne s'agit pas de l'ordre d'implémentation du code.

| Phase | Travail documentaire | Livrable / condition de sortie |
|---|---|---|
| P0 | Maintenir la présente feuille de route et confirmer le référentiel existant | Inventaire documentaire de référence |
| P1 | Fermer les contrats transverses : configuration, manifeste, `ChangePlan`, transaction et ports | Contrats structurants sans ambiguïté majeure |
| P2 | Organiser l'implémentation de la CLI (système de templates B5, structure d'implémentation B6) et définir l'architecture du code généré et le modèle de données partagé (E1, F4) | Organisation de la CLI sans ambiguïté critique et architecture cible du code généré cohérente avec les décisions produit |
| P3 | Spécifier les quatre features MVP, leurs dépendances et leurs critères d'acceptation | Spécifications fonctionnelles et techniques complètes |
| P4 | Fermer sécurité, OTP/concurrence, e-mail, secrets et stratégie de tests | Exigences transverses vérifiables |
| P5 | Réaliser la revue de cohérence croisée et corriger les documents existants | Dossier documentaire sans contradictions connues non arbitrées |
| P6 | Préparer les consignes IA, le plan d'implémentation et les tâches atomiques | Dossier de transfert prêt pour l'agent de codage |

### 6.1 Articulation B5 / B6 / P2 / E1

La phase P2 regroupe deux catégories de livrables qui ne doivent pas être confondues :

1. **Organisation de la CLI** : le système de templates B5 (`template-system-spec-v1.0.md`) et la structure d'implémentation B6 (`cli-implementation-structure.md`). B5 définit le contrat du système de templates ; B6 définit l'organisation du code interne de la CLI et hérite des contrats existants sans les modifier. B6 ne ferme aucune des quatre décisions ouvertes de B5 (OPEN-09).
2. **Architecture du code généré et modèle de données partagé** : E1 (`generated-auth-architecture-spec-v1.0.md`), complété par F4 (`database-and-prisma-generation-spec.md`). E1 reste un document du domaine E, complémentaire de [`architecture-conventions.md`](../architecture/architecture-conventions.md), et conserve son contenu cible (architecture du code généré, intégration au projet cible, déclinaisons propres aux features).

La formulation antérieure de la ligne P2 (« architecture du code généré et modèle de données partagé ») ne mentionnait pas B5/B6, alors que la section 4 rattache B5/B6 au domaine B et que la phase P2 suit P1 dans l'ordre de travail. La présente clarification aligne la ligne P2 sur les deux catégories ci-dessus sans déplacer E1 hors du domaine E, sans fusionner B6 et E1 et sans modifier les décisions produit. Le rattachement détaillé d'E1 à la phase P2 (ou à une étape de planification distincte) reste à confirmer lors de la préparation de P3 ; B6 ne satisfait pas les critères de l'architecture du code généré et ne doit pas être utilisé comme substitut d'E1.

## 7. Critères de préparation à l'implémentation

Le dossier ne sera déclaré **READY FOR AI IMPLEMENTATION** que lorsque tous les critères suivants seront satisfaits :

- [ ] Les documents normatifs existants sont identifiés et leur hiérarchie est explicite.
- [ ] Le schéma de configuration et le schéma du manifeste sont définis et illustrés par des exemples valides/invalides.
- [ ] Les contrats des composants transverses nécessaires à l'implémentation sont spécifiés.
- [ ] Le comportement de `ChangePlan`, du staging, du commit, du rollback et des limites de restauration est explicite.
- [ ] L'architecture du code généré est définie sans contradiction avec les choix de langage et de modules.
- [ ] Les quatre fonctionnalités MVP disposent chacune d'une spécification et de critères d'acceptation.
- [ ] Les règles de sécurité et de gestion des secrets sont vérifiables.
- [ ] Le comportement OTP, y compris concurrence, expiration, consommation et renvoi, est déterminé.
- [ ] Le contrat d'envoi d'e-mail et les scénarios de test associés sont définis.
- [ ] Les modèles de données et la stratégie Prisma/PostgreSQL sont cohérents entre les fonctionnalités.
- [ ] Les tests unitaires, d'intégration et E2E attendus sont décrits.
- [ ] Le plan d'implémentation est découpé en tâches ordonnées, testables et de taille maîtrisable.
- [ ] Les instructions de l'IA indiquent les sources à lire, les décisions non négociables et la conduite à tenir en cas d'ambiguïté.
- [ ] Une revue croisée finale ne révèle aucune contradiction normative non résolue.

## 8. Règles de mise à jour de cette feuille de route

À chaque évolution :

1. Mettre à jour le statut du document ou de la décision concernée.
2. Enregistrer les décisions validées dans le document normatif approprié et, si nécessaire, dans le registre ADR.
3. Indiquer les dépendances et documents affectés.
4. Réaliser une revue de cohérence des documents liés.
5. Incrémenter la version de ce plan lorsqu'une modification de périmètre, d'ordre ou de statut est significative.
6. Après publication dans le dépôt, synchroniser la Source du projet ChatGPT avec le fichier versionné.

Statuts autorisés :
- **EXISTANT** : document déjà disponible et utilisable comme référence.
- **À COMPLÉTER** : document existant nécessitant des ajouts ciblés.
- **À CRÉER** : document non encore rédigé.
- **EN COURS** : rédaction ou revue commencée.
- **À VALIDER** : proposition rédigée, décision ou validation encore attendue.
- **VALIDÉ** : contenu explicitement approuvé et intégré au référentiel.
- **REMPLACÉ** : ancienne version conservée pour l'historique, mais non normative.

## 9. État initial de la feuille de route

Cette section décrit l'état historique du projet lors de l'intégration de la feuille de route dans la baseline documentaire 3.1 :

- Le référentiel actif était celui inventorié en section 3 ; le référentiel produit était réparti entre `docs/product/`, `docs/architecture/`, les spécifications CLI/ProjectContext et la revue finale, sans fichier produit consolidé unique.
- Le plan directeur était intégré dans `docs/internal/` et versionné dans le dépôt GitHub ; le dépôt constituait la version publiée de référence et la Source ChatGPT était synchronisée à chaque version validée.
- Les documents D1 et D2 (configuration et manifeste) étaient identifiés comme les premiers contrats bloquants à concevoir.
- Les spécifications détaillées des fonctionnalités MVP devaient venir ensuite, en coordination avec les contrats transverses.
- Le développement du code et le transfert à l'IA de codage restaient volontairement différés jusqu'à l'atteinte des critères de la section 7.

**Note :** L'état du projet à la baseline 3.4 est conservé en section 10 (historique) ; l'état courant à la baseline 3.6 est décrit en section 11.

## 10. État d'avancement — baseline 3.4 (historique)

À la publication de la baseline documentaire 3.4 :

- **D1 est validé** : [`authblueprint-config-schema-v1.0.md`](../specifications/authblueprint-config-schema-v1.0.md) définit le schéma normatif de `authblueprint.config.json`.
- **D2 est validé** : [`authblueprint-manifest-schema-v1.0.md`](../specifications/authblueprint-manifest-schema-v1.0.md) définit le schéma normatif de `authblueprint.manifest.json`.
- **D3 est validé** : [`configuration-and-manifest-lifecycle.md`](../specifications/configuration-and-manifest-lifecycle.md) définit les états, préconditions, contrôles de cohérence croisée, mises à jour, erreurs et limites de récupération du couple configuration/manifeste.
- **B3 est validé** : [`cli-internal-contracts-spec-v1.0.md`](../specifications/cli-internal-contracts-spec-v1.0.md) définit les signatures JSDoc, contrats des sept ports internes, erreurs, entrées/sorties et invariants.
- **B4 est validé** : [`change-plan-and-transaction-spec-v1.0.md`](../specifications/change-plan-and-transaction-spec-v1.0.md) définit le schéma complet du `ChangePlan`, journal de transaction, staging, revalidation, commit, rollback, limites de restauration et reprise.
- **P1 est terminé** : tous les contrats transverses prioritaires (D1, D2, D3, B3, B4) sont finalisés et publiés.
- Les phases P2 à P6 restent à réaliser avant le statut **READY FOR AI IMPLEMENTATION**.

## 11. État d'avancement — baseline 3.6

À la publication de la baseline documentaire 3.6 :

- **B5 est publié** : [`template-system-spec-v1.0.md`](../specifications/template-system-spec-v1.0.md) constitue le socle normatif du système de templates ; quatre décisions restent À VALIDER (OPEN-09 : moteur de rendu, composition des fichiers partagés, stratégie de cache, indentation/formatage post-rendu).
- **B6 est publié comme proposition** : [`cli-implementation-structure.md`](../specifications/cli-implementation-structure.md) définit l'organisation du code de la CLI (arborescence, modules, responsabilités, points d'entrée, règles d'import, flux, tests et modularité). Il hérite des contrats D1 à D15, B1, B3, B4 et B5 sans les modifier et reste soumis à revue avant validation.
- **P1 reste terminé** : D1, D2, D3, B3 et B4 sont validés et publiés.
- **La clarification P2 est consignée** en §6.1 : B5/B6 relèvent de l'organisation de la CLI ; E1 (architecture du code généré) et F4 (modèle de données/Prisma) restent à produire et ne sont ni déplacés ni remplacés par B6.
- Les phases P2 (volet architecture du code généré et modèle de données), P3, P4, P5 et P6 restent à compléter avant le statut **READY FOR AI IMPLEMENTATION**.

---

**Fin du plan directeur documentaire AuthBlueprint v1.2.**
