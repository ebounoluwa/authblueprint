# AuthBlueprint — Revue de cohérence CLI et ProjectContext (baseline initiale)

**Version :** 1.0  
**Date :** 18 décembre 2026  
**Statut :** HISTORIQUE — revue de la baseline initiale CLI et ProjectContext v1.0

## Périmètre documentaire de cette revue

Cette revue porte exclusivement sur la **baseline initiale** des spécifications CLI et ProjectContext, publiée en version documentaire 2.0 (décembre 2026).

**Documents examinés :**

- CLI specification v0.3
- CLI architecture decisions v0.1 (D1 à D8)
- ProjectContext technical specification v0.1
- ProjectContext detectors specification v0.2
- Documentation produit AuthBlueprint v1.2, notamment `compatibility.md`, `configuration.md`, `architecture-conventions.md` et `REVIEW-REPORT.md`.

**Documents consolidés résultants :**

- `cli-specification-v1.0.md`
- `cli-architecture-decisions-v1.0.md`
- `project-context-spec-v1.0.md`
- `project-context-detectors-spec-v1.0.md`

**Documents non couverts par cette revue :**

Les contrats transverses P1 publiés ultérieurement ne faisaient pas partie de cette revue historique :

- `authblueprint-config-schema-v1.0.md` (version documentaire 3.2)
- `authblueprint-manifest-schema-v1.0.md` (version documentaire 3.2)
- `configuration-and-manifest-lifecycle.md` (version documentaire 3.3)
- `cli-internal-contracts-spec-v1.0.md` (version documentaire 3.4)
- `change-plan-and-transaction-spec-v1.0.md` (version documentaire 3.4)

**Revue globale future :**

Cette revue historique ne remplace pas la revue globale de cohérence croisée prévue en phase P5 de la feuille de route documentaire. P5 devra examiner l'ensemble du référentiel actif, incluant tous les contrats P1 et les documents produits pendant P2, P3 et P4, et identifier les contradictions, références cassées, décisions divergentes et lacunes documentaires encore présentes.

## Résultat

Les documents intermédiaires ont été consolidés en quatre spécifications v1.0. Les décisions déjà validées ont été conservées. Les points précédemment reportés ont reçu une règle normative ou ont été explicitement exclus du périmètre v1.0.

## Corrections structurantes effectuées

1. Harmonisation de `ProjectAnalyzer.analyze({ rootPath, projectMode })` entre architecture, contexte et détecteurs.
2. Ajout d'une classification informative de l'architecture applicative distincte de la structure `single`/`monorepo`.
3. Définition des exclusions filesystem, du calcul de vacuité et du périmètre racine-only des lockfiles.
4. Définition de la priorité `npm-shrinkwrap.json` sur `package-lock.json`.
5. Définition des règles pour frameworks multiples et champs top-level.
6. Définition de la hiérarchie des preuves du fournisseur DB et interdiction de fuite de secrets.
7. Définition de la table de vérité du manifeste.
8. Définition du comportement `projectMode: unknown`, SemVer/prereleases et `analyzedAt` UTC.
9. Définition des catalogues de codes de détection et distinction avec les problèmes de compatibilité.
10. Fermeture des contrats de ChangePlan, staging, revalidation, commit, rollback et récupération.
11. Clarification de `doctor` : diagnostic PostgreSQL statique, sans connexion implicite ni affirmation de version serveur non vérifiée.
12. Définition de la grammaire de commandes, `--dry-run`, options et gestion non interactive.
13. Clarification de la séparation entre runtime CLI JavaScript/CommonJS et code généré JavaScript/TypeScript, CommonJS/ESM.

## Limites explicites du MVP

Les éléments suivants sont hors périmètre v1.0 et ne doivent pas être interprétés comme des fonctionnalités promises : résolution détaillée des lockfiles par workspace, connexion DB ou vérification réseau de version PostgreSQL, restauration garantie de `node_modules`, merge automatique de fichiers modifiés manuellement, migration implicite du manifeste, prise en charge de moteurs DB autres que PostgreSQL.

Ces limites sont des exclusions de périmètre, pas des décisions en attente. Leur évolution nécessitera une version documentaire ultérieure.

## Cohérence des versions produit

La matrice AuthBlueprint v1.2 est conservée : Node.js 22 LTS minimum ; Express 5.x pour nouveaux projets et 4.x/5.x pour existants ; Prisma 7.x pour nouveaux projets et 6.x/7.x pour existants ; PostgreSQL 15+. Les gestionnaires npm, pnpm et Yarn sont pris en charge. JavaScript/TypeScript et CommonJS/ESM sont supportés pour le code généré.

## État de publication

Les quatre spécifications v1.0 et ce rapport peuvent être publiés comme baseline normative d'implémentation. Les fichiers intermédiaires v0.x doivent être archivés dans un dossier `docs/archive/` ou conservés dans l'historique Git, mais ne doivent pas coexister dans le répertoire principal des spécifications sans avertissement explicite.

La revue confirme la cohérence documentaire et la fermeture des décisions de conception dans le périmètre défini. Elle ne remplace pas les tests d'implémentation, qui devront démontrer la conformité du code aux contrats.
