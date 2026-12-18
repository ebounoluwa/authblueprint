# AuthBlueprint — Protocole de mise à jour de la documentation

**Version documentaire :** 3.4  
**Statut :** processus interne (contributeurs et agents IA)

À lire avant de documenter une nouvelle route, de modifier le contrat de l'API ou de
publier une version documentaire.

> **Portée.** Le dépôt est en phase de cadrage documentaire. Il ne contient ni code, ni
> `package.json`, ni tests : les règles de release logicielle sont regroupées en
> [annexe](#annexe--release-et-tag-à-activer-à-limplémentation) et ne s'appliquent qu'à
> partir du début de l'implémentation.

---

## 1. Workflow Git

Le workflow de base est défini dans [`CONTRIBUTING.md`](../../CONTRIBUTING.md) §1 et n'est
pas dupliqué ici. En résumé :

1. Créer une branche depuis `develop` (`feat/…`, `fix/…`, `docs/…`, `chore/…`).
2. Effectuer la tâche sur cette branche uniquement.
3. Créer **un commit par tâche**.
4. Pousser la branche (`-u` à la première publication).
5. Demander la confirmation avant toute intégration.

> **Aucune modification n'est faite directement sur `main`, `staging` ou `develop`.**
> Ces trois branches permanentes ne reçoivent que des merges.

---

## 2. Intégration locale d'une branche

L'intégration se fait **en local, puis est poussée** : aucun merge dans l'interface GitHub
n'est nécessaire, les branches distantes sont mises à jour par `git push`.

### Étape 1 — Demander la confirmation

L'agent résume la branche (titre, commits, vérifications) puis demande :

> « La branche `<branche>` est poussée. Je déclenche l'intégration locale :
>
> 1. Rebase de `<branche>` sur `develop`, puis merge dans `develop` ;
> 2. Merge de `develop` → `staging` (merge commit) ;
> 3. Merge de `staging` → `main` (merge commit) ;
> 4. Push de `develop`, `staging` et `main` ;
> 5. Suppression de `<branche>` en local et sur le remote.
>
> Je continue ? »

Sans réponse affirmative, l'agent s'arrête et ne merge rien.

### Étape 2 — Intégration locale (après confirmation)

```bash
# 0. Se mettre à jour
git fetch --all --prune
git checkout develop && git pull --ff-only

# 1. Rebaser la branche sur develop, puis l'intégrer (fast-forward)
git checkout <branche>
git rebase develop
git checkout develop
git merge --ff-only <branche>

# 2. develop → staging (merge commit)
git checkout staging && git pull --ff-only
git merge --no-ff develop -m "Merge branch 'develop' into staging"

# 3. staging → main (merge commit)
git checkout main && git pull --ff-only
git merge --no-ff staging -m "Merge branch 'staging' into main"

# 4. Envoyer les trois branches
git push origin develop staging main
```

- Le rebase réécrit les commits de la branche : c'est l'équivalent local de « Rebase and
  merge ». En cas de conflit, s'arrêter et demander une consigne — ne jamais forcer
  (`--force`).
- Les merges vers `staging` et `main` sont volontairement des merge commits (`--no-ff`)
  pour garder la trace de l'intégration.
- Si le push est refusé (protection de branche, droits insuffisants), s'arrêter, expliquer
  et attendre une consigne.

### Étape 3 — Suppression de la branche

```bash
git branch -D <branche>
git push origin --delete <branche>
git fetch --prune
```

Une fois l'intégration terminée, l'agent reprend l'opération suivante demandée.

---

## 3. Version documentaire

La version de référence est celle affichée en tête de [`docs/README.md`](../README.md) :
`**Version documentaire :** X.Y`.

- Elle est affichée en tête de chaque document de `docs/` (version de sa dernière mise à
  jour) et dans le pied de page du `README.md` racine.
- Un incrément se décide au moment de la publication documentaire, pas à chaque tâche :
  une tâche alimente l'historique, la version est figée à la consolidation.
- Incréments (SemVer adapté au documentaire) :
  - **MAJOR** : rupture de structure (suppression ou fusion de document, réorganisation
    des dossiers, changement de contrat documentaire).
  - **MINOR** : ajout compatible (nouveau document, nouvelle section majeure, nouveau
    domaine documenté).
  - **PATCH** : correction (coquille, lien cassé, reformulation, précision sans impact).
- Les documents doivent rester **cohérents entre eux** : une version affichée ne doit pas
  contredire `CHANGELOG.md` (racine).

---

## 4. Convention de commits

Les messages suivent [Conventional Commits](https://www.conventionalcommits.org/fr/) :
`type(scope): description` **à l'impératif**, en minuscules, sans point final. La liste des
types et les règles sont définies dans [`CONTRIBUTING.md`](../../CONTRIBUTING.md) §2.

| Type       | Usage                                                        |
| ---------- | ------------------------------------------------------------ |
| `feat`     | Nouvelle capacité exposée par le générateur.                 |
| `fix`      | Correction de bug ou d'incohérence documentaire.             |
| `docs`     | Documentation uniquement (`README`, `docs/`, `CHANGELOG`).   |
| `refactor` | Réorganisation sans changement de comportement observable.   |
| `test`     | Ajout ou correction de tests.                                |
| `chore`    | Outillage, dépendances, configuration, release.              |
| `perf`     | Amélioration de performance.                                 |

Exemples : `docs(internal): adapter le protocole de documentation`,
`feat(auth): générer l'endpoint de vérification OTP`,
`chore(release): v2.1.0`.

### Commits atomiques

**Règle générale :** Un commit doit correspondre à **un changement cohérent et identifiable**.

- Chaque commit doit pouvoir être compris isolément et représenter une unité logique de travail.
- Ne jamais regrouper des modifications indépendantes dans un seul commit.
- Ne jamais mélanger plusieurs tâches ou plusieurs types de changements dans un même commit.
- Lorsqu'une tâche implique plusieurs modifications indépendantes (par exemple, harmoniser plusieurs sections d'un document), créer un commit par modification.
- Un commit doit pouvoir être revert sans affecter d'autres changements logiquement distincts.

Exemples de commits atomiques corrects :
- `docs(specifications): align RuntimeDetector with §15.7`
- `docs(specifications): align PackageManagerDetector with §15.3`
- `docs(changelog): add ProjectContext Detectors harmonization entry`

Exemple de commit non atomique (à éviter) :
- `docs(specifications): align all detectors with final rules` (regroupe 5 modifications indépendantes)

### Co-auteur (optionnel)

Lorsque demandé explicitement, ajouter une ligne `Co-authored-by:` dans le corps du message de commit pour reconnaître la contribution d'un agent IA :

```
docs(specifications): align RuntimeDetector with §15.7

Remove obsolete 'À préciser' mention resolved by final rule §15.7
regarding prereleases and invalid version handling.

Co-authored-by: Kiro <kiro@kiro.dev>
```

Cette ligne doit être placée après le corps du message, séparée par une ligne vide.

Format du message complet avec co-auteur :
```
type(scope): description courte

Corps du message optionnel expliquant le contexte
et les détails de la modification.

Co-authored-by: Nom <email>
```

**Par défaut, ne pas ajouter de co-auteur.** L'ajouter uniquement si l'utilisateur le demande explicitement pour une tâche ou une série de commits spécifique.

---

## 5. Changelog documentaire

[`CHANGELOG.md`](../../CHANGELOG.md) (à la racine du dépôt) suit l'esprit de
[Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et décrit **l'impact par version
documentaire publiée**, pas le détail d'implémentation.

- Format d'une entrée :

  ```markdown
  ## Version X.Y — AAAA-MM-JJ

  Résumé en une phrase de la consolidation.

  ### Modifications principales
  - Impact lisible par un lecteur de la documentation.

  ### Documents
  - État des documents concernés (mis à jour, ajouté, conservé).
  ```

- Une entrée = un impact lisible ; **pas** de liste de fichiers ni de détail de couches.
- Le détail technique (commits, vérifications) reste dans la branche et la description de
  l'intégration, pas dans le changelog.
- Ne jamais réécrire une version déjà publiée.
- L'entrée est ajoutée dans la même branche que le travail documentaire.

---

## 6. Checklist de mise à jour documentaire

Chaque document a un propriétaire unique. Mettre à jour le document concerné, pas un
doublon.

| Contenu modifié                                     | Document propriétaire                                   |
| --------------------------------------------------- | ------------------------------------------------------- |
| Comportement de la CLI (commandes, modes, protections, codes de sortie) | [`docs/specifications/cli-specification-v1.0.md`](../specifications/cli-specification-v1.0.md) |
| Architecture interne de la CLI (couches, ports, planification, exécution) | [`docs/specifications/cli-architecture-decisions-v1.0.md`](../specifications/cli-architecture-decisions-v1.0.md) |
| Contrat ProjectContext (schéma, invariants, builder, validator) | [`docs/specifications/project-context-spec-v1.0.md`](../specifications/project-context-spec-v1.0.md) |
| Détecteurs ProjectContext (contrats, priorités, snapshot) | [`docs/specifications/project-context-detectors-spec-v1.0.md`](../specifications/project-context-detectors-spec-v1.0.md) |
| Schéma de `authblueprint.config.json` (structure, types, défauts, validation) | [`docs/specifications/authblueprint-config-schema-v1.0.md`](../specifications/authblueprint-config-schema-v1.0.md) |
| Schéma du manifeste local (features, fichiers, empreintes, packages, provenance) | [`docs/specifications/authblueprint-manifest-schema-v1.0.md`](../specifications/authblueprint-manifest-schema-v1.0.md) |
| Cycle de vie configuration/manifeste (états, préconditions, cohérence, mise à jour, récupération) | [`docs/specifications/configuration-and-manifest-lifecycle.md`](../specifications/configuration-and-manifest-lifecycle.md) |
| Vision, principes, public cible                 | [`docs/product/vision.md`](../product/vision.md)        |
| Périmètre MVP et catalogue canonique             | [`docs/product/mvp.md`](../product/mvp.md)              |
| Matrice de compatibilité                         | [`docs/product/compatibility.md`](../product/compatibility.md) |
| Configuration, secrets et valeurs par défaut     | [`docs/product/configuration.md`](../product/configuration.md) |
| Architecture et conventions du code généré       | [`docs/architecture/architecture-conventions.md`](../architecture/architecture-conventions.md) |
| Décisions techniques (ADR)                       | [`docs/architecture/technical-decisions.md`](../architecture/technical-decisions.md) |
| Index, version, règles de maintenance               | [`docs/README.md`](../README.md)                        |
| Feuille de route documentaire, priorités et décisions ouvertes | [`docs/internal/documentation-roadmap-v1.2.md`](documentation-roadmap-v1.2.md) |
| Statut, périmètre, feuille de route                 | [`README.md`](../../README.md)                          |
| Historique des versions documentaires               | [`CHANGELOG.md`](../../CHANGELOG.md)                    |
| Documents remplacés (lecture seule)                 | [`docs/archive/README.md`](../archive/README.md)        |

Checklist :

- [ ] Le contenu est documenté dans son document propriétaire.
- [ ] Une décision structurante est documentée dans les spécifications actives et reflétée dans les documents concernés.
- [ ] L'index et la version de `docs/README.md` sont à jour.
- [ ] Le `README.md` racine est mis à jour si le statut, le périmètre ou la feuille de
      route changent.
- [ ] Une entrée est ajoutée dans `CHANGELOG.md`.
- [ ] Seules les fonctionnalités **implémentées** (ou les décisions **validées**) sont
      documentées.
- [ ] Les liens internes sont valides et aucun doublon actif n'existe à la racine du dépôt.
- [ ] Les documents archivés dans `docs/archive/anciennes-versions/` ne sont pas modifiés.
- [ ] Le travail est sur une branche dédiée, avec un commit par tâche.

---

## 7. Organisation de `docs/`

- `docs/product/` : vision, périmètre MVP et catalogue canonique, compatibilité, configuration.
- `docs/architecture/` : architecture et conventions du code généré, décisions techniques (ADR).
- `docs/specifications/` : spécifications normatives de la CLI v1.0 (comportement, architecture, ProjectContext, détecteurs) et contrats normatifs P1 de configuration, de manifeste local et de cycle de vie.
- `docs/reviews/` : revue finale interdocumentaire de la baseline.
- `docs/internal/` : documentation interne et processus (ce protocole et la feuille de route documentaire).
- `docs/archive/` : documents remplacés, conservés en lecture seule sous `docs/archive/anciennes-versions/` (ancienne spécification CLI v0.3 et ancien rapport de revue v1.2).

À la racine : `README.md`, `CONTRIBUTING.md` et `CHANGELOG.md` (historique documentaire puis releases logicielles).

Les six documents de cadrage v1.2 ont été promus dans `docs/product/` et `docs/architecture/` lors de la baseline 3.0 ; ils ne sont pas dupliqués dans l'archive. Seuls les documents réellement remplacés sont conservés dans [`docs/archive/`](../archive/README.md) et ne doivent pas être modifiés.

Règle : la documentation de ce dossier est la source de vérité ; aucun doublon actif ne doit exister à la racine du dépôt en dehors de ces trois fichiers.

---

## Annexe — Release et tag (à activer à l'implémentation)

Cette annexe ne s'applique **qu'à partir du moment où le dépôt contient du code**
(`package.json`, scripts de formatage et tests). Elle est conservée pour être activée sans
réécriture du protocole.

### Prérequis

- `package.json` existe et porte la version de référence du logiciel.
- Le formatage et les tests sont exécutables (`npm run format:check`, `npm test` ou
  équivalent selon le gestionnaire détecté).
- Le `CHANGELOG.md` racine porte l'historique documentaire puis les entrées de release
  logicielle ; les deux types d'entrées restent distingués par leur version et leur date.

### Versionnage logiciel

- **MAJOR** : rupture de contrat (suppression ou changement incompatible d'un endpoint,
  migration de schéma, changement de technologie).
- **MINOR** : ajout compatible (nouveau domaine, nouvelle route, nouveau champ optionnel).
- **PATCH** : correction de bug, sécurité, documentation, outillage.

### Checklist de release

1. [ ] Mettre à jour `package.json` avec la nouvelle version.
2. [ ] Déplacer les entrées non publiées du changelog vers `## [X.Y.Z] - AAAA-MM-JJ` et
       rouvrir une section vide.
3. [ ] Mettre à jour les liens de comparaison en bas du changelog.
4. [ ] Vérifier que la documentation reflète l'état réel.
5. [ ] Vérifier le formatage et les tests.
6. [ ] Committer `chore(release): vX.Y.Z`.
7. [ ] Appliquer la section 2 (intégration), puis supprimer la branche.
8. [ ] Après confirmation, créer le tag annoté sur `main` et le pousser :

   ```bash
   git checkout main
   git pull --ff-only
   git tag -a vX.Y.Z -m "Release X.Y.Z"
   git push origin vX.Y.Z
   ```

9. [ ] Publier la release GitHub sur ce **tag existant**, en reprenant la section
       correspondante du changelog.

Le tag marque une **version stable sur `main`**, jamais une branche de travail. Un tag par
tâche n'est pas nécessaire : les commits mergés survivent à la suppression des branches.

---

**Dernière mise à jour** : 18 décembre 2026
