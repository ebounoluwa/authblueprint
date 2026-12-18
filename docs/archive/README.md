# Archive documentaire — anciennes versions

Ce dossier conserve uniquement les documents remplacés qui ne font plus partie de la documentation active. Il est en **lecture seule** : il ne doit pas être modifié pour refléter l'état courant du produit ou de l'implémentation.

## Structure

```text
docs/archive/
└── anciennes-versions/
    └── v1.2/
        ├── specifications/
        │   └── cli-specification.md
        └── internal/
            └── reviews/
                └── 2026-12-16-revue-v1.2.md
```

- [Ancienne spécification CLI v0.3](anciennes-versions/v1.2/specifications/cli-specification.md) : remplacée par la [spécification CLI v1.0](../specifications/cli-specification-v1.0.md) et les autres spécifications actives.
- [Ancien rapport de revue croisée v1.2](anciennes-versions/v1.2/internal/reviews/2026-12-16-revue-v1.2.md) : remplacé par la [revue finale interdocumentaire](../reviews/FINAL-CROSS-DOCUMENT-REVIEW.md).

> Le fichier `REVIEW-REPORT.md` mentionné dans la revue finale CLI v1.0 correspond à l'ancien rapport `anciennes-versions/v1.2/internal/reviews/2026-12-16-revue-v1.2.md` conservé ici.

## Documents promus dans la documentation active

Les six documents de cadrage v1.2 ne sont pas dupliqués dans l'archive. Ils ont été promus dans la documentation active lors de la réorganisation de la baseline documentaire 3.0 :

| Ancien emplacement v1.2 | Emplacement actif |
|---|---|
| `product/vision.md` | [`docs/product/vision.md`](../product/vision.md) |
| `product/mvp.md` | [`docs/product/mvp.md`](../product/mvp.md) |
| `reference/compatibility.md` | [`docs/product/compatibility.md`](../product/compatibility.md) |
| `reference/configuration.md` | [`docs/product/configuration.md`](../product/configuration.md) |
| `architecture/architecture-conventions.md` | [`docs/architecture/architecture-conventions.md`](../architecture/architecture-conventions.md) |
| `decisions/technical-decisions.md` | [`docs/architecture/technical-decisions.md`](../architecture/technical-decisions.md) |

L'ancien index `archive/docs-v1.2/README.md` a été supprimé ; le présent fichier le remplace. Le protocole interne de mise à jour n'a jamais été archivé : il reste actif dans [`docs/internal/ai-update-protocol.md`](../internal/ai-update-protocol.md).

## Règle

Ne pas modifier ces documents pour refléter l'implémentation courante. Toute évolution doit être portée dans `docs/` et, si nécessaire, documentée dans `CHANGELOG.md`.
