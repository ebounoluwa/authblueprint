# Documentation AuthBlueprint

**Version documentaire :** 1.2

Cette documentation est organisée en cinq catégories : le produit, l'architecture, les décisions, les références techniques et la documentation interne.

## Produit

- [Vision produit](product/vision.md) — vision, principes directeurs, utilisateurs visés et frontière runtime.
- [Périmètre du MVP](product/mvp.md) — fonctionnalités, flux OTP, JWT, modèles de données, routes et exclusions.

## Architecture

- [Architecture et conventions](architecture/architecture-conventions.md) — structures Layered et Feature-based, responsabilités des couches, nommage et protection des fichiers.

## Décisions

- [Décisions techniques (ADR)](decisions/technical-decisions.md) — registre des décisions validées et des points encore ouverts.

## Références

- [Configuration](reference/configuration.md) — variables d'environnement, secrets, cookies et configuration du projet.
- [Compatibilité](reference/compatibility.md) — versions supportées, gestionnaires de paquets et matrice de compatibilité.

## Documentation interne

- [Protocole de mise à jour de la documentation](internal/ai-update-protocol.md) — workflow d'intégration, version documentaire, commits, changelog et checklist de mise à jour.

## Historique

- [Historique documentaire](CHANGELOG.md) — versions successives des documents de cadrage et modifications apportées.

## Règles de maintenance

Le workflow Git (branches, un commit par tâche, messages conventionnels) et les règles de contribution sont définis dans [CONTRIBUTING.md](../CONTRIBUTING.md). L'intégration des branches, le versionnage documentaire et la checklist de mise à jour sont détaillés dans le [protocole interne](internal/ai-update-protocol.md).

- La version de référence est celle affichée en tête de ce document ; elle est propagée dans l'en-tête de chaque document de `docs/` et dans le `README.md` racine.
- Les documents de ce dossier sont la source de vérité ; aucun doublon ne doit exister à la racine du dépôt.
- Toute décision structurante doit être ajoutée au registre ADR et reflétée dans les documents concernés.
- Un ADR accepté n'est pas réécrit : il est supersédé par un nouvel ADR qui le référence.
- Les spécifications détaillées (CLI, authentification) iront dans `specifications/` lorsqu'elles seront rédigées.
- Toute évolution de schéma doit être accompagnée d'une migration et d'une mise à jour documentaire.
