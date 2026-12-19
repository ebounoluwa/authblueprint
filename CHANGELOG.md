# AuthBlueprint — Historique documentaire

## Version 3.6 — 2026-12-19

Publication de la structure d'implémentation de la CLI (B6) comme proposition d'organisation soumise à revue, sans modification des contrats antérieurs.

### Modifications principales
- Publication du document `cli-implementation-structure.md` (B6) : arborescence cible couvrant l'entrée npm, `src/{presentation,application,domain,infrastructure,bootstrap}`, les ressources internes `templates/`, les tests unitaires/intégration/e2e, les fixtures de projets et les fichiers de configuration CLI (`package.json`, `jsconfig.json`, `jest.config.js`).
- Définition des responsabilités par module et couche : Presentation (commandes, registre, parsing/validation, adaptation, menu interactif, prompts, sorties/prévisualisation/erreurs), Application (cas d'utilisation, services, ports, orchestration `ProjectAnalyzer`, `ChangePlanner`, `ChangeExecutor`, intégration templates, résultats/erreurs), Domain (entités, objets-valeurs, règles pures, erreurs, types partagés sans accès externe), Infrastructure (adaptateurs B3 aux emplacements fixés, détecteurs/ProjectContext, manifeste, configuration sans port dédié, logging, composants templates) et Bootstrap (distinction entrée npm/bootstrap/Presentation, conteneur, cycle de vie du processus, projection centralisée des erreurs et codes de sortie).
- Matrice des imports autorisés/interdits entre couches, règles intra-couches, exports CommonJS explicites et interdiction des dépendances circulaires.
- Description des flux de collaboration au niveau modules (lancement, commande, analyse, planification, prévisualisation/autorisation, rendu des templates, staging/exécution transactionnelle renvoyant à B4, projection du résultat).
- Organisation des tests et correspondance avec les sources (unitaires, adaptateurs, intégration, e2e, fixtures et fakes partagés), sans ajouter de tests logiciels ni réécrire la stratégie D15/B3/B4/B5.
- Conventions de modularité et section des points ouverts : localisation bornée des quatre décisions B5 restant À VALIDER (moteur de rendu, composition des fichiers partagés, stratégie de cache, indentation/formatage post-rendu) et propositions d'organisation B6 explicitement soumises à validation.
- Mise à jour de l'index `docs/README.md` (version 3.6, ajout de B6, hiérarchie et politique de version), de la feuille de route (baseline 3.6, inventaire B5/B6, OPEN-09, clarification de l'articulation B6/P2/E1 sans déplacement d'E1) et du `README.md` racine (version 3.6 et état de la feuille de route).
- B6 est publié au statut **PROPOSITION** : les contrats D1 à D15, B1, B3, B4 et B5 ne sont pas modifiés et ne sont pas déclarés validés par cette publication.

### Documents
- Ajout de `docs/specifications/cli-implementation-structure.md`.
- Mise à jour de `docs/README.md`, `docs/internal/documentation-roadmap-v1.2.md`, `README.md` et `CHANGELOG.md`.

### Phase documentaire
- Phase P1 (D1 à D5, B3 et B4) terminée.
- Phase P2 : B5 publié avec quatre décisions À VALIDER ; B6 publié comme proposition à valider ; E1 (architecture du code généré) et F4 (modèle de données/Prisma) restent à produire.
- Phases P3 (E2 à E6, spécifications des features MVP), P4 (F1 à F6) et P5-P6 (G1 à G5) restent à documenter.

## Version 3.5 — 2026-12-18

Publication du premier livrable de la phase P2 : contrat normatif du système de templates (B5).

### Modifications principales
- Publication du spec `template-system-spec-v1.0.md` (B5) : identification stable des templates, versionnement SemVer, compatibilité déclarée par `compatibleWith`, contexte de rendu validé, support des variantes de langage et d'architecture, règles de déterminisme, prévention des injections et path traversal, staging transactionnel et codes d'erreur `TEMPLATE_*`.
- Définition des responsabilités du système de templates : génération déterministe des contenus, adaptation aux variantes, fourniture des métadonnées au plan, interdiction d'écriture directe et d'accès aux secrets.
- Syntaxe Handlebars pour templates : helpers déterministes obligatoires (eq, ne, and, or, not, pathJoin, escapeJsString), interdiction d'expressions JavaScript dans les conditions, échappement adapté à la génération de code source.
- Déterminisme strict : contexte de rendu sans valeurs volatiles affectant le contenu généré ; normalisation post-rendu limitée aux transformations lexicalement sûres ; empreintes SHA-256 calculées sur les octets UTF-8 exacts transmis au staging.
- Quatre décisions **À VALIDER** : choix du moteur de rendu (Handlebars recommandé), mécanisme de composition pour fichiers partagés, stratégie de cache des templates, gestion de l'indentation et du formatage post-rendu. Le socle normatif est validé ; le document n'est pas intégralement finalisé.
- Corrections post-publication : réconciliation des sections déterminisme (6.7, 7.6, 10.1, 10.3), unification des règles de normalisation limitée (7.5, 8.5, 10.2), mécanisme de composition marqué À VALIDER (4.6, 4.7), harmonisation du versionnement (5.5), correction des statuts de décisions (15, 16).
- Audit final de cohérence (2026-12-19) : séparation de la validation physique des chemins et de leur encodage `escapeJsString` dans les chaînes JavaScript/TypeScript (CommonJS et ESM), traitement déterministe des mots réservés, normalisation limitée aux transformations lexicalement sûres (LF, espaces de fin de ligne, trailing newline unique), compatibilité déterminée par les plages de `compatibleWith`, alignement du statut sur les quatre décisions ouvertes ; statut de l'index `docs/README.md` mis à jour et B6 toujours à réaliser.

### Documents
- Ajout de `docs/specifications/template-system-spec-v1.0.md`.

### Phase documentaire
- Phase P1 (D1 à D5, B3 et B4) terminée.
- Phase P2 (B5, B6) : B5 publié ; B6 (`cli-implementation-structure.md`) reste à créer.
- Phases P3 (E1 à E6), P4 (F1 à F6) et P5-P6 (G1 à G5) restent à documenter.

## Corrections éditoriales post-3.4 — 2026-12-18

Alignement de la feuille de route documentaire avec l'état réel de la baseline 3.4 : mise à jour des références de baseline, correction du statut des documents B3 et B4, clarification de l'historique de la section 9 et restructuration de la section 10 pour refléter la complétion de la phase P1. Alignement de la feuille de route du README racine pour distinguer les contrats P1 terminés des phases documentaires restantes. Harmonisation de la spécification ProjectContext Detectors v1.0 : suppression des cinq mentions obsolètes « À préciser » des détecteurs §8.2, §8.4, §8.5, §8.6 et §8.7, déjà résolues dans les règles finales §15.3 à §15.7. Clarification du périmètre historique du rapport de revue interdocumentaire : précision du titre, statut et périmètre documentaire examiné (baseline initiale CLI et ProjectContext v1.0 uniquement), distinction explicite avec les cinq contrats transverses P1 publiés ultérieurement et avec la future revue globale P5.

Correction éditoriale sans changement de version documentaire.

### Documents
- Feuille de route mise à jour.
- README racine mis à jour.
- Spécification ProjectContext Detectors harmonisée.
- Rapport de revue interdocumentaire clarifié.

## Version 3.4 — 2026-12-18

Validation et publication des contrats transverses P1 : contrats des ports et adaptateurs (B3) et plan de changement et transaction (B4).

### Modifications principales
- Publication du spec `cli-internal-contracts-spec-v1.0.md` (B3) : signatures JSDoc, contrats des sept ports internes, erreurs, entrées/sorties et invariants.
- Publication du spec `change-plan-and-transaction-spec-v1.0.md` (B4) : schéma complet du `ChangePlan`, journal de transaction, staging, revalidation, commit, rollback, limites de restauration et reprise.
- Mise à jour de l'index `docs/README.md`, du protocole interne, du `README.md` racine et de `CONTRIBUTING.md`.
- P1 se termine avec la validation de B3 et B4 ; OPEN-04 et OPEN-06 fermés.

### Documents
- Ajout de `docs/specifications/cli-internal-contracts-spec-v1.0.md`.
- Ajout de `docs/specifications/change-plan-and-transaction-spec-v1.0.md`.
- Feuille de route promue au statut 3.4 ; index et protocole alignés sur la version documentaire 3.4.

## Version 3.3 — 2026-12-18

Validation et publication du contrat de cycle de vie conjoint de la configuration et du manifeste local, dernier contrat de données de P1.

### Modifications principales
- Publication du contrat normatif du cycle de vie : états `not_initialized`, `partial`, `invalid`, `inconsistent` et `ready`, distinction `invalid` / `unreadable`, préconditions par commande et séparation des responsabilités entre `init`, `add`, `remove`, `update`, `config`, `list` et `doctor`.
- Définition des contrôles de cohérence croisée config/manifeste, des codes `PROJECT_*`, `CONFIG_UNREADABLE`, `MANIFEST_UNREADABLE` et `CONFIG_MANIFEST_INCONSISTENT`, et des règles de non-réparation, de sauvegarde transactionnelle et de compatibilité de schéma.
- Mise à jour de la feuille de route en version 1.2 : D3 validé, `OPEN-01` et `OPEN-02` confirmés fermés, P1 se poursuivant avec B3 et B4.
- Mise à jour de l'index `docs/README.md`, du protocole interne, du `README.md` racine et de `CONTRIBUTING.md`.
- Aucune modification des quatre spécifications CLI v1.0.

### Documents
- Ajout de `docs/specifications/configuration-and-manifest-lifecycle.md`.
- Feuille de route promue en `docs/internal/documentation-roadmap-v1.2.md` ; index et protocole alignés sur la version documentaire 3.3.

## Version 3.2 — 2026-12-18

Validation et publication des premiers contrats bloquants P1 : schémas de configuration et du manifeste local.

### Modifications principales
- Publication du schéma normatif de `authblueprint.config.json` : structure `schemaVersion`, `project`, `api`, `paths`, `environment`, types, valeurs par défaut, sérialisation canonique, erreurs `CONFIG_*` et exemples valides/invalides.
- Publication du schéma normatif de `authblueprint.manifest.json` : fonctionnalités, fichiers suivis, identifiants logiques, templates, empreintes SHA-256, dépendances, provenance des packages, erreurs `MANIFEST_*` et exemples.
- Fermeture de OPEN-01 et OPEN-02 ; mise à jour de la feuille de route en version 1.1 avec l'état d'avancement P1.
- Mise à jour de l'index `docs/README.md`, du protocole interne, du `README.md` racine et de `CONTRIBUTING.md`.
- Aucune modification des quatre spécifications CLI v1.0.

### Documents
- Ajout de `docs/specifications/authblueprint-config-schema-v1.0.md` et `docs/specifications/authblueprint-manifest-schema-v1.0.md`.
- Feuille de route promue en `docs/internal/documentation-roadmap-v1.1.md` ; index et protocole alignés sur la version documentaire 3.2.

## Version 3.1 — 2026-12-18

Intégration de la feuille de route documentaire centrale et alignement sur l'état réel du dépôt.

### Modifications principales
- Ajout de `docs/internal/documentation-roadmap-v1.0.md` : inventaire documentaire, domaines A à G, décisions ouvertes OPEN-01 à OPEN-08, phases P0 à P6 et critères de préparation à l'implémentation.
- Alignement de l'inventaire sur la documentation active 3.0 : référentiel produit et architecture réparti dans `docs/product/` et `docs/architecture/`, sans fichier consolidé unique.
- Précision des sujets déjà partiellement couverts : rollback et transaction, SMTP/Nodemailer, modèles Prisma, tokens et sessions ; rappel de l'absence de rotation du refresh token en v1.0.
- Définition de la règle de référence : le fichier versionné dans le dépôt GitHub fait foi et la Source ChatGPT est synchronisée à chaque version validée.
- Mise à jour de l'index `docs/README.md`, du protocole interne, du `README.md` racine et de `CONTRIBUTING.md`.
- Aucune modification des spécifications CLI v1.0.

### Documents
- Nouveau document de pilotage dans `docs/internal/`.
- Index, protocole et références alignés sur la version documentaire 3.1.

## Version 3.0 — 2026-12-18

Réorganisation de la documentation active et harmonisation avec les spécifications CLI v1.0.

### Modifications principales
- Promotion des six documents de cadrage v1.2 dans `docs/product/` et `docs/architecture/` (vision, MVP, compatibilité, configuration, architecture et conventions, décisions techniques).
- Regroupement des seuls documents remplacés — l'ancienne spécification CLI v0.3 et l'ancien rapport de revue v1.2 — dans `docs/archive/anciennes-versions/v1.2/`.
- Mise à jour de l'index `docs/README.md`, du `README.md` racine, de `CONTRIBUTING.md` et du protocole interne.
- Harmonisation des décisions techniques avec les spécifications CLI v1.0 : renvois vers D6 à D13, clarification des points reportés et désignation du catalogue MVP comme source canonique.
- Clarification des périmètres entre code généré et architecture interne de la CLI, correction de l'ordre des sections et explicitation de la dette documentaire sur le schéma de `authblueprint.config.json` et du manifeste.
- Aucune modification des quatre spécifications CLI v1.0.

### Documents
- Documents produit, architecture et décisions promus comme documentation active.
- Archive réduite aux documents réellement remplacés et conservée en lecture seule.
- Protocole interne et index alignés sur la version documentaire 3.0.

## Version 2.0 — 2026-12-18

Publication de la baseline documentaire CLI v1.0 et archivage de la documentation v1.2.

### Modifications principales
- Publication des spécifications normatives CLI v1.0 et de la revue finale interdocumentaire dans `docs/`.
- Remplacement strict de `docs/` : seules les spécifications CLI v1.0 et la revue finale restent actives.
- Archivage des documents produit, architecture, décisions, références, de l'ancienne spécification CLI v0.3 et du rapport de revue croisée v1.2 dans `archive/docs-v1.2/`.
- Maintien du protocole interne de mise à jour comme document actif dans `docs/internal/ai-update-protocol.md`.
- Mise à jour de l'index `docs/README.md`, du README racine et des liens de contribution.

## Version 1.2 — 2026-12-16

Clarification du catalogue fonctionnel MVP et alignement documentaire avec la spécification CLI.

### Modifications principales
- Catalogue MVP fixé à `registration`, `email-verification`, `login` et `refresh`.
- `verify-otp` et `resend-otp` explicitement définies comme opérations de `email-verification`.
- `password-reset`, `two-factor-authentication` et le rate limiting explicitement exclus du MVP.
- Distinction maintenue entre le catalogue d'authentification et les commandes CLI `remove` / `update`.
- Ajout de précisions de périmètre dans la vision, le MVP, les conventions architecturales, les décisions techniques et la compatibilité.
- Ajout de la spécification de la CLI v0.3 et du rapport de revue croisée associé.
- `configuration.md` conservé strictement inchangé en version 1.1.

## Version 1.1 — 2026-12-15

Consolidation des six documents de cadrage originaux v1.0 à partir des décisions validées depuis leur rédaction.

### Modifications principales
- Réponses anti-énumération identiques en `202` pour `POST /register` et `POST /resend-otp`.
- Contrôles DB de session et `tokenVersion` actifs dans le middleware access et l'endpoint refresh.
- Distinction entre contrôle du champ `revokedAt` (MVP) et fonctionnalité effective de logout/révocation (hors MVP).
- `lastUsedAt` conservé sans obligation de mise à jour à chaque requête.
- Interdiction stricte des branches métier `if`/`else`/`switch` dans les services.
- Paramètres Argon2id documentés ; Jest fixé comme framework de tests par défaut.
- Politique Origin précisée selon transport web cookie ou mobile JSON.
- Configuration SMTP précisée : Nodemailer, port 587/STARTTLS par défaut, port 465/TLS implicite.
- ADR-027 nettoyé : décisions validées transférées dans ADR-028 à ADR-033 ; points réellement reportés conservés comme tels.

### Documents
Les six documents v1.0 ont été conservés et mis à jour. Aucun des six n'a été reconstruit.
