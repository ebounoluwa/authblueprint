# Documentation AuthBlueprint

**Version documentaire :** 1.1

Cette documentation est organisée en quatre catégories : le produit, l'architecture, les décisions et les références techniques.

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

## Historique

- [Historique documentaire](CHANGELOG.md) — versions successives des documents de cadrage et modifications apportées.

## Règles de maintenance

Le workflow Git (branches, un commit par tâche, messages conventionnels) et les règles de contribution sont définis dans [CONTRIBUTING.md](../CONTRIBUTING.md).

- Les documents de ce dossier sont la source de vérité ; aucun doublon ne doit exister à la racine du dépôt.
- Toute décision structurante doit être ajoutée au registre ADR et reflétée dans les documents concernés.
- Un ADR accepté n'est pas réécrit : il est supersédé par un nouvel ADR qui le référence.
- Les spécifications détaillées (CLI, authentification) iront dans `specifications/` lorsqu'elles seront rédigées.
- Toute évolution de schéma doit être accompagnée d'une migration et d'une mise à jour documentaire.
