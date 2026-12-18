# AuthBlueprint — Documentation technique CLI

Ce répertoire contient les spécifications normatives de la CLI AuthBlueprint v1.0. Ces documents constituent la référence de conception et d'implémentation de la première version.

## Documents normatifs

| Document | Responsabilité | Statut |
|---|---|---|
| [CLI specification v1.0](specifications/cli-specification-v1.0.md) | Comportement utilisateur, commandes, protections, transactions, erreurs et critères d'acceptation | FINAL |
| [Architecture decisions v1.0](specifications/cli-architecture-decisions-v1.0.md) | Couches, dépendances, ports, planification, exécution et tests | FINAL |
| [ProjectContext spec v1.0](specifications/project-context-spec-v1.0.md) | Schéma normalisé, invariants, builder, validator et erreurs | FINAL |
| [ProjectContext detectors v1.0](specifications/project-context-detectors-spec-v1.0.md) | Contrats des sept détecteurs, priorités, snapshot et compatibilité | FINAL |
| [Final cross-document review](reviews/FINAL-CROSS-DOCUMENT-REVIEW.md) | Résultats de la revue, décisions de fermeture et limites connues | FINAL |

## Documentation interne

- [Protocole de mise à jour de la documentation](internal/ai-update-protocol.md) — workflow d'intégration, version documentaire, commits, changelog et checklist de mise à jour.

## Hiérarchie des références

1. La documentation produit AuthBlueprint v1.2 (vision, MVP, configuration, compatibilité) définit le produit et la matrice supportée.
2. `cli-specification-v1.0.md` définit le comportement observable de la CLI.
3. `cli-architecture-decisions-v1.0.md` définit l'architecture interne de la CLI.
4. `project-context-spec-v1.0.md` définit le contrat du contexte partagé.
5. `project-context-detectors-spec-v1.0.md` spécialise les contrats des détecteurs.

Pour une question de compatibilité, `compatibility.md` v1.2 fait autorité. Pour le comportement des détecteurs, le document des détecteurs complète le contrat ProjectContext sans le contredire.

Les documents produit et techniques v1.2 mentionnés ci-dessus sont archivés dans [`archive/docs-v1.2/`](../archive/docs-v1.2/README.md).

## Politique de version

Les quatre spécifications v1.0 sont figées comme baseline de l'implémentation MVP. Elles ne doivent pas être modifiées directement pour refléter un détail d'implémentation. Une modification du contrat exige une proposition, une analyse d'impact interdocumentaire, une mise à jour de version et des tests associés. Les corrections purement éditoriales sans changement de sens peuvent être intégrées sans changer la version, avec revue.

Le statut FINAL signifie que le périmètre décrit est suffisamment défini pour être implémenté. Il ne signifie pas que le logiciel est déjà implémenté ni qu'aucune version future ne sera nécessaire.
