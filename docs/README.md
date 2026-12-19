# AuthBlueprint — Documentation

**Version documentaire :** 3.6
**Statut :** documentation active — baseline CLI v1.0, cadrage produit promu, feuille de route et contrats transverses P1 terminés, contrat du système de templates (B5) publié avec quatre décisions À VALIDER, structure d'implémentation de la CLI (B6) publiée comme proposition à valider
**Dernière mise à jour :** 19 décembre 2026

Ce répertoire regroupe la documentation active d'AuthBlueprint. Les spécifications CLI v1.0 constituent la baseline normative d'implémentation ; les documents produit et d'architecture décrivent le périmètre, la compatibilité et les conventions du code généré.

## Index actif

### Produit

| Document | Responsabilité |
|---|---|
| [Vision produit](product/vision.md) | Vision, principes, public cible et frontière runtime |
| [Périmètre du MVP](product/mvp.md) | Catalogue canonique des fonctionnalités, flux OTP, JWT, modèles, routes et exclusions |
| [Compatibilité](product/compatibility.md) | Matrice des versions, gestionnaires de paquets, langages et modules supportés |
| [Configuration](product/configuration.md) | Variables d'environnement, secrets, cookies, origines et configuration du projet |

### Architecture et conventions du code généré

| Document | Responsabilité |
|---|---|
| [Architecture et conventions](architecture/architecture-conventions.md) | Structures Layered et Feature-based, responsabilités des couches, nommage, protection des fichiers et tests du code généré |
| [Décisions techniques (ADR)](architecture/technical-decisions.md) | Registre des décisions produit et techniques (ADR-001 à ADR-034), harmonisé avec les spécifications CLI v1.0 |

> Ces deux documents décrivent le **code généré dans le projet cible** et les décisions de cadrage. L'architecture **interne de la CLI** est définie dans les [décisions d'architecture CLI](specifications/cli-architecture-decisions-v1.0.md).

### Spécifications CLI v1.0 (normatives)

| Document | Responsabilité | Statut |
|---|---|---|
| [CLI specification v1.0](specifications/cli-specification-v1.0.md) | Comportement utilisateur, commandes, protections, transactions, erreurs et critères d'acceptation | FINAL |
| [Architecture decisions v1.0](specifications/cli-architecture-decisions-v1.0.md) | Couches, dépendances, ports, planification, exécution et tests de la CLI | FINAL |
| [ProjectContext spec v1.0](specifications/project-context-spec-v1.0.md) | Schéma normalisé, invariants, builder, validator et erreurs | FINAL |
| [ProjectContext detectors v1.0](specifications/project-context-detectors-spec-v1.0.md) | Contrats des sept détecteurs, priorités, snapshot et compatibilité | FINAL |
| [Revue finale interdocumentaire](reviews/FINAL-CROSS-DOCUMENT-REVIEW.md) | Résultats de la revue, décisions de fermeture et limites connues | FINAL |

### Contrats normatifs P1 : configuration, manifeste, ports et transaction

| Document | Responsabilité | Statut |
|---|---|---|
| [Schéma de configuration](specifications/authblueprint-config-schema-v1.0.md) | Schéma exact de `authblueprint.config.json`, types, défauts, validation, sérialisation et exemples | FINAL |
| [Schéma du manifeste local](specifications/authblueprint-manifest-schema-v1.0.md) | Schéma exact de `authblueprint.manifest.json`, features, fichiers, templates, empreintes, dépendances et provenance | FINAL |
| [Cycle de vie configuration et manifeste](specifications/configuration-and-manifest-lifecycle.md) | États du couple, préconditions par commande, cohérence croisée, mise à jour, corruption et récupération | FINAL |
| [Contrats internes des ports et adaptateurs](specifications/cli-internal-contracts-spec-v1.0.md) | Signatures JSDoc, contrats des sept ports/adaptateurs, erreurs, entrées/sorties et invariants | FINAL |
| [Plan de changement et transaction](specifications/change-plan-and-transaction-spec-v1.0.md) | Schéma du `ChangePlan`, journal, staging, revalidation, commit, rollback, limites et reprise | FINAL |

### Contrats P2 : système de templates et structure d'implémentation de la CLI

| Document | Responsabilité | Statut |
|---|---|---|
| [Système de templates v1.0](specifications/template-system-spec-v1.0.md) | Catalogue de templates, identification et versionnement, compatibilité déclarée par `compatibleWith`, contexte de rendu, helpers Handlebars, déterminisme, normalisation limitée post-rendu, empreintes SHA-256 et intégration transactionnelle | FINAL pour le socle normatif — quatre décisions À VALIDER (moteur de rendu, composition de fichiers partagés, stratégie de cache, indentation/formatage post-rendu) |
| [Structure d'implémentation de la CLI](specifications/cli-implementation-structure.md) | Arborescence cible, modules et responsabilités, points d'entrée npm/bootstrap/Presentation, règles d'import, flux de collaboration, organisation des tests et conventions de modularité de la CLI | PROPOSITION — à valider ; hérite des contrats normatifs D1 à D15, B1, B3, B4 et B5 |

### Processus interne

- [Feuille de route documentaire](internal/documentation-roadmap-v1.2.md) — inventaire du référentiel, domaines A à G, décisions ouvertes, phases P0 à P6 et critères de préparation à l'implémentation.
- [Protocole de mise à jour de la documentation](internal/ai-update-protocol.md) — workflow d'intégration, version documentaire, commits, changelog et checklist de mise à jour.

### Archive

- [Archive documentaire](archive/README.md) — anciennes versions remplacées, conservées en lecture seule (ancienne spécification CLI v0.3 et ancien rapport de revue v1.2).

## Hiérarchie des références

1. La documentation produit active ([vision](product/vision.md), [MVP](product/mvp.md), [compatibilité](product/compatibility.md), [configuration](product/configuration.md)) définit le produit, le périmètre et la matrice supportée. Le catalogue fonctionnel canonique est défini dans [MVP §3.1](product/mvp.md#31-catalogue-canonique-des-fonctionnalités).
2. La [spécification CLI v1.0](specifications/cli-specification-v1.0.md) définit le comportement observable de la CLI.
3. Les [décisions d'architecture CLI v1.0](specifications/cli-architecture-decisions-v1.0.md) définissent l'architecture interne de la CLI.
4. La [spécification ProjectContext v1.0](specifications/project-context-spec-v1.0.md) définit le contrat du contexte partagé.
5. La [spécification des détecteurs ProjectContext v1.0](specifications/project-context-detectors-spec-v1.0.md) spécialise les contrats des détecteurs.
6. Les [schémas de configuration](specifications/authblueprint-config-schema-v1.0.md) et du [manifeste local](specifications/authblueprint-manifest-schema-v1.0.md) définissent les formats JSON normatifs utilisés par la CLI et `ProjectContext` ; le [contrat de cycle de vie](specifications/configuration-and-manifest-lifecycle.md) définit leur création, leur cohérence, leur mise à jour et leur récupération ; les [contrats internes des ports et adaptateurs](specifications/cli-internal-contracts-spec-v1.0.md) et le [plan de changement et transaction](specifications/change-plan-and-transaction-spec-v1.0.md) définissent le moteur de planification et d'exécution transactionnelle de la CLI.
7. La [spécification du système de templates v1.0](specifications/template-system-spec-v1.0.md) définit le catalogue de templates, la compatibilité déclarée par `compatibleWith`, le contexte de rendu, les helpers Handlebars, le déterminisme, la normalisation limitée et l'intégration transactionnelle ; quatre décisions restent À VALIDER (moteur de rendu, composition de fichiers partagés, stratégie de cache, indentation/formatage post-rendu). B5 est le premier livrable de la phase P2.
8. La [structure d'implémentation de la CLI](specifications/cli-implementation-structure.md) (B6) précise l'organisation du code de la CLI : arborescence cible, modules et responsabilités, points d'entrée npm/bootstrap/Presentation, règles d'import, flux de collaboration entre modules, organisation des tests et conventions de modularité. Elle hérite des contrats D1 à D15, B1, B3, B4 et B5 sans les modifier et ne définit pas l'architecture du code généré (E1). Elle est publiée comme proposition soumise à revue ; les quatre décisions de B5 restent ouvertes.
9. Les [conventions d'architecture](architecture/architecture-conventions.md) et les [décisions techniques](architecture/technical-decisions.md) complètent ces documents pour le code généré et le cadrage produit. En cas de divergence sur le comportement ou l'architecture de la CLI, les spécifications CLI v1.0 prévalent ; pour la matrice de compatibilité, [compatibility.md](product/compatibility.md) fait autorité.
10. La [feuille de route documentaire](internal/documentation-roadmap-v1.2.md) organise le travail documentaire et les décisions encore ouvertes ; elle ne remplace aucun contrat normatif.

Les documents conservés dans [`docs/archive/`](archive/README.md) sont historiques et ne constituent pas une référence active.

## Politique de version

La version documentaire 3.6 publie la structure d'implémentation de la CLI (`docs/specifications/cli-implementation-structure.md`, B6) comme proposition d'organisation soumise à revue. Elle localise les modules et les frontières d'import de la CLI sans modifier les contrats hérités et sans fermer les quatre décisions ouvertes de B5. La feuille de route documentaire est alignée sur cette publication et clarifie l'articulation entre B5, B6 et E1 sans déplacer E1 ni modifier les décisions produit.

La version documentaire 3.5 a publié le premier livrable de la phase P2 : le contrat normatif du système de templates (`docs/specifications/template-system-spec-v1.0.md`). Son socle normatif est validé, mais le document n'est pas intégralement finalisé : quatre décisions restent À VALIDER (choix du moteur de rendu, mécanisme de composition des fichiers partagés, stratégie de cache, gestion de l'indentation et du formatage post-rendu). Les corrections post-publication ont réconcilié les sections de déterminisme et de normalisation limitée, séparé la validation physique des chemins de leur encodage `escapeJsString`, unifié les règles de compatibilité autour de `compatibleWith` et aligné les statuts de décisions. B5 est le premier livrable P2 ; B6 restait à réaliser à cette publication. La version 3.4 validait et publiait les contrats transverses de P1 : les contrats des ports et adaptateurs CLI (`docs/specifications/cli-internal-contracts-spec-v1.0.md`) et le plan de changement et transaction (`docs/specifications/change-plan-and-transaction-spec-v1.0.md`), mettait à jour la feuille de route en version 1.2 et clôturait P1. La version 3.3 validait et publiait le contrat de cycle de vie conjoint de la configuration et du manifeste local (`docs/specifications/configuration-and-manifest-lifecycle.md`), dernier contrat de données de P1. La version 3.2 validait les schémas normatifs de configuration (`authblueprint.config.json`) et du manifeste local (`authblueprint.manifest.json`). La version 3.1 intégrait la feuille de route documentaire, alignée sur l'état réel du dépôt et les décisions déjà couvertes. La version 3.0 correspondait à la réorganisation de la documentation active : promotion des documents produit et architecture, regroupement des documents réellement remplacés dans `docs/archive/anciennes-versions/v1.2/` et harmonisation des renvois avec les spécifications CLI v1.0.

Les quatre spécifications CLI v1.0 sont conservées sans modification et restent la baseline figée de l'implémentation MVP. Elles ne doivent pas être modifiées directement pour refléter un détail d'implémentation. Une modification du contrat exige une proposition, une analyse d'impact interdocumentaire, une mise à jour de version et des tests associés. Les corrections purement éditoriales sans changement de sens peuvent être intégrées sans changer la version, avec revue.

Le statut FINAL signifie que le périmètre décrit est suffisamment défini pour être implémenté. Il ne signifie pas que le logiciel est déjà implémenté ni qu'aucune version future ne sera nécessaire. Pour la spécification du système de templates (B5), FINAL s'applique au socle normatif validé ; les quatre décisions listées en §15 restent À VALIDER et le document n'est pas intégralement finalisé. La structure d'implémentation de la CLI (B6) est au statut PROPOSITION : ses choix d'organisation doivent être revus et validés avant d'être considérés comme normatifs, et elle ne préjuge pas des décisions ouvertes de B5.
