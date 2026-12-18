# Contribuer à AuthBlueprint

Ce document décrit les règles de contribution au dépôt. Il s'applique aux contributeurs humains comme aux agents IA et doit être lu **avant de documenter une nouvelle route ou de modifier l'API existante**.

## 1. Workflow Git (agent IA)

Si le dépôt est sur la branche `develop` et qu'une tâche doit être réalisée, l'agent IA ne travaille **jamais directement sur `develop`**.

1. **Créer une branche depuis `develop`**, avec un nom court et descriptif de la tâche :
   - `feat/…` pour une fonctionnalité ;
   - `fix/…` pour une correction ;
   - `docs/…` pour la documentation ;
   - `chore/…` pour la maintenance.
2. **Effectuer la tâche sur cette branche uniquement.**
3. **Créer un commit par tâche réalisée**, avec un message conventionnel de type `type(scope): description`. Ne jamais mélanger plusieurs tâches dans un même commit.
4. **Vérifier le formatage et relancer les tests** avant de committer.
5. **Pousser la branche** sur le remote avec `-u` à la première publication, une fois les commits de la tâche effectués.

## 2. Convention de commits

Format :

```text
type(scope): description
```

Types autorisés : `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`.

Exemples :

```text
docs(readme): ajouter le lien vers l'index de documentation
docs(decisions): déplacer le registre ADR dans docs/decisions
feat(auth): générer l'endpoint de vérification OTP
fix(config): valider OTP_HASH_SECRET au démarrage
```

Règles :
- un commit = une tâche terminée et cohérente ;
- description à l'impératif, courte et explicite ;
- scope facultatif mais recommandé pour cibler le domaine concerné ;
- pas de commit de travail en cours (WIP) sur une branche poussée.

## 3. Mise à jour de la documentation

Lorsqu'une route est ajoutée ou que l'API existante change, la documentation concernée doit être mise à jour dans le même travail :

- routes et périmètre fonctionnel : [`docs/product/mvp.md`](docs/product/mvp.md) ;
- comportement de la CLI (commandes, modes, protections, codes de sortie) : [`docs/specifications/cli-specification-v1.0.md`](docs/specifications/cli-specification-v1.0.md) ;
- architecture interne de la CLI (couches, ports, planification, exécution) : [`docs/specifications/cli-architecture-decisions-v1.0.md`](docs/specifications/cli-architecture-decisions-v1.0.md) ;
- contrat ProjectContext (schéma, invariants, builder, validator) : [`docs/specifications/project-context-spec-v1.0.md`](docs/specifications/project-context-spec-v1.0.md) ;
- détecteurs ProjectContext (contrats, priorités, snapshot) : [`docs/specifications/project-context-detectors-spec-v1.0.md`](docs/specifications/project-context-detectors-spec-v1.0.md) ;
- nouvelles variables ou valeurs de configuration : [`docs/reference/configuration.md`](docs/reference/configuration.md) ;
- décision structurante : nouveau ADR dans [`docs/decisions/technical-decisions.md`](docs/decisions/technical-decisions.md) ;
- impact sur les versions supportées : [`docs/reference/compatibility.md`](docs/reference/compatibility.md) ;
- règles de couches ou de nommage : [`docs/architecture/architecture-conventions.md`](docs/architecture/architecture-conventions.md) ;
- vision et frontière runtime : [`docs/product/vision.md`](docs/product/vision.md).

Les documents remplacés sont conservés dans [`archive/docs-v1.2/`](archive/docs-v1.2/README.md) et ne doivent pas être modifiés.

L'index complet se trouve dans [`docs/README.md`](docs/README.md).

## 4. Avant de pousser

- [ ] La branche part bien de `develop` et ne contient pas de commit direct sur `develop`.
- [ ] Chaque commit correspond à une seule tâche.
- [ ] Les messages respectent `type(scope): description`.
- [ ] Le formatage est appliqué et les tests passent.
- [ ] La documentation concernée est à jour, l'index et la version de [`docs/README.md`](docs/README.md) sont à jour, et une entrée a été ajoutée dans [`CHANGELOG.md`](CHANGELOG.md).
- [ ] La branche est poussée avec `-u` lors de la première publication.

## 5. Intégration et release

L'intégration d'une branche et la publication d'une version suivent la procédure détaillée de [`docs/internal/ai-update-protocol.md`](docs/internal/ai-update-protocol.md) (§2 et annexe) : rebase sur `develop`, merge `develop` → `staging` → `main`, push des trois branches, suppression de la branche, puis tag après confirmation.

Aucun merge, suppression de branche ou création de tag n'est effectué sans confirmation explicite de l'utilisateur.
