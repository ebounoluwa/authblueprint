# AuthBlueprint — Compatibilité

**Version documentaire :** 1.2 (document) · baseline active 3.0  
**Statut :** matrice de compatibilité MVP

> **Portée.** Cette matrice est la source de vérité pour les versions et combinaisons supportées. Les contrats de détection qui l'appliquent sont définis dans la [spécification des détecteurs ProjectContext v1.0](../specifications/project-context-detectors-spec-v1.0.md) ; en cas d'ambiguïté, la CLI ne choisit pas arbitrairement et demande une clarification.

## 1. Runtime

| Composant | Nouveau projet | Projet existant |
|---|---|---|
| Node.js | 22 LTS minimum | 22 LTS minimum pour support officiel |
| Express | 5.x | 4.x et 5.x |
| Prisma | 7.x | 6.x et 7.x |
| PostgreSQL | 15+ | 15+ |

Les versions non prises en charge doivent produire un avertissement explicite ou un refus contrôlé selon le niveau d'incompatibilité. AuthBlueprint ne doit pas tenter une migration majeure implicite.

## 2. Bases de données

- PostgreSQL 15+ est le seul moteur officiellement supporté dans le MVP.
- L'architecture peut être conçue pour faciliter l'ajout ultérieur de MySQL/MariaDB, SQLite, SQL Server ou MongoDB.
- Cette extensibilité ne constitue pas une promesse de compatibilité actuelle.

## 3. Gestionnaires de paquets

| Gestionnaire | Support |
|---|---|
| npm | Oui |
| pnpm | Oui |
| Yarn | Oui |

Règles de détection :
- projet existant : détection via lockfiles ;
- dossier vide : npm par défaut ;
- plusieurs lockfiles : demander confirmation ;
- ne pas convertir silencieusement le gestionnaire d'un projet existant.

La version exacte de chaque gestionnaire n'est pas encore fixée ; elle doit être compatible avec le runtime Node.js et les dépendances retenues.

## 4. JavaScript, TypeScript et systèmes de modules

Pris en charge :
- JavaScript ;
- TypeScript ;
- CommonJS ;
- ESM.

Valeurs par défaut pour un dossier vide :
- JavaScript ;
- CommonJS.

Pour un projet existant, détecter les conventions à partir de `package.json`, extensions, configuration TypeScript et fichiers présents. Ne pas convertir automatiquement le projet d'un système de modules à un autre.

## 5. Dépendances techniques retenues

| Besoin | Technologie |
|---|---|
| ORM | Prisma |
| Base de données | PostgreSQL |
| Validation | Joi |
| JWT | jose |
| Hachage mot de passe | argon2, Argon2id |
| Logging | Pino |
| E-mail initial | SMTP via adaptateur Nodemailer |
| Tests | Jest |

La version exacte des dépendances devra être épinglée ou résolue selon la politique de génération et le gestionnaire de paquets détecté. Les templates et tests doivent couvrir les variantes CommonJS/ESM et JavaScript/TypeScript prises en charge.

## 6. Particularité jose et CommonJS

`jose` est à traiter comme une dépendance ESM-first dans les versions modernes. Les templates CommonJS doivent employer une stratégie compatible, notamment l'import dynamique si la version choisie l'exige. La version exacte et la matrice Node.js doivent être vérifiées au moment de l'implémentation et des tests ; ne pas supposer qu'un `require('jose')` direct fonctionne.

## 7. Compatibilité Prisma/PostgreSQL

Le modèle `User` utilise `@db.Uuid` et `dbgenerated("gen_random_uuid()")`. Les migrations doivent vérifier la disponibilité de `gen_random_uuid()` sur PostgreSQL 15+ et produire un schéma cohérent. Le générateur ne doit pas remplacer silencieusement une stratégie UUID existante dans un projet.

## 8. Projet existant

AuthBlueprint doit :
- détecter les versions et le gestionnaire de paquets ;
- détecter JavaScript/TypeScript et CommonJS/ESM ;
- repérer Prisma et Express ;
- conserver les conventions de dossiers autant que possible ;
- avertir des versions non prises en charge ;
- demander une clarification lorsque la détection est ambiguë ;
- ne pas imposer de migration de version ou de structure.

## 9. Hors matrice MVP

Aucun support officiel MVP n'est annoncé pour :
- moteurs de base de données autres que PostgreSQL ;
- versions Express autres que 4.x et 5.x ;
- versions Prisma autres que 6.x et 7.x ;
- runtimes Node.js antérieurs à 22 LTS.


## 10. Périmètre fonctionnel couvert

La matrice de compatibilité de ce document s'applique au catalogue MVP suivant : `registration`, `email-verification` (opérations `verify-otp` et `resend-otp`), `login` et `refresh`. Le catalogue canonique est défini dans [MVP §3.1](mvp.md#31-catalogue-canonique-des-fonctionnalités).

`password-reset`, `two-factor-authentication` et le rate limiting ne font pas partie du MVP et ne sont donc pas couverts comme fonctionnalités disponibles. `remove` et `update` sont des commandes CLI de gestion des composants générés, non des features d'authentification.

## 11. Tests

Jest est le framework de test par défaut du générateur. La configuration doit être adaptée au langage et au système de modules du projet cible ; les tests sont générés avec chaque fonctionnalité.

## 12. Historique documentaire

- **1.1 :** ajout de Jest et précision de l'adaptation des tests aux variantes de langage et de modules.
- **1.2 :** ajout du périmètre fonctionnel couvert par la matrice de compatibilité (section 10 après reclassement).
- **Baseline active 3.0 :** promotion dans `docs/product/`, alignement du renvoi vers la spécification des détecteurs et correction de l'ordre des sections.
