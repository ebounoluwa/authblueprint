# Documentation AuthBlueprint

**Version documentaire :** 1.2

Cette documentation est organisée en six catégories : le produit, l'architecture, les décisions, les références techniques, les spécifications et la documentation interne.

## Produit

- [Vision produit](product/vision.md) — vision, principes directeurs, utilisateurs visés, frontière runtime et catalogue fonctionnel du MVP.
- [Périmètre du MVP](product/mvp.md) — catalogue canonique des fonctionnalités, flux OTP, JWT, modèles de données, routes et exclusions.

## Architecture

- [Architecture et conventions](architecture/architecture-conventions.md) — structures Layered et Feature-based, responsabilités des couches, nommage, protection des fichiers et périmètre des composants générés.

## Décisions

- [Décisions techniques (ADR)](decisions/technical-decisions.md) — registre des décisions validées, du cadrage MVP au catalogue fonctionnel (ADR-001 à ADR-034).

## Références

- [Configuration](reference/configuration.md) — variables d'environnement, secrets, cookies et configuration du projet.
- [Compatibilité](reference/compatibility.md) — versions supportées, gestionnaires de paquets, matrice et périmètre fonctionnel couverts.

## Spécifications

- [Spécification de la CLI](specifications/cli-specification.md) — comportement fonctionnel de la CLI (v0.3) : modes interactif et non interactif, commandes, prévisualisation, protection des fichiers, rollback et codes de sortie.

## Documentation interne

- [Protocole de mise à jour de la documentation](../../docs/internal/ai-update-protocol.md) — workflow d'intégration, version documentaire, commits, changelog et checklist de mise à jour.
- [Rapport de revue croisée v1.2](internal/reviews/2026-12-16-revue-v1.2.md) — revue de la documentation v1.1 et de la spécification CLI, écarts corrigés et points restant à détailler.

## Historique

- [Historique](../../CHANGELOG.md) — versions successives des documents de cadrage, puis des releases logicielles.

## Règles de maintenance

Le workflow Git (branches, un commit par tâche, messages conventionnels) et les règles de contribution sont définis dans [CONTRIBUTING.md](../../CONTRIBUTING.md). L'intégration des branches, le versionnage documentaire et la checklist de mise à jour sont détaillés dans le [protocole interne](../../docs/internal/ai-update-protocol.md).

- La version de référence est celle affichée en tête de ce document et dans la dernière entrée de [`CHANGELOG.md`](../../CHANGELOG.md). Chaque document porte la version de sa dernière mise à jour.
- Les documents de ce dossier sont la source de vérité ; aucun doublon ne doit exister à la racine du dépôt. Seuls `README.md`, `CONTRIBUTING.md` et `CHANGELOG.md` y sont légitimement placés.
- Toute décision structurante est ajoutée au registre ADR et reflétée dans les documents concernés.
- Les spécifications détaillées vivent dans `specifications/` ; la spécification CLI y est publiée en v0.3.
- Toute évolution de schéma doit être accompagnée d'une migration et d'une mise à jour documentaire.
